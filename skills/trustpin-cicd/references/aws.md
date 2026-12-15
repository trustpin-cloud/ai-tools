# AWS

Sources: TrustPin's DevOps guide (https://docs.trustpin.cloud/cli/devops-guide, section "AWS ACM: Automated Certificate Pinning on Renewal"), Automating with the CLI for projects with pinning policies (https://docs.trustpin.cloud/pinning-policies/automation), the command reference (https://docs.trustpin.cloud/cli/commands), the installation page (https://docs.trustpin.cloud/cli/installation), the CLI overview (https://docs.trustpin.cloud/cli/overview), the official CLI documentation (https://trustpin-cloud.github.io/homebrew-trustpin/trustpin-cli), AWS's documentation of ACM events (https://docs.aws.amazon.com/acm/latest/userguide/supported-events.html), and lessons from a working production deployment. Confirm AWS service details against the current AWS documentation.

## Contents

1. Choose a pattern
2. ACM renewal, event-driven
3. The simpler refresh-certs variant
4. What the Lambda needs
5. Writing the function
6. ACM rotates the key on every renewal, and every region has its own key
7. Scheduled refresh on AWS
8. Self-hosted configuration on S3 and CloudFront
9. Test safely
10. Infrastructure as code

## 1. Choose a pattern

| The user's situation | Pattern |
|---|---|
| The certificate lives in ACM and renews automatically | Sections 2 and 3: an EventBridge rule on the ACM event runs a Lambda |
| Any certificate, on a timetable | Section 7: a scheduled refresh |
| The domain is served from several regions or through CloudFront | Sections 2 and 7 together (see section 6) |
| The signed configuration is hosted on the user's own CDN | Section 8, on top of any pattern |

In production the best result combines the event (fast reaction to a renewal) with a schedule (a backstop for drift and for anything the event misses).

## 2. ACM renewal, event-driven

When ACM renews a certificate, an EventBridge rule detects it and starts a Lambda that updates the TrustPin pins and publishes.

Use the event as AWS documents it. ACM publishes `ACM Certificate Available` on issuance, renewal, import, and reimport. The certificate ARN is in the top-level `resources` array, and the kind of event is in `detail.Action`. A rule that matches renewals of specific certificates:

```json
{
  "source": ["aws.acm"],
  "detail-type": ["ACM Certificate Available"],
  "resources": ["<certificate ARN>", "<another certificate ARN>"],
  "detail": { "Action": ["RENEWAL"] }
}
```

If TrustPin's DevOps guide shows different names for the detail type or for the fields, follow the AWS documentation above, because the rule matches AWS's events. `ISSUANCE` fires for a new certificate. `IMPORT` and `REIMPORT` apply to certificates the user imported (a reimport can change the key). Ask the user whether to include them.

The function's flow, per the guide:

```
ACM certificate becomes available (renewal)
  -> EventBridge rule
  -> Lambda function:
       1. resolve which monitored certificate fired (resources[0])
       2. either refresh-certs (section 3), or get the certificate from ACM,
          extract the SPKI SHA-256 pin, cleanup, and upsert
       3. if config_version differs from published_version (or an active
          signing profile is active_unpublished): dry run, then sign with
          the BYOK keys (ES256, and ES512 once es512-v1 is active) or a
          KMS signer (and the approved pinning policy digest, when the
          project needs one)
```

The guide's handler runs `cleanup` unconditionally and signs without checking. Keep its steps, but add the checks in section 5: on a project with pinning policies, `cleanup` can remove an expired CA approval and change the digest the next `sign` needs.

Prerequisites from the guide: an ACM certificate with automatic renewal, a TrustPin project that uses BYOK, the BYOK private key and the TrustPin API token both stored in AWS Secrets Manager. When the project's `es512-v1` signing profile is active (it publishes for apps built with SDK 9), the ES512 private key too, passed to `projects sign` with `--private-key-es512`; or the two keys stay in AWS KMS and the function signs with `--signer` (section 5).

## 3. The simpler refresh-certs variant

If the renewed certificate is served publicly, the guide's simpler alternative replaces the ACM export, the SPKI extraction, the date conversion, and the separate cleanup:

1. `trustpin-cli projects refresh-certs <org> <project> --domain <fqdn> --remove-expired --output json`
2. Sign, only if there is something to publish (see section 5).

The function then needs no `acm:GetCertificate` permission and no cryptography library. EventBridge only tells it when to refresh. It also replaces any custom lookup of Certificate Transparency through a third-party API, which adds a dependency and rate limits. Keep the full extraction flow only when the certificate is served on a private endpoint TrustPin cannot reach, or when it must be pinned before it goes live.

**Timing:** TrustPin's lookup pins the live certificate plus every unexpired issuance found in Certificate Transparency, and it can pin a certificate issued ahead of its deployment, so the renewed certificate can often be pinned as soon as it is issued. `refresh-certs` also fails closed: if the lookup finds nothing, it changes nothing. A scheduled refresh (section 7) is a reasonable backstop if a run at renewal time finds nothing. Let the user decide.

## 4. What the Lambda needs

Least privilege:

- `secretsmanager:GetSecretValue` on exactly the secrets the run needs: the API token and the BYOK private key (one more if the user's ES256 key is password-protected), plus the ES512 private key once the project's `es512-v1` signing profile is active (only the ES512 key when `legacy-es256` is frozen or the project has the ES512 key only).
- For BYOK keys kept in AWS KMS instead (signing with `--signer`): `kms:Sign` and `kms:GetPublicKey` on exactly the project's keys (key spec `ECC_NIST_P256` for ES256, `ECC_NIST_P521` for ES512), and no private key secret.
- For a project that has, or had, an issuer or root pinning policy: read access to the stored pinning policy digest. The digest is not a secret but an approval record. Keep it where only the people who review the pinning policy can change it (for example a Parameter Store parameter whose write access is limited to them), not in a function environment setting that anyone who deploys the function can edit. The function only reads it; it never writes it.
- `acm:GetCertificate` and `acm:DescribeCertificate` on exactly the monitored certificates, only for the full extraction flow (not the refresh-certs variant).
- Permission for EventBridge to invoke the function, scoped to each rule (one permission per rule).
- Log permissions, and a log group with a retention period.

Secrets handling:

- The secrets are read inside the function at run time. They never go in the template, in a parameter, in plain environment settings, in the repository, or in logs. Pass only the secret ARNs (or names) to the function.
- Let the infrastructure code create the secret containers without values, and have the user set the values out of band. The state then never holds a secret.
- The BYOK secret must be a PEM private key that contains only the `EC PRIVATE KEY` block. A key generated with `openssl ecparam -genkey` also prints an `EC PARAMETERS` block, which must be removed, or generate it with `-noout` (the command reference states this). The ES512 key is a P-521 key in an unencrypted PEM file (`openssl ecparam -name secp521r1 -genkey -noout`).
- Write each key file with permissions only the function can read (the CLI refuses a key file that other users can read).
- Use the variable names and options TrustPin's guide gives: `TRUSTPIN_API_TOKEN` for the token, `--private-key <file>` for the BYOK key, `--private-key-es512 <file>` for the ES512 key, and, for a password-protected ES256 key, `TRUSTPIN_MASTER_PASSWORD` set only in the CLI process's environment or the password piped to `--password-stdin`. Never pass `--password`: it is deprecated, and a command-line argument shows in the process list and in logs.

## 5. Writing the function

From the guide and from a working deployment:

- **Runtime.** The guide uses a custom runtime (`provided.al2023`, handler `bootstrap`) with a shell script. A managed runtime such as Python works well too: `boto3` is already available, and the SPKI pin needs a cryptography library only in the full extraction flow. Choose a runtime that AWS currently supports, and check the support dates in the AWS documentation, because older runtimes get deprecated. With Terraform, the AWS provider version must know the runtime identifier, so a new runtime can require a provider upgrade. Package native wheels for the Lambda platform (for example `pip install --platform manylinux2014_x86_64 --only-binary=:all:`). Use 120 seconds and 256 MB as a starting point, as the guide does.
- **Bundle the CLI** in the deployment package and call it by absolute path. Bundle `trustpin-cli-linux-x64` for x86_64 or `trustpin-cli-linux-arm64` for ARM from the `v9.1.0` release tag (`https://github.com/trustpin-cloud/homebrew-trustpin/releases/download/v9.1.0/<binary>`; a project that publishes for SDK 9 needs 9.1.0 or later), with its SHA-256 verified against the digest listed in `trustpin-integration`'s `references/cli.md` section 2, not the `latest` download the guide's deployment step uses. Never make one up.
- **Writable home.** Lambda's file system is read-only except `/tmp`. Set `HOME` to `/tmp` for the CLI process so it can write its configuration.
- **Clean up.** `/tmp` survives between invocations while the execution environment stays warm. Delete the key files and any CLI configuration file in a `finally` block, so a token or key never lingers.
- **Fail on any non-zero exit from staging.** Do not treat API errors from `refresh-certs`, `upsert`, or `cleanup` as success. A swallowed error can publish a configuration that lacks the new pin, and the next certificate switch then breaks pinning in installed apps. Decide whether to sign by comparing `config_version` with `published_version`, not by tolerating exit codes or parsing each staging command's result. Surface the failure so the invocation fails visibly.
- **Sign only when there is something to publish.** `projects sign`, and `projects sign --dry-run` too, stop with `VERSION_ALREADY_PUBLISHED` (exit code 2) when the current version is already published. After an ACM renewal there is usually a new pin, but a scheduled run often has nothing to publish. Per project, read `projects get --output json` after staging and compare `data.project.config_version` with `data.project.published_version` (a missing published version counts as 0). When they are equal, end the invocation successfully without signing, unless `projects keys list` shows an active profile as `active_unpublished` (right after SDK 9 signing is activated; `sign` then publishes that profile's file for the published version only, see `SKILL.md`, "Design the job", step 4). Otherwise run `sign --dry-run` (credentials preflight), then `sign`. Parse the JSON. Do not match substrings of the output.
- **Sign for every active signing profile.** One `sign` run signs every file of the project: with BYOK keys, pass `--private-key` and, once `es512-v1` is active, `--private-key-es512` (only `--private-key-es512` when `legacy-es256` is frozen or the project has the ES512 key only). Without the ES512 key the run stops with `MISSING_PRIVATE_KEY_ES512` (exit code 4). With the keys in AWS KMS, pass `--signer <program> --signer-mode digest` in place of the key files, and base the program on the example in the official CLI documentation (`signer-aws-kms.sh`); give `--signer-timeout` a value well under the function's timeout.
- **Map `sign`'s exit codes as documented.** Exit code 2 with `PUBLISHED_VERSION_CHANGED`, `VERSION_ALREADY_PUBLISHED`, `PUBLISH_IN_PROGRESS`, `PUBLISH_CONFLICT`, `PUBLISHED_CONFIGURATION_UNREADABLE`, or `CA_STATE_UNAVAILABLE`: nothing was published, run again later. `PUBLICATION_UNCONFIRMED`: check with `projects get` before signing again. `CLI_UPGRADE_REQUIRED`: the bundled CLI is too old for a project that publishes for SDK 9; bundle 9.1.0 or later. `CONTENT_DIGEST_DISAGREES`, `POLICY_DIGEST_DISAGREES`, and exit code 8 (including the signer's `SIGNER_FAILED`, `SIGNER_OUTPUT_INVALID`, `SIGNER_SIGNATURE_INVALID`): stop, do not retry. Exit codes 4 and 10 (including `MISSING_PRIVATE_KEY_ES512` and `NO_SIGNING_KEY`): a person has to look (see the pinning policies bullet). Fail the invocation visibly in every one of these cases; read `error_code` and `error_message` from the JSON output for the alert. A pending distribution exits 0: the version is stored and reaches devices without signing again.
- **Recovery after a failed sign.** If signing fails after staging, the staged changes stay unpublished, so `config_version` still differs from `published_version` and the next run (the scheduled backstop, or a manual invocation) publishes them. Make the failed invocation visible so someone looks before then.
- **Pinning policies.** Leaf pins stay the main path: apps on SDKs before 8.0.0 enforce only them, whatever the domain's policy. For a project that has, or had, an issuer or root policy (read `data.project.domains[].ca_policy` from `projects get --output json`), follow https://docs.trustpin.cloud/pinning-policies/automation and `SKILL.md`'s "Pinning policies" section:
  - Pass the stored digest on every sign: `--ca-policy-digest "$DIGEST"`, read from the protected location in section 4. Never take it from a dry run in the same invocation or from a TrustPin API response.
  - In the full extraction flow, run `cleanup --dry-run --output json` first, and run the real `cleanup` only when `data.removed_ca_authorizations` is 0 and `data.switched_to_strict_leaf` is empty. Otherwise skip it and alert: removing an expired approval, or the switch of a domain to Strict leaf that comes with it, changes the digest and needs a person.
  - Log `ca_candidates` from `refresh-certs` as a warning for a person. A candidate authorizes nothing, and the function never acts on it.
  - `CA_POLICY_DIGEST_REQUIRED`, `CA_POLICY_DIGEST_MISMATCH`, `CA_LEAF_PIN_REQUIRED` (exit code 4), and `CA_PINNING_NOT_ENABLED` (exit code 10) mean "needs review": alert, do not retry. A person reviews in the console, stores the new digest, or adds the missing leaf pin; the next run publishes.
  - The function never selects or changes a pinning policy and never approves a CA.
- **Do not feed already-expired certificates to `upsert`.** A third-party certificate source can list expired certificates. `cleanup` removes their pins and the next run adds them again, so the version changes on every run and the job signs every time. Filter them out first, or use `refresh-certs`, which handles it.
- **Several certificates, several projects.** One function can serve several certificates and projects. Keep a non-secret mapping from certificate ARN to domain in the configuration. On an event, look up the domain from `resources[0]`, upsert into every project, then sign each project once after all its upserts. Fail clearly when the ARN is not in the mapping.
- **Network calls need timeouts.** Without one, a hung call runs until the function times out.

## 6. ACM rotates the key on every renewal, and every region has its own key

ACM generates a new key pair at every renewal and does not support key reuse, so the SPKI pin changes every time. To avoid pinning failures in installed apps:

- Keep the old and new pins active together during the overlap.
- The guide recommends 7 to 14 days of overlap for mobile apps. Apps that users open rarely need a longer overlap. For server-to-server use with guaranteed refresh, hours to days can be enough.
- `refresh-certs` maintains the overlap for you: its lookup returns every unexpired issuance TrustPin can see, so the new certificate is pinned alongside the one still being served, and the old pin stays until it expires.
- Never remove an unexpired pin to "clean up". `cleanup` and `--remove-expired` remove only expired pins. `--remove-expired` applies to the single domain named, and `cleanup` sweeps the whole project.

Every ACM certificate has its own key pair, and certificates are regional. A domain served from several regions, or from CloudFront (whose certificate lives in us-east-1) alongside regional load balancers, has several valid certificates with different SPKI pins. Pin all of them, not only the one the event names. A scheduled `refresh-certs` finds them through Certificate Transparency, which is the reason to keep a schedule next to the event.

## 7. Scheduled refresh on AWS

For any certificate, or as the backstop in sections 3 and 6:

- An EventBridge scheduled rule or EventBridge Scheduler invokes the same Lambda, or starts a CodeBuild project that reads a `buildspec.yml` in the repository. A common interval for the backstop is every 12 hours. The user chooses it.
- Or add the job as a CodeBuild action in CodePipeline, with a manual approval action before the signing stage.
- CodeBuild can map secrets from Secrets Manager or Parameter Store into the build environment (see the `env` section of the buildspec reference in the AWS documentation), so nothing is stored in the repository or in `buildspec.yml`. Grant the build role read access to those secrets only.
- A pipeline that runs on another CI service reaches AWS through OpenID Connect and a role with a narrow policy, not long-lived access keys.

The job follows the order in `SKILL.md`: pinned CLI install, refresh, the `config_version` and `published_version` comparison, dry-run preflight, sign behind approval (with the approved digest when needed), verify. Give the scheduled rule a name that matches its interval, so it does not mislead whoever reads the console later.

## 8. Self-hosted configuration on S3 and CloudFront

Only when the user hosts the signed configuration themselves (the SDK's configuration URL points to their CDN; that SDK side is out of scope for these skills, see the SDK documentation). An app built with SDK 9 needs the file for SDK 9 (`jws.es512.b64`) at its configuration URL, and an app built with SDK 8 or earlier needs `jws.b64`; host each file the user's apps read. The guide's deployment flow after signing, once per file:

1. Download the signed configuration: `trustpin-cli projects jws <org> <project> --profile <es512-v1 or legacy-es256> --output-file <path>` (without `--profile`, the command reads the file of the newest active signing profile).
2. Verify it: `trustpin-cli projects jws <org> <project> --profile <same profile> --verify`, and abort the deployment if it fails.
3. Upload the file to the bucket, with a cache policy the user chooses.
4. Invalidate the CloudFront path if needed.

Add those steps to the job after signing. The job role then also needs write access to that one bucket path and permission to create the invalidation.

## 9. Test safely

To test the deployed function, invoke it with a payload that mimics the event: `source`, `detail-type`, a `resources` array holding a monitored certificate ARN, and `detail.Action`. Give the CLI call a read timeout longer than the function's timeout. That invocation runs the whole flow, including signing and publishing, so it publishes a configuration. Only suggest it with the user's explicit go-ahead, after `projects sign --dry-run` has passed, and prefer a test project. A dry run needs an unpublished version (or an `active_unpublished` signing profile): when nothing is waiting to be published it stops with `VERSION_ALREADY_PUBLISHED` (exit code 2), which says nothing about the credentials. Never invoke the function yourself.

Test the scheduled path the same way, with a payload that is not an ACM event. A scheduled run that finds nothing to publish must end successfully without signing.

## 10. Infrastructure as code

The guide uses AWS SAM. If the repository already uses Terraform, CDK, or CloudFormation, write the equivalent in that tool and keep the same permissions and event pattern. A typical set of resources: the function and its role, the policy with the scoped permissions above, one EventBridge rule with its target and invoke permission for ACM renewals, a second rule with its target and invoke permission for the schedule, the secret containers (API token, BYOK key, and the ES512 key for SDK 9) or, with a KMS signer, the KMS key permissions, the protected digest parameter when the project needs one, and a log group with retention. Write the files only. The user reviews them and runs the deployment.

---
name: trustpin-cicd
description: Set up, review, or troubleshoot CI/CD automation for TrustPin certificate pins with trustpin-cli. Covers scheduled pin refresh, automatic pinning when an AWS ACM certificate renews (EventBridge and Lambda), CodeBuild and CodePipeline jobs, GitHub Actions, GitLab CI, Azure DevOps, Jenkins, CircleCI, release gates, and embedded-configuration regeneration. Use whenever the user wants TrustPin pin rotation, pin refresh, or signing and publishing automated in a pipeline or on AWS, or asks about running trustpin-cli in CI. To add the SDK to an app, use trustpin-integration instead.
license: TrustPin Binary License Agreement. See LICENSE
metadata:
  skill-version: "2.0.0"
  verified-against: "trustpin-cli 8.0.3"
  docs: https://docs.trustpin.cloud/cli/devops-guide
---

# TrustPin CI/CD automation

This skill designs and writes pipeline definitions that keep TrustPin certificate pins current, with `trustpin-cli`. It does not add the SDK to an app (that is the `trustpin-integration` skill). To publish an app attestation policy from CI (`trustpin-cli projects attestation update` and `sign`), read the `trustpin-attestation` skill's `references/project-side.md`; the same rules apply: no secret values, and no signing without the user's go-ahead.

TrustPin's CLI documentation is the source of truth: the DevOps guide (https://docs.trustpin.cloud/cli/devops-guide), the command reference (https://docs.trustpin.cloud/cli/commands), the installation page (https://docs.trustpin.cloud/cli/installation), and the overview (https://docs.trustpin.cloud/cli/overview). For projects with pinning policies, also Automating with the CLI (https://docs.trustpin.cloud/pinning-policies/automation) and Publishing with pinning policies (https://docs.trustpin.cloud/pinning-policies/publishing). This skill summarizes them and adds guardrails. If the guides or `trustpin-cli --help` differ from this skill, follow the guides and tell the user what differed.

## Before you start

1. Load the `trustpin-integration` skill and read its `references/cli.md`. Its safety rules apply here without exception:
   - Never ask for, read, print, or write an API token, master password, or private key.
   - Never run `trustpin-cli projects sign` without the user's explicit go-ahead in this conversation.
   - Never fix a failure by weakening pinning.
2. Choosing a domain's pinning policy and approving a CA are done only by a person in the TrustPin console. The CLI never selects a pinning policy or approves a CA (only `cleanup` can switch a domain back to Strict leaf; see "Pinning policies"). A pipeline you write never selects or changes a policy, never approves a CA, and never computes a pinning policy digest and then publishes with it. Do not work around this with direct API calls, by reusing the CLI's token against the API, or by scripting the console.
3. Do not create cloud resources, run commands that change an AWS account or any other system, deploy infrastructure, or enable a pipeline. You write the pipeline definition and, when the repository already uses infrastructure as code, the matching definitions. The user creates the secrets, applies the infrastructure, and turns the pipeline on.
4. If the user named a target (for example `aws`, `github`, `gitlab`), use it. Otherwise detect it from the repository (`buildspec.yml`, `template.yaml`, CDK, Terraform, `.github/workflows/`, `.gitlab-ci.yml`, `azure-pipelines.yml`, `Jenkinsfile`, `.circleci/config.yml`) and confirm before writing anything.

## Ask only what you cannot find

- What to automate: a scheduled pin refresh, pinning when an AWS ACM certificate renews, a release gate, embedded-configuration regeneration (only for apps the user states are protected by RASP), or a host inventory check.
- Which TrustPin project for which environment (one project per app and environment is the documented practice) and which hosts.
- The key mode: cloud-managed key with a master password, or bring your own key (BYOK). The ACM renewal flow in the guide assumes BYOK.
- Whether any domain of the project has a Leaf or issuer or Leaf or root pinning policy (`projects get` shows each domain's current policy; a `sign` that needs a digest stops with `CA_POLICY_DIGEST_REQUIRED`). If so, or once one was needed, who reviews and stores the pinning policy digest, and where (see "Pinning policies" below).
- Who approves a production publish, and whether the job should publish at all or stop after staging.

## Design the job

Leaf pinning kept current by automation is the main, fully supported path, and this order serves it. Keep staging separate from signing:

1. Install `trustpin-cli` 8.0.3, pinned. Download the binary from the `v8.0.3` release tag (`https://github.com/trustpin-cloud/homebrew-trustpin/releases/download/v8.0.3/<binary>`, not the `latest/download` path the installation page shows), and verify its SHA-256 against the digest listed for that file in `trustpin-integration`'s `references/cli.md`, section 2; never make one up. Homebrew (`brew tap trustpin-cloud/trustpin`, `brew trust trustpin-cloud/trustpin`, `brew install trustpin-cli`) installs the tap's current release rather than a fixed one; if the user prefers it, print `trustpin-cli --version` in the log. See `trustpin-integration`'s `references/cli.md`, section 2.
2. Authenticate from the provider's secret store: `TRUSTPIN_API_TOKEN` in the environment, and for a cloud-managed key `TRUSTPIN_MASTER_PASSWORD` in the environment (or the password piped to `projects sign --password-stdin`). Never use `--password`: it is deprecated, and a command-line argument shows in the process list and in logs. For BYOK, write the key from the secret store to a file only the job can read, pass it with `--private-key`, and delete it afterwards.
3. Stage with `projects refresh-certs` (the guide's recommended method), or `cleanup` plus `upsert` when the host is not observable by TrustPin. With pinning policies, run `cleanup` unattended only as described under "Pinning policies".
4. Decide whether there is something to publish: read `projects get --output json` and compare `data.project.config_version` with `data.project.published_version` (treat a missing published version as 0). When they are equal, exit successfully without running `sign` or `sign --dry-run`: both stop with `VERSION_ALREADY_PUBLISHED` (exit code 2) when the current version is already published.
5. When there is something to publish, rehearse with `projects sign --dry-run` so bad credentials fail before anything is uploaded (`INVALID_KEY_PAIR`, `INCORRECT_PASSWORD`), then sign, behind an approval step for production. Pass `--ca-policy-digest` with the stored, person-approved digest when the project needs one.
6. Confirm with `projects jws --verify`, and alert on failure.

A staged change that a run did not publish stays unpublished, so `config_version` differs from `published_version` and the next run publishes it. The same comparison also picks up changes someone staged in the console; say so to the user.

Handle exit codes as the documentation says, never by matching text. With `--output json`, an error response carries `status` `error`, `error_code`, and `error_message`, so branch on the exit code and `error_code`:

- Staging commands (`refresh-certs`, `upsert`, `cleanup`): any non-zero exit stops the job. Do not tolerate API errors: a swallowed error can leave the new pin out of a configuration that then gets published. `PROJECT_CHANGE_IN_PROGRESS` (exit code 2) means run again later.
- `sign` exit code 2 with `PUBLISHED_VERSION_CHANGED`, `VERSION_ALREADY_PUBLISHED`, `PUBLISH_IN_PROGRESS`, `PUBLISH_CONFLICT`, `PUBLISHED_CONFIGURATION_UNREADABLE`, or `CA_STATE_UNAVAILABLE`: nothing was published; run again later (the next run reviews against the current publication). `PUBLICATION_UNCONFIRMED`: check with `projects get` before signing again. `CONTENT_DIGEST_DISAGREES` or `POLICY_DIGEST_DISAGREES`: stop, do not retry, contact TrustPin support.
- `sign` exit code 4 or 10: nothing was published and a person has to look. Branch on `error_code`: the pinning policy codes (see "Pinning policies") are "needs review"; other exit-4 codes such as `MISSING_PRIVATE_KEY`, `CA_POLICY_DIGEST_UNDEFINED` or `PROJECT_BINDING_MISMATCH` are setup problems (check the key and the IDs; see the error table at https://docs.trustpin.cloud/pinning-policies/automation#exit-codes-and-error-codes). Either way, do not retry, and still end the job with that non-zero exit code so the stop is visible. `CLI_UPGRADE_REQUIRED` (exit 2) means install the current CLI.
- `sign` exit code 8 (for example `PUBLISHED_CONFIGURATION_UNVERIFIED`): stop and do not retry; check that the key belongs to the project.
- Any other non-zero exit: fail the job visibly. The full table is in the command reference (https://docs.trustpin.cloud/cli/commands#exit-codes) and in https://docs.trustpin.cloud/pinning-policies/automation#exit-codes-and-error-codes.

Also: allow one run at a time per project (never two pipelines for the same project at once), grant the job only the access it needs, and make it runnable by hand for the first test.

Facts about the CLI that shape the design:

- The API token is user-scoped: it reaches every project that user may access, and it can expire. Suggest creating it from an account that has only the access the pipeline needs (a suggestion; check TrustPin's documentation on token permissions), and plan for rotating it.
- `projects jws` exits 0 with empty output when nothing has been published yet, so a release gate must check for non-empty output as well as `--verify`.
- The `--allow-*` flags of `projects sign` (`--allow-no-valid-leaf-pin`, `--allow-domain-without-valid-pins`, `--allow-oversize`) are accepted with a deprecation warning and have no effect. Remove them from existing pipelines and never add them.

An unattended job that signs publishes to every installed app with no human involved. Say so plainly whenever you propose one, and offer the safer variant: stage in the job, then sign in a separate step that needs approval. Never present unattended signing as the only option.

## Pinning policies

Pinning policies (**Strict leaf**, the default; **Leaf or issuer** and **Leaf or root**, available on every paid plan, while the free plan has Strict leaf only) are an addition to leaf pinning, not a replacement. Apps on SDKs before 8.0.0 ignore issuer and root policies and enforce leaf pins only, so the job keeps refreshing leaf pins exactly as above for every domain, whatever its policy. Follow https://docs.trustpin.cloud/pinning-policies/automation exactly; in short:

**What the pipeline does on its own.** `refresh-certs` and `upsert` change leaf pins only, keep the pinning policy, and do not change the pinning policy digest. For a domain with an issuer or root policy, `refresh-certs` also reports CAs it sees that are not approved, under `ca_candidates` in its JSON output, with exit code 0; a failed CA lookup is reported in `ca_lookup_error` and changes neither the pins nor the exit code. A candidate authorizes nothing: surface it as a warning for a person, never act on it. `sign --ca-policy-digest "$TRUSTPIN_CA_POLICY_DIGEST"` publishes routine leaf changes unattended because the digest stays the same.

**Cleanup needs care.** `projects cleanup` removes expired leaf pins and also expired CA approvals, and it sets a domain left without any CA key to Strict leaf. Removing an approval (and with it any switch to Strict leaf) changes the digest the next `sign` needs. Run `cleanup --dry-run --output json` first; run the real cleanup unattended only when `data.removed_ca_authorizations` is 0 and `data.switched_to_strict_leaf` is empty, and otherwise leave it for a person to review. `refresh-certs --remove-expired` removes expired leaf pins of the named domain only.

**What stops it, and what a person then does.**

| Stops `sign` | Exit code | What a person does |
|---|---|---|
| `CA_POLICY_DIGEST_REQUIRED` (no digest given) or `CA_POLICY_DIGEST_MISMATCH` (the policy changed: an approval added, removed, extended, or cleaned up, or a policy switched) | 4 | Reviews the policy in the console and with `projects sign --dry-run`, then stores the new digest in the protected configuration; the next run publishes |
| `INVALID_CA_POLICY_DIGEST` | 4 | Fixes the stored value (64 hexadecimal characters, as the dry run prints it) |
| `CA_LEAF_PIN_REQUIRED` (a domain with an issuer or root policy has no unexpired leaf pin; nothing overrides it) | 4 | Adds the domain's current leaf pin (console, or `refresh-certs` or `upsert`), or sets the domain to Strict leaf in the console and stores the new digest |
| `CONFIGURATION_TOO_LARGE_FOR_OLDER_SDKS` or `CONFIGURATION_TOO_LARGE` | 4 | Cleans up expired entries or removes pins, approvals, or domains no longer needed |
| `CA_PINNING_NOT_ENABLED` (the plan does not allow a policy wider than the last publication's) | 10 | Moves the organization to a paid plan, or narrows or removes the policy |

The full scenario table (renewal under the same or a new intermediate, a move to a new root, an unapproved CA, an approval nearing or past its expiry) is on the automation page; read it before designing a job for such a project.

**The approved-digest workflow.** A person reviews the policy (`projects sign --dry-run`, which prints the review and the digest, or the console's **Publish** page) and stores the digest in CI configuration only they control: for example a variable of an environment that only the protected branch can deploy to and whose variables only administrators can edit, or a file on a protected branch whose changes need code-owner review. Nobody who can change the pinning policy alone should be able to change it. The publishing job reads it and passes `--ca-policy-digest` on every run. Never derive the digest in the run that publishes it (for example by piping a dry run's digest into the real run), and never read it from a TrustPin API response: that approves whatever is there. A dry run needs the same signing credentials as a real run, so a job that shows a reviewer the dry run's review is started by hand from the same protected environment (or the reviewer runs it on a workstation), never from a less protected one.

When the digest is required: when the configuration carries a CA approval, when the last publication carries one, or when the last publication is not available. A project that never had an issuer or root policy publishes without it (an empty value counts as not given). Once a project has had one, keep the digest configured. A stale digest given when none is required still stops the run with `CA_POLICY_DIGEST_MISMATCH`.

The CLI needs pinning policy support for such a project: `trustpin-cli projects sign --help` lists `--ca-policy-digest` (8.0.3 does).

## Pick the provider reference

- AWS, including ACM renewal, EventBridge, Lambda, CodeBuild, CodePipeline, and S3 with CloudFront for a self-hosted configuration: read `references/aws.md`.
- GitHub Actions, GitLab CI, Azure DevOps, Jenkins, CircleCI, and mobile CI services: read `references/ci-providers.md`.

## Secrets

Do not copy credential-handling commands into pipeline files. Wire each secret through the provider's own secret store, by name, and use the variable names and options in TrustPin's DevOps guide: `TRUSTPIN_API_TOKEN`, `TRUSTPIN_MASTER_PASSWORD` (or `--password-stdin`), and `--private-key` with a job-only file for BYOK. Never write a secret value, never echo one, never pass one on the command line, and never put one in a template parameter, a plain environment setting, or a repository file. The pinning policy digest is not a secret, but it is an approval record: keep it where only its reviewers can change it.

## Finish

1. Validate what you can without side effects: parse the YAML or JSON, check shell scripts with `bash -n` (and `shellcheck` if installed), and use the provider's linter if it is installed. Do not run the pipeline and do not invoke cloud functions, because the guide's test invocation runs the full flow, including publishing.
2. Report: the files you created or changed, the jobs and their order, the secrets the user must create (by purpose, never by value), where the approval gate is, who stores the pinning policy digest and where (if the project needs one), how to run it by hand for a first test, and what you did not check, including that you did not run the pipeline or touch any cloud account.
3. Do not claim that the pipeline makes the app compliant with any standard, and do not quote uptime figures.

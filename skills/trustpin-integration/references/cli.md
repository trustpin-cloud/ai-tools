# CLI, pin rotation, and CI

Source: https://docs.trustpin.cloud/cli/overview, /cli/installation, /cli/commands, /cli/devops-guide, https://docs.trustpin.cloud/pinning-policies/automation, and the official CLI documentation at https://trustpin-cloud.github.io/homebrew-trustpin/trustpin-cli. Applies to trustpin-cli 8.0.3. Run `trustpin-cli <command> --help` to confirm flags on the installed version.

## Contents

1. Safety rules
2. Install and authenticate
3. The model: stage, then sign
4. Command reference
5. Rotating a certificate
6. Bring your own key
7. CI pipelines
8. Embedded configuration in release builds
9. Exit codes
10. Behavior to rely on
11. Pinning policies and the approved digest

## 1. Safety rules

- **`projects sign` publishes to every installed app.** Do not run it without the user's explicit go-ahead in this conversation. Offer `--dry-run` first.
- **Secrets stay out of the chat and the repository.** The API token (`tp_...`), the master password, and a bring-your-own-key private key are secrets. Do not ask the user to paste them, do not read them, and never put a secret value in a command, a file, or a message. The user enters them at the CLI's own prompt, or supplies them from their CI secret store as environment variables (`TRUSTPIN_API_TOKEN`, and `TRUSTPIN_MASTER_PASSWORD` for cloud-managed keys) or through `--password-stdin`. Never use `--password`: it is deprecated because a command-line argument shows in the process list and shell history.
- **Pinning policies are a person's decision in the console.** The CLI never selects a policy or approves a CA, and you must not try to do either any other way (no direct API calls, no reuse of the CLI token against the API, no scripted console). Never derive, pick, or approve a pinning policy digest yourself. See section 11.
- **Staging commands are safe to preview.** `upsert`, `cleanup`, and `refresh-certs` accept `--dry-run`. Use it before the real run when working on a production project.
- **Read commands are safe.** `user info`, `projects list`, `projects get`, `projects config`, `projects jws`, `domains certificates` change nothing.

## 2. Install and authenticate

```bash
brew tap trustpin-cloud/trustpin
brew trust trustpin-cloud/trustpin   # one-time, required by Homebrew 6.0+
brew install trustpin-cli
```

Update with `brew update && brew upgrade trustpin-cli`. To install through a Brewfile, mark the formula as trusted so `brew bundle` does not prompt: `tap "trustpin-cloud/trustpin"` and `brew "trustpin-cloud/trustpin/trustpin-cli", trusted: true` (Homebrew 6.0+). Check the installed version with `trustpin-cli --version`. A CLI with pinning policy support lists `--ca-policy-digest` in `trustpin-cli projects sign --help`; older CLIs cannot publish a project with an issuer or root policy.

Upgrading from 7.x changes script behavior: `projects sign --dry-run` needs a configuration version that is not published yet (section 10), `--password` is deprecated, the `--allow-*` flags of `projects sign` are accepted but have no effect, and a project with an issuer or root policy needs `--ca-policy-digest` (section 11). WebAuthn signing was removed in 7.3.0.

Direct download (CI), pinned to a version. Use the versioned release URL, not `latest`:

```text
https://github.com/trustpin-cloud/homebrew-trustpin/releases/download/v8.0.3/<file>
```

The release publishes no checksum file, so verify against the SHA-256 digest shown on the release page (https://github.com/trustpin-cloud/homebrew-trustpin/releases/tag/v8.0.3). The binaries and their digests for v8.0.3:

| File | SHA-256 |
|---|---|
| `trustpin-cli-linux-x64` | `bacb508ebd32bb7bad7707d8b78c608cf3f2e5241eff61e1eb50be2040f5ad67` |
| `trustpin-cli-linux-arm64` | `38fa66a9bb3f65b08fc5d68a9beb718adb04f90a5d30589658f75fc6146eaf23` |
| `trustpin-cli-macos-x64` | `1362b2a2cbb09b761e8dbd66d39f6699562b8d1da10c2d35028f32222bb6bfbc` |
| `trustpin-cli-macos-arm64` | `1c542c896507d353cf64b9ab61930c110df501c85734e20f4c627af7c86aceda` |

Never make up a digest, and never compute it from the file you just downloaded. Linux x64 example:

```bash
TRUSTPIN_CLI_VERSION=v8.0.3
TRUSTPIN_CLI_SHA256=bacb508ebd32bb7bad7707d8b78c608cf3f2e5241eff61e1eb50be2040f5ad67
curl -fL "https://github.com/trustpin-cloud/homebrew-trustpin/releases/download/${TRUSTPIN_CLI_VERSION}/trustpin-cli-linux-x64" -o trustpin-cli
echo "${TRUSTPIN_CLI_SHA256}  trustpin-cli" | sha256sum -c -
chmod +x trustpin-cli && sudo mv trustpin-cli /usr/local/bin/
```

When the CLI moves to a newer release, change both the version and the digest. Use `trustpin-cli-linux-arm64` on ARM runners and ARM Lambda functions.

Authentication uses a Personal Access Token the user creates at https://app.trustpin.cloud/account/access-tokens. The user runs `trustpin-cli configure` themselves and enters the token at the prompt. In CI, the user supplies it from their CI secret store as `TRUSTPIN_API_TOKEN`. TrustPin's DevOps guide (https://docs.trustpin.cloud/cli/devops-guide) has the setup. Do not write token values anywhere.

Find the IDs:

```bash
trustpin-cli user info
trustpin-cli projects list --output json | jq -r '.data.projects[] | "\(.organization_id) \(.id) \(.name)"'
```

## 3. The model: stage, then sign

1. **Stage** pin changes in the stored configuration (`refresh-certs`, or `cleanup` plus `upsert`). Nothing reaches devices.
2. **Sign** the configuration (`projects sign`). This publishes it and it is live.

`projects get` shows the configuration version and the published version (`config_version` and `published_version` in `data.project` with `--output json`). If they differ, there are unpublished changes. For a domain with a pinning policy it also shows the policy, the CA approvals, unapproved CA candidates, and when the last usable leaf pin expires.

## 4. Command reference

| Command | Effect |
|---|---|
| `projects get <org> <project>` | Project details, public key, stored vs published version, each domain's pinning policy and CA approvals |
| `projects config <org> <project>` | The stored configuration, always JSON (domains, pins, expiry, and each domain's `ca_pins`) |
| `domains certificates <domain>` | Live and Certificate Transparency certificates for a host, with all pin formats |
| `projects refresh-certs <org> <project> --domain <fqdn> [--remove-expired] [--dry-run]` | Pins every certificate TrustPin can see for that host as SPKI SHA-256. Adds the domain if missing. Never discards existing pins. Writes nothing if the lookup fails. For a domain on Leaf or issuer or Leaf or root, also reports CAs it sees that are not approved (`ca_candidates`); it never approves one |
| `projects upsert <org> <project> --domain <d> --pin <type>:<value> [--expires <ISO8601>] [--dry-run]` | Add or update one leaf pin by hand. Types: `spki-sha256`, `spki-sha512`, `sha256`, `sha512`. The pinning policy is kept |
| `projects cleanup <org> <project> [--dry-run]` | Remove expired leaf pins and expired CA approvals across the whole project; a domain left without any CA key is set to Strict leaf |
| `projects sign <org> <project> [--private-key <path>] [--password-stdin] [--dry-run] [--ca-policy-digest <digest>]` | Review, sign, and publish. See section 11 for the digest |
| `projects jws <org> <project> [--verify] [--decode] [--output-file <path>]` | Fetch the published signed configuration from the CDN |

Most commands accept `--output json`. With it, an error response has `status` `error`, `error_code`, and `error_message`.

Use `refresh-certs` when the certificate is live or visible in Certificate Transparency. Use `upsert` for a host TrustPin cannot observe (internal only), a specific digest type, or a custom expiry.

## 5. Rotating a certificate

The safe order is: new pin published first, new certificate deployed second.

```bash
# 1. Stage: pick up the new certificate (already issued and in CT, or already live)
trustpin-cli projects refresh-certs "$ORG_ID" "$PROJECT_ID" \
  --domain api.example.com --remove-expired --output json

# 2. Review what changed: the configuration version now differs from the published version
trustpin-cli projects get "$ORG_ID" "$PROJECT_ID"
```

3. **Publish is the user's step.** Offer `trustpin-cli projects sign "$ORG_ID" "$PROJECT_ID" --dry-run` first: it reviews the configuration, fails on a bad key or password, and publishes nothing. Then the same command without `--dry-run`. The CLI asks for the master password at its own prompt (or reads `TRUSTPIN_MASTER_PASSWORD` or `--password-stdin`). Run it only with the user's go-ahead, and never put the password in a command. If the project has, or had, an issuer or root policy, the run also needs the digest the user approved (section 11).
4. **Confirm what is live:** `trustpin-cli projects jws "$ORG_ID" "$PROJECT_ID" --verify`.

Then the user deploys the new certificate to the servers. Keep the old and new pins active together during the overlap, because an app only picks up a new configuration when it next refreshes it. The documentation recommends adding the new pin well before the old certificate is replaced. If the renewal reuses the same key pair, the SPKI pin does not change and only the expiry needs updating.

If signing fails, the previously published configuration stays active.

## 6. Bring your own key

For projects of type "Bring Your Own Keys", the private key never leaves the user's side and publishing from the web dashboard may be disabled, so the CLI is how configurations get published.

The user runs `trustpin-cli projects sign` with `--private-key` pointing at their PEM file, first with `--dry-run`, then without it. The key must be PEM. A key generated with `openssl ecparam -genkey` also prints an `EC PARAMETERS` block. Keep only the `EC PRIVATE KEY` block in the file (reported from a working deployment, not in the documentation). If it is password-protected, the password is supplied the same way as a master password (prompt, `TRUSTPIN_MASTER_PASSWORD`, or `--password-stdin`). `--dry-run` validates the key against the project's public key: a wrong key fails with `INVALID_KEY_PAIR` (exit 6), a wrong password with `INCORRECT_PASSWORD` (exit 8). Run `trustpin-cli projects sign --help` for the exact options on the installed version.

Do not read, print, copy, or commit the key file. In CI, the user writes it from their secret store to a temporary file with restricted permissions and deletes it at the end of the job.

## 7. CI pipelines

For a complete walk-through of a pipeline on AWS (including pinning automatically when an ACM certificate renews) or another CI system, use the `trustpin-cicd` skill. A scheduled job can refresh pins and publish only when something changed. TrustPin's DevOps guide (https://docs.trustpin.cloud/cli/devops-guide) and the pinning policy automation page (https://docs.trustpin.cloud/pinning-policies/automation) have the current CI examples. Credentials come from the CI secret store as environment variables (`TRUSTPIN_API_TOKEN`, `TRUSTPIN_MASTER_PASSWORD`); you may reference those names in a pipeline file, but never write a value.

The job, in order:

1. Install the CLI pinned to a version, as in section 2, including the digest check.
2. Refresh the pins:

   ```bash
   set -euo pipefail
   trustpin-cli projects refresh-certs "$ORG_ID" "$PROJECT_ID" --domain api.example.com --remove-expired --output json
   ```

3. Publish only when something is unpublished:

   ```bash
   STATE=$(trustpin-cli projects get "$ORG_ID" "$PROJECT_ID" --output json)
   if [ "$(jq -r '.data.project.config_version' <<<"$STATE")" = \
        "$(jq -r '.data.project.published_version // 0' <<<"$STATE")" ]; then
     echo "Nothing to publish."; exit 0
   fi
   ```

   Rehearse with `--dry-run` here, after staging, not before: a dry run with nothing unpublished exits 2 with `VERSION_ALREADY_PUBLISHED`.
4. Sign (with `--ca-policy-digest "$TRUSTPIN_CA_POLICY_DIGEST"` when the project has, or had, an issuer or root policy), then confirm with `trustpin-cli projects jws "$ORG_ID" "$PROJECT_ID" --verify`. Exit code 4 or 10 from `sign` is not retried: branch on `error_code` (section 11), and still end the job with that non-zero code so the stop is visible.

To refresh every host in the project, read the list from the stored configuration:

```bash
trustpin-cli projects config "$ORG_ID" "$PROJECT_ID" | jq -r '.data.config.domains[].domain'
```

Do not run two pipelines for the same project at the same time. Writing a pipeline file is an edit to the user's repository like any other. Creating the secrets, storing the approved digest, and enabling the workflow are the user's steps. An unattended job that signs is publishing without a human in the loop, so state that plainly when you propose one.

## 8. Embedded configuration in release builds

Only for apps protected by RASP (see the rule in `SKILL.md`). From SDK 8.0.0 the bundled file must be a copy of a configuration published for the project, so take it from the current publication and regenerate it on every release:

```bash
trustpin-cli projects jws "$ORG_ID" "$PROJECT_ID" --output-file path/to/trustpin-seed.b64
```

Write it to the location the platform reference file gives, in a build step that runs before the app is compiled. Never edit the file or build it from anything other than the published payload.

## 9. Exit codes

| Code | Meaning |
|---|---|
| 0 | Success (including a no-op, a completed dry run, and a publication whose distribution is pending) |
| 1 | CLI not configured |
| 2 | API error (including `VERSION_ALREADY_PUBLISHED` and other publication conflicts) |
| 3 | Authentication error |
| 4 | Validation error (bad arguments, and the pinning policy stops in section 11) |
| 5 | Resource not found |
| 6 | Key error (`INVALID_KEY_PAIR`) |
| 7 | File error |
| 8 | Cryptography error (for example signature verification failed, `INCORRECT_PASSWORD`) |
| 9 | Cancelled by user |
| 10 | Permission error (including `CA_PINNING_NOT_ENABLED`) |
| 99 | Unexpected error |

## 10. Behavior to rely on

From the command reference, the DevOps guide, and the automation page:

- **`refresh-certs` is safe to run unattended.** It never discards existing pins. A failed lookup, or a lookup that returns no certificates, writes nothing at all (not even expired-pin removal), so a transient DNS or TLS failure cannot strip a domain's pins. A run that changes nothing sends no request and does not bump the configuration version. A failed CA lookup is reported in `ca_lookup_error` and does not change the exit code.
- **`refresh-certs` adds the domain if missing, and never removes one.** It writes pins as SPKI SHA-256. It pins every unexpired certificate TrustPin can see (the live one plus Certificate Transparency issuances), so a newly issued certificate is pinned alongside the one still served. That is the dual-pin overlap that makes rotation safe.
- **Expired-entry removal has two scopes.** `refresh-certs --remove-expired` prunes only the named domain's leaf pins. `projects cleanup` sweeps the whole project, removing expired leaf pins and expired CA approvals; pins with no expiry are kept. `cleanup --output json` reports `data.removed_pins`, `data.removed_ca_authorizations`, and `data.switched_to_strict_leaf`. A cleanup that removes a CA approval changes the pinning policy digest, so an unattended job should run `cleanup --dry-run` first and leave that case to a person.
- **`upsert` is idempotent.** Pins match by type and value, and the expiry is not part of the key.
- **`domains certificates` labels each certificate** as live or Certificate Transparency. "Not available for this record" on a certificate digest is expected for precertificates. The SPKI digest is always present, which is why it is the recommended pin.
- **`projects sign` shows a review before signing**, built from the exact bytes it signs: per domain the policy, leaf pins and CA approvals with expiry, changes since the last publication, warnings, and the pinning policy digest (`data.review` with `--output json`).
- **`projects sign --dry-run` needs something to publish.** It does everything except the upload, but when the configuration version equals the published version it stops with `VERSION_ALREADY_PUBLISHED` (exit 2). A real run on an unchanged configuration fails the same way. Sign only when a staging command changed something. A dry run does not stop for a missing digest; it exits 0 and lists what a real run would still need in `data.would_need`.
- **`--dry-run` and `--verbose` print the signed token** (`data.jws` with `--output json`) when a real run would publish it. It is not secret: the identical token is served from the public CDN once published.
- **The `--allow-no-valid-leaf-pin`, `--allow-domain-without-valid-pins`, and `--allow-oversize` flags have no effect.** They are accepted so old scripts keep running. A domain with an issuer or root policy and no unexpired leaf pin (`CA_LEAF_PIN_REQUIRED`), or a configuration larger than SDKs before 8.0.0 load (`CONFIGURATION_TOO_LARGE_FOR_OLDER_SDKS`), is never published.
- **`projects jws`** has `--verify`, `--decode`, and `--output-file`. It exits 8 when verification fails and 7 when it cannot write the file.
- **The API token is user-scoped and can expire.** Unless credentials come from the environment, the CLI stores what `configure` is given under `~/.trustpin/`. Remove that directory at the end of a job on a persistent or shared machine.
- **Global flags:** `--verbose`, `--debug`, `--log-http`, and `--version`. Use `--verbose --log-http` to diagnose a lookup or an API error.

## 11. Pinning policies and the approved digest

The CLI never selects a pinning policy and never approves, changes, or removes an individual CA approval: a person does that in the console. What a pipeline does with such a project is refresh leaf pins, clean up, and publish exactly the policy a person approved.

**The pinning policy digest** (64 hexadecimal characters) identifies one exact set of pinning policies: each domain with an issuer or root policy, its role, and each approved key with its expiry. It does not cover leaf pins, so a routine leaf refresh keeps it. Approving or removing a CA, changing an approval's expiry, switching policy, or a cleanup that removes an expired approval changes it.

`projects sign` needs `--ca-policy-digest` when the configuration being signed carries a CA approval, when the last publication carries one, or when the last publication is not available. A project that never had an issuer or root policy publishes without it. Once a project has had one, keep the digest configured.

The approved-digest workflow (follow it exactly):

1. **A person reviews the policy** with `trustpin-cli projects sign "$ORG_ID" "$PROJECT_ID" --dry-run` (while a version is unpublished), or on the console's Publish page, which shows the same digest.
2. **The person stores the digest in CI configuration they control**, for example a variable of a protected environment that only administrators can edit, or a file on a protected branch whose changes need code-owner review.
3. **The pipeline passes it on every run**: `--ca-policy-digest "$TRUSTPIN_CA_POLICY_DIGEST"`.
4. **When the policy changes, the pipeline stops** with exit 4 (`CA_POLICY_DIGEST_MISMATCH`, or `CA_POLICY_DIGEST_REQUIRED` when none was given), signs nothing, and prints the review. A person reviews the new policy and stores its digest; the next run publishes.

You may write the step that passes the stored variable. You must never: pipe a dry run's digest into the real run, read the digest from an API response, choose or update the stored value yourself, or suggest that the user approve a digest without reviewing it. Each of those approves whatever is there.

Error codes a pipeline meets with pinning policies (full list: https://docs.trustpin.cloud/pinning-policies/automation#exit-codes-and-error-codes):

| Exit | Error codes | What it means |
|---|---|---|
| 4 | `CA_POLICY_DIGEST_REQUIRED`, `CA_POLICY_DIGEST_MISMATCH` | A person must review the policy and store its digest |
| 4 | `INVALID_CA_POLICY_DIGEST` | The stored value is not 64 hexadecimal characters |
| 4 | `CA_LEAF_PIN_REQUIRED` | A domain with an issuer or root policy has no unexpired leaf pin. Add its current leaf pin (`refresh-certs` or `upsert`), or a person sets the domain to Strict leaf in the console. Nothing overrides it |
| 4 | `CONFIGURATION_TOO_LARGE_FOR_OLDER_SDKS`, `CONFIGURATION_TOO_LARGE` | Clean up, or remove pins, approvals, or domains |
| 10 | `CA_PINNING_NOT_ENABLED` | The plan (free: Strict leaf only) does not allow publishing a wider policy than the last publication's |
| 2 | `VERSION_ALREADY_PUBLISHED`, `PUBLISHED_VERSION_CHANGED`, `PUBLISH_IN_PROGRESS`, `PUBLISH_CONFLICT` | Nothing to publish, or another publication happened; run again later |
| 2 | `PROJECT_CHANGE_IN_PROGRESS` (from `refresh-certs`, `upsert`, `cleanup`) | Run again later |
| 2 | `PUBLICATION_UNCONFIRMED` | Check with `projects get` before signing again |
| 2 | `CONTENT_DIGEST_DISAGREES`, `POLICY_DIGEST_DISAGREES` | Stop; do not retry; contact support |
| 8 | `PUBLISHED_CONFIGURATION_UNVERIFIED`, `CA_CERTIFICATE_MISMATCH`, `CA_EXPIRY_AFTER_CERTIFICATE` | Stop; do not publish; check the key belongs to the project, contact support |

The full table: https://docs.trustpin.cloud/pinning-policies/automation#exit-codes-and-error-codes.

An older CLI fails with `UPLOAD_FAILED` (exit 2) on a project with an issuer or root policy: upgrade it. Unapproved CA candidates reported by `refresh-certs` authorize nothing; surface them to the user as warnings, never act on them.

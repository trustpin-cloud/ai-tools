# Other CI systems

Sources: https://docs.trustpin.cloud/cli/devops-guide and, for projects with pinning policies, https://docs.trustpin.cloud/pinning-policies/automation (it has a complete GitHub Actions workflow and a generic shell script with the exit-code mapping; adapt those rather than writing your own), and, for signing for SDK 9, the official CLI documentation (https://trustpin-cloud.github.io/homebrew-trustpin/trustpin-cli). Written from the guides plus common practice for each service. Confirm service details against the provider's current documentation, and follow the guide for how to supply the token and signing credentials.

## The same job everywhere

1. Install `trustpin-cli` 9.1.0. The guides install it with Homebrew on the runner (`brew tap trustpin-cloud/trustpin`, `brew trust trustpin-cloud/trustpin`, `brew install trustpin-cli`), which takes the tap's current release. Prefer a pinned download from the `v9.1.0` release tag with its SHA-256 checked against the digest listed in `trustpin-integration`'s `references/cli.md` section 2; never make one up. A project that publishes for SDK 9 refuses an older CLI (`CLI_UPGRADE_REQUIRED`).
2. Authenticate from the provider's secret store: `TRUSTPIN_API_TOKEN` and, for cloud-managed keys, `TRUSTPIN_MASTER_PASSWORD` as environment variables of the step that needs them (or the password piped to `--password-stdin`); the master password opens both keys. Never `--password` on the command line. For BYOK, job-only key files written with permissions only the job can read (for example under `umask 077`), deleted afterwards: the ES256 key with `--private-key` and, once the `es512-v1` signing profile is active, the ES512 key, a second secret, with `--private-key-es512` (only `--private-key-es512` when `legacy-es256` is frozen or the project has the ES512 key only). For keys in a KMS or an HSM, `--signer` in place of the key files (see `SKILL.md`, "Design the job", step 2).
3. Run `projects refresh-certs --domain <fqdn> --remove-expired --output json`. For a domain with an issuer or root policy, report `ca_candidates` from the JSON as warnings for a person.
4. Compare `data.project.config_version` with `data.project.published_version` from `projects get --output json`. When they are equal and `projects keys list` shows no active profile as `active_unpublished`, exit successfully: do not run `sign` or `sign --dry-run`, which stop with `VERSION_ALREADY_PUBLISHED` (exit code 2) when nothing is unpublished.
5. Otherwise rehearse with `projects sign --dry-run`, then sign behind approval for production, passing `--ca-policy-digest` with the stored digest when the project needs one (see `SKILL.md`, "Pinning policies"). Map the exit codes as `SKILL.md` describes: 4 and 10 are not retried, and the job still ends with that non-zero exit code so the stop is visible.
6. Run `projects jws --verify`, once per published file (`--profile legacy-es256`, `--profile es512-v1`) when the project publishes two.

To refresh every host in a project, read the domains from `projects config` (`.data.config.domains[].domain`) and loop `refresh-certs` over them, then sign once after the last domain, as the guide's all-domains script does. To sweep expired leaf pins across every domain, run `projects cleanup`; on a project with pinning policies, run it unattended only after a `--dry-run` shows `data.removed_ca_authorizations` 0 and an empty `data.switched_to_strict_leaf`, because removing an expired approval changes the digest.

Never add the `--allow-*` flags of `projects sign`: they have no effect.

## Per service

**GitHub Actions**: `schedule` plus `workflow_dispatch`, repository or environment secrets, a `concurrency` group, and a protected `environment` with required reviewers on the signing job. The DevOps guide has a scheduled workflow example to follow, the automation page a complete one for projects with pinning policies, and the official CLI documentation's automation page the signing step of a BYOK project that publishes for SDK 9 (two key secrets) and one that signs with AWS KMS through `--signer`. Keep the approved digest as a variable of an environment that only the protected branch can deploy to (deployment branch rules) and whose variables only administrators can edit.

**GitLab CI**: a pipeline schedule, protected and masked CI/CD variables, and a manual job (`when: manual`) in a protected environment for signing. Keep the approved digest where only its reviewers can change it, for example a file on a protected branch whose changes need code-owner approval.

**Azure DevOps**: a scheduled trigger, a variable group linked to Key Vault, and an environment with approvals before the signing stage.

**Jenkins**: a cron trigger, the Credentials plugin with credential bindings, and an `input` step before signing.

**CircleCI**: a scheduled pipeline, a restricted context for the secrets, and an approval job before signing.

**Mobile CI (Xcode Cloud, Codemagic, Bitrise)**: use these for the release gate only. Confirm that the published configuration is current (`projects get` shows the stored and published versions, and `projects jws --verify` confirms what is live). For an app built with SDK 9, also gate on `projects keys list --require-ready es512-v1` and on `projects jws --profile es512-v1 --verify --app-config <the app's TrustPin-Info.plist or trustpin.json>` (see `SKILL.md`). For RASP-protected apps, regenerate the embedded configuration before each build with the file for the app's SDK (`projects jws --profile es512-v1 --output-file <path>` for SDK 9, `--profile legacy-es256` for SDK 8 and earlier; see `trustpin-integration`'s `references/cli.md` section 8). Keep signing in a separate, approved job.

For any provider, the approved pinning policy digest lives in configuration that nobody who can change the pinning policy alone can edit, and the job only reads it. A dry run needs the signing credentials, so a job that shows a reviewer the dry run's review and digest runs only by hand from the same protected environment, never from a less protected one.

## Archiving

For an audit trail, `trustpin-cli projects jws <org> <project> --output-file <path>` saves the published signed configuration (the newest active profile's file; add `--profile` to save each), and `--decode` shows what it contains. The guide suggests keeping dated copies.

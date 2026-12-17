# The project side: policy, verifier, domain, CLI

Source: https://docs.trustpin.cloud/attestation/setup, /attestation/verifier, /attestation/operations, /attestation/rollout, and the CLI's attestation commands (https://docs.trustpin.cloud/cli/commands, which points to the setup page's "Changing the policy later"). These are steps the **user** does in the TrustPin console, their own infrastructure, or with the CLI. Walk them through what is missing; do not do it for them.

## Before attestation

- A TrustPin project with pinning set up and its configuration published.
- The project signs with a cloud key (master password) or with the user's own key (BYOK, a PEM file). For verifier 2.0.0 the project also needs its ES512 (P-521) key: a cloud project adds it in the console (project settings, **SDK 9 signing key (ES512)**), a BYOK project proposes it with `trustpin-cli projects keys register` (CLI 9.1.0) and an owner or admin approves it. See https://docs.trustpin.cloud/getting-started/setup#publishing-for-sdk-9.
- The **Member** role or above in the organization. Viewers can read the attestation settings but not edit or publish them.
- Apple Developer portal access for Apple apps. Play Console and Google Cloud access for Android apps that use Play Integrity.

## 1. Apps in the policy

**Apple**, per app:

1. Enable **App Attest** on the App ID in the Apple Developer portal.
2. Add the **App Attest** capability in Xcode. Its entitlement `com.apple.developer.devicecheck.appattest-environment` is `development` for builds run from Xcode and `production` for TestFlight and the App Store.
3. The policy needs the **Team ID** and **Bundle ID**.
4. **Accept development builds** must be on while testing Xcode-run builds, or they are refused with `dev_environment`. Turn it off for production.

**Android**, per app:

1. The **Package name**.
2. The **Signing certificate SHA-256** of every certificate that signs an accepted build: the debug key (Android Studio builds), the upload key if builds signed with it are installed, and the **Play app signing** key (Play Console, Test and release, App integrity). `keytool -list -v -keystore <keystore> -alias <alias> | grep 'SHA256:'` prints it.
3. **Evidence**: **Key Attestation only** is the simplest start (no Google setup). **Either**, **Both** and **Play Integrity only** need Play Integrity: the API enabled in a Google Cloud project linked to the app in Play Console, a service account for the verifier, and the Cloud project **number** in both the policy and the app.

## 2. Policy settings to start with

| Setting | Start with |
|---|---|
| Mode | **Monitor (recommended to start)**: tokens are issued even when checks fail, so the API can measure before enforcing |
| Access token lifetime | 1 h |
| Key certificate lifetime | 30 days |
| Require token binding | Off until the API checks `bind` |
| Allow debug tokens | On for staging only |

Setting up attestation and its **first publish** happen in the console: project, **Attestation** page, **Set up**, add the apps, then **Sign and publish**. Until that first publish, the project's verifiers refuse to start. Running verifiers pick up later versions on their own, with no redeploy.

**The ES512 policy.** Verifier 2.0.0 reads only a policy signed with the project's ES512 key, published as `attest.jws.es512.b64`; verifier 1.x reads `attest.jws.b64`. The attestation settings say what the policy is signed with (`signing` in `trustpin-cli projects attestation get --output json`). A policy version is published one time only, so a policy that was published with the ES256 key is published again as a new version (save the same policy in the console, then sign). Once policies are signed with ES512, `attest.jws.b64` gets no new version, and a 1.x verifier keeps the last policy it read.

## 3. The verifier

The verifier runs in the user's infrastructure, behind their gateway, from the deployment bundle on the console's **Deployment** tab (Docker Compose, Kubernetes, or an env file). The image is `trustpincloud/attest-verifier:2.0.0`, pinned to that exact version or its digest in anything long-lived. Never `latest`, `2` or `2.0`, which move. Full steps: https://docs.trustpin.cloud/attestation/verifier.

Verifier 2.0.0 is ES512 only, with EC P-521 keys:

- `TRUSTPIN_PROJECT_PUBLIC_KEY` is the project's ES512 (P-521) public key, as the console and the deployment bundle show it. A P-256 key, which 1.x used, stops the verifier with exit code `2`.
- `TRUSTPIN_TOKEN_SIGNING_KEYS` holds PKCS#8 EC P-521 keys made with the image's `attest-verifier keygen` (challenge secrets and the monitor API key with `keygen --secret`), kept in the user's secret store. A 1.x P-256 key stops the verifier at startup.
- Exit code `3`: no published policy for the project, also when the policy was published only for verifier 1.x.
- The JWKS lists P-521 keys with `alg` `ES512`. The API or gateway must accept ES512 only (`references/backend.md`).
- The app-to-verifier protocol, reason codes and the other environment variables did not change. The Go module path for embedding is `github.com/trustpin-cloud/cloud-console-attest-verifier/v2`.

Every SDK from 7.1.x, 9.1.0 included, requires a verifier at contract version 2 or newer (verifier 1.0.0 or later) and works with 2.0.0. An older verifier makes the SDK report `verifierIncompatible` and send no header.

### Upgrading the verifier from 1.x to 2.0.0

The user does these steps, in order (https://docs.trustpin.cloud/attestation/operations#upgrading-from-1x-to-200). Both versions behind one address do not work together: each refuses the other's key certificates, so no rolling upgrade across them.

1. Add the project's ES512 key if it has none, and publish a policy version signed with it (above).
2. Set `TRUSTPIN_PROJECT_PUBLIC_KEY` to the project's ES512 (P-521) public key.
3. Make new token-signing keys with `attest-verifier keygen` and put them in `TRUSTPIN_TOKEN_SIGNING_KEYS`.
4. Change the API or gateway to accept `ES512` tokens from the new JWKS, before the switch, or accept both for the switch only (`references/backend.md`).
5. Run `attest-verifier check` with the 2.0.0 image, then replace all 1.x instances with 2.0.0 in one step.
6. After the switch, each device's next renewal answers `401 invalid_key_certificate` and the SDK attests a new key, one time, within one access-token lifetime. With Play Integrity, check that the daily quota covers the active Android devices.

The apps need no change. A 1.x policy cache (`attest.jws.b64` files) is not read and can be deleted.

## 4. Register the verifier's domain

The SDKs pin their calls to the verifier, so its host (for example `attest.example.com`) must be a registered domain of the same TrustPin project, with the pin configuration signed and published again. In strict mode an unregistered verifier host fails every call with `verifierUnavailable`. The docs recommend an SPKI SHA-256 pin of the verifier's certificate, which survives renewals that keep the key; the console's **Status** tab, **Verifier checks**, **Check now** confirms it (`pinned`). Steps: https://docs.trustpin.cloud/attestation/setup#registering-the-verifiers-domain.

## 5. Policy as code with the CLI (trustpin-cli 9.1.0)

After the first publish in the console, the policy can live in the repository and be published from CI. The rules of the `trustpin-integration` skill's `references/cli.md` apply: never ask for, print, or write the API token, master password, or private keys, and never sign without the user's explicit go-ahead. Signing a policy with the ES512 key needs CLI 9.1 or later; the API refuses an older CLI.

```text
trustpin-cli projects attestation get     <org-id> <project-id> [--output json]
trustpin-cli projects attestation update  <org-id> <project-id> --file <settings.json | ->
trustpin-cli projects attestation config  <org-id> <project-id> [--raw]
trustpin-cli projects attestation sign    <org-id> <project-id> [-k key.pem | --private-key-es512 key-es512.pem | --signer program] [--password-stdin] [--dry-run] [--jws-out file] [--output json]
trustpin-cli projects attestation publish <org-id> <project-id> --jws <file | -> [--output json]
trustpin-cli projects attestation bundle  <org-id> <project-id> --format compose|kubernetes|env [--environment name] [--out dir] [--force]
```

Export the editable part once and commit it:

```bash
trustpin-cli projects attestation get "$ORG_ID" "$PROJECT_ID" --output json \
  | jq '.data | {policy, deployment}' > attestation.json
```

- `update` stores and validates a change as a new, unpublished policy version. An identical file keeps the version, so running it on every build is safe. The API rejects the first invalid or unknown field and names it.
- `sign` signs the current version and publishes it. When the current version is already published it prints `Version N is already published - nothing to sign` and succeeds, so `update` then `sign` is safe on every merge. Cloud-key projects take the master password from `--password-stdin`, the `TRUSTPIN_MASTER_PASSWORD` environment variable (the usual choice in CI, from the CI secret store), or an interactive prompt; never use the deprecated `-p`/`--password`, which exposes it in the process list and shell history. BYOK projects pass `-k key.pem` while the policy is signed with the ES256 key, and `--private-key-es512 key-es512.pem` (an unencrypted P-521 PEM; `-k` is then ignored) once it is signed with the ES512 key; keys in a KMS or an HSM use `--signer <program>` instead. Rehearse with `--dry-run`, which signs and verifies locally and uploads nothing.
- With ES512 signing: a project without a registered ES512 key stops with `ATTESTATION_ES512_KEY_REQUIRED`; a policy already published with ES256 stops with `ATTESTATION_NEW_VERSION_REQUIRED` until a new version is saved in the console; a BYOK run without the P-521 key stops with `MISSING_PRIVATE_KEY_ES512`. None of them publishes anything. In CI, keep the P-521 key as its own secret, written to a file readable only by the job.
- `sign --dry-run --jws-out` signs without publishing, where the key lives; `publish --jws` publishes that file elsewhere with a member token. `publish` accepts `ES256` or `ES512` (ES512 only when the project signs its policy with the ES512 key, with the `kid` ending in `-es512`), and refuses a JWS whose header carries a `fido` member: WebAuthn signing was removed from the CLI in 7.3.0. `config --raw` prints the exact payload for signing with other tooling; the CLI's command reference gives the JWS header for each algorithm.
- In the file, signing digests are the unpadded base64url of the SHA-256, not the colon-separated hex `keytool` prints: `echo '<SHA256 value>' | tr -d ':' | xxd -r -p | base64 | tr '+/' '-_' | tr -d '='`.
- The token must belong to a **member** of the organization: viewers can run `get`, `config` and `bundle` only.
- Setting up attestation, its first publish, disabling, re-enabling and abandoning a setup stay in the console. Before the first console publish, the CLI refuses with "The first publish must be done in the TrustPin console."

`attestation get` shows `Published version: <n> (up to date)` once a change is live. Each verifier also logs `policy updated` with the new version when it picks the change up.

## 6. Rolling out: monitor to enforce

1. **Monitor.** The API logs `tp.result` and `tp.reasons` and allows every request.
2. **Measure** per endpoint: the share of requests without the header, and `fail` results by reason, platform and app, over a full release cycle.
3. **Adjust** the policy for legitimate devices that fail.
4. **Enforce** in the policy, then refuse in the API, starting with the most sensitive endpoints. Turn **Allow debug tokens** off, and remove certificates no longer shipped.
5. **Keep a fallback** for app versions without attestation, per endpoint.

Moving to enforce is the user's call. Full guide: https://docs.trustpin.cloud/attestation/rollout.

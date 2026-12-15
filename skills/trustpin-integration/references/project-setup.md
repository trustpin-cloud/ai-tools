# Project setup (dashboard steps for the user)

You cannot do the dashboard steps. Relay them to the user and wait for the project values. Once a project exists, domains and pins can also be managed with the CLI (see `cli.md`), which you can run with the user's go-ahead. Full guide: https://docs.trustpin.cloud/getting-started/setup

## Steps

1. **Sign in** at https://app.trustpin.cloud (Google, GitHub, or an account).
2. **Create a project.** One project per app and per environment is the documented practice, for example "MyApp (Testing)" and "MyApp (Production)".
3. **Choose key management.** This decides how configurations are signed:
   - *Cloud Managed Key*: key created in the browser, encrypted with a master password. Simplest. Suited to development and testing.
   - *Bring Your Own Key*: the user creates and keeps an ECDSA key that is never uploaded (P-521 for a project created with the ES512 key only, otherwise P-256), and signs with the CLI. The documented recommendation for production. Publishing from the web dashboard may be disabled with this option.

   When this step shows **A new project works with TrustPin SDK 9 and later.**, the project is signed with an ES512 key only. An app built with SDK 8 or earlier cannot use such a project. If the app has earlier versions in use that must keep working, tell the user before they pick it. A BYOK project of this kind starts without a key: the user registers it with TrustPin CLI 9.1.0 or later (`trustpin-cli projects keys register <org> <project> --private-key-es512 <file>`), and an owner or admin approves it in the project settings. That command handles the private key: the user runs it, not you.
4. **Add domains.** Enter each host the app connects to (use the host inventory from the skill workflow). For each domain add one or more pins. At least one of these must be set: SHA-256 fingerprint, SHA-512 fingerprint, SPKI SHA-256, SPKI SHA-512.
   - SPKI SHA-256 is the documented preferred choice for most apps.
   - A certificate fingerprint takes precedence over SPKI. To pin by SPKI, leave both fingerprint fields empty.
   - A domain can carry several pins, for example the current certificate and the next one.
   - Pins for any hostname can be looked up at https://trustpin.cloud/tools/certificate-pins
   - Each domain has a **pinning policy**. **Strict leaf** is the default and needs nothing more. On paid plans, the user can choose **Leaf or issuer** or **Leaf or root** on the domain's Pinning policy card and approve a CA, so apps on SDK 8.0.0 and later keep connecting when a renewal outruns the leaf pins. That choice and the approval are the user's, in the console only: explain the trade-off with https://docs.trustpin.cloud/pinning-policies/overview and leave the decision to them. Such a domain still needs at least one unexpired leaf pin.
5. **Apply changes, then publish.** "Apply changes" only saves locally. Nothing reaches devices until the user opens **Publish config** and publishes. This is the most common reason a fresh integration reports `domainNotRegistered`. With an issuer or root policy, the publish review shows a pinning policy digest; the user reviews it before publishing (see `cli.md` section 11 for publishing from CI).
6. **Publish for SDK 9.** An app built with SDK 9 receives its configuration only after the project publishes for SDK 9. A project created with the ES512 key only does this with every publication. A project created with an ES256 key first adds its ES512 key, in the card **SDK 9 signing key (ES512)** of the project settings (https://docs.trustpin.cloud/getting-started/setup#publishing-for-sdk-9):
   1. Cloud Managed Key: **Add the ES512 key** (the same master password protects it). Bring Your Own Key: the user proposes the key with `trustpin-cli projects keys register` (CLI 9.1.0 or later), and an owner or admin compares the fingerprint and approves it in the card.
   2. An owner or admin chooses **Activate SDK 9 signing**. From then on each publication serves SDK 9 apps and earlier apps, and everyone who signs for the project, pipelines included, needs CLI 9.1.0 or later.
   3. Publish the ES512 file of the published version: **Publish the ES512 file** in the card, or `trustpin-cli projects sign` (a BYOK project gives `--private-key` and `--private-key-es512`).

   A registered key cannot be changed, replaced or removed, so these are the user's decisions. Never try to register, approve or activate a key for them.
7. **Copy the project values** and give them to you:
   - Organization ID
   - Project ID
   - ES512 public key (Base64), which apps built with SDK 9 use. It goes in `PublicKeys` / `public_keys` / `publicKeys` with the member `es512`
   - Public Key (Base64 ECDSA P-256), which apps built with SDK 8 and earlier use. Needed in an SDK 9 app only when it updates an app released with an earlier SDK. A project created with the ES512 key only has none

## Notes to pass on

- Many certificate providers generate a new key pair at renewal (AWS ACM always, Let's Encrypt and Cloudflare by default). When the key changes, the SPKI pin changes, so the new pin must be added and published before the old certificate is replaced.
- Use separate projects for development and production so a permissive development setup never reaches a release build.
- Apps on SDKs before 8.0.0 ignore issuer and root policies and check leaf pins only, so keep leaf pins current while such app versions are in use.
- An owner or admin can **Stop the updates for SDK 8 and earlier**. Apps built with SDK 8 and earlier then keep their last configuration. Point out that consequence while such app versions are in use; the decision is the user's.

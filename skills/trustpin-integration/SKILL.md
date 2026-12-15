---
name: trustpin-integration
description: Integrate, review, or automate TrustPin certificate pinning in an iOS, macOS, Android, Flutter, or React Native (bare or Expo) app. Use this skill whenever the user mentions TrustPin, TrustPinKit, trustpin_sdk, @trustpin/react-native, cloud.trustpin, trustpin-cli, TrustPin-Info.plist, or trustpin.json, and also when they ask to add certificate pinning, SSL pinning, public key pinning, or remotely updatable pins to a mobile app and TrustPin is in the project or is the chosen tool. Covers first-time SDK integration, wiring pinning into an existing HTTP client (URLSession, Alamofire, OkHttp, Retrofit, Ktor, HttpsURLConnection, Dio, package:http, fetch), auditing an existing TrustPin integration, diagnosing pinning errors, and pin rotation or CI automation with the TrustPin CLI. For app attestation (the TrustPin-Attestation header, App Attest, Play Integrity), use trustpin-attestation instead.
license: TrustPin Binary License Agreement. See LICENSE
metadata:
  skill-version: "3.0.0"
  verified-against: "TrustPinKit 9.0.0, kotlin-sdk 9.0.0, trustpin_sdk 9.0.0, @trustpin/react-native 9.0.0, trustpin-cli 9.1.0"
  docs: https://docs.trustpin.cloud
---

# TrustPin integration

TrustPin delivers certificate pins to an app as a signed configuration fetched at runtime, so rotating a pin is a configuration change, not a code change. This skill covers three jobs. Pick the one the user is asking for:

| The user wants | Do |
|---|---|
| TrustPin added to an app | The integration workflow below |
| An existing integration checked, or a pinning error explained | `references/review-checklist.md`, then `references/troubleshooting.md` |
| Pins rotated by hand, or bring-your-own-key signing | `references/cli.md` |
| A pinning policy (Leaf or issuer, Leaf or root) explained, or its coverage checked in the app | "Pinning policies" below |
| A CI/CD pipeline for pin rotation, automatic pinning when an AWS ACM certificate renews, or release checks in CI | The `trustpin-cicd` skill (it builds on `references/cli.md`) |
| App attestation: proving to the API that requests come from the genuine app on a genuine device | The `trustpin-attestation` skill. It needs pinning in place first, so finish this workflow if pinning is missing |

The SDK API references are the most current source: https://trustpin-cloud.github.io/swift.sdk, https://trustpin-cloud.github.io/kotlin.sdk, https://trustpin-cloud.github.io/flutter.sdk, https://trustpin-cloud.github.io/react-native.sdk. The documentation at https://docs.trustpin.cloud and the SDK repositories at https://github.com/trustpin-cloud are the wider source of truth. If the installed SDK behaves differently from this skill, follow the SDK and tell the user what differed.

## What you can do and what only the user can do

| You (in the codebase) | The user (dashboard at app.trustpin.cloud, or the CLI) |
|---|---|
| Detect the platform and HTTP client | Create the account and the project |
| Add the SDK dependency | Choose key management |
| Create the config file with the project values | Add domains and their pins |
| Add setup code and the readiness gate | Publish (sign) the configuration, for SDK 9 too |
| Wire pinning into the HTTP client | Copy Organization ID, Project ID, ES512 public key (and the older Public Key when the app updates a version released with an earlier SDK) |
| Inventory the hosts the app calls | Hold the master password, private keys, and API token |
| Record verification outcomes, when asked | Choose each domain's pinning policy and approve CAs (console only), and approve the pinning policy digest |
| | Add the project's ES512 key and activate SDK 9 signing (console; an owner or admin approves and activates) |

Never invent the Organization ID, Project ID, or public keys. If the user has not given them, write the placeholders `your-org-id`, `your-project-id`, `your-base64-es512-public-key` (and `your-base64-public-key` for the optional older key), and say clearly that setup will fail until they are replaced. These values are not secrets (a public key only verifies signatures), but they identify the project, so prefer the bundled config file over values hardcoded in source.

SDK 9 needs the project's **ES512 public key**, given as a key map with the member `es512` (`PublicKeys` in `TrustPin-Info.plist`, `public_keys` in `trustpin.json`, `publicKeys` in code and in the Expo config plugin). The older single public key (`PublicKey`, `public_key`, `publicKey`) is optional: keep it when the app is an update of a version released with an earlier SDK; a new app does not need it. An app built with SDK 9 receives its configuration only after the project publishes for SDK 9 (https://docs.trustpin.cloud/getting-started/setup#publishing-for-sdk-9).

The master password, a bring-your-own-key private key (the ES256 key or the ES512 key), and the API token are secrets. Never ask the user to paste them into the chat, never write them to a file in the repository, and never echo them in a command you show.

## Integration workflow

Follow these steps in order. Do not skip the host inventory: it is the step that prevents a broken release.

### 1. Detect the platform

| Signal in the repo | Platform | Read |
|---|---|---|
| `pubspec.yaml` with a `flutter:` section | Flutter | `references/flutter.md` |
| `package.json` depending on `react-native` or `expo` | React Native | `references/react-native.md` |
| `*.xcodeproj`, `Package.swift`, or `Podfile` (and neither of the above) | Swift (iOS, macOS) | `references/swift.md` |
| `build.gradle(.kts)` with an Android plugin (and neither of the first two) | Android / Kotlin | `references/kotlin.md` |

Check Flutter and React Native first, since those projects also contain `ios/` and `android/` folders. If a repository holds separate native iOS and Android apps, integrate each one. Read only the reference file for the platform in front of you.

Check the minimum requirements in the reference file against the project before changing anything. If the project is below them (for example Xcode older than 27.2, Flutter older than 3.44, React Native older than 0.85, or Android minSdk under 25), stop and tell the user what would need to be raised. Do not raise deployment targets or toolchain versions without asking.

### 2. Confirm the project side

Ask the user whether a TrustPin project exists, whether it has its ES512 key, and whether it has published for SDK 9. If not, walk them through `references/project-setup.md`. The integration can be written before this is done, but it cannot be verified until the project publishes for SDK 9: until then an SDK 9 app gets no configuration (`errorFetchingPinningInfo` / `ERROR_FETCHING_PINNING_INFO` on Swift, Flutter and React Native).

### 3. Inventory the hosts

Run the bundled script from the repository root, then review its output yourself (it finds URL literals, so also check hosts assembled at runtime or loaded from remote config):

```bash
python3 <skill-dir>/scripts/find_hosts.py .
```

Give the user the list and ask them to confirm each host that the pinned client will reach is registered in the TrustPin project.

Why this matters: the default mode is `strict`, and in strict mode a pinned client refuses any host that is not in the published configuration (`domainNotRegistered`). From SDK 8.0.0 on, a registered domain also covers the hosts one label below it (with `example.com` registered, `api.example.com` is checked against the pins of `example.com`); deeper hosts need their own entry. On React Native (Expo's `fetch` on iOS included), and on iOS when the system-wide `TrustPinURLProtocol` is used, pinning covers requests made by third-party libraries too, so their hosts count.

### 4. Install, configure, initialize, wire

Follow the reference file. On every platform the shape is the same:

1. Add the SDK dependency. Use the newest 9.x release on the platform's registry, and keep every TrustPin package in the app (SDK, adapters, attestation) on the same 9.0.x version. The versions in the reference files are the ones this skill was verified against. On Android, from 9.0.0 the Kotlin artifacts come from the TrustPin Maven repository `https://maven.trustpin.cloud`, not Maven Central: a native Android app adds that repository; the Flutter and React Native packages add it themselves except when Gradle settings set `repositoriesMode` to `PREFER_SETTINGS`. If the app is on 8.x, 9.0.0 is a major upgrade: follow https://docs.trustpin.cloud/sdk/migrating-8-to-9 and the platform's "Migrating to 9.0.0" section. If it is on 7.x, also apply the platform's "Migrating to 8.0.0" section (both linked from each reference file).
2. Add the bundled config file (`TrustPin-Info.plist` on Apple platforms, `trustpin.json` on Android) holding the Organization ID, the Project ID and the ES512 public key map (plus the older public key when updating an app released with an earlier SDK).
3. Call setup once at app start.
4. Wire pinning into the existing HTTP client. Find the client the app already uses and modify it. Do not introduce a new networking library, and do not leave a second, unpinned client talking to the same hosts.

### 5. Verify

Build the app. Then, with the user, confirm a request to a registered host succeeds with the log level at debug. `validateConnection` (every platform; on Apple: iOS, iPadOS, macOS and Mac Catalyst, not tvOS, watchOS or native visionOS) is a direct check of one host: pass the bare host, not a URL. Return the log level to error or none for production. If you cannot build or run in this environment, say so and give the user the exact check to run.

Before an app built with SDK 9 ships, the project's SDK 9 file must be served. With the user's go-ahead (these commands are read-only and need the user's CLI token), run or hand over the release gate from `references/cli.md`: `trustpin-cli projects keys list <org> <project> --require-ready es512-v1`, then `trustpin-cli projects jws <org> <project> --profile es512-v1 --verify --app-config <path to TrustPin-Info.plist or trustpin.json>`.

### 6. Report

End with a short summary: files changed, the host list, any placeholders still to be replaced, and the project steps still open.

## Rules that hold on every platform

These come from how the SDK behaves. Each one exists because the obvious shortcut produces an app that either stops connecting or silently stops pinning.

- **Keep `strict` as the mode for anything that ships.** `permissive` lets unregistered hosts through and is for development only. If you set it, set it in a debug-only config file or build variant and say so.
- **`setup()` is non-blocking, so follow the documented gate per platform.** It returns before the configuration is downloaded and verified. `awaitConfiguration()` is the fail-closed gate that waits for a validated configuration. On Android, Flutter, and React Native, add it by default: after setup and before the first pinned request or before constructing the pinned client. On Swift it is optional: add it when the user wants to fail closed at startup, and always when the app uses the Alamofire adapter (it keeps the first handshake fast). Where the gate is skipped, the first pinned request waits for the configuration by itself.
- **Call setup once per instance.** A second call is an error (`alreadyInitialized`). Do not call it from several tasks at once.
- **Never fall back to an unpinned client.** If setup or `awaitConfiguration()` fails, surface the error. Catching it and retrying over a plain client removes the protection exactly when it matters.
- **Never fix a pinning error by weakening pinning.** `pinsMismatch`, `allPinsExpired`, and `domainNotRegistered` are answered in the project (add the host, rotate the pin, publish), not by switching a release build to permissive, removing the delegate, or adding a trust-all manager. `platformTrustFailed` (from 8.0.0: the system does not trust the server, or its certificate does not list the host) is refused in every mode; fix the server's chain or names, and treat it as a possible interception.
- **Do not add an embedded configuration unless the user states the app is protected by RASP.** It is a last-resort fallback for first launch with no reachable source, and an unprotected app must not ship one. If they do use it, it must be a copy of a configuration published for the project, and for SDK 9 it must be the file for SDK 9, regenerated in CI from the latest publication on every release (see `references/cli.md`). The same holds for a file served at a custom configuration URL.
- **Setup failure should not crash app launch.** Handle the error and let the app start. Pinned requests will fail closed on their own.
- **Reuse the pinned client.** Create one session or client and share it. Do not build one per request.
- **Validation listeners and log sinks are observe-only and run on TLS handshake paths.** Keep them fast, do no I/O inline, and never call back into TrustPin from inside one.
- **Publishing is the user's decision.** `trustpin-cli projects sign` makes a configuration live for every installed app. Never run it without the user's explicit go-ahead in this conversation. Use `--dry-run` to rehearse (it needs an unpublished version). Adding or approving the project's ES512 key and activating SDK 9 signing are likewise the user's steps in the console.

## Pinning policies

Each domain in a TrustPin project has a pinning policy, chosen in the console:

| Policy | A connection is accepted when |
|---|---|
| **Strict leaf** (default) | A leaf pin (the server's own certificate or key) matches |
| **Leaf or issuer** | A leaf pin matches, or the server's certificate was signed directly by an approved CA key |
| **Leaf or root** | A leaf pin matches, or the device's trust evaluation ended at an approved root |

What matters for the integration:

- **Nothing in app code is needed** beyond SDK 8.0.0 or later (9.x included): the policy arrives with the downloaded configuration. Apps on SDKs before 8.0.0 ignore issuer and root policies and enforce leaf pins only, so leaf pins must stay current while such apps are in use.
- **Where it applies** (SDK 8.0.0 and later): iOS and iPadOS 17.5+, native macOS 27+, Android 10 (API 29)+ with the SDK set up with a `Context`. Elsewhere (earlier versions, Mac Catalyst, iPhone and iPad apps on a Mac, tvOS, watchOS, native visionOS, the JVM build) only leaf pins apply. Flutter and React Native follow the native SDKs. An embedded configuration never grants a CA approval. The full table: https://docs.trustpin.cloud/pinning-policies/overview#where-issuer-and-root-policies-apply
- **Checking coverage**: when the user wants to know whether a policy covers their users, record the verification outcome in the app (its matched pin and CA coverage; each reference file names the API) and look for `matched` across the devices and OS versions they support. The outcome stays in the app; TrustPin does not receive it.
- **Plans**: Leaf or issuer and Leaf or root are on every paid plan; the free plan has Strict leaf only.

**Safety boundary.** Choosing a domain's pinning policy and approving a CA are done only by a person in the TrustPin console. Never try to set a policy or approve a CA any other way: no direct API calls, no reuse of a CLI token against the API, no scripted console session. The CLI deliberately cannot change policies. Publishing a project that has, or had, an issuer or root policy needs the pinning policy digest a person reviewed (`--ca-policy-digest`); you never derive, choose or approve a digest yourself (see `references/cli.md`). Recommend a policy only by pointing to the docs: https://docs.trustpin.cloud/pinning-policies/what-they-are

## What not to claim

When you describe the result to the user, in code comments, commit messages, or documentation you write for them, do not say the app is now compliant with any security standard (OWASP, MASVS, PCI DSS, or similar) and do not quote uptime figures. Whether an app meets a pinning requirement depends on the whole implementation across all its endpoints. Say what was done: which client is pinned, for which hosts, in which mode.

## Out of scope

The REST API, self-hosted configuration URLs, and server-side JVM use (the published Kotlin artifact is an Android AAR). Point the user to https://docs.trustpin.cloud or support@trustpin.cloud.

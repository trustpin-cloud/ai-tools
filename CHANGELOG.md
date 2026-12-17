# Changelog

## 3.1.0

- The pinning and attestation skills target the 9.1.0 SDKs. Every TrustPin package in an app is expected on one 9.1.x version; the install snippets name 9.1.0. trustpin-cli 9.1.0 and attest-verifier 2.0.0 do not change.
- `trustpin-integration`: the validation listener and the validation events also report `invalidServerCert` (`INVALID_SERVER_CERT`) when a connection to a domain without a leaf pin is refused because its certificate authority policy could not be checked for that connection; a listener checks the error before it treats a report as a pin mismatch. Kotlin: the `presentedCertificate` parameter of `onValidationFailure` is `X509Certificate?`, `null` when the server presented no certificate, so a Kotlin listener changes its override when it moves from 9.0.x; an empty or too long certificate chain is reported as `PlatformTrustFailed`. Flutter: `certificatePem` can be `null`.

Verification for this release:

| Platform | Packages | What was checked |
|---|---|---|
| Swift | TrustPinKit, TrustPinAttestKit 9.1.0 | API names checked against the 9.1.0 changelog and documentation; resolved from swift.sdk 9.1.0 in the React Native example, which built and passed its tests |
| Kotlin | kotlin-sdk, kotlin-attest, trustpin-okhttp, trustpin-ktor 9.1.0 | API names checked against the 9.1.0 changelog and documentation; all four found on maven.trustpin.cloud; kotlin-sdk and kotlin-attest resolved in the React Native Android build, which passed its tests |
| Flutter | trustpin_sdk, trustpin_attest 9.1.0 | The plugin repository's checks at the 9.1.0 release commit (Android, iOS and macOS builds, Dart tests); snippets not re-analyzed |
| React Native | @trustpin/react-native, @trustpin/react-native-attest 9.1.0 | The package repository's checks at the 9.1.0 release commit (Android, iOS, JavaScript); snippets not re-type-checked |
| CLI | trustpin-cli 9.1.0 | Unchanged from 3.0.0 |
| Verifier | attest-verifier 2.0.0 | Unchanged from 3.0.0 |

## 3.0.0

- All three skills target TrustPin 9: the 9.0.0 SDKs, trustpin-cli 9.1.0 and the attestation verifier 2.0.0. Every TrustPin package in an app is expected on one 9.0.x version; upgrades from 8.x follow "Migrating from 8 to 9" (https://docs.trustpin.cloud/sdk/migrating-8-to-9).
- `trustpin-integration`: the pinning configuration has the project's ES512 public key (`PublicKeys`, `public_keys` or `publicKeys`, member `es512`); the older single key stays only in an app updated from an earlier SDK. The Kotlin artifacts come from the TrustPin Maven repository, `https://maven.trustpin.cloud`, and no longer from Maven Central; the Flutter and React Native plugins add that repository themselves, except in an app that sets `PREFER_SETTINGS`. Swift needs Xcode 27.2. Expo fetch on iOS needs the provider line in `AppDelegate` (`EXPO_FETCH_NOT_PINNED`). The project checks add the ES512 key and publishing for SDK 9, which stay a person's decision in the console.
- `trustpin-cicd` and the CLI reference: trustpin-cli 9.1.0 with the digests of its four binaries. `projects sign` signs one file for each active signing profile, BYOK projects give their ES512 key (`--private-key-es512`) or a signer program for a KMS or an HSM, `projects keys list --require-ready es512-v1` gates a release of an app built with SDK 9, and `projects jws --verify` checks one profile at a time. Registering a key and activating a profile are never part of a pipeline.
- `trustpin-attestation`: verifier 2.0.0 is ES512 only, with EC P-521 keys, for the policy it reads and the tokens it signs; the API or gateway accepts ES512 only, and each app attests again after the upgrade. A deployment pins an exact image version, never `latest`. New upgrade checklist from verifier 1.x. The attestation APIs of the SDKs did not change from 8.x.

Verification for this release:

| Platform | Packages | What was checked |
|---|---|---|
| Swift | TrustPinKit, TrustPinAttestKit 9.0.0 | API names checked against the 9.0.0 documentation; resolved from swift.sdk 9.0.0 and run in the Flutter and Expo apps below |
| Kotlin | kotlin-sdk, kotlin-attest, trustpin-okhttp, trustpin-ktor 9.0.0 | API names checked against the 9.0.0 documentation; kotlin-sdk, kotlin-attest and trustpin-okhttp resolved from maven.trustpin.cloud and run in the apps below |
| Flutter | trustpin_sdk, trustpin_attest 9.0.0 | An app with the pub.dev packages built and pinned on iOS and Android; snippets not re-analyzed |
| React Native | @trustpin/react-native, @trustpin/react-native-attest 9.0.0 | An Expo app with the npm packages prebuilt, built and pinned on iOS and Android; snippets not re-type-checked |
| CLI | trustpin-cli 9.1.0 | Flags and codes checked against the 9.1.0 documentation; the four digests checked against the release and the Homebrew formula |
| Verifier | attest-verifier 2.0.0 | Configuration and token rules checked against the 2.0.0 changelog, documentation and examples; not run |

## 2.0.0

- All three skills target the 8.0.0 SDKs and trustpin-cli 8.0.3. Every TrustPin package in an app is expected on one 8.0.x version; upgrades from 7.x follow each platform's "Migrating to 8.0.0" section.
- `trustpin-integration` and `trustpin-cicd` cover pinning policies (Strict leaf, Leaf or issuer, Leaf or root). Choosing a domain's policy and approving a certificate authority stay with the user in the TrustPin console; the skills never do either, and a pipeline publishes a project with an issuer or root policy only with a digest a person approved.
- Upgrade-relevant changes the skills now teach: Swift is installed with Swift Package Manager only; Flutter's Dio integration is `TrustPinDioAdapter` (`TrustPinDioInterceptor` was removed); attested and pinned hosts are written in ASCII form; WebAuthn signing is gone from the CLI.
- CLI reference: the `trustpin-cloud/trustpin` tap, digests for all four v8.0.3 binaries, credentials from the environment or standard input, and the 8.0 exit and error codes.

Verification for this release:

| Platform | Packages | What was checked |
|---|---|---|
| Swift | TrustPinKit, TrustPinAttestKit 8.0.0 | API names checked against the 8.0.0 source and documentation; not recompiled |
| Kotlin | kotlin-sdk, kotlin-attest, trustpin-okhttp, trustpin-ktor 8.0.0 | API names checked against the 8.0.0 source and documentation; not recompiled |
| Flutter | trustpin_sdk, trustpin_attest 8.0.0 | API names checked against the 8.0.0 source and documentation; not re-analyzed |
| React Native | @trustpin/react-native, @trustpin/react-native-attest 8.0.0 | API names checked against the 8.0.0 source and documentation; not re-type-checked |
| CLI | trustpin-cli 8.0.3 | Flags and codes checked against the 8.0.3 source; the four binaries checked against their published digests |

## 1.2.1

- `trustpin-attestation` targets the attestation verifier `trustpincloud/attest-verifier` 1.0.0 or later, and installs kotlin-attest, trustpin_attest and @trustpin/react-native-attest 7.1.1. The snippets for sensitive operations add the attestation header before asking for the assertion headers, so the assertion is bound to that request's session. On Android, a debug token identifies the app by the package name it runs under, so a debug build with an `applicationIdSuffix` needs its own entry in the policy.
- `trustpin-integration` installs kotlin-sdk, trustpin-okhttp, trustpin-ktor and trustpin_sdk 7.1.1. The pinning API is unchanged.

Verification for this release:

| Platform | Packages | What was checked |
|---|---|---|
| Swift | TrustPinKit, TrustPinAttestKit, TrustPinKitAlamofire 7.1.0 | Unchanged since 1.2.0 |
| Kotlin | kotlin-sdk, kotlin-attest, trustpin-okhttp, trustpin-ktor 7.1.1 | Changed snippets and API names checked against the 7.1.1 source; not recompiled |
| Flutter | trustpin_sdk, trustpin_attest 7.1.1 | Changed snippets and API names checked against the 7.1.1 source; not re-analyzed |
| React Native | @trustpin/react-native, @trustpin/react-native-attest 7.1.1 | Changed snippets and API names checked against the 7.1.1 source; not re-type-checked |
| CLI | trustpin-cli 7.0.0 | Unchanged since 1.2.0 |

## 1.2.0

- New skill `trustpin-attestation` (`/trustpin:trustpin-attestation`): adds, reviews, and troubleshoots TrustPin app attestation (Apple App Attest, Android Key Attestation, Google Play Integrity) on iOS, macOS, Android, Flutter, and React Native (bare and Expo), with token binding, assertions for sensitive operations, debug tokens for simulators and emulators, verifying tokens in the API or at a gateway, rolling out from monitor to enforce, and policy publishing with `trustpin-cli projects attestation`. It never handles the verifier's keys, secrets or debug tokens, and never publishes a policy without approval.
- `trustpin-integration` now targets the 7.1 SDKs: TrustPinKit, kotlin-sdk, trustpin_sdk and @trustpin/react-native 7.1.0. Swift: watchOS 9, Mac Catalyst 15, Alamofire 5.10 or later for the adapter. Flutter: Flutter 3.44 and Swift Package Manager only, and `TrustPinDioInterceptor(dio: dio)`. Each platform reference points to the attestation skill, and the review checklist expects every TrustPin package on one 7.x version.
- CLI reference updated to trustpin-cli 7.0.0 (digests for all four binaries), which adds the `projects attestation` commands. The pinning commands and flags are unchanged.
- The release now also publishes `trustpin-attestation.skill`, and `trustpin-skills.zip` holds all three skills.

Verification for this release:

| Platform | Packages | What was checked |
|---|---|---|
| Swift | TrustPinKit, TrustPinAttestKit, TrustPinKitAlamofire 7.1.0 | Pinning and attestation reference snippets built in a Swift package for macOS (`swift build`) and iOS (`xcodebuild`), Xcode 27, Alamofire 5.12 |
| Kotlin | kotlin-sdk, kotlin-attest, trustpin-okhttp, trustpin-ktor 7.1.0 | Reference snippets compiled (Kotlin 2.3.0, Android Gradle plugin 8.13) with OkHttp 4.12, Retrofit 2.11, Ktor 3.0, including exhaustive `when` over `TrustPinError` and `TrustPinAttestError` |
| Flutter | trustpin_sdk, trustpin_attest 7.1.0 | Reference snippets pass `flutter analyze` (Flutter 3.47) in a new project |
| React Native | @trustpin/react-native, @trustpin/react-native-attest 7.1.0 | JavaScript snippets type-checked against the npm packages (React Native 0.85); both Expo config plugins run through `expo prebuild` |
| CLI | trustpin-cli 7.0.0 | The Linux x64 binary checked against its published digest |

## 1.1.0

- New skill `trustpin-cicd` (`/trustpin:trustpin-cicd`): sets up or reviews CI/CD automation for pin rotation and release checks with trustpin-cli. Covers pinning automatically when an AWS ACM certificate renews (EventBridge and Lambda), scheduled refresh on CodeBuild and CodePipeline, a self-hosted configuration on S3 and CloudFront, and GitHub Actions, GitLab CI, Azure DevOps, Jenkins, CircleCI, and mobile CI services. It never handles secret values and never signs without approval.
- The AWS reference uses ACM's events as AWS documents them, and adds lessons from a working deployment: one function for several certificates and projects, a schedule next to the event for drift and regional certificates, writable `/tmp` and cleanup, strict exit-code handling, and signing only when something changed.
- CLI reference updated from TrustPin's CLI documentation: digests for all four v6.0.0 binaries, Brewfile install, the safety guarantees of `refresh-certs` and `cleanup`, `projects jws` behavior, and CLI troubleshooting entries.
- The release now also publishes `trustpin-cicd.skill` and `trustpin-skills.zip` (both skills) in place of `trustpin-integration.zip`.

Verification for this release: the plugin validates with `claude plugin validate --strict`.

## 1.0.0

First release.

- Integration workflow for Swift, Kotlin, Flutter, and React Native (bare and Expo).
- Review checklist, troubleshooting reference, CLI and CI reference.
- Host inventory script.

Verification performed for this release. On every platform a sample app was built and a pinned request tested at runtime, in addition to:

| Platform | SDK | What was checked |
|---|---|---|
| Kotlin | kotlin-sdk 6.4.0, trustpin-okhttp, trustpin-ktor | Reference snippets compiled with kotlinc 2.4.20 against the published artifacts, OkHttp 4.12, Retrofit 2.11, Ktor 3.6 |
| Flutter | trustpin_sdk 6.4.0 | Reference snippets pass `flutter analyze` (Flutter 3.47) |
| React Native | @trustpin/react-native 6.4.0 | Expo config plugin run through `expo prebuild` (React Native 0.86), JavaScript snippet type-checked |
| Swift | TrustPinKit 6.4.0 | Every symbol checked against the published `.swiftinterface`. Reference snippets built for iOS and macOS with Swift 6.4 (Xcode 27) and Alamofire 5.9 |
| CLI | trustpin-cli 6.0.0 | Commands run against a test project |

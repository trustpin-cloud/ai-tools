# Troubleshooting

Source: https://docs.trustpin.cloud/troubleshooting, plus what the SDK artifacts show. Error names are written in the upper-case code form used by Flutter and React Native. Swift uses camelCase cases of `TrustPinErrors` and Kotlin uses PascalCase subclasses of `TrustPinError`.

Start every diagnosis the same way: set the log level to debug before setup, reproduce, and read the SDK log. Then find the error below.

## Setup and configuration

**`INVALID_PROJECT_CONFIG`** at setup.
- The config file is not in the app bundle. On Apple platforms check Target Membership / Copy Bundle Resources for `TrustPin-Info.plist`. On Android check the file is at `app/src/main/assets/trustpin.json`.
- A value is missing, wrong, or contains whitespace or a line break. Compare each against the dashboard.
- SDK 9: the ES512 key map is missing or invalid. Add `PublicKeys` with the member `es512` (`TrustPin-Info.plist`), `public_keys` with the member `es512` (`trustpin.json`), or `publicKeys` in code or the Expo plugin. Flutter writes the reason with the `[TrustPin]` prefix to logcat (Android) or the Xcode console (iOS, macOS), not to `TrustPin.logs`. Kotlin: Java code still calling an 8.0.0 `TrustPinConfiguration` constructor compiles and fails here. See https://docs.trustpin.cloud/sdk/migrating-8-to-9
- Wrong environment: the debug build is reading the production file or the reverse.
- React Native: the native init call (`TrustPinReactNative.start`) was never wired.
- An embedded configuration is declared but missing, modified, signed for a different project, or (SDK 9) not the file for SDK 9.
- A configuration URL that is not HTTPS on a public host.

**`ERROR_FETCHING_PINNING_INFO`**: the configuration could not be downloaded.
- No connectivity, or a firewall or proxy blocks outbound HTTPS from the app. If the network only allows listed hosts, the user asks support@trustpin.cloud which hosts to allow.
- No configuration has been published yet. Confirm with `trustpin-cli projects jws <org> <project>` or in the dashboard under Publish config.
- Swift, Flutter and React Native 9.0.0: the project has no published configuration for SDK 9 yet. The project adds its ES512 key, activates SDK 9 signing and publishes (`project-setup.md` step 6). Check with `trustpin-cli projects keys list <org> <project> --require-ready es512-v1`.
- Service status: https://status.trustpin.cloud
- Sandboxed macOS app without the `com.apple.security.network.client` entitlement.

**`CONFIGURATION_VALIDATION_FAILED`**: downloaded, but the signature did not verify.
- The public key in the config file is not this project's key (SDK 9: the ES512 key). Copy it again from the dashboard.
- SDK 9: a file served at a custom configuration URL is not the file for SDK 9 (Swift), or the project is not published for TrustPin 9 (Kotlin). On Swift, also check the device clock is reasonably accurate.
- Something between the device and the configuration download is altering the response.
- From SDK 8.0.0: the configuration lists a domain twice (remove the duplicate in the project), or it was signed with an older tool (publish again with the current console or CLI).

**`CONFIG_INTEGRITY_FAILED`** (Swift `configIntegrityFailed`, Kotlin `ConfigIntegrityError`): no acceptable configuration. Hard stop.
- The Organization ID, Project ID and public key do not all belong to the same project (from 8.0.0 a configuration is bound to its project).
- macOS, Mac Catalyst, or an iPhone or iPad app on a Mac: the app is not signed with the application-identifier entitlement of its own App ID. For Flutter's macOS template, select a development team for the Runner target in every build configuration.
- An embedded configuration that is not a copy of a published configuration, or newer than anything published.

**`ALREADY_INITIALIZED`**: setup ran twice on the same instance. Common causes are Flutter hot restart, a test harness, or setup called from both the app entry point and a dependency-injection module. Keep one call site.

**`NOT_INITIALIZED` (Kotlin)**: an HTTP client was built or used before setup finished. Await `awaitConfiguration()` before constructing the pinned client, or construct it lazily.

**Timeout from `awaitConfiguration()`**: same causes as a fetch failure. The gate is doing its job. Do not respond by removing it.

## Certificate validation

**`DOMAIN_NOT_REGISTERED`**: strict mode, and the host is not in the published configuration.
- Add the domain in the project and publish. Staged changes that were never published are the usual cause.
- Coverage of subdomains (SDK 8.0.0 and later): a registered domain covers hosts one label below it, so with `example.com` registered, `api.example.com` is checked against the pins of `example.com`, and `www.api.example.com` is not covered. A covered host must serve a certificate matching the parent domain's pins; if it serves another, register it with its own entry.
- If the host belongs to a third-party library caught by system-wide pinning, either register it or narrow pinning to the app's own client.
- For local development against hosts that will never be registered, use `permissive` in a debug-only config. Never in a release build.

**`PINS_MISMATCH`**: the server certificate matches no active pin.
- The certificate was rotated and the new pin was not published first. Run `trustpin-cli domains certificates <host>` to see the live certificate's pins, compare with `trustpin-cli projects config`, then stage and publish.
- A pin was entered as a certificate fingerprint when the SPKI was intended, or the reverse.
- A corporate proxy or security appliance is intercepting TLS. This is pinning working as designed. The fix is to exclude the app's hosts from inspection, not to weaken pinning.
- It can be a real interception attempt. Do not dismiss it without checking the certificate that was presented (the validation listener receives it).

**`PLATFORM_TRUST_FAILED`** (Swift `platformTrustFailed`, Kotlin `PlatformTrustFailed`, SDK 8.0.0 and later): the system does not trust the server's chain, or the certificate does not list the host among its DNS alternative names. It is checked before any pin, in every mode, `permissive` included. It is not a pin verdict and not a setup problem.
- Check the chain reaches a root the device trusts (a test CA the system does not trust is refused) and that the certificate lists the host as a subject alternative name.
- A debugging or corporate proxy that intercepts TLS (Flutter's pinned clients use the system proxy). Turn it off or exclude the app's hosts.
- Treat an unexplained one as possible interception. Never respond with a trust-all manager or by removing pinning.

**An issuer or root policy does not match** (connections fail after a renewal although a CA is approved): check that the configuration is published (for SDK 9 apps, published for SDK 9), the app runs SDK 8.0.0 or later, the platform applies issuer and root policies (see `SKILL.md`), and the app has downloaded the configuration (an embedded one grants no CA approval). Then read the outcome's CA coverage: `notMatched` (a new intermediate or another root; the user approves it in the console), `unsupported` (leaf-only platform, or Android set up without a `Context`), `ineligibleOrigin` (embedded configuration in use), `expired`, `unavailable`. Meanwhile, publish the new leaf pin. Approving a CA is the user's step in the console. Details: https://docs.trustpin.cloud/pinning-policies/troubleshooting

**`ALL_PINS_EXPIRED`**: every pin for the host has passed its expiry. Refresh the pins and publish. Prevent it with a scheduled `refresh-certs` job (see `cli.md`).

**`INVALID_SERVER_CERT`**: the server sent a certificate the SDK could not parse, or (from 8.0.0) a manual check was given something other than a bare hostname in ASCII form (a URL, a port, a path, a Unicode name), or `validateConnection` could not connect. On Flutter and React Native, a URL passed to `validateConnection` is rejected earlier with `INVALID_ARGUMENTS`.

**A fix was published but the app still fails**: a published change reaches an app only after it has been distributed and the app has refreshed its configuration. Connections that are already open keep running. Wait, or restart the app. Confirm what is live with `trustpin-cli projects jws <org> <project> --verify` (for SDK 9 apps add `--profile es512-v1`). An app built with SDK 9 only sees publications for SDK 9.

## CLI and pipelines

- **`refresh-certs` reports no certificates and changes nothing.** The domain did not resolve, the TLS handshake failed, or there are no unexpired Certificate Transparency records for it. This is the fail-closed behavior, not a partial failure. Run `trustpin-cli domains certificates <host>` to see what TrustPin can see. If the host is internal-only, use `projects upsert` with a pin extracted another way.
- **`refresh-certs` succeeds but the configuration version did not change.** Every certificate returned was already pinned with a matching expiry. This is expected, and it is what makes the command safe to run on a schedule.
- **Expired pins on other domains remain after `--remove-expired`.** That flag is scoped to the named domain. Use `projects cleanup` to sweep the whole project.
- **`sign --dry-run` fails with `INVALID_KEY_PAIR`.** The key does not belong to this project. Compare the public half of the key (derived with openssl) with the public key shown by `projects get`. The usual cause in multi-project pipelines is pairing a key with the wrong project ID.
- **`sign --dry-run` fails with `INCORRECT_PASSWORD`.** The master password (cloud keys) or the key's password (bring your own key) the pipeline supplied is wrong. A dry run publishes nothing, so it is safe to iterate against the real project.
- **`sign` or `sign --dry-run` fails with `VERSION_ALREADY_PUBLISHED` (exit 2).** Nothing is unpublished. Sign only when `config_version` differs from `published_version`.
- **`sign` stops with `CA_POLICY_DIGEST_REQUIRED` or `CA_POLICY_DIGEST_MISMATCH` (exit 4).** The project has, or had, an issuer or root policy and the approved digest is missing or no longer matches. The user reviews the dry run's review and stores the new digest. Never pass the digest from the same run, and never pick it yourself (`cli.md` section 11).
- **`sign` stops with `CA_LEAF_PIN_REQUIRED` (exit 4).** A domain with an issuer or root policy has no unexpired leaf pin. Add its current leaf pin (`refresh-certs` or `upsert`), or the user sets the domain to Strict leaf in the console. No flag overrides it; the `--allow-*` flags have no effect.
- **`sign` stops with `CA_PINNING_NOT_ENABLED` (exit 10).** The organization is on the free plan and the configuration widens the pinning policy of the last publication.
- **An older CLI fails with `UPLOAD_FAILED` (exit 2)** on a project with an issuer or root policy. Upgrade to a CLI that lists `--ca-policy-digest` in `projects sign --help`.
- **`CLI_UPGRADE_REQUIRED` (exit 2).** The project publishes for SDK 9 and the API refuses this CLI. Run again once; if it repeats, upgrade every machine and pipeline that signs for the project to CLI 9.1.0 or later.
- **`sign` stops with `MISSING_PRIVATE_KEY_ES512` (exit 4).** A BYOK project whose `es512-v1` signing profile is active, and the run had no ES512 key. The user's pipeline gives the P-521 key file with `--private-key-es512` (or a signer program with `--signer`). Nothing was published.
- **`sign` stops with `NO_SIGNING_KEY` (exit 4).** A BYOK project created with the ES512 key only, whose key is not registered and approved yet (`project-setup.md` step 3).
- **`projects keys list --require-ready es512-v1` fails with `PROFILE_NOT_READY` (exit 4).** The message gives the readiness: `registered` (an owner or admin activates SDK 9 signing in the console), `active_unpublished` (run `projects sign`, with the user's go-ahead), `active_distributing` (wait a few minutes and check again), `frozen` (an owner or admin resumes the profile in the console), or the project has no ES512 key yet. Do not release an SDK 9 app before it passes.
- **`projects jws --verify` fails.** Exit 2 with `NOT_PUBLISHED`: nothing is published for that profile. Exit 4 with `--app-config`: the app's config file holds no key for the profile (an app built before its key was configured). Exit 8: the published file does not verify with the key used (with `--app-config`, check the app's `es512` value against the dashboard).
- **`SIGNER_FAILED` or `SIGNER_SIGNATURE_INVALID` (exit 8)** with `--signer`: the signer program timed out, failed, or signed with another key or mode. Nothing was published. See the CLI documentation on signing with a key in a KMS or an HSM.
- **HTTP 401 or exit code 3.** The token is missing, revoked, or expired, or it cannot access that organization or project.

## iOS and macOS

- **System-wide pinning has no effect**: confirm `autoRegisterURLProtocol: true` was passed to setup or `TrustPin.registerURLProtocol()` was called, and that nothing unregisters it. Plain `http://` URLs are never pin-validated.
- **Requests hang**: confirm the session was created with the TrustPin delegate and that the session is retained and reused.
- **`pod 'TrustPinKit'` cannot find 8.0.0 or 9.0.0**: from 8.0.0 the SDK is Swift Package Manager only. Remove the pod and add the `swift.sdk` package. For package resolution errors, reset package caches in Xcode (File, Packages).
- **The package does not build after upgrading to 9.0.0**: 9.0.0 needs Xcode 27.2 or later (Swift 6.4.2 or later).
- **`TrustPinConfiguration(... publicKey: ...)` is unavailable after upgrading**: use `init(organizationId:projectId:publicKeys:publicKey:mode:configurationURL:embeddedConfigurationURL:)` with `publicKeys: ["es512": ...]`.
- **Setup appears to do nothing**: the `Task` that calls setup is swallowing the error. Log the catch block.

## Android

- **`Could not find cloud.trustpin:kotlin-sdk:9.0.0`** (or another `cloud.trustpin` 9.x artifact): from 9.0.0 the artifacts are served from `https://maven.trustpin.cloud`, not Maven Central. Add the repository (see `kotlin.md`). Flutter and React Native add it themselves, except when the Gradle settings set `repositoriesMode` to `PREFER_SETTINGS`: then add it in `settings.gradle(.kts)`.
- **Works in debug, fails in release with a missing class**: the AAR ships its own R8/ProGuard consumer rules, so apps need no TrustPin keep rules. Do not add a blanket keep rule for `cloud.trustpin.**`: the documentation says it is not needed and undoes the SDK's obfuscation of its internals. Check that the code uses only the documented public API (for example `trustPin()`, not internal classes), and send a persisting case to support.
- **TrustPin never initializes**: the `Application` subclass is not registered with `android:name` in `AndroidManifest.xml`.
- **A Network Security Config also declares pins**: two pinning mechanisms will disagree at rotation. Keep the trust anchors and cleartext settings, and remove the `<pin-set>` for hosts TrustPin manages. Ask the user before removing it.
- **`TrustPinSSLSocketFactory` does not resolve**: that class is not public in the Android artifact. With OkHttp, use the `trustpin-okhttp` adapter's `trustPin()` (see `kotlin.md`).
- **`verify` or `fetchCertificate` does not resolve after upgrading**: both were removed in 8.0.0. Use `validateCertificateChain` or `validateConnection`, or pin the client itself.
- **Exhaustive `when` over `TrustPinError` fails to compile after upgrading**: add a `PlatformTrustFailed` branch.
- **`TrustPinConfiguration(...)`, `copy` or `componentN` does not compile after upgrading to 9.0.0**: the constructor changed. Pass `publicKeys = mapOf("es512" to ...)`; rebuild code compiled against 8.0.0. Java call sites compile but fail setup with `InvalidProjectConfig`.
- **`fromAssets` does not resolve**: add `import cloud.trustpin.kotlin.sdk.fromAssets`.
- **`UNSUPPORTED_DEVICE`**: the runtime lacks required security primitives. On React Native Expo, see the `android.allowNonOemImages` plugin prop.

## Flutter

- **Config changes are not picked up**: native config files are read by native code. Do a full rebuild, not a hot reload.
- **Setup fails on iOS or macOS only**: the plist is not a member of the Runner target.
- **Compilation errors**: the platform minimums are iOS 15 / macOS 13 (set `IPHONEOS_DEPLOYMENT_TARGET` or `MACOSX_DEPLOYMENT_TARGET` in the Xcode build settings, then run `flutter build ios --config-only` before building from Xcode) and Android `minSdk 25`. The plugin builds through Swift Package Manager only.
- **`TrustPinConfiguration` does not compile after upgrading to 9.0.0**: it needs `publicKeys: {'es512': ...}`; `publicKey` is optional.
- **Android build cannot resolve `cloud.trustpin` 9.x**: the Gradle settings set `repositoriesMode` to `PREFER_SETTINGS`; add `https://maven.trustpin.cloud` (with `includeGroup("cloud.trustpin")`) in `android/settings.gradle(.kts)`.
- **`TrustPinDioInterceptor`, `TrustPinHttpClient(http.Client())`, `verify` or `fetchCertificate` does not compile**: removed in 8.0.0. Use `dio.httpClientAdapter = TrustPinDioAdapter()` and `TrustPinHttpClient()`; check servers with `validateConnection`.
- **`INSECURE_REDIRECT`**: the server redirects from `https` to `http`; fix the redirect on the server.
- **`TOO_MANY_REQUESTS` on Android**: more than 128 requests in flight; read or cancel every response.
- **Release builds on Android cannot reach the network**: declare `INTERNET` in `android/app/src/main/AndroidManifest.xml`; Flutter adds it only to debug and profile builds.
- **Binding error at startup**: `WidgetsFlutterBinding.ensureInitialized()` must run before setup.

## React Native

- **`INVALID_PROJECT_CONFIG` from JavaScript**: the native init helper is missing, (Expo) `expo prebuild` was not re-run after adding the plugin, or the config files lack the `es512` key.
- **`EXPO_FETCH_NOT_PINNED` (iOS)**: the app has Expo's fetch module and the Expo fetch provider line did not run before `TrustPinReactNative.start`; TrustPin is not set up and every `https` request fails. Expo: run `npx expo prebuild` again. Bare app with Expo modules: add the line from `react-native.md` right before `TrustPinReactNative.start()`.
- **`expo prebuild` fails**: `publicKeys` has no string member `es512`, `publicKey` is set without `publicKeys`, or `publicKey` is empty. On iOS also when `AppDelegate.swift` has no `TrustPinReactNative.start` call, or already sets another Expo fetch configuration provider.
- **Android build cannot resolve `cloud.trustpin` 9.x**: the Gradle settings set `repositoriesMode` to `PREFER_SETTINGS`; add `https://maven.trustpin.cloud` in `android/settings.gradle(.kts)`.
- **Nothing is pinned in Expo Go**: expected. Use a development build.
- **Android build fails on Kotlin metadata**: align the Kotlin Gradle plugin to 2.2.0 or later.
- **`TrustPinReactNative.start` throws an `IllegalStateException` naming an OkHttp version**: the app holds OkHttp below 4.12.0. Allow 4.12.0 or later.
- **iOS build stops naming `trustpin_post_install`**: add `trustpin_post_install(installer)` at the end of the `post_install` block in `ios/Podfile`, then `pod install`.
- **`validateConnection` rejects with `INVALID_ARGUMENTS`**: pass the bare host and the port separately, not a URL.

## When to send the user to support

After the steps above, collect: platform, SDK version, error code and full message, debug logs, steps to reproduce, and the network environment. Contact: support@trustpin.cloud

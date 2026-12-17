# Reviewing an existing integration

Use this when the user asks you to check, audit, or review a TrustPin integration, or before a release. Read the platform reference file first so you know what correct looks like. Work through every item, cite the file and line for each finding, and do not change code unless the user asks for fixes.

## Checklist

**Configuration**

1. The config file exists at the right path and is in the app bundle (`TrustPin-Info.plist` in the target's resources, `trustpin.json` under `assets/`).
2. The project values are real, not placeholders, and contain no whitespace. On SDK 9 the config file (or code, or Expo plugin props) has the ES512 key map: `PublicKeys` / `public_keys` / `publicKeys` with the member `es512`. An app updated from an earlier SDK keeps its older `PublicKey` / `public_key` / `publicKey`.
3. Release builds use `strict` mode. `permissive` appears only in debug-only files or build variants.
4. Debug and release point at different TrustPin projects, or the user has confirmed a single project is intended.
5. No secret is in the repository: no API token (`tp_`), master password, or private key file. The three project values are not secrets.

**Initialization**

6. Setup is called exactly once per instance, at app start.
7. The readiness gate matches the platform rule in `SKILL.md`.
8. Setup errors are handled and logged, and do not crash launch.
9. Android: the configuration comes from `fromAssets(context)` or `.withAndroidStorage(context)`, and each configuration object is passed to only one `setup` call.
10. React Native: the native init call is present on both platforms and runs before React Native starts; bare iOS projects call `trustpin_post_install(installer)` in the `Podfile` (unless they use React Native's Swift Package Manager mode). An app with Expo modules sets the Expo fetch configuration provider in `AppDelegate.swift` right before `TrustPinReactNative.start()` (otherwise `EXPO_FETCH_NOT_PINNED`).
11. Android (native, Flutter, React Native) on 9.x: `cloud.trustpin` resolves from `https://maven.trustpin.cloud`. A native app declares the repository (ideally with `includeGroup("cloud.trustpin")`); a Flutter or React Native app whose Gradle settings set `repositoriesMode` to `PREFER_SETTINGS` declares it in settings.

**Coverage**

12. Every HTTP client that talks to the app's own backends is pinned. Search for other client constructors: a second `URLSession`, `OkHttpClient.Builder()`, `Dio()`, `http.Client()`, WebSocket clients, image loaders, analytics or auth SDKs with their own networking.
13. Run `scripts/find_hosts.py` and compare its output with the registered domains (`trustpin-cli projects config`, or ask the user to read them from the dashboard). Report hosts in the code that are not registered, and registered hosts the code no longer uses.
14. No code path retries over an unpinned client after a pinning failure.
15. No other mechanism disables or duplicates validation: trust-all trust managers, `hostnameVerifier` overrides, `NSAllowsArbitraryLoads`, an Android Network Security Config `<pin-set>` for the same hosts, or another pinning library.
16. The client wiring is the form current since 8.0.0: OkHttp clients use `trustPin()` from `trustpin-okhttp` (not a hand-set `sslSocketFactory`/`makeTlsPair()`), Ktor uses `engine { trustPin() }`; Flutter uses `TrustPinDioAdapter` or `TrustPinHttpClient()` (not `TrustPinDioInterceptor`, which no longer exists, and not `dart:io` `HttpClient`, `IOClient` or Dio's default adapter for the app's backends); Swift has no task-level delegate answering server-trust challenges, and WebSockets are not left to the system-wide `URLProtocol`. No call to the removed `verify(...)` with a single certificate or `fetchCertificate(...)` remains.
17. Code that matches on errors handles `platformTrustFailed` / `PlatformTrustFailed` / `PLATFORM_TRUST_FAILED` (Swift `switch` keeps `@unknown default`; Kotlin `when` is exhaustive), and React Native code that switches over codes handles `EXPO_FETCH_NOT_PINNED`. A validation listener does not treat `PLATFORM_TRUST_FAILED` as a pin mismatch. Manual checks pass a bare hostname, not a URL. No code uses an 8.0.0 `TrustPinConfiguration` constructor without `publicKeys` (Java call sites on Android compile but fail setup with `InvalidProjectConfig`).

**Operations**

18. Production log level is error or none.
19. Pin-validation failures are observable (validation listener or event stream feeding the app's monitoring). Recommended, not required.
20. If an embedded configuration is shipped (or a file is served at a custom configuration URL): the user confirms RASP protection, and a build step regenerates the file from the current publication on every release, for an SDK 9 app the SDK 9 file (`projects jws --profile es512-v1 --output-file`). The SDK refuses one that is not a copy of a published configuration, and SDK 9 refuses one that is not the file for SDK 9.
21. Every TrustPin package in the app (SDK, adapters, `kotlin-attest`, `trustpin_attest`, `@trustpin/react-native-attest`, the Swift package) is on the same 9.1.x version. Flag an 8.x package as a finding (the upgrade follows https://docs.trustpin.cloud/sdk/migrating-8-to-9), and a 7.x package as a more serious one: it ignores issuer and root policies and misses the 8.0.0 verification changes.
22. SDK 9 app: the project publishes for SDK 9, checked with the release gate in `cli.md` (`projects keys list --require-ready es512-v1`, then `projects jws --profile es512-v1 --verify --app-config <file>`). Run it only with the user's go-ahead; otherwise list it as not checked.
23. Rotation is owned: there is a scheduled refresh job or a named person, and pins for each host include more than the single live certificate where the provider rotates keys. If a domain uses Leaf or issuer or Leaf or root, its leaf pins are still kept current, and any CI that signs passes a digest a person approved (`--ca-policy-digest`), never one derived in the same run.
24. Apple platforms (macOS, Mac Catalyst, iPhone and iPad apps on a Mac): the app is signed with the application-identifier entitlement of its own App ID, otherwise setup fails with `configIntegrityFailed`. Android Flutter apps declare `INTERNET` in the main manifest.

## Reporting

Group findings by severity:

- **Breaks pinning or breaks the app**: items 3, 11, 12, 14, 15, 16, 22, 24, a missing `es512` key under item 2, and unregistered hosts under item 13.
- **Will break later**: items 6, 7, 9, 17, 20, 21, 23.
- **Hygiene**: the rest.

For each finding give the location, what is wrong, and the fix. State what you could not check from the code alone (anything that lives in the dashboard, including each domain's pinning policy). Do not recommend or change a pinning policy as a fix; that is the user's decision in the console. Follow the "What not to claim" section of `SKILL.md`: a clean review is not a statement of standards compliance.

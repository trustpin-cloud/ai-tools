# React Native (bare and Expo)

Source: https://docs.trustpin.cloud/sdk/react-native. API reference: https://trustpin-cloud.github.io/react-native.sdk

## How this platform differs

Pinning is configured and activated in native code before any JavaScript runs. Ordinary `fetch` calls are then pinned inside the TLS handshake with no extra code, and the JavaScript API is observe-only: it cannot disable or reconfigure pinning. Two consequences:

- There is no HTTP client to wire. Do not wrap `fetch` or axios.
- In strict mode every host the app reaches is checked, including hosts used by third-party libraries. The host inventory matters most here.

What is pinned: on iOS, every `https` request through React Native's networking (`fetch`, `XMLHttpRequest` and libraries built on them such as axios, and images loaded through it) and, in an app with Expo modules, every `https` request of Expo's `fetch` (`expo/fetch`, the global `fetch` of Expo apps), but not WebSockets. On Android, every request made with React Native's OkHttp clients, WebSockets included (checked when they open). On Android, do not replace React Native's OkHttp client factory after `TrustPinReactNative.start`, and do not set a custom `sslSocketFactory` or `hostnameVerifier` on a client built from it: such a client may not be pinned.

## Requirements

React Native 0.85+ with the New Architecture, Node 22.11+, iOS 15+ with Xcode 27.2 or later, Android API 25+ (React Native's default minSdk is 24), Kotlin 2.2.0+, OkHttp 4.12.0 or later on Android. No macOS. Expo Go cannot run pinning, since it is native code: a development build is required. This skill covers `@trustpin/react-native` 9.1.x, which requires the native SDKs 9.1.x (pulled in by the package).

- Android: from 9.0.0 the Kotlin SDK is served from the TrustPin Maven repository `https://maven.trustpin.cloud`, not Maven Central. The package adds this repository to the app's build, for the group `cloud.trustpin` only, and the Expo config plugin writes it into the generated `android/build.gradle`. If `android/settings.gradle` (or `settings.gradle.kts`) sets `repositoriesMode` to `PREFER_SETTINGS`, add it there:

  ```kotlin
  dependencyResolutionManagement {
      repositories {
          maven("https://maven.trustpin.cloud") {
              content { includeGroup("cloud.trustpin") }
          }
      }
  }
  ```

- OkHttp: the package raises React Native's OkHttp to 4.12.0; an app on a later version, 5.x included, keeps it. If the app holds OkHttp below 4.12.0 (`strictly`, `force`, an exclusion), `TrustPinReactNative.start` throws an `IllegalStateException` naming the version and network requests fail.
- An iPhone or iPad app that also runs on a Mac with Apple silicon must be signed with the application identifier entitlement of its own App ID; without it, setup fails there with `CONFIG_INTEGRITY_FAILED`.

If the project is below React Native 0.85 or on the old architecture, stop and tell the user. Do not attempt an upgrade as a side effect.

## Install

```bash
npm install @trustpin/react-native
# or
yarn add @trustpin/react-native
```

Use the package manager the project already uses. If `@trustpin/react-native-attest` is installed, keep it on the same 9.1.x version.

Upgrading from 8.x: 9.0.0 is a major release, though the JavaScript API does not change. Read "Migrating to 9.0.0" (https://docs.trustpin.cloud/sdk/react-native#migrating-to-900, side by side with the other SDKs at https://docs.trustpin.cloud/sdk/migrating-8-to-9) and apply every item:

- Expo: pass `publicKeys` with the member `es512` to the config plugin. Bare: add `PublicKeys` with the member `es512` to `TrustPin-Info.plist` and `public_keys` with the member `es512` to `trustpin.json`. Keep the existing `publicKey` (`PublicKey`, `public_key`): the app was released with an earlier SDK.
- Expo, iOS: run `npx expo prebuild` again. The config plugin adds the Expo fetch line to `AppDelegate.swift` (below). A bare app that has Expo modules adds that line itself.
- Code that switches over error codes gains `EXPO_FETCH_NOT_PINNED` (iOS).
- An embedded configuration file, and a file served at a custom configuration URL, must be the file for SDK 9. The app receives a configuration only after the project publishes for SDK 9 (`project-setup.md`).

Upgrading from 7.x: also read "Migrating to 8.0.0" (https://docs.trustpin.cloud/sdk/react-native#migrating-to-800) and apply every item that touches the app. Going back to 7.x is not supported.

## Expo

Add the config plugin to `app.json` or `app.config.js`:

```json
{
  "expo": {
    "plugins": [
      ["@trustpin/react-native", {
        "organizationId": "your-org-id",
        "projectId": "your-project-id",
        "publicKeys": { "es512": "your-base64-es512-public-key" },
        "mode": "strict"
      }]
    ]
  }
}
```

Then:

```bash
npx expo prebuild
npx expo run:ios      # or: npx expo run:android
```

The plugin writes the native config files, wires the native init call on both platforms (including the iOS `Podfile` line and the Expo fetch line below), adds the TrustPin Maven repository on Android, and applies Kotlin 2.2.0 and minSdk 25. Prefer `app.config.js` reading environment variables if the repository is public.

`publicKeys` is required (unless a `configFile` is used): an object whose member `es512` is the project's ES512 public key, base64, as the dashboard shows it; members with other names are ignored. `publicKey` is optional: keep it in an app updated from an earlier SDK. Prebuild fails when `publicKeys` has no string member `es512`, when `publicKey` is set without `publicKeys`, and when `publicKey` is empty; a `configFile` without the `es512` member gives a prebuild warning.

Other props: `configurationUrl` (the file served there must be the file for SDK 9), `logLevel` (`none`, `error`, `info`, `debug`), `ios.configFile` and `android.configFile` (use existing files instead of generating them), `embeddedConfigurationFile` (RASP-protected apps only; a copy of a configuration published for the project, the file for SDK 9; not combinable with `ios.configFile` or `android.configFile`), `android.allowNonOemImages`. Inline credentials together with a `configFile` for the same platform are rejected, as are partial credentials.

**Expo fetch on iOS.** Expo replaces the global `fetch` with `expo/fetch`, which on iOS has its own `URLSession`. The config plugin pins it by writing this line into `AppDelegate.swift`, right before the native init call:

```swift
ExpoFetchCustomExtension.setCustomURLSessionConfigurationProvider(TrustPinReactNative.expoFetchConfigurationProvider())
TrustPinReactNative.start()
```

Keep that line and its order. In an app with Expo's fetch module, `TrustPinReactNative.start` checks that it ran first; without it TrustPin is not set up, `awaitConfiguration` rejects with `EXPO_FETCH_NOT_PINNED`, and every `https` request fails. Prebuild fails when `AppDelegate.swift` has no `TrustPinReactNative.start` call, or already sets another Expo fetch configuration provider (Expo keeps one). To keep an own provider, start from `TrustPinReactNative.expoFetchSessionConfiguration()` in it, and call `TrustPinReactNative.expoFetchConfigurationProvider()` once before `TrustPinReactNative.start`. On Android nothing changes: Expo's `fetch` uses React Native's OkHttp client.

## Bare React Native

**1. Config files**

iOS: `ios/<YourApp>/TrustPin-Info.plist`, added to the app target's Copy Bundle Resources phase in Xcode. The user must confirm this in Xcode.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>OrganizationId</key>
  <string>your-org-id</string>
  <key>ProjectId</key>
  <string>your-project-id</string>
  <key>PublicKeys</key>
  <dict>
    <key>es512</key>
    <string>your-base64-es512-public-key</string>
  </dict>
  <key>Mode</key>
  <string>strict</string>
</dict>
</plist>
```

Android: `android/app/src/main/assets/trustpin.json`.

```json
{
  "organization_id": "your-org-id",
  "project_id": "your-project-id",
  "public_keys": { "es512": "your-base64-es512-public-key" },
  "mode": "strict"
}
```

`PublicKeys` / `public_keys` with the member `es512` is required. Optional: `PublicKey` / `public_key` (keep it in an app updated from an earlier SDK), `Mode` / `mode`, `ConfigurationURL` / `configuration_url` (the file for SDK 9), `EmbeddedConfigurationFile` / `embedded_configuration_asset`.

**2. Native init call**

iOS, `AppDelegate.swift`, first line of `didFinishLaunchingWithOptions`:

```swift
import TrustPinReactNative

TrustPinReactNative.start()          // or: .start(logLevel: .debug)
```

If the bare app has Expo modules, add the Expo fetch line right before this call, as in "Expo fetch on iOS" above.

Android, `MainApplication.kt`, before `super.onCreate()`:

```kotlin
import cloud.trustpin.reactnative.TrustPinReactNative

override fun onCreate() {
  TrustPinReactNative.start(this)    // or: .start(this, TrustPinLogLevel.DEBUG)
  super.onCreate()
  loadReactNative(this)
}
```

If this call is missing, the JavaScript API reports `INVALID_PROJECT_CONFIG`.

**3. Android toolchain**, in `android/build.gradle`:

```groovy
buildscript {
    ext {
        kotlinVersion = "2.2.0"     // or the newer version the project already uses
        minSdkVersion = 25
    }
    dependencies {
        classpath("org.jetbrains.kotlin:kotlin-gradle-plugin:2.2.0")
    }
}
```

Ask before changing these if the project pins different values. The Maven repository is added by the package (see Requirements for `PREFER_SETTINGS`).

**4. iOS native SDK.** Match how the app builds iOS today; do not switch it between CocoaPods and React Native's Swift Package Manager mode without asking.

- **Swift Package Manager mode** (React Native 0.88 and later, set up with `npx react-native spm add`): the packages' `Package.swift` provides the native SDK. No Podfile line and no `pod install`. After adding, removing or updating a package, the user runs `npx react-native spm update`.
- **CocoaPods**: call `trustpin_post_install(installer)` at the end of the `post_install` block in `ios/Podfile` (it comes with the package, no `require` needed). It links and embeds TrustPinKit (and TrustPinAttestKit when the attest package is installed) from the TrustPin Swift package; without it the build stops with an error naming this line.

```ruby
post_install do |installer|
  react_native_post_install(installer, config[:reactNativePath], :mac_catalyst_enabled => false)
  trustpin_post_install(installer)
end
```

With CocoaPods, then `cd ios && pod install` and rebuild.

## JavaScript side

```ts
import TrustPin, { TrustPinErrorCodes } from '@trustpin/react-native';

// Fail-closed readiness gate before the first request.
try {
  await TrustPin.awaitConfiguration(10_000);   // native side clamps to 10-120 s
} catch (error) {
  // Hard stop. Do not fall through to an unpinned client.
}

// Definitive verdicts, for reporting suspected interception.
const subscription = TrustPin.onValidationEvent(event => {
  if (event.code) {
    // event.domain, event.code, event.timestampMs.
    // PLATFORM_TRUST_FAILED is reported here too: not a pin verdict. From 9.1.0,
    // INVALID_SERVER_CERT too, for a domain without a leaf pin whose certificate
    // authority policy could not be checked for the connection.
  }
});
```

Other methods: `isConfigurationLoaded()`, `validateConnection(host, port?, timeoutMs?)`, `setLogLevel(level)`, `onLogEvent(listener)`, `onVerificationOutcome(listener)` (8.0.0 and later). Events raised before JavaScript is alive are replayed to the first subscriber.

A refused request rejects like any network failure: React Native's `fetch` with `TypeError: Network request failed`; Expo's `fetch` on iOS with a message naming the TrustPin code. For the reason in code, use `onValidationEvent`.

`validateConnection` resolves with a `TrustPinVerificationOutcome` and checks only the connection it makes. Pass a bare host in ASCII form (an internationalized name in its `xn--` form) or an IP address, and the port as the second argument: `validateConnection('https://api.example.com')` is rejected with `INVALID_ARGUMENTS`. `timeoutMs` defaults to 30 000 and is clamped to 10 to 120 seconds.

**Hosts one label below a registered domain**: with `example.com` registered, `api.example.com` is checked against the pins of `example.com` in both modes, unless it is registered itself. Deeper hosts need their own entry.

## Pinning policies

A domain on **Leaf or issuer** or **Leaf or root** needs nothing in app code beyond `@trustpin/react-native` 8.0.0 or later: the policy arrives with the downloaded configuration. It is applied on iOS and iPadOS 17.5 and later and on Android 10 and later; elsewhere only the leaf pins apply. Leaf pins are always checked first, and an embedded configuration never grants a CA approval.

To see whether a policy covers the app's users, subscribe with `TrustPin.onVerificationOutcome(({ domain, outcome }) => ...)` and read `outcome.matchedPin` (`leafCertificate`, `leafKey`, `issuerKey`, `rootKey`, `noPin`) and `outcome.caCoverage` (`matched`, `notMatched`, `notConfigured`, `unsupported`, `expired`, `ineligibleOrigin`, `invalidPolicy`, `unavailable`). Only add this when the user asks for it.

## Errors

Every rejection carries a stable `code` (constants in `TrustPinErrorCodes`): `PLATFORM_TRUST_FAILED` (new in 8.0.0), `PINS_MISMATCH`, `ALL_PINS_EXPIRED`, `DOMAIN_NOT_REGISTERED`, `INVALID_SERVER_CERT`, `FETCH_CERTIFICATE_TIMEOUT`, `CONFIG_INTEGRITY_FAILED`, `CONFIGURATION_VALIDATION_FAILED`, `ERROR_FETCHING_PINNING_INFO` (also while the project has no published configuration for SDK 9), `INVALID_PROJECT_CONFIG`, `INVALID_ARGUMENTS`, `EXPO_FETCH_NOT_PINNED` (new in 9.0.0, iOS: the Expo fetch line did not run before `TrustPinReactNative.start`). Android also: `UNSUPPORTED_DEVICE`, `SETUP_IN_PROGRESS`, `LOCK_TIMEOUT`, `SSL_CONTEXT_SETUP_FAILED`. Code that switches over codes needs the `PLATFORM_TRUST_FAILED` and `EXPO_FETCH_NOT_PINNED` cases.

## App attestation

The companion package `@trustpin/react-native-attest` (same version as `@trustpin/react-native`) starts natively next to pinning; `fetch`, `XMLHttpRequest` and axios then carry a `TrustPin-Attestation` token proving requests come from the genuine app on a genuine device. Add it only when the user asks for attestation, and follow the `trustpin-attestation` skill.

# Flutter

Source: https://docs.trustpin.cloud/sdk/dart. API reference: https://trustpin-cloud.github.io/flutter.sdk

## Requirements

Flutter 3.44.0+. iOS 15+, Android API 25+, macOS 13+. No web, Windows or Linux implementation.

- iOS/macOS: Xcode 27.2+ (Swift 6.4.2+), through Swift Package Manager only: the plugin ships no podspec, so an app that turned Swift Package Manager off must turn it back on (`flutter config --enable-swift-package-manager`). Set `IPHONEOS_DEPLOYMENT_TARGET = 15.0` (or `MACOSX_DEPLOYMENT_TARGET = 13.0`) or higher in the Xcode build settings, and run `flutter build ios --config-only` (or `macos`) before building from Xcode, since `flutter pub get` resets the generated package wrapper.
- macOS, and iPhone or iPad apps on a Mac: the app must be signed with the application identifier entitlement of its own App ID, in every build configuration (Debug, Profile, Release). Flutter's macOS template signs ad hoc until a development team is selected for the `Runner` target; signed ad hoc, setup fails with `CONFIG_INTEGRITY_FAILED`. Tell the user to select a team in Xcode (Signing & Capabilities).
- Android: Kotlin 2.2.0+, compile SDK 36, OkHttp 4.12.0 or later (the plugin brings 4.12.0; an app on a later OkHttp, 5.x included, keeps its version).

The package bundles the native SDKs (9.1.x), so there is nothing else to install. If the project is below Flutter 3.44, stop and tell the user. Do not upgrade Flutter as a side effect.

## Install

```yaml
dependencies:
  trustpin_sdk: ^9.1.0
```

Then `flutter pub get`. Confirm `minSdk 25` or higher in `android/app/build.gradle`. If the app uses attestation, `trustpin_attest` must be on the same 9.1.x version.

**Android: the TrustPin Maven repository.** From 9.0.0 the Kotlin SDK is served from `https://maven.trustpin.cloud`, not Maven Central. The plugin adds this repository to the app's build, for the group `cloud.trustpin` only; the standard Flutter template needs no change. If `android/settings.gradle` (or `settings.gradle.kts`) sets `repositoriesMode` to `PREFER_SETTINGS`, add the repository there:

```kotlin
dependencyResolutionManagement {
    repositories {
        maven("https://maven.trustpin.cloud") {
            content { includeGroup("cloud.trustpin") }
        }
    }
}
```

Upgrading from 8.x: 9.0.0 is a major release. Read "Migrating to 9.0.0" (https://docs.trustpin.cloud/sdk/dart#migrating-to-900, side by side with the other SDKs at https://docs.trustpin.cloud/sdk/migrating-8-to-9) and apply every item:

- Add `PublicKeys` with the member `es512` to each `TrustPin-Info.plist` and `public_keys` with the member `es512` to `trustpin.json` (below), or pass `publicKeys` to `TrustPinConfiguration`. Keep the existing `PublicKey` / `public_key` (`publicKey` in Dart): the app was released with an earlier SDK.
- `TrustPinConfiguration` without `publicKeys` does not compile; `publicKey` is now optional (`String?`).
- Custom platform implementations: `TrustPinSDKPlatform.setup` takes `Map<String, String> publicKeys` in place of the public key, and an optional named `publicKey`.
- `trustpin_attest` moves to 9.1.x with it and needs no code change.
- An embedded configuration file, and a file served at a custom configuration URL, must be the file for SDK 9. The app receives a configuration only after the project publishes for SDK 9 (`project-setup.md`).

Upgrading from 7.x: also read "Migrating to 8.0.0" (https://docs.trustpin.cloud/sdk/dart#migrating-to-800); the HTTP integrations changed there. Going back to 7.x is not supported.

## Config files

The recommended setup reads a native config file on each platform, so the project values never enter Dart code. Create one per platform the app targets. These are native files, not Flutter assets: do not list them under `assets:` in `pubspec.yaml`.

**iOS**: `ios/Runner/TrustPin-Info.plist`. **macOS**: `macos/Runner/TrustPin-Info.plist`.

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

Creating the file on disk is not enough. The user must open the project in Xcode and confirm Target Membership is checked for the Runner target, otherwise the plist is not copied into the bundle and setup fails. Tell them this explicitly.

Sandboxed macOS apps also need the network client entitlement in both `macos/Runner/DebugProfile.entitlements` and `macos/Runner/Release.entitlements`:

```xml
<key>com.apple.security.network.client</key>
<true/>
```

**Android**: `android/app/src/main/assets/trustpin.json`. Gradle bundles it automatically.

```json
{
  "organization_id": "your-org-id",
  "project_id": "your-project-id",
  "public_keys": { "es512": "your-base64-es512-public-key" },
  "mode": "strict"
}
```

`PublicKeys` / `public_keys` is required, with the member `es512`: the project's ES512 public key, Base64, as the dashboard shows it. Members with other names are ignored. The older `PublicKey` / `public_key` is optional: keep it in an app updated from an earlier SDK; a new app does not need it.

Flutter adds the `INTERNET` permission only to debug and profile builds. Confirm `<uses-permission android:name="android.permission.INTERNET" />` is in `android/app/src/main/AndroidManifest.xml`, or release builds cannot reach the network.

Optional keys, as on the native SDKs: `ConfigurationURL` / `configuration_url` (HTTPS, public host, the exact signed file for SDK 9), `EmbeddedConfigurationFile` / `embedded_configuration_asset` (RASP-protected apps only; a copy of a configuration published for the project, the file for SDK 9, shipped per platform, never as a Flutter asset).

If setup fails with `INVALID_PROJECT_CONFIG`, the native SDK writes the reason with the `[TrustPin]` prefix to logcat on Android and to the Xcode console on iOS and macOS; it is not on `TrustPin.logs`.

## Initialize

```dart
import 'package:flutter/material.dart';
import 'package:trustpin_sdk/trustpin_sdk.dart';

Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();
  try {
    await TrustPin.shared.setupWithNativeBundle();
    await TrustPin.shared.awaitConfiguration();   // fail-closed gate
  } on TrustPinException catch (e) {
    // Log e.code and e.message. Do not fall back to an unpinned client.
  }
  runApp(const MyApp());
}
```

Setup is one-shot: a second call on the same instance throws `ALREADY_INITIALIZED`. Watch for this with hot restart during development and in tests. `await TrustPin.shared.isConfigurationLoaded` is a non-fetching status read.

Per-flavor files:

```dart
await TrustPin.shared.setupWithNativeBundle(
  iosFileName: 'TrustPin-Staging.plist',
  macosFileName: 'TrustPin-Staging.plist',
  androidFileName: 'trustpin-staging.json',
);
```

## Wire the HTTP client

Only two clients are pinned: `TrustPinHttpClient` (`package:http`) and a `Dio` whose adapter is `TrustPinDioAdapter`. Both send each request through the platform's HTTP client (OkHttp on Android, `URLSession` on iOS and macOS), and TrustPin verifies the server in the TLS handshake of every connection, each redirect hop included. Call setup first.

**Dio**: set the adapter on the existing `Dio` instance.

```dart
dio.httpClientAdapter = TrustPinDioAdapter();
```

It replaces Dio's own `IOHttpClientAdapter`, so `createHttpClient` and `validateCertificate` settings no longer apply; remove them. Interceptors for logging, authentication or retries keep working. A refused server arrives as a `DioException` of type `badCertificate`; one TrustPin could not verify (configuration not available, timeout, setup missing) as `connectionError`. In both, `error` is a `TrustPinException`.

**package:http**: replace the client with a pinned one and reuse it.

```dart
final client = TrustPinHttpClient();   // TrustPinHttpClient.create() is the same
```

It does not wrap another `http.Client`. Pinning failures throw `TrustPinException`.

**Not pinned**: `dart:io` `HttpClient`, `IOClient`, Dio's default adapter, WebSockets (`dart:io` `WebSocket`, `web_socket_channel`) and other `dart:io` sockets. Search the app for these and move its own backends onto a pinned client. The pinned clients use the system proxy, so a debugging proxy that intercepts TLS is refused (`PINS_MISMATCH` or `PLATFORM_TRUST_FAILED`). An `https` to `http` redirect is refused with `INSECURE_REDIRECT`. On Android, at most 128 requests can be in flight per engine: read or cancel every response.

7.x code to replace: `TrustPinDioInterceptor` is removed (use `TrustPinDioAdapter`), `TrustPinHttpClient(http.Client())` no longer compiles, and `verify()` and `fetchCertificate()` are removed with no replacement.

**Pre-flight check of a server**:

```dart
final outcome = await TrustPin.shared.validateConnection('api.example.com',
    timeout: const Duration(seconds: 15));   // optional port:, default 443
```

Pass the host only, in ASCII form (an internationalized name in its `xn--` form), or an IP address. A URL, port, path or whitespace throws `INVALID_ARGUMENTS`. It returns a `TrustPinVerificationOutcome` and checks only the connection it makes; on Android it does not use the system proxy.

**Hosts one label below a registered domain**: with `example.com` registered, `api.example.com` is checked against the pins of `example.com` in both modes, unless it is registered itself. Deeper hosts need their own entry.

## Logging and monitoring

```dart
await TrustPin.shared.setLogLevel(TrustPinLogLevel.debug);   // before setup
```

All streams are static and observe-only:

- `TrustPin.logs` streams SDK log events.
- `TrustPin.validationEvents` streams definitive failure verdicts (`PINS_MISMATCH`, `ALL_PINS_EXPIRED`, `DOMAIN_NOT_REGISTERED`, `PLATFORM_TRUST_FAILED`), and from 9.1.0 also `INVALID_SERVER_CERT` for a domain without a leaf pin whose certificate authority policy could not be checked for the connection, with the presented certificate as PEM (`event.certificatePem`, `null` when the server presented no certificate), for reporting suspected interception. Check `event.error?.code`: neither `PLATFORM_TRUST_FAILED` nor `INVALID_SERVER_CERT` is a pin mismatch.
- `TrustPin.verificationOutcomes` (8.0.0 and later) streams one `TrustPinOutcomeEvent` (`instanceId`, `domain`, `outcome`) per verification, accepted or refused.

## Pinning policies

A domain on **Leaf or issuer** or **Leaf or root** needs nothing in Dart code beyond `trustpin_sdk` 8.0.0 or later: the policy arrives with the downloaded configuration. It is applied on iOS and iPadOS 17.5 and later, macOS 27 and later, and Android 10 and later. Elsewhere, iPhone and iPad apps on a Mac included, only the leaf pins apply. Leaf pins are always checked first, and an embedded configuration never grants a CA approval.

To see whether a policy covers the app's users, read `outcome.matchedPin` (`leafCertificate`, `leafKey`, `issuerKey`, `rootKey`, `noPin`) and `outcome.caCoverage` (`matched`, `notMatched`, `notConfigured`, `unsupported`, `expired`, `ineligibleOrigin`, `invalidPolicy`, `unavailable`) from `TrustPin.verificationOutcomes` or `validateConnection`. Only add this when the user asks for it.

## Errors

All errors are `TrustPinException` with `code` and `message`, plus getters: `isDomainNotRegistered`, `isPinsMismatch`, `isAllPinsExpired`, `isPlatformTrustFailed`, `isInvalidServerCert`, `isInvalidProjectConfig`, `isAlreadyInitialized`, `isErrorFetchingPinningInfo`, `isConfigurationValidationFailed`, `isConfigIntegrityFailed`, `isFetchCertificateTimeout`, and for the pinned clients `isHandshakeRejected` and `isInsecureRedirect`. Android only: `isSetupInProgress`, `isLockTimeout`, `isSslContextSetupFailed`, `isUnsupportedDevice`. `INVALID_ARGUMENTS` (from `validateConnection`) has no getter. Code that switches over codes needs the 8.0.0 additions (`PLATFORM_TRUST_FAILED`, `HANDSHAKE_REJECTED`, `INSECURE_REDIRECT`).

SDK 9 specifics: `INVALID_PROJECT_CONFIG` is also thrown when `publicKeys` has no valid `es512` key, or a given `publicKey` is not a valid key. `ERROR_FETCHING_PINNING_INFO` is also thrown while the project has no published configuration for SDK 9.

## Multiple projects

```dart
final pin = TrustPin.instance('payments');
await pin.setupWithNativeBundle(iosFileName: 'TrustPin-Payments.plist',
    macosFileName: 'TrustPin-Payments.plist',
    androidFileName: 'trustpin-payments.json');
final client = TrustPinHttpClient(instance: pin);
dio.httpClientAdapter = TrustPinDioAdapter(instance: pin);
```

`TrustPin.instance('default')` and an empty id throw `ArgumentError`; use `TrustPin.shared` for the default instance.

## App attestation

The companion package `trustpin_attest` (same version as `trustpin_sdk`) makes `TrustPinHttpClient` and `TrustPinDioAdapter` add a `TrustPin-Attestation` token proving requests come from the genuine app on a genuine device. Add it only when the user asks for attestation, and follow the `trustpin-attestation` skill.

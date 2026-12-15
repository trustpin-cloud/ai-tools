# React Native, bare and Expo (@trustpin/react-native-attest)

Source: https://docs.trustpin.cloud/attestation/sdk/react-native. Package: https://www.npmjs.com/package/@trustpin/react-native-attest

## How this platform differs

Like pinning, attestation starts in **native code** before JavaScript runs, from the same config files. React Native's networking is native, so `fetch`, `XMLHttpRequest` and axios carry the `TrustPin-Attestation` header to the attested hosts with nothing to change. From 9.0.0, with Expo on iOS, Expo's `fetch` (`expo/fetch`, the global `fetch` of Expo apps) carries it too, once `npx expo prebuild` has run again. Do not wrap `fetch` or add interceptors for the header.

## Requirements

React Native 0.85+ (New Architecture), iOS 15+ with Xcode 27.2 or later, Android API 25+, Kotlin Gradle plugin 2.2.0+. `@trustpin/react-native` set up at the same version as `@trustpin/react-native-attest`, 9.0.0 (the attestation package's peer range is `~9.0.0`); they bring the native 9.0.x modules. Upgrading from 8.x: set up `@trustpin/react-native` with the project's ES512 public key (`publicKeys` with the member `es512` in the Expo plugin, or `PublicKeys` / `public_keys` in the config files) and, with Expo, run `npx expo prebuild` again: https://docs.trustpin.cloud/sdk/react-native#migrating-to-900. Neither package's JavaScript API changes, apart from one new pinning error code, `EXPO_FETCH_NOT_PINNED` (iOS). On Android the packages add the TrustPin Maven repository (`https://maven.trustpin.cloud`) to the build; an app whose Gradle settings prefer their own repositories (`PREFER_SETTINGS`) adds it there. From 7.x, also https://docs.trustpin.cloud/sdk/react-native#migrating-to-800; going back to 7.x is not supported. React Native uses the default TrustPin instance only. Expo Go cannot run it: a development build is required. The native device requirements apply (`references/swift.md`, `references/kotlin.md`).

## Install

```bash
npm install @trustpin/react-native @trustpin/react-native-attest
```

Use the package manager the project already uses, and keep both packages on the same 9.0.x version.

## Expo

List the plugin with the pinning one (which, from 9.0.0, carries `"publicKeys": { "es512": "..." }`):

```json
["@trustpin/react-native-attest", {
  "verifierUrl": "https://attest.example.com",
  "attestedHosts": ["api.example.com"],
  "appAttestEnvironment": "development"
}]
```

Then `npx expo prebuild`. The plugin adds the attestation keys to the config files the pinning plugin writes, the App Attest entitlement, and the native start call right after pinning's. `attestedHosts` are in ASCII form (`xn--` for an internationalized name). Other props: `googleCloudProjectNumber` (Android, Play Integrity only), `logLevel` (`none`, `error`, `warning`, `info`, `debug`; default `error`). `appAttestEnvironment` defaults to `production`; use `development` for dev-client builds. Prefer `app.config.js` with environment variables in a public repository.

## Bare React Native

1. Add the attestation keys to the config files pinning reads: `AttestVerifierURL` and `AttestedHosts` in `ios/<App>/TrustPin-Info.plist`; `attest_verifier_url`, `attested_hosts` (and `google_cloud_project_number` only for Play Integrity) in `android/app/src/main/assets/trustpin.json`. Hosts in ASCII form, as in `references/swift.md`.
2. Start attestation right after pinning:

```swift
// AppDelegate.swift
import TrustPinReactNativeAttest

TrustPinReactNative.start()
TrustPinReactNativeAttest.start()        // or: .start(logLevel: .debug)
```

```kotlin
// MainApplication.kt
import cloud.trustpin.reactnative.attest.TrustPinReactNativeAttest

override fun onCreate() {
  TrustPinReactNative.start(this)
  TrustPinReactNativeAttest.start(this)   // or: .start(this, TrustPinAttestLogLevel.DEBUG, debugToken)
  super.onCreate()
  loadReactNative(this)
}
```

3. The App Attest capability on the iOS app target. Then the native SDK, the same way pinning gets it:
   - React Native's Swift Package Manager mode (React Native 0.88 and later, the first choice for bare apps from 9.0.0): the packages' `Package.swift` provides TrustPinAttestKit, with no Podfile line. Run `npx react-native spm update`, then rebuild.
   - CocoaPods: the `trustpin_post_install(installer)` line that the pinning setup puts at the end of the `post_install` block in `ios/Podfile` also links and embeds TrustPinAttestKit; there is no second line to add. Check it is there, then `cd ios && pod install` and rebuild.

## JavaScript side

```ts
import TrustPinAttest from '@trustpin/react-native-attest';

await TrustPinAttest.bindToHeader('Authorization');
TrustPinAttest.prefetch();   // never rejects

const subscription = TrustPinAttest.onStateChange(state => {
  // current state first, then changes: unavailable | attesting | ready | failed
});
```

Other calls: `getToken()`, `attestationHeaders(url, { method, headers })` (for clients outside React Native's networking; never rejects), `setTokenBinding(value)`, `getState()`, `onEvent(listener)`, `onLogEvent(listener)`, `reset()`, `setLogLevel(level)`.

## Sensitive operations

```ts
const body = JSON.stringify(payload);
const headers: Record<string, string> = { Authorization: `Bearer ${session}`, 'Content-Type': 'application/json' };
// With header binding, ask for this request's token first, then the assertion.
Object.assign(headers, await TrustPinAttest.attestationHeaders(url, { method: 'POST', headers }));
Object.assign(headers, await TrustPinAttest.assertionHeaders(sha256Bytes(body)));
await fetch(url, { method: 'POST', headers, body });
```

`assertionHeaders` takes the digest as 32 bytes (`Uint8Array` or `ArrayBuffer`) or 64 hex characters. React Native has no built-in SHA-256: use the crypto library the app already has, and ask before adding one.

## Debug tokens

- iOS simulator: `TRUSTPIN_DEBUG_TOKEN` in the Xcode scheme's environment, or `TrustPinReactNativeAttest.start(debugToken:)` from a debug-only build setting.
- Android: `TrustPinReactNativeAttest.start(this, level, BuildConfig.TRUSTPIN_DEBUG_TOKEN)` from a debug-only build field (`references/kotlin.md`).

Never in a config file, `app.json`, or JavaScript source. The Expo plugin passes no debug token: after `npx expo prebuild`, apply the steps above to the generated native projects (`--clean` discards them).

## Errors

Every rejection is a `TrustPinAttestError` with `code`: `INVALID_CONFIGURATION`, `ALREADY_INITIALIZED`, `NOT_SET_UP` (also when the native start call is missing), `UNSUPPORTED_DEVICE`, `EVIDENCE_UNAVAILABLE`, `BINDING_REQUIRED`, `ATTESTATION_FAILED` (with `reasons`), `VERIFIER_UNAVAILABLE`, `VERIFIER_INCOMPATIBLE`, `INVALID_DIGEST`, `INVALID_ARGUMENTS`, `CANCELLED`, `ATTEST_ERROR`. Handle unknown codes.

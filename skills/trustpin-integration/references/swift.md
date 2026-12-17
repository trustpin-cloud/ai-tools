# Swift: iOS and macOS

Source: https://docs.trustpin.cloud/sdk/swift. API reference: https://trustpin-cloud.github.io/swift.sdk

## Requirements

iOS 15+, macOS 13+, Mac Catalyst 15+ (also watchOS 9+, tvOS 15+, visionOS 2+). Xcode 27.2+ (Swift 6.4.2+). async/await is required. The Alamofire adapter needs Alamofire 5.10 or later.

On macOS, including Mac Catalyst apps and iPhone or iPad apps running on a Mac, the app must be signed with the application-identifier entitlement of its own App ID. Without it, setup fails with `configIntegrityFailed`. An app with a legacy App ID prefix lists `$(AppIdentifierPrefix)$(PRODUCT_BUNDLE_IDENTIFIER)` first. Developer ID apps can have the entitlement through a provisioning profile.

## Install

Swift Package Manager only: `https://github.com/trustpin-cloud/swift.sdk`, version 9.1.0 or later, Up to Next Major. 7.1.0 was the last version on CocoaPods. If the project still has `pod 'TrustPinKit'` (or `TrustPinAttestKit`) in its `Podfile`, remove the pods and add the package instead.

```swift
dependencies: [
    .package(url: "https://github.com/trustpin-cloud/swift.sdk", from: "9.1.0")
],
targets: [
    .target(name: "YourApp", dependencies: [
        .product(name: "TrustPinKit", package: "swift.sdk"),
        // Only when the app uses Alamofire:
        .product(name: "TrustPinKitAlamofire", package: "swift.sdk")
    ])
]
```

For an Xcode project without a `Package.swift`, you usually cannot add the package reliably by editing `project.pbxproj`. Ask the user to add it through File, Add Package Dependencies, and continue with the code.

Upgrading from 8.x: 9.0.0 is a major release. Read "Migrating to 9.0.0" (https://docs.trustpin.cloud/sdk/swift#migrating-to-900, side by side with the other SDKs at https://docs.trustpin.cloud/sdk/migrating-8-to-9) and apply every item:

- Add `PublicKeys` with the member `es512` to `TrustPin-Info.plist` (below), or pass `publicKeys` in code.
- Keep the existing `PublicKey` entry: the app was released with an earlier SDK.
- The initializers of `TrustPinConfiguration` that take `publicKey:` without `publicKeys:` are unavailable. Use `init(organizationId:projectId:publicKeys:publicKey:mode:configurationURL:embeddedConfigurationURL:)`. The `publicKey` property is now optional.
- An embedded configuration file, and a file served at a custom configuration URL, must be the file for SDK 9.
- The app receives a configuration only after the project publishes for SDK 9 (`project-setup.md`).

Upgrading from 7.x: also read "Migrating to 8.0.0" (https://docs.trustpin.cloud/sdk/swift#migrating-to-800) and apply every item that touches the app.

## Config file

Create `TrustPin-Info.plist` and make sure it is a member of the app target (Copy Bundle Resources). If it is not in the bundle, setup throws `invalidProjectConfig`.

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

`PublicKeys` is required: a dictionary whose member `es512` is the project's ES512 public key, Base64, as the dashboard shows it. Members with other names are ignored. A missing or invalid `es512` key makes setup throw `invalidProjectConfig`.

Optional keys: `PublicKey` (the key SDKs before 9 used; keep it in an app updated from an earlier SDK, a new app does not need it), `Mode` (`strict` default, or `permissive`, lowercase), `ConfigurationURL` (HTTPS, public host; it must serve the exact signed file for SDK 9), `EmbeddedConfigurationFile` (RASP-protected apps only; a copy of a configuration published for the project, the file for SDK 9).

In code, the same values: `TrustPinConfiguration(organizationId: "your-org-id", projectId: "your-project-id", publicKeys: ["es512": "your-base64-es512-public-key"], mode: .strict)`.

Per-environment files: `TrustPinConfiguration.fromPlist(fileName: "TrustPin-Info-Debug.plist")`.

## Initialize

Put this where the app starts (`@main` App `init`, or `AppDelegate`). Match the app's existing structure.

```swift
import TrustPinKit

Task {
    do {
        let config = try TrustPinConfiguration.fromPlist()
        try await TrustPin.setup(config)
        // Optional fail-closed gate (default timeout 30s):
        // try await TrustPin.awaitConfiguration()
    } catch {
        // Log it. Do not block launch and do not fall back to an unpinned session.
    }
}
```

## Wire the HTTP client

Pick the row that matches what the app already does.

| App uses | Do this |
|---|---|
| Its own `URLSession` | Delegate (recommended) |
| Alamofire | Adapter |
| Third-party libraries that own their sessions | System-wide `URLProtocol` |
| `URLSession.shared` | It cannot take a delegate. Either replace it with a session you create (preferred, pins only what you choose), or use the system-wide protocol, which also covers `URLSession.shared` |
| WebSockets (`URLSessionWebSocketTask`) | Delegate or Alamofire adapter. The system-wide protocol does not cover WebSockets |

**URLSession delegate**

```swift
let session = URLSession(
    configuration: .default,
    delegate: TrustPin.makeURLSessionDelegate(),
    delegateQueue: nil
)
```

If the session already has a delegate, keep it: `TrustPin.makeURLSessionDelegate(forwardingTo: existingDelegate)`. Pinning answers the server-trust challenge and every other callback reaches the existing delegate unchanged.

A delegate set on an individual task (`URLSessionTask.delegate`, or the `delegate:` argument of `data(for:delegate:)` and similar) that implements `urlSession(_:task:didReceive:completionHandler:)` receives authentication challenges first. A connection whose server-trust challenge it answers is not pinned. Do not answer authentication challenges in a task delegate; where one must, verify server-trust challenges there with `verify(domain:serverTrust:)` (below).

**Alamofire**

```swift
import Alamofire
import TrustPinKit
import TrustPinKitAlamofire

let session = Session(serverTrustManager: ServerTrustManager(evaluators: [
    "api.example.com": TrustPinServerTrustEvaluating()
]))
```

List every pinned host as an evaluator key. Named instance and per-evaluation timeout: `TrustPinServerTrustEvaluating(instance: try TrustPin.instance(id: "payments"), timeout: 15)`. The evaluator blocks Alamofire's delegate queue while it verifies, so call `try await TrustPin.awaitConfiguration()` once at startup to keep the first handshake fast.

**System-wide**

```swift
try await TrustPin.setup(config, autoRegisterURLProtocol: true)
```

This covers HTTPS data, upload and download tasks of every `URLSession` in the app, including `URLSession.shared` and sessions owned by third-party libraries. It does not cover WebSocket tasks. Include those libraries' hosts in the host inventory. Plain `http://` requests perform no TLS handshake and are never pin-validated, so keep App Transport Security on.

**Manual verification** (every method returns a `TrustPinVerificationOutcome`, which may be ignored; `timeout` is in seconds, default 30, clamped to 10 to 120):

- From your own server-trust challenge handler: `try await TrustPin.verify(domain: host, serverTrust: trust)`, then answer with `URLCredential(trust: trust)` only when it returns; cancel the challenge if it throws.
- A certificate chain you hold, leaf first: `try await TrustPin.validateCertificateChain(domain: "api.example.com", certificateChain: pemBundle)`. Offline, and it does not authenticate a live connection.
- A server, by connecting to it: `try await TrustPin.validateConnection(host: "api.example.com")` (optional `port:`, `timeout:`). Validates only the connection it makes. Offered on iOS, iPadOS, macOS and Mac Catalyst, not on tvOS, watchOS or native visionOS.

Pass a bare hostname in ASCII form (an internationalized name in its `xn--` form) or an IP address. A URL, port, path or user information throws `invalidServerCert`. The 7.x `verify(domain:certificate:)` and `fetchCertificate(host:port:)` are removed; do not write them.

**Hosts one label below a registered domain**: with `example.com` registered, `api.example.com` is checked against the pins of `example.com` in both modes, whatever certificate it serves, unless it is registered itself. Deeper hosts need their own entry.

## Logging and monitoring

```swift
TrustPin.set(logLevel: .debug)   // before setup; .none, .error, .info, .debug
```

`TrustPin.setLogSink(...)` (for example `TrustPinClosureLogSink { level, instanceId, message in ... }`) routes SDK log output to your own logger.

To report suspected interception, implement `TrustPinValidationListener` and install it with `TrustPin.setValidationListener(_:)`:

- `onValidationFailure(instanceId:domain:error:presentedCertificate:)` fires for definitive verdicts: `pinsMismatch`, `allPinsExpired`, `domainNotRegistered`, `platformTrustFailed` (the server is not trusted by the system or not valid for the host; not a pin verdict), and from 9.1.0 `invalidServerCert` when a domain without a leaf pin is refused because its certificate-authority policy could not be checked. Check `error` before treating a report as a pin mismatch.
- `onValidationSuccess(instanceId:domain:)` is optional.
- `onValidationOutcome(instanceId:domain:outcome:)` (8.0.0 and later) is optional and called after every verification, accepted or refused, with the `TrustPinVerificationOutcome`.

All of them are observe-only and cannot change the outcome. `TrustPin.addConfigurationChangeListener(_:)` reports changes of the configuration in use (call `cancel()` on the returned registration); use it to close idle connections to the listed domains.

## Pinning policies

A domain on **Leaf or issuer** or **Leaf or root** needs nothing in app code beyond SDK 8.0.0 or later: the policy arrives with the downloaded configuration. It is applied on iOS and iPadOS 17.5 and later (iPhone and iPad apps on Apple Vision Pro included) and in native macOS apps on macOS 27 and later. On earlier versions, Mac Catalyst, iPhone and iPad apps on a Mac, tvOS, watchOS and native visionOS, only the leaf pins of the domain apply. Leaf pins are always checked first, and an embedded configuration never grants a CA approval.

To see whether a policy covers the app's users, read `outcome.matchedPin` (`.leafCertificate`, `.leafKey`, `.issuerKey`, `.rootKey`, `.noPin`) and `outcome.caCoverage` (`.matched`, `.notMatched`, `.notConfigured`, `.unsupported`, `.expired`, `.ineligibleOrigin`, `.invalidPolicy`, `.unavailable`) in `onValidationOutcome` or from a manual method. Only add this when the user asks for it, and keep the listener fast.

## Errors

Cases of `TrustPinErrors`: `invalidProjectConfig`, `errorFetchingPinningInfo`, `configurationValidationFailed`, `domainNotRegistered`, `pinsMismatch`, `allPinsExpired`, `invalidServerCert`, `platformTrustFailed` (new in 8.0.0), `alreadyInitialized`, `timeout`, `configIntegrityFailed`. The enum may gain cases: keep an `@unknown default` branch in a `switch`.

SDK 9 specifics: `invalidProjectConfig` also means a missing or invalid `es512` key, or an embedded configuration that does not verify with the ES512 key. `errorFetchingPinningInfo` is also thrown while the project has no published configuration for SDK 9. `configurationValidationFailed`: check the ES512 key matches the dashboard, that a file served at a custom configuration URL is the file for SDK 9, and that the device clock is reasonably accurate.

## App attestation

The same package vends `TrustPinAttestKit`, which adds a `TrustPin-Attestation` token proving requests come from the genuine app on a genuine device. It is a separate product: add it only when the user asks for attestation, and follow the `trustpin-attestation` skill.

## Multiple projects

`let api = try TrustPin.instance(id: "payments")`, then `try await api.setup(config)` with its own plist (`TrustPinConfiguration.fromPlist(fileName: "TrustPin-Payments.plist")`), which carries that project's own `PublicKeys`. The id must be non-empty, not `"default"`, and match `^[a-zA-Z0-9._-]+$`.

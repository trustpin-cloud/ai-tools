# Kotlin: Android

Source: https://docs.trustpin.cloud/sdk/kotlin. API reference (the most current source): https://trustpin-cloud.github.io/kotlin.sdk

## Requirements

Android API 25+, Kotlin 2.2.0+, Java 11+. The published artifact is an Android AAR. For server-side JVM, desktop, or Compose Multiplatform targets, the user must request the JVM JAR from support@trustpin.cloud. Do not try to use the AAR there.

Release builds run only on stock production devices; elsewhere the SDK fails with `UnsupportedDevice`. Use debug builds on emulators and in CI. To support release builds on community or custom OS images, the documentation describes a manifest opt-out (`cloud.trustpin.android.allowNonOemImages`); it is an availability trade-off, so add it only when the user asks.

## Install

**1. Add the TrustPin Maven repository.** From 9.0.0, the TrustPin artifacts are published in the TrustPin Maven repository, `https://maven.trustpin.cloud`, not on Maven Central (releases up to 8.0.0 stay on Maven Central). Without the repository, Gradle cannot resolve `cloud.trustpin` 9.x. Add it once, where the project declares its repositories, usually `settings.gradle.kts`:

```kotlin
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven("https://maven.trustpin.cloud") {
            content { includeGroup("cloud.trustpin") }
        }
    }
}
```

Groovy (`settings.gradle`): `maven { url 'https://maven.trustpin.cloud'; content { includeGroup 'cloud.trustpin' } }` in the same block. A project that declares repositories in `build.gradle` (`allprojects { repositories { ... } }`) adds the same entry there. Keep the `content { includeGroup(...) }` filter so only `cloud.trustpin` is resolved from this repository.

**2. Add the dependencies.**

```kotlin
dependencies {
    implementation("cloud.trustpin:kotlin-sdk:9.1.0")
    // Adapters. Add the one matching the app's client:
    implementation("cloud.trustpin:trustpin-okhttp:9.1.0")  // OkHttp, Retrofit
    implementation("cloud.trustpin:trustpin-ktor:9.1.0")    // Ktor with the OkHttp engine (includes trustpin-okhttp)
}
```

Follow the project's existing convention (version catalog, Groovy DSL). The SDK, the adapters and `kotlin-attest` are versioned in lockstep: keep them on the same 9.1.x version. The adapters do not pull in the SDK or the HTTP client; the app supplies both. The OkHttp adapter is built against OkHttp 4.12.

Upgrading from 8.x: 9.0.0 is a major release. Read "Migrating to 9.0.0" (https://docs.trustpin.cloud/sdk/kotlin#migrating-to-900, side by side with the other SDKs at https://docs.trustpin.cloud/sdk/migrating-8-to-9) and apply every item:

- Add the Maven repository above.
- Add `public_keys` with the member `es512` to `trustpin.json` (below), or pass `publicKeys` in code. Keep the existing `public_key`: the app was released with an earlier SDK.
- `TrustPinConfiguration` has a new constructor; `copy` and the `componentN` functions change with it. Kotlin code that calls an 8.0.0 constructor does not compile. Java code that calls one compiles, and `setup` then throws `InvalidProjectConfig`: search Java sources too. Code built against 8.0.0 that calls them must be built again.
- An embedded configuration, and a file served at a custom configuration URL, must be the file for TrustPin 9.
- The app receives a configuration only after the project publishes for TrustPin 9 (`project-setup.md`).

Upgrading from 9.0.x to 9.1.x: a listener written in Kotlin declares the `presentedCertificate` parameter of `onValidationFailure` as `X509Certificate?` (it is `null` when the server presented no certificate); Java listeners compile unchanged.

Upgrading from 7.x: also read "Migrating to 8.0.0" (https://docs.trustpin.cloud/sdk/kotlin#migrating-to-800) and apply every item that touches the app. Going back to 7.x is not supported.

## Config file

`app/src/main/assets/trustpin.json`:

```json
{
  "organization_id": "your-org-id",
  "project_id": "your-project-id",
  "public_keys": { "es512": "your-base64-es512-public-key" },
  "mode": "strict"
}
```

`organization_id`, `project_id` and `public_keys` with its member `es512` (the project's ES512 public key, base64, as the dashboard shows it) are required. Members of `public_keys` with other names are ignored.

Optional keys: `public_key` (the key SDKs before 9 used; keep it in an app updated from an earlier SDK, a new app does not need it), `mode` (`strict` default, or `permissive`), `configuration_url` (HTTPS, public host; it must serve the file for TrustPin 9), `embedded_configuration_asset` (RASP-protected apps only; a copy of a configuration published for the project, the file for TrustPin 9).

Per build variant: place another file at `src/debug/assets/trustpin.json` or `src/<flavor>/assets/trustpin.json`. Standard source-set merging applies.

## Initialize

In the `Application` class. If the app has none, create one and register it with `android:name` in `AndroidManifest.xml`. Confirm the manifest has `<uses-permission android:name="android.permission.INTERNET" />`.

```kotlin
import cloud.trustpin.kotlin.sdk.TrustPin
import cloud.trustpin.kotlin.sdk.TrustPinConfiguration
import cloud.trustpin.kotlin.sdk.TrustPinError
import cloud.trustpin.kotlin.sdk.fromAssets   // extension function: this import is required

class MyApplication : Application() {
    override fun onCreate() {
        super.onCreate()
        CoroutineScope(Dispatchers.IO).launch {
            try {
                val config = TrustPinConfiguration.fromAssets(this@MyApplication)
                TrustPin.setup(config)
                TrustPin.awaitConfiguration()   // fail-closed gate, default timeout 30 s
            } catch (e: TrustPinError) {
                // Log it. Do not block launch and do not fall back to an unpinned client.
            }
        }
    }
}
```

Two Android-specific rules:

- Always build the configuration with `fromAssets(context)`, or for a programmatic one `TrustPinConfiguration(organizationId = "your-org-id", projectId = "your-project-id", publicKeys = mapOf("es512" to "your-base64-es512-public-key")).withAndroidStorage(context)` with `import cloud.trustpin.kotlin.sdk.withAndroidStorage`. The plain constructor on Android still works, but the instance loses persistent storage, and issuer and root pinning policies are applied only when the SDK is set up with a `Context`.
- A configuration built this way is single-use. Pass it to exactly one `setup` call. Reusing it for a second instance silently downgrades that instance. For a second named instance, build a new one.

Call `awaitConfiguration()` after setup and before constructing any HTTP client that depends on pinning. For synchronous call sites use `TrustPin.awaitConfigurationBlocking()`. `TrustPin.isConfigurationLoaded` (a property, not a function) is a non-throwing status read. If the app builds its client through dependency injection at startup, make sure the client is created after setup, for example lazily.

## Wire the HTTP client

TrustPin supports three clients: OkHttp through `trustpin-okhttp`, Ktor with its OkHttp engine through `trustpin-ktor`, and `HttpsURLConnection` with the SDK's socket factory. Plain `http://` URLs are never pin-validated.

**OkHttp, with the adapter (required for OkHttp)**

```kotlin
import cloud.trustpin.kotlin.sdk.okhttp.trustPin

val client = OkHttpClient.Builder()
    .trustPin()                      // or .trustPin(TrustPin.instance("payments"))
    .build()
```

Java: `TrustPinOkHttp.trustPin(new OkHttpClient.Builder()).build();`

From 8.0.0, an OkHttp client configured any other way is not supported. Do not give an OkHttp builder `sslSocketFactory(...)` from `makeTlsPair()` or `makeSSLSocketFactory()` by hand; replace such code with `trustPin()`. Set the app's own hostname verifier and connection pool, if any, before `trustPin()`, and never call `sslSocketFactory(...)` or `hostnameVerifier(...)` after it. If you meet `TrustPinSSLSocketFactory.create()` from a `cloud.trustpin.kotlin.sdk.ssl` package in older material, it is not public API and does not compile.

**Retrofit**: pass the pinned `OkHttpClient` to `Retrofit.Builder().client(...)`. Find the existing client and add pinning to it. Do not create a second one.

**Ktor (OkHttp engine only)**

```kotlin
import cloud.trustpin.kotlin.sdk.ktor.trustPin

val ktorClient = HttpClient(OkHttp) {
    engine { trustPin() }            // or trustPin(TrustPin.instance("payments"))
}
```

With a Ktor `preconfigured` OkHttpClient, call `trustPin()` in the same `engine { }` block. Do not pin a client used by Ktor with the OkHttp adapter as well.

**HttpsURLConnection**

```kotlin
val connection = URL("https://api.example.com").openConnection() as HttpsURLConnection
connection.sslSocketFactory = TrustPin.makeSSLSocketFactory()
```

`HttpsURLConnection.setDefaultSSLSocketFactory(TrustPin.makeSSLSocketFactory())` instead sets the process-wide default, so it affects every `HttpsURLConnection` in the app, including ones opened by libraries. Include their hosts in the host inventory, and call it after `awaitConfiguration()`. `makeTrustManager()` is supported only together with a socket factory from the SDK; never place it in a TLS context of your own.

**Manual checks** (each returns a `TrustPinVerificationOutcome`; `timeout` in milliseconds, default 30 000, clamped to 10 000 to 120 000):

- A certificate chain you hold, leaf first: `TrustPin.validateCertificateChain("api.example.com", chain)` (a `List<X509Certificate>` or a PEM bundle; `validateCertificateChainBlocking` for Java). Offline, and it does not authenticate a live connection.
- A server, by connecting to it: `TrustPin.validateConnection("api.example.com")` (port 443 by default; `validateConnectionBlocking` must not run on the main thread). It connects directly, without the system proxy, and validates only the connection it makes.

Pass a bare hostname in ASCII form (an internationalized name in its `xn--` form) or an IP address; anything else throws `InvalidServerCert`. The 7.x `verify(...)` and `fetchCertificate(...)` are removed; do not write them.

**Anything else** (Volley with a custom stack, Cronet, WebView): there is no documented path. Tell the user, and do not improvise a trust manager.

**Hosts one label below a registered domain**: with `example.com` registered, `cdn.example.com` is checked against the pins of `example.com` in both modes, whatever certificate it serves, unless it is registered itself. Deeper hosts need their own entry.

## Logging and monitoring

```kotlin
TrustPin.setLogLevel(TrustPinLogLevel.DEBUG)   // before setup; NONE, ERROR, INFO, DEBUG
```

`TrustPin.setLogSink { level, instanceId, message -> ... }` routes SDK log output to your own logger instead of logcat.

To report suspected interception, install a `TrustPinValidationListener` with `TrustPin.setValidationListener(...)`. It observes all TrustPin instances and cannot change the outcome:

- `onValidationFailure(instanceId, domain, error, presentedCertificate)` fires for definitive verdicts: `PinsMismatch`, `AllPinsExpired`, `DomainNotRegistered`, `PlatformTrustFailed` (not trusted by the system, not valid for the host, or an empty or too long chain; not a pin verdict), and `InvalidServerCert` when a connection to a domain without a leaf pin is refused because its certificate authority policy could not be checked. `presentedCertificate` is an `X509Certificate?` from 9.1.0, `null` when the server presented no certificate. Check `error` before treating a report as a pin mismatch.
- `onValidationSuccess(instanceId, domain)` is optional.
- `onValidationOutcome(instanceId, domain, outcome)` (8.0.0 and later) is optional and called for every verification verdict with the `TrustPinVerificationOutcome`.

`TrustPin.addConfigurationChangeListener { change -> ... }` reports changes of the configuration in use (`close()` the returned registration to remove it).

## Pinning policies

A domain on **Leaf or issuer** or **Leaf or root** needs nothing in app code beyond SDK 8.0.0 or later set up with a `Context` (`fromAssets` or `withAndroidStorage`): the policy arrives with the downloaded configuration. It is applied on Android 10 (API 29) and later. On Android 9 and earlier, and on the JVM build, only the leaf pins of the domain apply. Leaf pins are always checked first, and an embedded configuration never grants a CA approval.

To see whether a policy covers the app's users, read `outcome.matchedPin` (`LEAF_CERTIFICATE`, `LEAF_KEY`, `ISSUER_KEY`, `ROOT_KEY`, `NO_PIN`) and `outcome.caCoverage` (`MATCHED`, `NOT_MATCHED`, `NOT_CONFIGURED`, `UNSUPPORTED`, `EXPIRED`, `INELIGIBLE_ORIGIN`, `INVALID_POLICY`, `UNAVAILABLE`) in `onValidationOutcome` or from a manual check. `UNSUPPORTED` on Android 10+ usually means setup without a `Context`. Only add this when the user asks for it, and keep the listener fast.

## Errors

`TrustPinError` is a sealed class: `DomainNotRegistered`, `PinsMismatch`, `AllPinsExpired`, `PlatformTrustFailed` (new in 8.0.0), `InvalidServerCert`, `InvalidProjectConfig`, `ErrorFetchingPinningInfo`, `ConfigurationValidationFailed`, `ConfigIntegrityError`, `NotInitialized`, `AlreadyInitialized`, `SetupInProgress`, `LockTimeout`, `Timeout`, `SSLContextSetupFailed`, `UnsupportedDevice`. Exhaustive `when` expressions need a `PlatformTrustFailed` branch.

`NotInitialized` usually means a client was built before setup finished. Guard with `awaitConfiguration()`.

SDK 9 specifics: `InvalidProjectConfig` also means a missing or invalid ES512 key, or an embedded configuration that does not verify against it. `ConfigurationValidationFailed`: check the ES512 key matches the dashboard and that the project is published for TrustPin 9.

## App attestation

The optional `cloud.trustpin:kotlin-attest` artifact (same version as the SDK) adds a `TrustPin-Attestation` token proving requests come from the genuine app on a genuine device. The OkHttp and Ktor adapters already carry it once attestation is set up. Add it only when the user asks for attestation, and follow the `trustpin-attestation` skill.

## Release builds

The AAR ships its own R8/ProGuard consumer rules, so no keep rules are needed. Do not add a blanket keep rule for `cloud.trustpin.**`: the documentation says it is not needed and that it undoes the SDK's obfuscation of its internals. If a release build fails with a missing TrustPin class, see `troubleshooting.md`.

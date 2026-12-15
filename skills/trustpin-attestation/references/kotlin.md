# Kotlin: Android (kotlin-attest)

Source: https://docs.trustpin.cloud/attestation/sdk/kotlin. API reference: https://trustpin-cloud.github.io/kotlin.sdk

## Requirements

Android API 25+, Kotlin 2.2.0+ (the libraries target JVM 11). `kotlin-sdk` set up in the app at the same version as `kotlin-attest`, 9.0.0; any adapter (`trustpin-okhttp`, `trustpin-ktor`) on that version too. Upgrading from 8.x: follow https://docs.trustpin.cloud/sdk/kotlin#migrating-to-900 (the TrustPin Maven repository, and the project's ES512 public key in the pinning configuration; the attestation code needs no change). From 7.x, also https://docs.trustpin.cloud/sdk/kotlin#migrating-to-800. Key Attestation needs hardware-backed key attestation (emulators offer only software attestation, never accepted). Play Integrity needs Google Play on the device, and only when the policy asks for it.

## Install

From 9.0.0, TrustPin is published in the TrustPin Maven repository, not on Maven Central (8.0.0 and earlier stay on Maven Central). If the pinning setup has not added it yet, add it once, in `settings.gradle.kts` (or the project's `allprojects { repositories { ... } }`):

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

```kotlin
dependencies {
    implementation("cloud.trustpin:kotlin-sdk:9.0.0")
    implementation("cloud.trustpin:kotlin-attest:9.0.0")
    // The adapter for the app's client, if not already there:
    implementation("cloud.trustpin:trustpin-okhttp:9.0.0")   // OkHttp, Retrofit
    implementation("cloud.trustpin:trustpin-ktor:9.0.0")     // Ktor with the OkHttp engine; includes trustpin-okhttp
}
```

Follow the project's convention (version catalog, Groovy DSL). The adapters do not bring OkHttp or Ktor; the app supplies its own. The AARs ship their consumer R8 rules; `kotlin-attest` declares no permissions and always brings the Play Integrity library.

## Configure

Add to `app/src/main/assets/trustpin.json`, next to the pinning keys (with TrustPin 9 these include `public_keys` with the member `es512`):

```json
"attest_verifier_url": "https://attest.example.com",
"attested_hosts": ["api.example.com"]
```

The verifier URL's host and every attested host are written in ASCII form (an internationalized name in its `xn--` form); a Unicode host makes `TrustPinAttestConfiguration` throw `InvalidConfiguration`. One to fifty hosts, no duplicates; `*.example.com` covers exactly one label.

Add `"google_cloud_project_number": "<number>"` only when the policy uses Play Integrity: with a number, the app contacts Google Play services from setup on (declare it in Play Console's Data safety form). The number is the Cloud project **number**, not its id.

## Set up

In the `Application`, after pinning, in the same coroutine:

```kotlin
import cloud.trustpin.kotlin.attest.TrustPinAttest
import cloud.trustpin.kotlin.attest.TrustPinAttestConfiguration
import cloud.trustpin.kotlin.attest.TrustPinAttestError
import cloud.trustpin.kotlin.attest.fromAssets   // extension function: this import is required
import cloud.trustpin.kotlin.sdk.TrustPin
import cloud.trustpin.kotlin.sdk.TrustPinConfiguration
import cloud.trustpin.kotlin.sdk.TrustPinError
import cloud.trustpin.kotlin.sdk.fromAssets

appScope.launch {
    try {
        TrustPin.setup(TrustPinConfiguration.fromAssets(this@MyApp))
        TrustPinAttest.setup(this@MyApp, TrustPinAttestConfiguration.fromAssets(this@MyApp))
        TrustPinAttest.bindToHeader("Authorization")
        TrustPinAttest.prefetch()
    } catch (e: TrustPinError) {
        // Pinning setup failed. Log it; do not fall back to an unpinned client.
    } catch (e: TrustPinAttestError) {
        // Log it. Do not block launch; requests go out without the header.
    }
}
```

`setup` makes no verifier call. A second `setup` throws `AlreadyInitialized`; one made while the first is still running throws `InvalidConfiguration`. Set attestation up in the process that does the networking. Named instances: `TrustPinAttest.instance("id")` pairs with `TrustPin.instance("id")`. Java: `setupBlocking` and the other `...Blocking` forms, off the main thread.

## Send the header

| App uses | The header |
|---|---|
| OkHttp or Retrofit pinned with `.trustPin()` | Added automatically, including the right header on each redirect. Build the client after `TrustPin.setup` |
| Ktor with `engine { trustPin() }` | Added automatically |
| OkHttp pinned with `makeTlsPair()` by hand | Switch to the adapter's `.trustPin()`, which also installs the attestation interceptor. From 8.0.0 an OkHttp client given the socket factory and trust manager by hand is not supported for pinning either |
| Any other client | `TrustPinAttest.attestationHeaders(url, requestHeaders)`, add them yourself, and turn automatic redirects off (or rebuild each hop's headers with `TrustPin.redirectedRequestHeaders(TrustPinAttestationRequest(newUrl, method, headers))`) |
| gRPC, WebSockets | `TrustPinAttest.getToken()`, sent in `TrustPinAttest.HEADER_NAME` |

## Sensitive operations

```kotlin
val digest = MessageDigest.getInstance("SHA-256").digest(bodyBytes)
val headers = TrustPinAttest.assertionHeaders(digest)   // assertionHeadersBlocking for Java
```

Add both headers to that request. With header binding, call `attestationHeaders(url, headers)` for this request first, then `assertionHeaders`.

## Emulators and debug tokens

The debug token comes from a debug-only build field, never from `trustpin.json` or the repository:

```kotlin
// build.gradle.kts
android {
    buildFeatures { buildConfig = true }
    buildTypes {
        debug {
            buildConfigField("String", "TRUSTPIN_DEBUG_TOKEN",
                "\"${providers.gradleProperty("trustpinDebugToken").getOrElse("")}\"")
        }
        release { buildConfigField("String", "TRUSTPIN_DEBUG_TOKEN", "\"\"") }
    }
}
```

```kotlin
val fromAssets = TrustPinAttestConfiguration.fromAssets(context)
val config = TrustPinAttestConfiguration(
    verifierUrl = fromAssets.verifierUrl,
    attestedHosts = fromAssets.attestedHosts,
    googleCloudProjectNumber = fromAssets.googleCloudProjectNumber,
    debugToken = BuildConfig.TRUSTPIN_DEBUG_TOKEN.ifEmpty { null },
)
```

The user keeps the token in `~/.gradle/gradle.properties` (`trustpinDebugToken=...`). It is used only in debuggable builds, on emulators and on real devices. A debug token identifies the app by the package name it runs under, so a debug build with an `applicationIdSuffix` must be listed in the policy as its own package.

## Errors and state

`TrustPinAttestError` (sealed): `InvalidConfiguration`, `AlreadyInitialized`, `NotSetUp`, `UnsupportedDevice`, `EvidenceUnavailable`, `BindingRequired`, `AttestationFailed(reasons)`, `VerifierUnavailable`, `VerifierIncompatible`, `InvalidDigest`. Give `when` over it an `else` branch.

`TrustPinAttest.state`: `Unavailable`, `Attesting`, `Ready(expiresAtMillis)`, `Failed(error, retryAtMillis)` (`Long.MAX_VALUE`: no new attempt in this process). `setStateListener` does not replay. Logging: `TrustPinAttest.setLogLevel(TrustPinAttestLogLevel.DEBUG)` in development (logcat tag `TrustPinAttest`). Events: `TrustPinAttest.setEventListener { ... }`.

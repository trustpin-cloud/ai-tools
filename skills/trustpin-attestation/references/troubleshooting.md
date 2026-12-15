# Troubleshooting attestation

Source: the SDK attestation pages at https://docs.trustpin.cloud. Codes are written in the upper-case form of Flutter and React Native; Swift uses camelCase cases of `TrustPinAttestError`, Kotlin PascalCase subclasses.

Start every diagnosis the same way: set the attestation log level to debug, reproduce, and read the state (it carries the error and, for `ATTESTATION_FAILED`, the verifier's reasons). The verifier's log has the matching line for each request.

## The request has no header

- The host is not in the attested hosts, or the URL is `http://`. From 8.0.0 a request whose host is written in Unicode is not attested.
- Flutter (from 8.0.0): the pinned clients add the header inside the platform's HTTP client, so the Dart code never sees it. Check on the server or with debug logging before concluding it is missing.
- The client is not one the SDK serves automatically (see the platform reference), so nothing adds the header.
- No token yet: the first attestation is still running, a wait after a failure is in progress, or the state is failed. Check the state.
- React Native: the native start call (`TrustPinReactNativeAttest.start`) or the Expo plugin is missing, so every call rejects with `NOT_SET_UP`. Expo on iOS after the update to 9.0.0: without `npx expo prebuild` run again, `AppDelegate.swift` lacks the Expo fetch line, TrustPin is not set up (`EXPO_FETCH_NOT_PINNED`) and every `https` request fails; see the `trustpin-integration` skill.

## Setup

**`INVALID_CONFIGURATION`**: a key is missing or invalid (`AttestVerifierURL` / `attest_verifier_url`, `AttestedHosts` / `attested_hosts`), the verifier URL is not HTTPS on a host name, or a host is an IP address. After upgrading from 7.x: a host written in Unicode; write it in its `xn--` form. Also when a second setup starts while the first is running.

**`ALREADY_INITIALIZED`**: setup ran twice for one instance (hot restart, tests, two call sites).

## Failed states

**`VERIFIER_UNAVAILABLE`** every time: the verifier's host is not a registered domain of the TrustPin project (strict pinning refuses it), the verifier is down, or the URL is wrong. Register the domain and publish the pin configuration; never switch pinning to permissive.

**`VERIFIER_INCOMPATIBLE`**: the verifier is older than contract version 2, which every SDK from 7.1.x (9.0.0 included) needs. Upgrade it to 1.0.0 or later; a new deployment uses 2.0.0. The app needs no change.

**`ATTESTATION_FAILED`** with `reasons`:

| Reason | Cause | Fix |
|---|---|---|
| `app_not_allowed` | The app, its Team ID, or its signing certificate is not in the policy | Add it. Android installs from Play use the Play app signing key |
| `dev_environment` | An Xcode-run iOS build, with **Accept development builds** off | Turn it on for development |
| `too_many_attestations` | The verifier's per-key limit | The SDK keeps the key and waits as asked. Look for a loop calling `reset()` or `assertionHeaders` |
| `http_<status>`, `invalid_key`, `invalid_input` | Supplied by the SDK, not the verifier | Read the SDK debug log |

After a refusal the SDK waits before trying again, as long as the verifier asks, also across launches. Once the cause is fixed, `reset()` retries at once.

**`BINDING_REQUIRED`**: the policy requires a binding and none is set yet. Expected before sign-in. With header binding the first request carrying the header gets a token; with a fixed binding, call `setTokenBinding` before `prefetch()`.

**`UNSUPPORTED_DEVICE`**: App Attest unavailable (simulators without a debug token, some Macs, older hardware), or new keys keep failing. Requests go out without the header; the API decides.

**`EVIDENCE_UNAVAILABLE`**: the policy's evidence option needs something the device cannot provide (Play Integrity without Google Play or without a project number, Key Attestation on an emulator).

## Simulators and emulators

They need a debug token, allowed by both the policy (**Allow debug tokens**) and the verifier. iOS: `TRUSTPIN_DEBUG_TOKEN` in the Xcode scheme (Flutter: `--dart-define`), only when run from Xcode or the Flutter tool. Android: passed in debuggable builds only. Its tokens carry `tp.env` `debug`, which production APIs refuse.

## The API refuses a valid-looking token

- The API accepts only `ES256` (written for verifier 1.x) and the verifier is 2.0.0, whose tokens are `ES512`; or the API was switched to `ES512` while a 1.x verifier still issues tokens. See `references/backend.md`, "Upgrading the verifier from 1.x to 2.0.0".
- The JWKS key is not found (`kid` unknown): the token comes from another environment's verifier, for example a staging app calling a production API.
- Wrong issuer, audience or project in the API's check: compare with the verifier's `TRUSTPIN_TOKEN_ISSUER` and `TRUSTPIN_TOKEN_AUDIENCE`.
- The binding was computed over a different value than the app bound (another header, or the value after the API modified it).
- Clock skew over 60 seconds.
- A debug token in production, correctly refused.

## Assertions refused

A header is missing (`400 bad_request`), the API's digest is not over the same bytes the app digested (`payload_mismatch`), the nonce expired (`401 invalid_challenge`) or was reused (`409 challenge_reused`), the token was issued by a verifier before 2.0.0 (`401 invalid_token`), or the verifier is older than contract version 2.

## After upgrading the verifier to 2.0.0

These are on the user's side; the app needs no change (`references/project-side.md`, "Upgrading the verifier from 1.x to 2.0.0").

| Symptom | Cause | Fix |
|---|---|---|
| The verifier exits with code `2`, naming a P-256 key | `TRUSTPIN_PROJECT_PUBLIC_KEY` or `TRUSTPIN_TOKEN_SIGNING_KEYS` still holds a 1.x key | The project's ES512 (P-521) key from the bundle, and new keys from `attest-verifier keygen` |
| The verifier exits with code `3` | No policy signed with the project's ES512 key is published (also when it was published only for 1.x) | Add the ES512 key, save a new policy version, **Sign and publish** |
| Every token is refused by the API or gateway | The check still accepts `ES256` only | Accept `ES512` with the new verifier's JWKS |
| One `401 invalid_key_certificate` per device, then a new attestation and a new `sub` | Expected: 1.x key certificates are refused | Nothing; it happens one time, within one access-token lifetime. Check the Play Integrity quota |
| Attestation fails behind one address where 1.x and 2.0.0 instances both run | Each version refuses the other's key certificates | Replace all 1.x instances in one step |

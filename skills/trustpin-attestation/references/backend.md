# Verifying tokens in the API

Source: https://docs.trustpin.cloud/attestation/backend and /attestation/gateways. Use this when the user wants their backend, or an API gateway, to check the `TrustPin-Attestation` header.

## The token

A JWT signed by the user's verifier with ES512 (ECDSA with a P-521 key and SHA-512), from verifier 2.0.0. Header: `alg: ES512`, `typ: trustpin-attest+jwt`, `kid`. Verifier 1.x signed with ES256 and P-256 keys; a 2.0.0 verifier issues no such token, and the API must not accept them (except during the switch, below).

| Claim | Meaning |
|---|---|
| `iss` | The verifier's issuer: by default `tprn::attest::<org id>::<project id>`, or its public URL when the deployment bundle sets one |
| `aud` | By default `tprn::project::<org id>::<project id>` |
| `sub` | The device key. It changes whenever the device attests a new key (reinstall, key-certificate expiry, rejected key, reset): **not** a device or user identifier |
| `iat`, `exp`, `jti` | Times and a random id |
| `bind` | Only when the app bound the token: `base64url(SHA-256(bound value))`, unpadded |
| `cnf` | The device public key, an EC P-256 key, used by `POST /v1/assertion`. Not a verifier signing key and not in the JWKS. Ignore it |
| `tp.prj` | The project, `tprn::project::<org id>::<project id>` |
| `tp.plat` | `apple`, `android`, or `debug` |
| `tp.app` | `<teamId>.<bundleId>` on Apple, the package name on Android |
| `tp.ev` | An **array**: `app_attest`, `key_attestation`, `play_integrity`, `debug_token` |
| `tp.env` | `production`, `development` (Xcode-run builds), or `debug` |
| `tp.pv` | The policy version |
| `tp.mode`, `tp.result`, `tp.reasons` | `monitor` or `enforce`, `pass` or `fail`, and the reason codes |

The four values the API needs (issuer, audience, project, JWKS URL) are on the console's **Attestation** page, **Go-live guide** tab, step **Verify tokens in your backend**, per environment. `curl -s <verifier>/.well-known/jwks.json` should list keys with `"crv":"P-521"` and `"alg":"ES512"`.

## Verification steps

1. Fetch and cache `GET <verifier>/.well-known/jwks.json`. Refetch on an unknown `kid`, at most once every 30 s, with a 5 s timeout. Use the JWT library's remote JWKS support rather than writing a cache, where it has a cooldown.
2. Accept only `alg` `ES512` and `typ` `trustpin-attest+jwt`. The type check also rejects key certificates and any other JWT signed by the same keys. Give the library `ES512` as the one permitted algorithm, so it also refuses to verify with a key that is not on P-521.
3. Check the signature with the key named by `kid`.
4. Check `iss`, `aud` and `exp`, with at most 60 seconds of clock skew, and that `tp.prj` equals the project. Refuse a token without `tp.prj`.
5. With binding: require `bind` and compare it with `base64url(SHA-256(<agreed value>))`, unpadded, over the value exactly as received. With the SDKs' `bindToHeader("Authorization")`, the agreed value is the request's `Authorization` header, scheme included. With **Require token binding** on, refuse a token without `bind`.
6. Refuse `tp.env == "debug"` outside development and staging.
7. Apply the mode rules below.

Write this in the API's existing language and JWT library. The verifier's tested examples use `jose` 6.x in Node.js (`createRemoteJWKSet` with `cacheMaxAge`, `cooldownDuration` and `timeoutDuration`, and `jwtVerify` with `algorithms: ["ES512"]`), `PyJWT` with `cryptography` in Python (`PyJWKClient` alone refetches on every unknown `kid`, so add the 30 s cooldown), `go-jose` v4 in Go (cooldown written by hand), and Nimbus JOSE + JWT in Java or Kotlin (raise its default HTTP timeouts to 5 s). The Node.js version is on the backend page of the docs. Put the check in the existing auth middleware, next to the session check. Read the verifier URL, issuer, audience and project from configuration, not from code.

## Monitor and enforce

| Policy mode | Tokens | The API should |
|---|---|---|
| Monitor | `tp.result` may be `fail`, with `tp.reasons` | Log result and reasons, and allow the request |
| Enforce | New tokens always carry `pass`; a failing device gets none. Tokens issued before the switch keep `fail` until they expire | Refuse requests without a valid token on protected endpoints. For an immediate cut-off, also refuse `tp.result == "fail"` |

## Requests without the header

The SDKs never block the app's requests, so these arrive: old app versions, unsupported devices, failures, requests sent before a token was ready. Decide per endpoint with the user: refuse sensitive operations, rate-limit harder, or flag the session. Do not refuse everything by default while the policy is in monitor mode.

## Assertions for sensitive operations

With SDK 7.1.0 or later and verifier 1.0.0 or later, a request for one operation can carry, next to the token:

```text
TrustPin-Assertion: <base64url(clientData)>.<base64url(signature)>
```

To verify, compute the API's own SHA-256 of the same bytes the app digested (usually the raw request body as received, not a re-serialised copy), base64url without padding, and call the verifier:

```http
POST <verifier>/v1/assertion
Content-Type: application/json

{ "token": "<TrustPin-Attestation value>", "assertion": "<TrustPin-Assertion value>", "payload": "<base64url(SHA-256 digest)>" }
```

A `200` returns `sub`, `bind` when present, `tp` and `assertion.payload`; the verifier checks the token itself. Anything else means the operation must be refused: `403 attestation_failed` (`assertion_invalid`, `payload_mismatch`, `key_mismatch` or `counter_invalid`), `401 invalid_token` (expired, from another verifier, from a verifier before 2.0.0, or no longer allowed by the policy), `401 invalid_challenge` (malformed, forged or expired nonce), `409 challenge_reused`, `400 bad_request`, `429` or `503`. Call the verifier from the backend over its private route, with a short timeout (5 s in the docs), and refuse the operation when the call fails. Keep running the token check on the same request: the verifier does not know the request, so the API still checks the binding, debug tokens and `tp.result`.

## At a gateway

The docs offer tested recipes for nginx, Envoy, Kong, Cloudflare Workers and AWS API Gateway (HTTP API): https://docs.trustpin.cloud/attestation/gateways. They come from verifier 2.0.0, check ES512 only, and refuse ES256 tokens of 1.x. They enforce whatever the policy's mode and do not read `tp.result`, so during monitor check tokens in the API instead. A gateway's built-in JWT authorizer checks the signature, `iss`, `aud` and `exp`, but not `typ`, `tp.prj`, debug tokens or the binding (and the AWS HTTP API JWT authorizer documents RSA algorithms only): use a recipe, or add those checks in the API. Never put a recipe in front of the verifier's own routes.

## Upgrading the verifier from 1.x to 2.0.0

The token check changes from ES256 to ES512, with the keys from the new verifier's JWKS. Change the API or gateway **before** the verifier is switched. If that is not possible, accept both `ES256` and `ES512` for the time of the switch only: a 1.x token is valid for one access-token lifetime at most. Then remove `ES256`. Everything else in the check (`typ`, claims, binding, mode rules) stays the same. After the switch every device attests one more time, so expect a short rise in attestations, and one `sub` change per device. The rest of the upgrade is the user's (`references/project-side.md`).

## Do not

- Do not use `sub` as a user or device identifier, or as a rate-limit key that should survive a reinstall.
- Do not log the token, the assertion, or the bound value. Log `tp.result`, `tp.reasons`, `tp.plat`, `tp.app`, and a request id.
- Do not accept `alg: none`, HS256, ES256 (after the switch), or keys from the token header. Only ES512 with keys from the JWKS.

---
title: Authorization Helpers
description: Low-level CEP-75 functions, constants and types in @contextvm/sdk for building, verifying and parsing transport key authorization events and -32044 errors.
---

# Authorization Helpers (CEP-75)

Low-level helpers for [CEP-75](/reference/ceps/cep-75) are exported from `@contextvm/sdk` and `@contextvm/sdk/core`.

Use `NostrServerTransport` and `NostrClientTransport` `authorization` options instead of these helpers unless you are building a custom transport, verifier or test harness. For the high-level transport API, see [Transport Key Authorization](/how-to/transport-key-authorization).

## Constants

| Export                                       | Value                          | Description                                                                         |
| -------------------------------------------- | ------------------------------ | ----------------------------------------------------------------------------------- |
| `TRANSPORT_AUTHORIZATION_KIND`               | `27519`                        | Event kind of a CEP-75 authorization event (a Nostr Web Token profile).             |
| `AUTHORIZATION_REQUIRED_ERROR_CODE`          | `-32044`                       | JSON-RPC error code for `Authorization Required`.                                   |
| `AUTHORIZATION_REQUIRED_ERROR_MESSAGE`       | `'Authorization Required'`     | Error message paired with `-32044`.                                                 |
| `DEFAULT_AUTHORIZATION_MAX_LIFETIME_SECONDS` | `86400`                        | Maximum accepted lifetime when a server advertises none.                            |
| `AUTHORIZATION_FRESHNESS_WINDOW_SECONDS`     | `600`                          | Default maximum age of `created_at` when presenting an authorization event.         |
| `AUTHORIZATION_CLOCK_SKEW_SECONDS`           | `60`                           | Allowed future clock skew for `created_at`.                                         |
| `AUTHORIZATION_EVENT_TAGS`                   | `['typ', 'aud', 'cnf', 'exp']` | Tag names permitted on a CEP-75 authorization event (no extension tags or `scope`). |
| `NOSTR_TAGS.AUTHORIZATION`                   | `'authorization'`              | Tag on kind `25910` requests carrying the serialized authorization event JSON.      |
| `NOSTR_TAGS.SUPPORT_AUTHORIZATION`           | `'support_authorization'`      | Discovery tag (`'required'` or `'optional'`).                                       |
| `NOSTR_TAGS.AUTHORIZATION_MAX_LIFETIME`      | `'authorization_max_lifetime'` | Discovery tag holding the server's maximum lifetime in seconds.                     |

## Types

- `AuthorizationSupport`: `'required' | 'optional'`.
- `AuthorizationRequiredReason`: `'missing' | 'invalid'`.
- `AuthorizationRequiredErrorData`: `{ reason: AuthorizationRequiredReason | (string & {}); max_lifetime?: number }`.

## `buildAuthorizationTemplate(params)`

Builds the unsigned `EventTemplate` presented to the user's identity signer. Always sets `tags` to `typ` (`cep-75`), `aud`, `cnf` and `exp`.

```typescript
interface AuthorizationTemplateParams {
  serverPubkey: string; // `aud` — server pubkey (hex)
  transportPubkey: string; // `cnf` — transport pubkey (hex)
  lifetimeSeconds: number; // `exp = created_at + floor(max(1, lifetimeSeconds))`
  content?: string; // human-readable description for the signer; defaults to ''
  now?: number; // `created_at`; defaults to current Unix time
}
```

## `verifyAuthorizationEvent(event, options)`

Verifies Server Verification rules 1–5 of CEP-75 (`id`/`sig`, kind `27519`, exact single `typ` `cep-75`, `aud`, `cnf`, `exp` bounds and lifetime cap, tag allowlist, `created_at` freshness). It does **not** check rule 6 (ended-binding list) or track transport-key bindings; `TransportAuthorizationGate` handles those on the server transport.

```typescript
interface VerifyAuthorizationOptions {
  serverPubkey: string; // expected `aud`
  transportPubkey: string; // expected `cnf` (carrier event's pubkey)
  maxLifetimeSeconds: number;
  now?: number; // defaults to current Unix time
  freshnessWindowSeconds?: number; // defaults to 600
}

type AuthorizationVerificationResult =
  | {
      ok: true;
      identity: string;
      exp: number;
      eventId: string;
      createdAt: number;
    }
  | { ok: false; error: string };
```

The signature is verified last, after cheap tag and timestamp checks.

## `parseAuthorizationTag(tags)` and `createAuthorizationTag(event)`

`parseAuthorizationTag` inspects the `authorization` tag on carrier event tags:

```typescript
type AuthorizationTagParseResult =
  | { kind: "absent" }
  | { kind: "present"; event: unknown } // JSON parsed, not yet verified
  | { kind: "invalid"; error: string }; // more than one tag, non-string value, or invalid JSON
```

`createAuthorizationTag(event: NostrEvent): string[]` serializes a signed event into a single `['authorization', json]` tag.

## `checkSignedAuthorization(signed, template, expectedIdentity?)`

Client-side check (Requesting Authorization step 4) that a signer's returned `NostrEvent` is safe to present: valid `id`/`sig`, `kind` `27519`, `signed.pubkey` matching `expectedIdentity` (when given), exact single `typ` `cep-75` and single `aud`, `cnf`, `exp` equal to the template, and the same total tag count as the template.

## `-32044` error helpers

- `createAuthorizationRequiredError(id: string | number, reason: AuthorizationRequiredReason, maxLifetimeSeconds?: number): JSONRPCErrorResponse` — builds the JSON-RPC error object (`data.reason` and optional `data.max_lifetime`).
- `getAuthorizationRequiredError(message: unknown): AuthorizationRequiredErrorData | undefined` — returns `data` when `message` is an error object with code `-32044`, else `undefined`. Missing or non-string `reason` normalizes to `'missing'`; `max_lifetime` is kept only when it is a positive number.

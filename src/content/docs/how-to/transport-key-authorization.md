---
title: "Transport Key Authorization"
description: "Require user identity on a ContextVM server and let a client authorize a throwaway transport key to act for the user without handing over the identity key."
---

# How-to: Transport Key Authorization

[CEP-75](/reference/ceps/cep-75) binds a session's **transport key** (the key that signs kind `25910` messages) to a **user identity key** for one server. The user approves with their identity signer; the transport key signs traffic afterwards, and the server injects `params._meta.authPubkey` for tools, middleware and access checks.

Use this when:

- A server needs to know _which user_ a request acts for, not just which key signed the envelope.
- A client is an app, agent or napplet that holds its own short-lived transport key rather than the user's identity key.

Stick with plain `allowedPublicKeys` / `isPubkeyAllowed` when clients already sign with their own user keys and you don't need delegation. Use [CEP-8 payments](/how-to/payments/getting-started) for billing rather than identity — on servers with both, CEP-75 authorization runs before payment requests.

## Prerequisite

`NostrClientTransport` and `NostrServerTransport` accept `authorization` from the `@contextvm/sdk` release that includes CEP-75 (`0.15.0` and later; use a version that implements `typ: cep-75` events).

## Configure the server

Set `authorization.mode` to `'required'` to demand a user identity on requests, or `'optional'` to accept authorizations without demanding them.

```typescript
import { NostrServerTransport, PrivateKeySigner } from "@contextvm/sdk";

const transport = new NostrServerTransport({
  signer: new PrivateKeySigner(process.env.SERVER_PRIVATE_KEY!),
  relayHandler: relayPool,
  serverInfo: { name: "Wallet API" },

  // List USER IDENTITY pubkeys here — not throwaway transport keys.
  allowedPublicKeys: [trustedUserIdentityPubkey],

  authorization: {
    mode: "required",
    // Optional limits:
    maxLifetimeSeconds: 86_400, // default 24h
    maxBindings: 10_000, // LRU cap; eviction acts like a restart
    rejectionReplyLimit: {
      perKeyPerMinute: 10, // default 10
      totalPerMinute: 600, // default 600
    },
  },
});
```

### How identity resolution works

1. Any client-supplied `authPubkey` is stripped from `params._meta` and top-level `_meta` on every inbound request and notification — even if `authorization` is not configured.
2. An `authorization` tag on a request is verified and bound before `allowedPublicKeys`, `isPubkeyAllowed` and `inboundMiddleware` run. An allowlisted identity therefore admits any transport key it has authorized.
3. A key with no binding but already recognized by `allowedPublicKeys` / `isPubkeyAllowed` is treated as a **direct identity**: existing clients that sign with the user's own key keep working without changing. Override this with `authorization.isDirectIdentity`.
4. In `required` mode, an unbound request without a recognized direct identity gets `-32044 Authorization Required` (`data.reason` is `missing` or `invalid`). Notifications from unbound keys are dropped unless they are lifecycle notifications (`notifications/initialized`, `notifications/cancelled`) or belong to a request already accepted under a binding.

### Read the identity in tools and middleware

`authPubkey` is injected into `params._meta.authPubkey` on authorized requests regardless of `injectClientPubkey` (which controls `clientPubkey`). `clientPubkey` remains the **transport key**; `authPubkey` is the **user identity** (or the direct-identity key).

```typescript
mcpServer.registerTool(
  "whoami",
  { description: "Caller identity" },
  async (extra) => {
    const userPubkey = (extra._meta?.authPubkey ??
      extra._meta?.clientPubkey) as string;
    return { content: [{ type: "text", text: userPubkey }] };
  },
);
```

You can also read `ctx.authPubkey` in `inboundMiddleware` or `transport.onmessageWithContext(message, ctx)` (`ctx` has `clientPubkey` and optional `authPubkey`).

> **Key rate limits and per-user quotas on `authPubkey` (falling back to `clientPubkey` when CEP-75 is off), not on `clientPubkey` alone.** With CEP-75, `clientPubkey` is a session transport key that a client can rotate freely.

### Leave public methods public on a `required` server

On `mode: 'required'`, `requiresAuthorization` gates the CEP-75 check and `excludedCapabilities` bypasses the allowlist check. They are independent. To allow public `tools/list` while requiring authorization on `tools/call` behind an identity allowlist, configure **both**:

```typescript
const transport = new NostrServerTransport({
  // ...
  allowedPublicKeys: [trustedUserIdentityPubkey],
  excludedCapabilities: [{ method: "tools/list" }],
  authorization: {
    mode: "required",
    requiresAuthorization: (msg) => msg.method !== "tools/list",
  },
});
```

### End a binding early

Bindings expire at `exp` or can be ended explicitly (for example on logout). Ending remembers the ended event IDs until expiry so an old token cannot restore the binding:

```typescript
transport.endAuthorizationBinding(transportPubkey); // ends one transport key's binding
transport.endAuthorizationForIdentity(identityPubkey); // ends all bindings for a user; returns transport keys
transport.getAuthorizedIdentity(transportPubkey); // current bound identity or undefined
```

Capacity eviction (`maxBindings`) acts like a restart rather than an explicit end and does not record ended-event IDs.

## Configure the client

Pass `authorization` to `NostrClientTransport` with the **user's identity signer** (`authorization.signer`), separate from the transport's own `signer` (the transport key that signs Nostr messages):

```typescript
import { Client } from "@modelcontextprotocol/sdk/client";
import {
  NostrClientTransport,
  PrivateKeySigner,
  EncryptionMode,
  type NostrSigner,
} from "@contextvm/sdk";

// Transport key: generate per app installation/session (or per user identity).
// Never reuse one transport key for two different user identities on one server.
const transportKeySigner = new PrivateKeySigner(transportPrivateKeyHex);

const transport = new NostrClientTransport({
  signer: transportKeySigner,
  relayHandler: relayPool,
  serverPubkey: serverPubkeyHex,
  encryptionMode: EncryptionMode.OPTIONAL, // keep encryption enabled for auth tags
  authorization: {
    // User identity signer: NIP-07 extension, NIP-46 bunker or napplet shell.
    signer: window.nostr as unknown as NostrSigner,
    lifetimeSeconds: 3600, // default 1h; capped by server's advertised max
    // proactive: true, // optional: present before first request instead of waiting for -32044
  },
});

const client = new Client({ name: "My App", version: "1.0.0" });
await client.connect(transport); // -32044 on initialize triggers the signer prompt
```

### Control prompting explicitly

By default the client authorizes reactively: on `-32044` it asks the identity signer once, presents the grant on an internal `ping`, and retries each waiting request once without the tag. Any response other than `-32044` on that presentation confirms the binding.

For an explicit "Sign in" button or retry flow, call `await transport.authorize()` on a reference to the `NostrClientTransport`:

```typescript
// After user clicks "Sign in":
const ok = await transport.authorize(); // resets decline latch / cooldowns, prompts if needed
```

| Method                                      | Returns                                 | Notes                                                                                                                                    |
| ------------------------------------------- | --------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| `await transport.authorize()`               | `Promise<boolean>`                      | Clears refusal/cooldown state and runs (or joins) an authorization round now. Throws if `authorization` is not configured.               |
| `transport.hasAuthorization()`              | `boolean`                               | `true` while the client holds an accepted, unexpired authorization. Server eviction/restart can invalidate this until the next `-32044`. |
| `transport.getServerAuthorizationSupport()` | `'required' \| 'optional' \| undefined` | Learned from server tags, including a first `-32044` rejection.                                                                          |

When the user **declines** signing, the client latches refusal and stops prompting until `transport.authorize()` is called. The failing request rejects with an `McpError` whose `code` is `-32044`. Transient signer failures pause prompting for 30 seconds before another automatic attempt.

For signers whose refusal errors don't match English words like "rejected" or "cancelled", pass `isDeclineError`:

```typescript
authorization: {
  signer: bunkerSigner,
  isDeclineError: (err) => (err as { code?: number })?.code === 4001, // example custom error code
}
```

> **Wrapper note:** `withClientPayments(transport)` wraps the transport in a plain object and does not forward `authorize()` / `hasAuthorization()`. Automatic `-32044` handling still works inside the underlying transport, but keep a reference to `transport` itself when you need those methods.
>
> **`NostrMCPProxy` note:** `NostrMCPProxy` builds `withClientPayments(new NostrClientTransport(options.nostrTransportOptions))` internally and keeps it private. `nostrTransportOptions.authorization` works for `proactive: true` and reactive `-32044` flows, but you cannot call `transport.authorize()` through the proxy — after a user decline, prompts stay paused until the proxy restarts. Construct `NostrClientTransport` yourself if you need an explicit sign-in button.

## Important rules and limits

- **One transport key, one identity.** A transport key is bound to at most one identity for the server's record lifetime (even across expiry or explicit end). To act for a different user, create a fresh `NostrClientTransport` with a new transport key. Do not reuse a single transport key across many users (for example in a shared proxy holding one transport key for all downstream users).
- **Only trust `authPubkey` from a CEP-75 transport.** CEP-75-enabled `NostrServerTransport` strips spoofed values even when authorization is off, but a gateway or proxy version without CEP-75 does not strip `_meta` fields. If traffic passes through other transports, verify that every hop strips `authPubkey` before trusting it for authorization.
- **Encryption required by default.** Clients refuse to attach the `authorization` tag when `EncryptionMode.DISABLED` is set unless `allowPlaintext: true`. Setting `allowPlaintext` publishes the link between the user's identity and the transport key to relays — only enable it with explicit user consent.
- **Fragmented requests and streams.** Bind through an ordinary request (such as `initialize`) before starting CEP-22 oversized or CEP-41 open-stream transfers. Clients that skip `initialize` (`isStateless: true`) establish a binding via `-32044` on a regular request or automatically before oversized transfers.

## See also

- [CEP-75: Transport Key Authorization](/reference/ceps/cep-75) — wire format, verification rules and security model.
- [Nostr Server Transport](/reference/ts-sdk/transports/nostr-server-transport) and [Nostr Client Transport](/reference/ts-sdk/transports/nostr-client-transport) — full option and method reference.
- [Core Authorization Helpers](/reference/ts-sdk/core/authorization) — low-level event and error helpers.

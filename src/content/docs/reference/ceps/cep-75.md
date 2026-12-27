---
title: CEP-75 Transport Key Authorization
description: Lets a ContextVM client ask the user to authorize its transport key to act on their behalf with one remote server, using a short-lived Nostr Web Token the server verifies once per session
---

# Transport Key Authorization

**Status:** Draft
**Author:** @hzrd149
**Type:** Standards Track

## Abstract

A user can authorize a client’s transport key to act for them with one ContextVM server. The user’s signer signs an **authorization event**, a [Nostr Web Token](https://github.com/Open-Ranking/nostr-web-tokens) (kind `27519`) that names the server (`aud`), transport key (`cnf`) and expiry (`exp`).

The client attaches the event to a kind `25910` request as an `authorization` tag. The server verifies the event, binds the transport key to the user and supplies `params._meta.authPubkey` to the MCP application. While the binding is valid, the client signs subsequent messages with the transport key alone.

Servers can advertise authorization through the `support_authorization` discovery tag. When a request needs a user identity and the key is unauthorized, the server returns `-32044 Authorization Required`.

## Motivation

ContextVM identifies a client by the pubkey that signs its kind `25910` messages ([CEP-16](/reference/ceps/informational/cep-16) exposes it as `_meta.clientPubkey`). Servers that need a user identity therefore expect that pubkey to be the user's own key. This does not scale:

- **Chatty clients:** every request, notification and response acknowledgement must go through the user's signer (NIP-07, NIP-46, a napplet shell). Remote signers add latency and prompts to each call.
- **Sandboxed clients:** napplets and web apps sign ContextVM traffic with a per-session or throwaway transport key. The user's key is only reachable through a restricted signing path, so `clientPubkey` is never the user.
- **No standard:** applications work around this with ad-hoc login tools that pass a signed proof as a tool argument. Each application invents its own event kind, tags, lifetime and token storage. Signers cannot show users what they are approving, clients cannot authorize generically, and the ad-hoc designs have repeated weaknesses: unbound bearer tokens, bindings that never expire, and proofs published in plaintext.

A single, recognizable authorization event lets signers present one clear consent prompt, and lets every SDK and gateway handle the result in the transport, next to encryption and payments.

## Specification

### Terms

- **User:** the person whose identity the client acts for.
- **Identity key:** the user's long-lived Nostr key, held by their signer. Applications authorize on this key.
- **Signer:** whatever holds the identity key and asks the user for approval (NIP-07 extension, NIP-46 bunker, napplet shell).
- **Transport key:** the key that signs the client's kind `25910` messages. It is the CEP-16 `clientPubkey`. It MAY be ephemeral.
- **Authorization event:** a kind `27519` event, signed by the identity key, that authorizes one transport key to act for the user with one server.
- **Binding:** the server's record that a transport key acts for an identity until a given time.

### Authorization Event

The authorization event is a Nostr Web Token (NWT) with additional required claims. It MUST follow NWT rules unless this CEP overrides them.

```json
{
  "kind": 27519,
  "pubkey": "<identity-pubkey>",
  "created_at": 1765300000,
  "content": "Allow this app to use Weather Server as you until 2025-12-10 17:06 UTC",
  "tags": [
    ["typ", "cep-75"],
    ["aud", "<server-pubkey>"],
    ["cnf", "<transport-pubkey>"],
    ["exp", "1765386400"]
  ],
  "id": "<event-id>",
  "sig": "<identity-key-signature>"
}
```

| Tag     | Requirement       | Meaning                                                                                                                                                                                                                                                                 |
| ------- | ----------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `typ`   | MUST, exactly one | Literal string `cep-75`. Explicitly identifies this CEP's profile of kind `27519` (as in RFC 8725 §3.11) so tokens from other NWT profiles are not accepted. NWT does not register `typ`; this CEP defines it.                                                          |
| `aud`   | MUST, exactly one | Hex pubkey of the server the user authorizes the transport key to use.                                                                                                                                                                                                  |
| `cnf`   | MUST, exactly one | Hex pubkey of the transport key that may act for the user. This is the JWT confirmation claim (RFC 7800). JWT carries a key object (`jwk`, `jkt`); in Nostr the pubkey is the key, so the value is the pubkey itself. NWT does not register `cnf`; this CEP defines it. |
| `exp`   | MUST, exactly one | Expiry of the authorization, as a Unix timestamp string.                                                                                                                                                                                                                |
| `scope` | Reserved          | Reserved for a scopes extension. See below.                                                                                                                                                                                                                             |

- `content` is the client's human-readable description, for the user, of what the authorization is for. It SHOULD include the server's name when the client knows it and the expiry. It is informational: servers do not interpret it.
- Clients SHOULD request the shortest lifetime that suits the session. Clients MUST NOT omit `exp`, even though NWT allows it.
- The issuance time is the event's `created_at`. This CEP does not use the NWT claims `iat`, `nbf`, `iss` and `sub`.
- Servers MUST reject an event that carries any tag other than `typ`, `aud`, `cnf`, `exp` and `scope`, unless a CEP the server implements defines it. A server that does not implement a scopes extension MUST reject an event with any `scope` tag. Both rules keep a restriction the server does not understand from silently becoming an unrestricted binding.

### Requesting Authorization from the User

The client obtains an authorization event before it needs to act for the user, either proactively or after a server asks for it (see [Server-Requested Authorization](#server-requested-authorization)).

1. Identify the server by its pubkey. The client SHOULD look up a display name for `content` in the server’s [CEP-6 announcement](/reference/ceps/cep-6), [CEP-23 profile](/reference/ceps/cep-23), or the `name` tag on its [first direct message](/reference/ceps/informational/cep-35). That message may be a [`-32044` rejection](#discovery).
2. Build an unsigned kind `27519` event with the server’s pubkey in `aud` and the transport pubkey in `cnf`. Set `created_at` when asking the signer. Limit `exp - created_at` to the advertised `authorization_max_lifetime`, or 86400 seconds by default.
3. Ask the user's signer to sign the template:
   - NIP-07: `window.nostr.signEvent(template)`.
   - NIP-46: a `sign_event` request. Clients SHOULD ask for the narrow permission `sign_event:27519` when connecting.
   - Sandboxed napplets whose only signing path is publishing (for example NAP-OUTBOX) MAY publish the template and use the signed event from the result. Kind `27519` is in the NIP-01 ephemeral range, so relays do not store it. However, publishing sends the identity, `aud` and `cnf` in plaintext to the relays, and to anyone subscribed to them, before the client can encrypt anything. Clients MUST NOT use a publishing signing path unless the user explicitly accepts that disclosure, the same as for plaintext `authorization` tags (see [Presenting the Authorization Event](#presenting-the-authorization-event)). Clients SHOULD prefer a signing path that does not publish.
4. The client MUST check that the returned event is signed by the expected identity, that its `typ` tag is `cep-75` and that its `aud`, `cnf` and `exp` tags are the ones it requested. Otherwise the client MUST discard it.
5. If the user declines, the client MUST NOT retry without further user action, and continues unauthorized or reports the failure.

A client SHOULD use the existing binding while it is valid and SHOULD renew shortly before `exp` if the session continues. Clients MUST obtain a separate authorization for each server and transport key pair.

#### Signer Guidance

_This subsection is non-normative._ Signers (NIP-07 extensions, NIP-46 bunkers, napplet shells) are not bound by ContextVM, but a signer that recognizes kind `27519` can present it as an authorization request rather than a generic signature, showing:

- the requesting application,
- the server's pubkey from `aud` (for example as an `npub`), since that is the only server identity the signature binds,
- the expiry from `exp`,
- the `content` text, the client's description of the authorization, marked as written by the client and not verified.

Approving one authorization event should not count as approving events for other `aud` values. Signers should also refuse events whose `created_at` is later than their own clock plus a small skew (see [Security Implications](#security-implications)).

### Presenting the Authorization Event

The client presents the authorization event by adding an `authorization` tag to a kind `25910` message signed by the transport key. The tag value is the authorization event serialized as JSON.

```json
{
  "kind": 25910,
  "pubkey": "<transport-pubkey>",
  "content": "{\"jsonrpc\":\"2.0\",\"id\":1,\"method\":\"initialize\",\"params\":{...}}",
  "tags": [
    ["p", "<server-pubkey>"],
    ["authorization", "{\"kind\":27519,\"pubkey\":\"<identity-pubkey>\",...}"]
  ],
  "id": "<request-event-id>",
  "sig": "<transport-key-signature>"
}
```

- Clients MAY present the authorization event on the first request of a session (normally `initialize`) without waiting for the server to ask. They SHOULD do so when the server advertises `["support_authorization", "required"]` (see [Discovery](#discovery)).
- After `-32044`, follow the [retry rules](#server-requested-authorization).
- Clients MUST NOT repeat the `authorization` tag after the server has accepted it, except to renew the binding for the same identity shortly before it expires.
- A transport key acts for at most one identity in its lifetime. To switch identity, the client MUST generate a fresh transport key and request a new authorization for it. Requests carry no binding identifier, so rebinding a key would let a delayed request signed under one account execute as another.
- Clients MUST attach the `authorization` tag only to JSON-RPC requests (messages with both `method` and `id`). Servers MUST ignore an `authorization` tag on notifications and responses: they MUST NOT create a binding from it and MUST NOT reply to it.
- A message MUST NOT carry more than one `authorization` tag. Servers MUST reject a request that carries more than one with `reason` `invalid`.
- The `authorization` tag links the identity key to the transport key. Clients MUST only send it inside [CEP-4](/reference/ceps/cep-4) encrypted messages unless the user explicitly accepts plaintext disclosure.

#### Notifications from Unauthorized Keys

JSON-RPC forbids error responses to notifications, so a server cannot ask for authorization in reply to one. A server that requires authorization:

- MUST NOT reply to a notification from an unauthorized transport key.
- SHOULD process lifecycle notifications that act for no user (`notifications/initialized`, and `notifications/cancelled` for a request it accepted).
- MUST process notifications that belong to a request it already accepted (for example [CEP-41](/reference/ceps/cep-41) stream frames or `notifications/progress`) under the binding that was valid when the request was accepted, even if that binding has since expired.
- MUST silently drop any other notification from a key with no valid binding.

### Server Verification

The server transport verifies the authorization event before dispatching the carrying message to the MCP server. The event is valid only if all of the following hold:

1. The `id` and `sig` verify, `kind` is `27519`, and there is exactly one `typ` tag with value `cep-75`.
2. There is exactly one `aud` tag, and it equals the server's own pubkey.
3. There is exactly one `cnf` tag, and it equals the `pubkey` of the kind `25910` event that carries the `authorization` tag.
4. There is exactly one `exp` tag. `exp` is later than `created_at` and later than the server's current time, and `exp` minus `created_at` does not exceed the server's maximum lifetime.
5. `created_at` is within the freshness window of the server's current time: no older than the window and no later than the current time plus 60 seconds of clock skew. Servers SHOULD use a window of about 10 minutes. The check applies at every presentation, so every renewal needs a freshly signed event.
6. The event `id` is not on the server's list of ended bindings (see [Ending a Session](#ending-a-session)).

Whether the user is allowed to use the server (allowlists, accounts, roles) is application-defined and is not part of verification.

#### Ordering with Transport Access Checks

Servers often apply access checks to the signing key in the transport, such as pubkey allowlists, before handling a message. With this CEP:

1. The server transport MUST verify an `authorization` tag, and create or renew the binding, before applying any transport-level access check to the message. A message carrying an `authorization` tag MUST NOT be dropped or rejected by a key-based check before the tag is verified.
2. Access checks MUST then evaluate the **effective identity**: the bound identity when the transport key has a valid binding, otherwise the transport key itself (which is a direct identity only under the rules in [Bindings](#bindings)).
3. An allowlist therefore lists user identities, not transport keys. A napplet with a throwaway transport key passes an allowlist once its binding names an allowlisted user.

If verification fails, the server MUST reject the carrying request before dispatch and MUST NOT create or change a binding. If the transport key already has a valid binding, that binding stays in place unchanged. The server SHOULD respond to the rejected request with a `-32044` error whose `reason` is `invalid`.

### Bindings

On successful verification the server creates a binding from the transport key to the identity pubkey, valid until the event's `exp` or an earlier server-chosen time.

- While a binding is valid, every message signed by that transport key acts for the user. Clients do not attach the `authorization` tag again.
- A newer valid authorization event for the same transport key and the same identity replaces the binding, extending it. Servers MUST reject an authorization event whose `pubkey` differs from the identity of the transport key's current binding, or of any earlier binding of that key the server still has on record, with `reason` `invalid`.
- When a binding expires, the server MUST treat the transport key as unauthorized.
- Servers MAY keep active bindings in memory and evict them to limit storage. After eviction or loss on restart, the server treats the key as unbound. On receiving `-32044`, the client obtains a freshly signed event under the [retry rules](#server-requested-authorization), even if the previous event has time left before `exp`.
- The client’s one-identity-per-transport-key rule still applies after eviction or restart. Servers that need to enforce it across either event MUST retain the transport key’s identity until the binding’s `exp` and persist that record across restarts.
- An unbound transport key is unauthorized by default. A server MAY instead treat an unbound transport key as a **direct identity**, acting for itself, but only when the server already recognizes that pubkey as an identity it serves (for example a key on its allowlist or a registered account). The server cannot tell a user's long-lived key from a fresh transport key by its messages alone, so recognition MUST come from server state, never from the key's behavior. This preserves existing clients that sign with the user's key on servers that know that user.

### Exposing the Identity to the MCP Server

For an authorized request, the server transport writes the user’s pubkey to `params._meta.authPubkey` alongside the [CEP-16](/reference/ceps/informational/cep-16) transport identity, `clientPubkey`. It creates `params` and `_meta` if needed.

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "tools/call",
  "params": {
    "name": "get_weather",
    "arguments": { "city": "Lisbon" },
    "_meta": {
      "clientPubkey": "<transport-pubkey>",
      "authPubkey": "<identity-pubkey>"
    }
  }
}
```

- On every inbound request and notification, the server transport MUST strip any client-supplied `authPubkey` from both `params._meta` and top-level `_meta` before injecting metadata or forwarding the message to the application. This rule applies even when the transport injects no identity.
- `authPubkey` is the identity of the binding, or the transport key itself when the server treats it as a direct identity.
- `authPubkey` is absent when the transport key is unauthorized, including unknown unbound keys.
- The server transport also injects `authPubkey` into notifications it processes from a bound transport key (for example `notifications/cancelled` or `notifications/progress`), using the binding the notification is processed under (see [Notifications from Unauthorized Keys](#notifications-from-unauthorized-keys)), so the application can attribute them.

### Server-Requested Authorization

A server that needs to act on a user's identity for a request from an unauthorized transport key MUST reject the request with JSON-RPC error code `-32044` and message `Authorization Required`.

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "error": {
    "code": -32044,
    "message": "Authorization Required",
    "data": {
      "reason": "missing",
      "max_lifetime": 86400
    }
  }
}
```

| Field          | Requirement | Meaning                                                                                                                                                                                                                 |
| -------------- | ----------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `reason`       | MUST        | `missing` (the transport key has no valid binding, including an expired one) or `invalid` (the presented event failed verification). Extensions MAY define further values; clients treat an unknown value as `missing`. |
| `max_lifetime` | MAY         | The longest lifetime, in seconds, that the server will accept.                                                                                                                                                          |

On receiving `-32044`, a client that can ask the user for authorization:

1. Requests a new authorization event from the user as described in [Requesting Authorization from the User](#requesting-authorization-from-the-user), with `exp` minus `created_at` no greater than `max_lifetime`. A client MUST obtain a new event rather than resend an older one, so that it passes the freshness check.
2. Presents the event on the retry, or on a separate request when coalescing retries as described below.

Clients MUST retry each logical request with fresh authorization at most once. If the retry returns `-32044`, the client MUST pass the error to its caller without prompting again. If signer approval took longer than the freshness window, the client SHOULD report the failure and SHOULD NOT present the event.

Clients SHOULD coalesce concurrent `-32044` responses for the same server and transport key into one signer prompt. When the session permits it, the client SHOULD send the `authorization` tag on a cheap request such as `ping` so a slow operation does not delay the queue. Otherwise it retries one waiting request with the tag. Any response other than `-32044` confirms the binding. The client then retries each remaining request once without the tag. If the carrying request fails with `-32044` or a transport error, the client returns the error to the waiting callers without prompting again.

Servers MUST use `-32044` only when the transport key has no valid authorization, or when the request carried an `authorization` tag that failed verification (see [Server Verification](#server-verification)). A request from an authorized user who is not permitted by the application's own rules (roles, accounts, ownership) to perform the operation is an application error and MUST NOT use `-32044`.

Servers MAY return `-32044` for any request, including `initialize` and `tools/list`, when the whole server requires authorization. A `-32044` response to `initialize` MUST NOT create a session: the server keeps no session state for the transport key, and the client starts the session again with its retry.

### Discovery

Servers that support this CEP advertise it with a `support_authorization` tag in [CEP-6](/reference/ceps/cep-6) public announcements and on the first direct server-to-client message of a session, following the same rules as `support_encryption`.

A `-32044` rejection is often the first direct server-to-client message of a session. It MUST then carry the server's discovery baseline: the CEP-6 `name` tag when the server has a name, `support_authorization`, and `authorization_max_lifetime` when the server sets one. An unannounced server has no other way to tell the client what to show the user in the consent prompt.

```json
{
  "tags": [
    ["name", "Weather Server"],
    ["support_authorization", "required"],
    ["authorization_max_lifetime", "86400"]
  ]
}
```

| Tag                                           | Meaning                                                                                                 |
| --------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `["support_authorization", "required"]`       | Some or all capabilities need an authorized transport key.                                              |
| `["support_authorization", "optional"]`       | The server accepts authorization and may change behavior for authorized users.                          |
| `["authorization_max_lifetime", "<seconds>"]` | The longest lifetime the server will accept. Without this tag, the maximum is 86400 seconds (24 hours). |

Clients MUST still handle `-32044` from servers that advertise nothing, as tags are hints and not authoritative ([CEP-35](/reference/ceps/informational/cep-35)).

### Interactions with Other CEPs

#### Oversized transfers and streams

[CEP-22](/reference/ceps/cep-22) and [CEP-41](/reference/ceps/cep-41) carry frames in `notifications/progress`, which cannot carry authorization. Before starting a fragmented request or stream on the user’s behalf, the client MUST establish a binding with an ordinary request such as `initialize`.

If the operation requires authorization and the key has no valid binding at the `start` frame, the server MUST NOT accept, reassemble or dispatch the operation. It [drops the frames](#notifications-from-unauthorized-keys). For an accepted operation, the server processes all frames under the binding in effect at the start.

#### Payments

When an invocation requires both authorization and [CEP-8 payment](/reference/ceps/cep-8), the server MUST check authorization before pricing the invocation, issuing an invoice or returning a payment error. If authorization is missing or invalid, the server MUST return `-32044`.

Invoices, receipts and paid authorizations use the transport pubkey and invocation for correlation. Compute the CEP-8 invocation identity from the request as sent, before injecting `authPubkey`. The application uses `authPubkey` to decide whom to bill or credit.

If a binding expires after the server accepts a request but before settlement, the server MUST NOT invalidate the payment or issue a second invoice. Renewing the binding preserves the paid authorization, so the client can retrieve the result without paying again.

### Ending a Session

Bindings end at `exp`. To end a session early, the client discards the transport key.

Discarding a transport key does not revoke a leaked copy. Kind `27519` is ephemeral, so a NIP-09 deletion cannot revoke the grant. Short lifetimes limit exposure.

A server that explicitly terminates a binding before `exp` (for example on logout or when an operator removes a user) MUST remember the `id` of the authorization event that created it until that event's `exp`, and MUST reject the event if it is presented again. Capacity eviction alone does not require an ended-event record. Evicting active bindings MUST preserve any existing records of explicitly terminated events until their expiry.

## Security Implications

- **Holder-of-key:** an authorization event is useless without the transport key, because the server only accepts it on a message signed by the key named in `cnf`. A leaked event cannot be replayed from another key, unlike a bearer token.
- **Cross-server replay:** `aud` restricts the event to one server. A malicious server cannot reuse an event it received to impersonate the user elsewhere.
- **Transport-key compromise:** whoever holds the transport key acts as the user until the binding expires. Clients SHOULD keep lifetimes short and SHOULD store transport keys no less carefully than session tokens.
- **Privacy:** the `authorization` tag reveals which identity controls which transport key. Sending it unencrypted publishes that link. CEP-4 encryption, and CEP-19 ephemeral gift wraps where available, avoid this.
- **Consent:** the user's approval is the only control over which applications act for them. Signers should show the server, expiry and `content`. Blanket auto-approval of kind `27519` lets every application that can reach the signer act as the user on any server.
- **Misleading `content`:** `content` is written by the client and may misdescribe the server. Signers should derive what they display from `aud` and `exp` rather than trust `content` alone.
- **Metadata spoofing:** clients can supply their own `authPubkey`. The transport MUST [strip that field](#exposing-the-identity-to-the-mcp-server) even when it has no identity to inject.
- **Freshness and pre-signing:** omitting a server challenge saves a round trip. The freshness check bounds the age of the signed `created_at` value, but the signer chooses that value. A signer could sign a future-dated event today that passes verification later. Signers should reject timestamps ahead of their clock by more than a small skew. Older timestamps shorten the usable lifetime. Servers reject stale events as `invalid` and reject expired events at every presentation.

## Backward Compatibility

- Servers that do not implement it ignore the `authorization` tag and keep treating the transport key as the identity.
- Clients that do not implement it keep working against servers that do not require authorization. Against servers that do, they receive `-32044` instead of an application-specific error.
- Clients that sign with the user's key keep working on servers that recognize that key as a direct identity (see [Bindings](#bindings)). Servers that require authorization and do not recognize the key return `-32044`.
- Applications MUST trust `params._meta.authPubkey` as a user identity only when the message arrives through a trusted transport that implements this CEP. On other paths, the field may come from the client, so applications that require a user identity must use their existing authentication mechanism.

## Reference Implementation

None yet.

## Dependencies

- [CEP-4: Encryption Support](/reference/ceps/cep-4): carries the `authorization` tag privately.
- [CEP-6: Public Server Announcements](/reference/ceps/cep-6): announces the `support_authorization` and `authorization_max_lifetime` discovery tags and gives the server name shown to the user.
- [CEP-8: Capability Pricing and Payment Flow](/reference/ceps/cep-8): interaction defined in [Interactions with Other CEPs](#interactions-with-other-ceps).
- [CEP-16: Client Public Key Injection](/reference/ceps/informational/cep-16): `_meta.authPubkey` extends its injection mechanism.
- [CEP-19: Ephemeral Gift Wraps](/reference/ceps/cep-19): optional, reduces relay persistence of encrypted messages.
- [CEP-22: Oversized Payload Transfer](/reference/ceps/cep-22) and [CEP-41: Open-Ended Streams](/reference/ceps/cep-41): authorization must precede fragmented requests and streams.
- [CEP-23: Server Profile Metadata and Social Communications](/reference/ceps/cep-23): optional source of the server's display name.
- [CEP-35: Stateless Session Discovery and Capability Learning](/reference/ceps/informational/cep-35): first-message discovery, including on `-32044` rejections.
- [Nostr Web Tokens](https://github.com/Open-Ranking/nostr-web-tokens) (external draft): defines kind `27519` and its claims.

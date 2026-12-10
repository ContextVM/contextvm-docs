---
title: CEP-75 Transport Key Authorization
description: Lets a ContextVM client ask the user to authorize its transport key to act on their behalf with one remote server, using a short-lived Nostr Web Token the server verifies once per session
---

# Transport Key Authorization

**Status:** Draft
**Author:** @hzrd149
**Type:** Standards Track

## Abstract

This CEP lets a ContextVM client ask the user to authorize the client's transport key to act on the user's behalf with one remote server.

The client builds an **authorization event**, a [Nostr Web Token](https://github.com/Open-Ranking/nostr-web-tokens) (kind `27519`) that names the server in `aud`, the transport key in `cnf` and an expiry in `exp`. The client asks the user's signer to sign it. The user sees which server, which key and for how long, and approves or declines once.

The client attaches the signed event to a kind `25910` message as an `auth` tag. The server verifies it, treats the transport key as the user until the event expires, and exposes the user's pubkey to the MCP server as `_meta.authPubkey`. All later messages are signed only by the transport key, so the user's signer is not involved again until the authorization expires. The user can limit the authorization to specific tools, prompts and resources with `scope` claims, and the server then exposes only those capabilities to the client.

A server that needs the user's identity tells the client with a new JSON-RPC error, `-32044 Authorization Required`, and can advertise its requirements with an `auth` discovery tag.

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
| `aud`   | MUST, exactly one | Hex pubkey of the server the user authorizes the transport key to use.                                                                                                                                                                                                  |
| `cnf`   | MUST, exactly one | Hex pubkey of the transport key that may act for the user. This is the JWT confirmation claim (RFC 7800). JWT carries a key object (`jwk`, `jkt`); in Nostr the pubkey is the key, so the value is the pubkey itself. NWT does not register `cnf`; this CEP defines it. |
| `exp`   | MUST, exactly one | Expiry of the authorization, as a Unix timestamp string.                                                                                                                                                                                                                |
| `iat`   | MAY, at most one  | Issued-at time. If present, verifiers use it instead of `created_at`.                                                                                                                                                                                                   |
| `nbf`   | MAY, at most one  | Not-before time.                                                                                                                                                                                                                                                        |
| `scope` | MAY, any number   | One granted capability each. Without any `scope` tag the authorization is unrestricted. See [Scopes](#scopes).                                                                                                                                                          |

- `content` SHOULD be a human-readable statement of what the user authorizes, including the server's name when the client knows it and the expiry.
- Clients SHOULD request the shortest lifetime that suits the session. Clients MUST NOT omit `exp`, even though NWT allows it.
- `iss` and `sub` MAY each appear at most once and, if present, MUST equal the event `pubkey`.
- `alt` (NIP-31) MAY be included as a plain-text fallback description.
- Servers MUST reject an event that carries any tag other than `aud`, `cnf`, `exp`, `iat`, `nbf`, `iss`, `sub`, `alt` and `scope`, unless a CEP the server implements defines it. Servers that do not enforce [Scopes](#scopes) MUST reject an event with any `scope` tag. Both rules keep a restriction the server does not understand from silently becoming an unrestricted binding.

### Requesting Authorization from the User

The client obtains an authorization event before it needs to act for the user, either proactively or after a server asks for it (see [Server-Requested Authorization](#server-requested-authorization)).

1. The client determines the server's pubkey. It SHOULD also resolve a display name for the server from its [CEP-6](/reference/ceps/cep-6) announcement or [CEP-23](/reference/ceps/cep-23) profile, for use in `content`.
2. The client builds an unsigned kind `27519` template with `aud` set to the server, `cnf` set to its own transport key, `created_at` set to the current time at the moment it asks the signer, and `exp` set so that `exp` minus `created_at` does not exceed the server's `auth_max_lifetime` when known, and one `scope` tag per capability it wants, if it wants a scoped authorization.
3. The client asks the user's signer to sign the template:
   - NIP-07: `window.nostr.signEvent(template)`.
   - NIP-46: a `sign_event` request. Clients SHOULD ask for the narrow permission `sign_event:27519` when connecting.
   - Sandboxed napplets whose only signing path is publishing (for example NAP-OUTBOX) MAY publish the template and use the signed event from the result. Kind `27519` is in the NIP-01 ephemeral range, so relays do not store it. However, publishing sends the identity, `aud` and `cnf` in plaintext to the relays, and to anyone subscribed to them, before the client can encrypt anything. Clients MUST NOT use a publishing signing path unless the user explicitly accepts that disclosure, the same as for plaintext `auth` tags (see [Presenting the Authorization Event](#presenting-the-authorization-event)). Clients SHOULD prefer a signing path that does not publish.
4. The client MUST check that the returned event is signed by the expected identity, that its `aud`, `cnf` and `exp` tags are the ones it requested, and that its `scope` tags are a non-empty subset of the requested scopes (or absent if it requested none). Otherwise the client MUST discard it. In particular, a returned event with no `scope` tags when scopes were requested is unrestricted and MUST be discarded.
5. If the user declines, the client MUST NOT retry without further user action, and continues unauthorized or reports the failure.

A client SHOULD reuse an authorization event for as long as its binding is valid, and SHOULD request a new one shortly before `exp` if the session continues. A client MUST request a new authorization for each server and for each transport key; an event for one never authorizes another.

#### Signer Behavior

Signers that recognize kind `27519` SHOULD present it as an authorization request rather than a generic signature, showing:

- the requesting application,
- the server named in `aud` (by name when the signer can resolve it, and by pubkey),
- the expiry from `exp`,
- the requested scopes, described as in [Scopes](#scopes),
- the `content` text.

Signers MAY let the user remove requested scopes before signing, but MUST NOT add scopes and MUST NOT remove the last one; a user who grants nothing declines instead. Signers MUST NOT treat approval of one authorization event as approval for other `aud` values. Signers MAY offer to remember approval for the same application and server, with lifetimes capped by the user. A remembered approval covers a later request only if that request's scopes are a subset of the scopes the user approved and its lifetime is within the approved cap. A request with no `scope` tags is unrestricted and exceeds any scoped approval. Any request that exceeds the remembered grant MUST be shown to the user for fresh consent.

### Presenting the Authorization Event

The client presents the authorization event by adding an `auth` tag to a kind `25910` message signed by the transport key. The tag value is the authorization event serialized as JSON.

```json
{
  "kind": 25910,
  "pubkey": "<transport-pubkey>",
  "content": "{\"jsonrpc\":\"2.0\",\"id\":1,\"method\":\"initialize\",\"params\":{...}}",
  "tags": [
    ["p", "<server-pubkey>"],
    ["auth", "{\"kind\":27519,\"pubkey\":\"<identity-pubkey>\",...}"]
  ],
  "id": "<request-event-id>",
  "sig": "<transport-key-signature>"
}
```

- Clients MAY present the authorization event on the first request of a session (normally `initialize`) without waiting for the server to ask. They SHOULD do so when the server advertises `["auth", "required"]` (see [Discovery](#discovery)).
- Clients present it on the retry after a `-32044` error.
- Clients MUST NOT repeat the `auth` tag after the server has accepted it, except to renew the binding for the same identity: shortly before it expires, or to change its scopes (see [Changing Scopes](#changing-scopes)).
- A transport key acts for at most one identity in its lifetime. To switch identity, the client MUST generate a fresh transport key and request a new authorization for it. Requests carry no binding identifier, so rebinding a key would let a delayed request signed under one account execute as another.
- Clients MUST attach the `auth` tag only to JSON-RPC requests (messages with both `method` and `id`). Servers MUST ignore an `auth` tag on notifications and responses: they MUST NOT create a binding from it and MUST NOT reply to it.

#### Notifications from Unauthorized Keys

JSON-RPC forbids error responses to notifications, so a server cannot ask for authorization in reply to one. A server that requires authorization:

- MUST NOT reply to a notification from an unauthorized transport key.
- SHOULD process lifecycle notifications that act for no user (`notifications/initialized`, and `notifications/cancelled` for a request it accepted).
- MUST process notifications that belong to a request it already accepted (for example [CEP-41](/reference/ceps/cep-41) stream frames or `notifications/progress`) under the binding that was valid when the request was accepted, even if that binding has since expired.
- MUST silently drop any other notification from a key with no valid binding.
- A message MUST NOT carry more than one `auth` tag.
- The `auth` tag links the identity key to the transport key. Clients MUST only send it inside [CEP-4](/reference/ceps/cep-4) encrypted messages unless the user explicitly accepts plaintext disclosure.

### Server Verification

The server transport verifies the authorization event before dispatching the carrying message to the MCP server. The event is valid only if all of the following hold:

1. The `id` and `sig` verify, and `kind` is `27519`. Each single-valued claim (`cnf`, `exp`, `iat`, `nbf`, `iss`, `sub`) appears at most once; an event with a duplicate is invalid, rather than the parser picking one copy.
2. There is exactly one `aud` tag, and it equals the server's own pubkey.
3. There is exactly one `cnf` tag, and it equals the `pubkey` of the kind `25910` event that carries the `auth` tag.
4. Let the issuance time be `iat`, or `created_at` if `iat` is absent. The issuance time is no later than the server's current time plus the allowed clock skew. Servers SHOULD allow 60 seconds of skew.
5. `exp` is present exactly once, later than the issuance time and later than the server's current time. `nbf`, if present, is not later than the server's current time plus the skew.
6. `exp` minus the issuance time does not exceed the server's maximum lifetime.
7. The issuance time is no older than the server's freshness window. Servers SHOULD use a window of about 10 minutes, measured when the event is first presented.
8. The event `id` is not on the server's list of ended bindings (see [Ending a Session](#ending-a-session)).

Whether the user is allowed to use the server (allowlists, accounts, roles) is application-defined and is not part of verification.

#### Ordering with Transport Access Checks

Servers often apply access checks to the signing key in the transport, such as pubkey allowlists, before handling a message. With this CEP:

1. The server transport MUST verify an `auth` tag, and create or renew the binding, before applying any transport-level access check to the message. A message carrying an `auth` tag MUST NOT be dropped or rejected by a key-based check before the tag is verified.
2. Access checks MUST then evaluate the **effective identity**: the bound identity when the transport key has a valid binding, otherwise the transport key itself (which is a direct identity only under the rules in [Bindings](#bindings)).
3. An allowlist therefore lists user identities, not transport keys. A napplet with a throwaway transport key passes an allowlist once its binding names an allowlisted user.

If verification fails, the server MUST reject the carrying request before dispatch and MUST NOT create or change a binding. If the transport key already has a valid binding, that binding stays in place unchanged. The server SHOULD respond to the rejected request with a `-32044` error whose `reason` is `invalid`, or `stale` if only the freshness check failed.

### Bindings

On successful verification the server creates a binding from the transport key to the identity pubkey, valid until the event's `exp` or an earlier server-chosen time.

- While a binding is valid, every message signed by that transport key acts for the user. Clients do not attach the `auth` tag again.
- A newer valid authorization event for the same transport key and the same identity replaces the binding, extending it. Servers MUST reject an authorization event whose `pubkey` differs from the identity of the transport key's current binding, or of any earlier binding of that key the server still has on record, with `reason` `invalid`.
- When a binding expires, the server MUST treat the transport key as unauthorized.
- Servers MAY keep bindings in memory only. A client that receives `-32044` after a server restart requests a new authorization.
- An unbound transport key is unauthorized by default. A server MAY instead treat an unbound transport key as a **direct identity**, acting for itself, but only when the server already recognizes that pubkey as an identity it serves (for example a key on its allowlist or a registered account). The server cannot tell a user's long-lived key from a fresh transport key by its messages alone, so recognition MUST come from server state, never from the key's behavior. This preserves existing clients that sign with the user's key on servers that know that user.

### Exposing the Identity to the MCP Server

When a request comes from an authorized transport key, the server transport injects the user's pubkey as `authPubkey` in the request's `params._meta` object, which is where MCP defines request metadata. If the request has no `params` (for example `tools/list`), the server transport creates `params` with a `_meta` object. This extends [CEP-16](/reference/ceps/informational/cep-16) `clientPubkey` injection, which current SDKs also place in `params._meta`:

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

- `authPubkey` is the identity of the binding, or the transport key itself when the server treats it as a direct identity.
- `authPubkey` is absent when the transport key is unauthorized, including unknown unbound keys.
- The server transport MUST remove any client-supplied `authPubkey` from both `params._meta` and a top-level `_meta` object before injecting its own value, so a client cannot plant a value in either location.

### Scopes

Scopes let the user grant a transport key only part of what they could do on a server. Support is optional for servers and is advertised with `auth_scopes` (see [Discovery](#discovery)). Clients SHOULD request scopes only from servers that advertise it.

An authorization event with no `scope` tags creates an **unrestricted** binding. An event with one or more creates a **scoped** binding: every request not granted by a scope is denied.

#### Scope Values

A scope is `<method>` or `<method>:<name>`. The method ends at the first `:`; the rest, which may contain further `:` characters, is the name.

| Scope                          | Grants                                                                                                                                                           |
| ------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `tools/call`                   | Every tool.                                                                                                                                                      |
| `tools/call:<name>`            | The tool `<name>`.                                                                                                                                               |
| `prompts/get`                  | Every prompt, and `completion/complete` for them.                                                                                                                |
| `prompts/get:<name>`           | The prompt `<name>`, and `completion/complete` for it.                                                                                                           |
| `resources/read`               | Every resource, and `resources/subscribe` for them.                                                                                                              |
| `resources/read:<uri>`         | Exactly the resource `<uri>`, and `resources/subscribe` for it.                                                                                                  |
| `resources/read:<uri-prefix>*` | Resources whose URI starts with `<uri-prefix>`, and `resources/subscribe` for them. A trailing `*` marks a prefix grant; without it, the URI must match exactly. |
| `<namespace>:<name>`           | An application-defined scope the server advertises with `auth_scope` (for example `app:admin`). It grants no MCP method by itself; the application checks it.    |

Under a scoped binding, `initialize`, `ping`, the list methods (`tools/list`, `prompts/list`, `resources/list`, `resources/templates/list`) and `resources/unsubscribe` for the client's own existing subscriptions are always allowed. Every other request method is denied unless a scope grants it. A server that enforces scopes MUST ignore scope values it does not recognize: an unrecognized scope grants nothing, so ignoring it only narrows the binding.

#### Advertising Scopes

Every listed tool, prompt and resource implies its MCP scope, so `*/list` results and [CEP-6](/reference/ceps/cep-6) announcements already advertise MCP scopes. Servers advertise application-defined scopes, which no list reveals, with `auth_scope` tags (see [Discovery](#discovery)). Servers SHOULD NOT repeat MCP scopes in `auth_scope` when the client can enumerate capabilities.

The exception is a server that rejects `initialize` or the list methods with `-32044` when the client cannot read its capabilities from a public announcement. The client then has no list to read, so the server MUST attach `auth_scope` tags to that rejection for the MCP scopes it will grant, such as `tools/call:create_task`. Each entry is a choice the client may request on its own. These tags only bootstrap a first grant; once authorized, the client reads names from the lists. Because the reply is encrypted, a private server can disclose its scope names to the client without publishing them to relays. A server that keeps even its scope names hidden needs an out-of-band bootstrap, such as an invitation that carries the scope.

Signers SHOULD describe scopes using the server's announcements (kinds `11317` tools, `11318` resources, `11320` prompts) and `auth_scope` tags, resolved from `aud`, rather than client-supplied text. Clients that relay `auth_scope` descriptions from a direct reply MUST present them as the server's text.

#### Enforcement

- The server transport MUST check every request from a scoped binding against its scopes before dispatch, and reject a request that is not granted with `-32044` and `reason` `insufficient_scope` (see [Server-Requested Authorization](#server-requested-authorization)).
- Scopes also govern ongoing deliveries. When a binding expires, or a renewal no longer covers a subscribed resource, the server MUST end that subscription and stop sending `notifications/resources/updated` for it. The transport key MUST NOT keep learning about a resource after the user's grant for it ends.
- The server transport SHOULD filter `tools/list`, `prompts/list` and `resources/list` results down to the granted capabilities, so clients and agents only see what they can call. Filtering is presentation only. Enforcement MUST NOT depend on it, because clients can cache lists or guess names.
- The server transport injects the granted scopes as `authScopes` (an array of strings) next to `authPubkey` in `params._meta`, so the application can check application-defined scopes. `authScopes` is absent for unrestricted bindings. Client-supplied `authScopes` MUST be removed as for `authPubkey`.
- Clients discover capabilities hidden by filtering from `auth_scope` tags, the server's CEP-6 announcements, or lists fetched before authorization.

#### Changing Scopes

To gain more scopes, the client requests a new authorization event with the union of its current and needed scopes (removing scopes the same way narrows the binding), and presents it as a renewal (same identity, same transport key), which replaces the binding. When the granted set changes, a server that declared `listChanged` for a capability SHOULD send the matching `notifications/tools/list_changed`, `notifications/prompts/list_changed` or `notifications/resources/list_changed`. Clients that cache lists, including stateless clients ([CEP-35](/reference/ceps/informational/cep-35)), MUST treat cached lists as hints and expect `insufficient_scope`.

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

| Field          | Requirement                    | Meaning                                                                                                                                                                                                                                                                                                                                                                                                                |
| -------------- | ------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `reason`       | MUST                           | One of `missing` (no binding), `expired` (binding expired), `invalid` (the presented event failed verification), `stale` (the event was signed outside the freshness window), `insufficient_scope` (the binding is valid but no scope grants the request).                                                                                                                                                             |
| `max_lifetime` | MAY                            | The longest lifetime, in seconds, that the server will accept.                                                                                                                                                                                                                                                                                                                                                         |
| `scope`        | MUST with `insufficient_scope` | Array of the narrowest scopes that together grant the request, for example `["tools/call:delete_file"]`. Entries are cumulative requirements, not alternatives, and are not a catalog of requestable scopes (see [Advertising Scopes](#advertising-scopes)). Servers MUST name the least-privileged sufficient scope: the named tool or prompt, or the exact resource URI, never a broader grant such as `tools/call`. |

On receiving `-32044`, a client that can ask the user for authorization:

1. Requests a new authorization event from the user as described in [Requesting Authorization from the User](#requesting-authorization-from-the-user), with `exp` minus `created_at` no greater than `max_lifetime`. For `insufficient_scope`, it requests its current scopes plus exactly those in `data.scope`, and no broader scope unless the user chooses one (see [Changing Scopes](#changing-scopes)). A client MUST obtain a new event rather than resend an older one, so that it passes the freshness check.
2. Retries the original request with the `auth` tag attached.

Clients MUST count retries against the original logical request, not against each response: a request is retried with a new authorization at most once. If the retry also receives `-32044`, the client MUST return the error to its caller without prompting the signer again. This prevents signing loops. One exception: if the retry fails with `reason` `stale` (for example because the user took longer to approve than the freshness window), the client MAY request one more signature for the same logical request.

Clients SHOULD coalesce concurrent `-32044` responses from the same server into a single signer prompt. The client retries one waiting request with the `auth` tag and, once it succeeds, retries the others without the tag under the new binding.

Servers MUST use `-32044` only when the transport key has no valid authorization, when the request carried an `auth` tag that failed verification (see [Server Verification](#server-verification)), or when a scoped binding does not grant the request. A request from an authorized user who is not permitted by the application's own rules (roles, accounts, ownership) to perform the operation is an application error and MUST NOT use `-32044`.

Servers MAY return `-32044` for any request, including `initialize` and `tools/list`, when the whole server requires authorization. A server that enforces scopes and rejects these requests MUST include `auth_scope` tags on the rejection, as described in [Advertising Scopes](#advertising-scopes):

```json
{
  "tags": [
    ["auth", "required"],
    ["auth_scopes"],
    ["auth_scope", "tools/call:create_task", "Create a task"],
    ["auth_scope", "tools/call:list_tasks", "List your tasks"]
  ]
}
```

### Discovery

Servers that support this CEP advertise it with an `auth` tag in [CEP-6](/reference/ceps/cep-6) public announcements and on the first direct server-to-client message of a session, following the same rules as `support_encryption`.

```json
{
  "tags": [
    ["auth", "required"],
    ["auth_max_lifetime", "86400"],
    ["auth_scopes"],
    ["auth_scope", "app:admin", "Manage users and server settings"]
  ]
}
```

| Tag                                          | Meaning                                                                                                                                                                                            |
| -------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `["auth", "required"]`                       | Some or all capabilities need an authorized transport key.                                                                                                                                         |
| `["auth", "optional"]`                       | The server accepts authorization and may change behavior for authorized users.                                                                                                                     |
| `["auth_max_lifetime", "<seconds>"]`         | The longest lifetime the server will accept.                                                                                                                                                       |
| `["auth_scopes"]`                            | The server enforces [Scopes](#scopes).                                                                                                                                                             |
| `["auth_scope", "<scope>", "<description>"]` | An application-defined scope, or an MCP scope the client cannot enumerate (see [Advertising Scopes](#advertising-scopes)), with a human-readable description for signers. Repeated once per scope. |

Clients MUST still handle `-32044` from servers that advertise nothing, as tags are hints and not authoritative ([CEP-35](/reference/ceps/informational/cep-35)).

### Ending a Session

Bindings end at `exp`. To end a session early, the client discards the transport key. There is no revocation event. Users who need immediate revocation SHOULD use short lifetimes.

A server that ends a binding before `exp` (for example on logout, or when an operator removes a user) MUST remember the `id` of the authorization event that created it until that event's `exp`, and MUST reject the event if it is presented again. Otherwise the same transport key could restore the binding by resending the event.

## Security Implications

- **Holder-of-key:** an authorization event is useless without the transport key, because the server only accepts it on a message signed by the key named in `cnf`. A leaked event cannot be replayed from another key, unlike a bearer token.
- **Cross-server replay:** `aud` restricts the event to one server. A malicious server cannot reuse an event it received to impersonate the user elsewhere.
- **Transport-key compromise:** whoever holds the transport key acts as the user until the binding expires. Clients SHOULD keep lifetimes short and SHOULD store transport keys no less carefully than session tokens.
- **Privacy:** the `auth` tag reveals which identity controls which transport key. Sending it unencrypted publishes that link. CEP-4 encryption, and CEP-19 ephemeral gift wraps where available, avoid this.
- **Consent:** the user's approval is the only control over which applications act for them. Signers SHOULD show the server, expiry and `content`. Blanket auto-approval of kind `27519` lets every application that can reach the signer act as the user on any server.
- **Misleading `content`:** `content` is written by the client and may misdescribe the server. Signers SHOULD derive what they display from `aud` and `exp` rather than trust `content` alone.
- **`_meta` spoofing:** the server transport MUST overwrite client-supplied `authPubkey` and `authScopes`, or MCP servers would trust a client's own claim.
- **Scope stripping:** removing every `scope` tag turns a scoped authorization into an unrestricted one. Clients MUST discard such events and signers MUST NOT produce them from a scoped request.
- **Scopes are not argument limits:** a scope grants a capability by name with any arguments. Names are chosen by the server and can be reassigned; a scope means "this name on this server", not a guarantee about behavior. Scopes limit what a transport key can do; they do not make an untrusted server safe.
- **No challenge:** this CEP relies on `cnf`, `aud`, `exp` and the freshness window instead of a server challenge. A challenge would prove that a signature was produced after the challenge was issued, which the clock checks cannot. This CEP accepts that gap (see Pre-signed events) to avoid a round trip on every new session. Unlike the bearer proofs it replaces, the event cannot be presented by any key other than the one in `cnf`.
- **Pre-signed events:** the clock checks only bound the event's _claimed_ issuance time, which the signer chooses. They limit the claimed age of an event at first presentation and its total claimed lifetime. They cannot establish when the signature was actually produced: a signer can sign an event with a future `created_at` and hand it out early, and it becomes presentable once that time falls within the skew. Signers SHOULD refuse to sign kind `27519` events whose `created_at` or `iat` is later than their own current time plus a small skew, and SHOULD show `exp` to the user. An older `created_at` is safe to sign: it only shortens the event's usable life, and a server rejects it as `stale` if it falls outside the freshness window. A transport key holding such an event still cannot use it after `exp`.

## Backward Compatibility

This CEP is additive.

- Servers that do not implement it ignore the `auth` tag and keep treating the transport key as the identity.
- Clients that do not implement it keep working against servers that do not require authorization. Against servers that do, they receive `-32044` instead of an application-specific error.
- Clients that sign with the user's key keep working on servers that recognize that key as a direct identity (see [Bindings](#bindings)). Servers that require authorization and do not recognize the key return `-32044`.
- Applications with their own login tools can migrate by reading `_meta.authPubkey` instead.

## Reference Implementation

None yet.

## Dependencies

- [CEP-4: Encryption Support](/reference/ceps/cep-4): carries the `auth` tag privately.
- [CEP-6: Public Server Announcements](/reference/ceps/cep-6): announces the `auth` discovery tags and gives the server name shown to the user.
- [CEP-16: Client Public Key Injection](/reference/ceps/informational/cep-16): `_meta.authPubkey` extends its injection mechanism.
- [CEP-19: Ephemeral Gift Wraps](/reference/ceps/cep-19): optional, reduces relay persistence of encrypted messages.
- [CEP-23: Server Profile Metadata and Social Communications](/reference/ceps/cep-23): optional source of the server's display name.
- [Nostr Web Tokens](https://github.com/Open-Ranking/nostr-web-tokens) (external draft): defines kind `27519` and its claims.

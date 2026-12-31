---
name: "websocket-protocol"
description: "Implement, use, or debug the WebSocket protocol and API from first principles: RFC 6455 (opening handshake, Sec-WebSocket-Key/Accept, frame encoding/decoding, opcodes, masking, fragmentation, control frames, close handshake, status codes like 1000/1002/1006/1007/1009/1011, ws/wss URIs, extensions, security model) and the WHATWG WebSocket API (new WebSocket(url, protocols), readyState CONNECTING/OPEN/CLOSING/CLOSED, send(), close(), binaryType, bufferedAmount, MessageEvent, CloseEvent). Use when asked about WebSocket framing/handshake internals, writing a WebSocket server or client, parsing frames with a hex dump, \"invalid frame mask\", connection unexpectedly closing with code 1006, close code meaning, ping/pong keepalive, subprotocol negotiation, permessage-deflate, or why a ws:// upgrade returns 400/426."
version: 3
created: "2026-12-30"
updated: "2026-12-30"
---
Source of truth: RFC 6455 (The WebSocket Protocol, version 13) and the WHATWG WebSocket API spec (https://websockets.spec.whatwg.org/). RFC 6455 defines the wire protocol; WHATWG defines the browser/Worker client API and layers the handshake on the Fetch Standard.

## Protocol Overview

- Two-way communication over a single TCP connection: an HTTP Upgrade opening handshake, then a binary framing layer. Designed so browser apps get full-duplex messaging without multiple HTTP connections or polling.
- Protocol version is **13**, sent in `Sec-WebSocket-Version`.
- URI schemes: `ws://` (default port 80) and `wss://` (TLS, default port 443). `wss://` requires full TLS certificate validation; a failed TLS handshake is an abnormal closure.
- Security model is origin-based (RFC 6454): the client sends `Origin`; the server may reject unwanted origins with an ordinary HTTP error response.
- Data flows in **frames**; frames combine into **messages**; the connection closes with a **close handshake** carrying a status code and optional reason.

## Opening Handshake (RFC 6455 §4)

Client request (must be a valid HTTP/1.1 GET):

```
GET /chat HTTP/1.1
Host: server.example.com
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==
Sec-WebSocket-Version: 13
Origin: https://example.com          # sent by browsers
Sec-WebSocket-Protocol: chat, superchat   # optional subprotocols
Sec-WebSocket-Extensions: permessage-deflate  # optional
```

Client requirements (§4.1):
- `Sec-WebSocket-Key`: base64 of **16 freshly generated random bytes** (nonce). Must be random per connection.
- `Connection` header must include the `Upgrade` token; `Upgrade` must include `websocket` (case-insensitive).
- Must not include more than one `Sec-WebSocket-Key` or `Sec-WebSocket-Version`.
- Client must verify the response's `Sec-WebSocket-Accept` and otherwise fail the connection (1002).

Server response (101, §4.2.2):

```
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
Sec-WebSocket-Protocol: chat          # only if one was selected
Sec-WebSocket-Extensions: ...         # only if extensions agreed
```

`Sec-WebSocket-Accept` algorithm:
1. Concatenate the received `Sec-WebSocket-Key` value with the fixed GUID `258EAFA5-E914-47DA-95CA-C5AB0DC85B11`.
2. Take SHA-1 of the concatenation.
3. Base64-encode the digest.
If the response `Sec-WebSocket-Accept` doesn't match, the client must fail the connection. (SHA-1 here is acceptable — it's used as a checksum against untrusted proxies, not for authentication; see §10.8.)

Server handshake rules:
- If the request is not a valid WebSocket handshake: respond with a normal HTTP status (400 Bad Request, 426 Upgrade Required with `Sec-WebSocket-Version: 13`, 401/403 for auth/origin rejection, etc.). A 426 must list supported versions in `Sec-WebSocket-Version`.
- Multiple `Connection` header field-lines with different values → fail (respond 400).
- Subprotocol: server echoes exactly one of the client's offered protocols or omits the header (no subprotocol). WHATWG adds a stricter client rule: if the client offered protocols and the server's `Sec-WebSocket-Protocol` is absent or not among those requested, the client **fails the connection**.
- Unsupported `Sec-WebSocket-Version`: reply 426 with `Sec-WebSocket-Version` listing supported versions, then close.
- Server must ignore/never echo `Sec-WebSocket-Key` semantics beyond computing Accept; intermediaries must not rewrite these headers.

WHATWG difference: the handshake is performed via the **Fetch Standard** — CSP, cookies, HSTS, and upgrade-insecure-requests apply; `ws` maps internally to `http` and `wss` to `https`. **Redirects (3xx) are never followed** during the handshake.

## Data Framing (RFC 6455 §5)

Base frame format:

```
 0               1               2               3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|F|R|R|R| opcode|M| len | (if len==126: 16-bit ext len)
|I|S|S|S|  (4b) |A| (7b) |(if len==127: 64-bit ext len)
|N|V|V|V|       |S|       | (extended payload length)
| |1|2|3|       |K|       |
+-+-+-+-+-+-+-...-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-...-+
| masking-key (4 bytes, only if MASK=1) | payload data ...    |
+-------------------------------------------------------------+
```

Field rules:
- **FIN** (1 bit): 1 = final fragment of a message. First fragment MAY also be final.
- **RSV1–3** (1 bit each): MUST be 0 unless a negotiated extension defines them (e.g. permessage-deflate uses RSV1). Non-zero RSV with no extension defining it → **fail the connection (1002)**.
- **Opcode** (4 bits):
  - `%x0` Continuation (more fragments)
  - `%x1` Text (UTF-8 payload)
  - `%x2` Binary
  - `%x3–%x7` Reserved (non-control) — reserved for future; unrecognized → fail
  - `%x8` Connection Close
  - `%x9` Ping
  - `%xA` Pong
  - `%x B–%xF` Reserved (control) — unrecognized control opcode → fail
- **MASK** (1 bit): 1 = payload masked with a 4-byte masking key. **All client→server frames MUST be masked; all server→client frames MUST NOT be masked** (a masked server frame or unmasked client frame → fail with 1002).
- **Payload length** (7 bits): 0–125 = literal; 126 = following 2 bytes (16-bit, network order) hold the length; 127 = following 8 bytes (64-bit, most significant bit MUST be 0) hold the length. Extended lengths must be the minimal encoding (using 126 for a 100-byte payload → fail).
- **Masking algorithm** (§5.3): payload octet *i* is XORed with `masking-key[i mod 4]`. Key must come from a cryptographically secure RNG; it protects intermediaries from cache-poisoning/injection, not eavesdroppers. Unmasking is the same XOR.
- **Payload Data** = optional 4-byte masking key + application bytes. Text message payloads must be valid UTF-8; invalid UTF-8 → fail with **1007**.

Fragmentation (§5.4):
- A message may be split: first frame has opcode 1 or 2 with FIN=0; subsequent frames are opcode 0 (continuation) with FIN=0; the last continuation has FIN=1.
- A new data frame (opcode 1/2) arriving before the previous fragmented message finished → **protocol error (1002)**.
- Control frames (8/9/A) MAY be interleaved between fragments; a control frame must never itself be fragmented (FIN must be 1) and its payload MUST be ≤ 125 bytes.
- The reassembled message size is what matters for limits; implementations advertise/handle limits via close code 1009.

Control frames (§5.5):
- **Close (0x8)**: payload is either 0 bytes or ≥ 2 bytes: 2-byte big-endian status code + UTF-8 reason. A 1-byte payload is a protocol error. Code 1005/1006/1015 must never actually be sent on the wire (they are signaling values).
- **Ping (0x9)**: arbitrary (or empty) payload; recipient must respond with a Pong echoing the same payload data ("The application must not send any more data frames after sending a Close"; pending unsent data may be discarded).
- **Pong (0xA)**: response to a Ping; MAY be sent unsolicited as a keepalive. Payload ≤ 125 bytes.
- Opcode 0xF (reserved control) is used by the IETF-bis guidance (RFC 6455 §5.5 mentions reserved control opcodes); treat unknown control opcodes as fatal.

Data flow (§6):
- Sending: either one frame (FIN=1) or a fragmented sequence; the sending endpoint must not start a new message while one is half-sent.
- Receiving: assemble fragments in order; UTF-8 validation of text messages may be done per-fragment using an incremental decoder (must reject invalid UTF-8 with 1007).

## Closing the Connection (RFC 6455 §7)

- **Close handshake**: endpoint A sends Close(code, reason) → B responds with its own Close (same code if it was an error) → both then close the TCP connection. After sending a Close, an endpoint must not send more data frames; it may still receive. After receiving a Close, an endpoint must respond with a Close promptly (that's the "the connection is closed" path). B may close TCP immediately after responding without waiting.
- **Fail the WebSocket Connection**: on protocol errors — close TCP without (or with) a close frame; the API reports an `error` event then `close`.
- Abnormal closure (TCP died without a close handshake): the connection is reported as closed with code **1006**; no Close frame is sent or received. §7.2.3: a client shouldn't immediately reconnect in a loop (back off; a browser navigates/refreshes).
- Status codes (§7.4.1):
  - 1000 Normal Closure
  - 1001 Going Away (server down / browser navigating away)
  - 1002 Protocol error
  - 1003 Unsupported Data (e.g. text-only server got binary)
  - 1005 No Status Received — never sent on the wire; used internally when a Close frame had no payload
  - 1006 Abnormal Closure — never sent on the wire; used internally for unclean disconnects
  - 1007 Invalid Payload Data (bad UTF-8)
  - 1008 Policy Violation
  - 1009 Message Too Big
  - 1010 Mandatory Extension(s) Could Not Be Negotiated — client closes when it deemed an extension mandatory (client→server only)
  - 1011 Internal Error (server unexpected condition)
  - 1015 TLS Handshake Failure — never sent on the wire
  - No close payload → interpreted as 1005.
- Reserved ranges (§7.4.2): 0–999 reserved (unused); 1000–2999 reserved for extensions and IETF review; 3000–3999 for libraries/frameworks (may be used by end apps); 4000–4999 reserved for private application use. Codes outside 1000–4999 (and 3000–4999 for apps) must not be sent.
- Reason text must be valid UTF-8 and ≤ 123 bytes (125-byte payload minus 2-byte code); longer/invalid → 1002/1007.

## Extensions (RFC 6455 §9)

- Negotiated via `Sec-WebSocket-Extensions` (client offers; server replies with the accepted subset, in order of precedence; unknown/duplicate params must be handled gracefully).
- An extension that needs frame-header bits uses RSV1–3; it must document a migration strategy and permessage framing changes.
- If the client deemed an extension mandatory and the server didn't accept it, the client fails the connection with 1010.
- Known extension: **permessage-deflate (RFC 7692)** — compresses each message (not individual frames) using RSV1 on the first frame of a message; parameters include `client_max_window_bits`, `server_max_window_bits`, `client_no_context_takeover`, `server_no_context_takeover`.
- WHATWG: the server's chosen extensions are exposed read-only via `WebSocket.extensions`; if the server echoes extensions the client never requested, the client fails the connection.

## Security Considerations (RFC 6455 §10)

- Origin: validate `Origin` server-side; reject unwanted origins with an HTTP error before upgrading (this is the cross-origin defense).
- Masking exists to stop non-compliant clients from smuggling ASCII request/response patterns through intermediaries (cache poisoning, §10.3) — never disable it on the server.
- Do not put secrets in the `Sec-WebSocket-Key` nonce.
- Client authentication (§10.5): HTTP handshake can carry cookies or TLS client certs; re-authenticate as needed; cookies need `Origin` checks to avoid CSRF-style hijacks.
- Invalid data handling (§10.7): fail closed on malformed frames; don't echo unvalidated content.
- SHA-1 in the handshake is fine (§10.8); it guards against content-injection by intermediaries, not authentication. Use TLS (`wss://`) for confidentiality.
- A WebSocket connection bypasses same-origin policy after the upgrade, so servers must not blindly trust same-origin upgrades; treat every message as unauthenticated unless the app layer authenticates.

## WHATWG WebSocket API (browsers & workers)

Interface `WebSocket : EventTarget`, exposed to `Window` and `Worker`. There is **no server-side WebSocket interface** in this spec (Node/Bun/Deno `WebSocketServer`-style APIs are non-standard or from the newer server-WebSocket proposal).

Constructor:
```js
const ws = new WebSocket(url, protocols);
```
- `url`: only `ws`, `wss`, `http`, `https` schemes accepted (http/https are upgraded); a fragment (`#...`) throws `SyntaxError`. Non-ASCII is handled via URL serialization.
- `protocols`: string or sequence of strings; duplicates or invalid tokens throw `SyntaxError`; selection follows Fetch/HTTP token rules.
- The connection starts immediately; if it can't be established, `error` then `close` (code 1006) fire.

Ready state constants (unsigned short): `CONNECTING=0`, `OPEN=1`, `CLOSING=2`, `CLOSED=3`.

Attributes:
- `url` (ro) — serialized URL used to connect.
- `readyState` (ro).
- `bufferedAmount` (ro) — bytes queued by `send()` not yet handed to the OS; **does not reset to 0 on close**.
- `extensions` (ro) — server-selected extensions.
- `protocol` (ro) — server-selected subprotocol.
- `binaryType` — `"blob"` (default) or `"arraybuffer"`; controls how incoming binary messages surface.
- Event handlers: `onopen`, `onmessage`, `onclose`, `onerror`.

Methods:
- `send(data)` — accepts `USVString`, `Blob`, `ArrayBuffer`, `ArrayBufferView`. Throws `InvalidStateError` only in `CONNECTING` state (in CLOSING/CLOSED it's a silent no-op that returns). Increases `bufferedAmount`; if the send buffer exceeds the UA's limit the socket is "flagged as full" → error + close. Text sends as one text frame (or fragments); binary as binary. Backpressure is yours to implement: watch `bufferedAmount`.
- `close(code, reason)` — `code` must be 1000 or 3000–4999 (anything else throws `InvalidAccessError`; omitting sends no code → remote sees 1005 or 1006); `reason` must be ≤ 123 UTF-8 bytes (else `SyntaxError`). Does not discard already-queued sends; the closing handshake proceeds.

Events:
- `open` — handshake done, readyState OPEN.
- `message` — `MessageEvent`: `data` is a `DOMString` for text frames; `Blob`/`ArrayBuffer` for binary per `binaryType`.
- `close` — `CloseEvent { wasClean, code, reason }`. `wasClean=true` iff a proper close handshake completed (code 1006 ⇒ wasClean=false).
- `error` — connection failed or flagged full. **Details (DNS, TLS, refused) are deliberately hidden to prevent network probing — the failure always manifests as close code 1006.**

Ping/Pong: RFC 6455 control frames are **not exposed** to scripts; the UA may use them internally for keepalive. Keepalive and heartbeat protocols must be at the application layer.

## Implementation Checklist

When writing a server or client from scratch:
1. Handshake: validate method/headers; compute Accept with the GUID; handle bad version with 426; enforce origin policy; pick/omit subprotocol.
2. Frame decoder: read 2 bytes; branch on FIN/RSV/opcode/MASK/len; extended-length minimal encoding check; enforce client-masked / server-unmasked; unmask XOR; cap message size before allocating (1009).
3. State machine: track in-progress fragmented message; reject data-during-fragmentation (1002); allow interleaved control frames; auto-reply Pong→Ping with identical payload.
4. Text: incremental UTF-8 validation; 1007 on invalid; validate close reason UTF-8.
5. Close: send Close(code) then Close(reason); await peer Close; map abnormal TCP teardown to 1006; never emit 1005/1006/1015 on the wire; drop messages sent after close.
6. Keepalive: schedule Pings; disconnect if no Pong within timeout — detect dead peers behind proxies.
7. Browser client: guard `send()` with `readyState === WebSocket.OPEN`; use `binaryType = 'arraybuffer'` for binary protocols; reconnect with exponential backoff on 1006; check `event.code` in `onclose`.

## Pitfalls

- Forgetting to mask client→server frames (hand-rolled clients) → server closes with 1002; never disable masking or accept masked server frames — both are 1002 protocol errors by spec.
- Reusing one `Sec-WebSocket-Key`/masking-key nonce across connections or frames (must be fresh, CSPRNG-generated).
- Treating 1005/1006/1015 as sendable codes — they are internal-only; browsers refuse `close(1006)` (the API allows only 1000 or 3000–4999 as arguments, while implementations may *observe* 1005/1006/1015 internally).
- Fragmented UTF-8: validating each text fragment independently gives false negatives; use an incremental decoder or validate the reassembled message (invalid → 1007).
- Length-encoding errors: payloads ≤125 must use the 7-bit form; 126/127 escape forms must be minimal; the 64-bit form's MSB must be 0; using a longer form than needed → 1002.
- Responding to Ping with a Pong carrying a *new* payload instead of echoing the ping payload.
- Sending a Close frame then continuing to send data frames (must not send more data frames after Close is sent).
- Fragmenting a control frame or giving it a payload >125 bytes → 1002.
- Starting a new text/binary message while a fragmented message is still open (FIN=0) → 1002.
- Expecting redirects to work during the handshake — WHATWG forbids following them.
- `bufferedAmount` not reaching 0 after close is by spec; don't use it as an "is closed" test; guard `send()` on `readyState === OPEN` and implement backpressure by watching `bufferedAmount`.
- In the browser API there is no way to see *why* a connection failed; all low-level errors (DNS, TLS, refused) appear as code 1006 with `wasClean=false`. Diagnose server-side (logs, TLS config, Origin policy) instead.
- HTTP/2 connections don't carry `Upgrade: websocket` without RFC 8441 (extended CONNECT); plain HTTP/1.1 upgrade is required for RFC 6455 handshakes — a common reverse-proxy failure.
- Server must not blindly trust the `Origin` header from non-browser clients (spoofable) — it's a browser-enforced defense only; use real authentication (app-layer or TLS client certs); note tokens in the URL are visible to logs/proxies.
- Interoperability: if the server returns a subprotocol the client never requested (or omits one the client required), the WHATWG client fails the connection — stricter than plain RFC 6455 text.

## Verification

1. Handshake vector: responding to `Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==` must yield `Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=` (RFC 6455 §1.3 canonical example).
2. Frame round-trip: an unmasked `0x81 0x05 Hello` decodes to text "Hello"; the masked client form `0x81 0x85 0x37 0xfa 0x21 0x3d 0x7f 0x9f 0x4d 0x51 0x58` (RFC §5.7 example) decodes identically.
3. Close semantics: a clean `close(1000, "bye")` peer round-trip reports `code=1000, wasClean=true`; killing the TCP connection reports `code=1006, wasClean=false`.
4. Fragmentation: split a text message across FIN=0 + continuation frames and confirm byte-identical reassembly; inject an opcode-1 frame mid-fragmentation and expect a 1002 close.
5. Payload validation: send invalid UTF-8 in a text frame and expect 1007; send an oversized message against the configured limit and expect 1009.
6. Control frames: send a Ping with payload `abc` and verify the Pong echoes exactly `abc`; send a masked frame from the server side and verify the client fails with 1002.
7. Interop: a known-good reference client (`wscat`, `websocat`, or `curl` with raw handshake headers) completes handshake + echo on both `ws://` and `wss://` against your implementation.

## When to Use
Use when implementing a WebSocket server or client from scratch (handshake + framing), debugging protocol-level failures (bad Sec-WebSocket-Accept, unexpected close codes like 1002/1006/1007/1009, mask/fragmentation bugs), building libraries layered on WebSocket (subprotocol negotiation, permessage-deflate, ping/pong keepalive), or using the browser/Worker WHATWG WebSocket API (readyState, send/close semantics, binaryType, CloseEvent, bufferedAmount backpressure). Not for HTTP long-polling or SSE (different protocols), and not for non-standard server-side WebSocket APIs (e.g. Node `ws` package specifics) beyond what RFC 6455 and the WHATWG spec define.
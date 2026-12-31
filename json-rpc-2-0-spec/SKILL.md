---
name: "json-rpc-2-0-spec"
description: "Implement, debug, or review JSON-RPC 2.0 per the official spec (jsonrpc.org/specification): request/response objects, notifications, by-position vs by-name params, error codes (-32700 parse, -32600 invalid request, -32601 method not found, -32602 invalid params, -32603 internal, -32000..-32099 server), batches, rpc. extensions, id correlation. Use when asked about JSON-RPC, building an RPC server/client, a \"Method not found\"/\"Parse error\"/-32601 response, JSON-RPC over HTTP/WebSocket/stdio, MCP-style protocols, or validating RPC payloads against 2.0."
version: 1
created: "2026-12-30"
updated: "2026-12-30"
---
# JSON-RPC 2.0 — Complete Specification Reference

Source: https://www.jsonrpc.org/specification (origin 2010-03-26, updated 2013-01-04,
Copyright (C) 2007-2010 JSON-RPC Working Group).

## 1 Overview

JSON-RPC is a **stateless, light-weight remote procedure call (RPC) protocol**. The
specification defines several data structures and the rules around their processing.

Key properties:

- **Transport agnostic**: the concepts can be used within the same process, over sockets,
  over HTTP, or in many message-passing environments. The spec defines *only* the message
  format and processing rules — it does **not** define an HTTP binding, content types,
  status codes, auth, TLS, or a method-introspection/registration mechanism.
- Uses **JSON** (RFC 4627 / json.org) as the data format.
- **Designed to be simple.**

Roles: the **Client** is the origin of Request objects and the handler of Response objects;
the **Server** is the origin of Response objects and the handler of Request objects. One
implementation may fill both roles, even simultaneously, to other clients or to itself; the
spec does not address that layer of complexity.

## 2 Conventions (RFC 2119 + type system)

- The words MUST, MUST NOT, REQUIRED, SHALL, SHALL NOT, SHOULD, SHOULD NOT, RECOMMENDED,
  MAY, OPTIONAL are as described in RFC 2119.
- Same type system as JSON: four **Primitive** types (String, Number, Boolean, Null) and two
  **Structured** types (Object, Array). "Primitive" and "Structured" are capitalized when
  referring to JSON types; True, False, Null are capitalized too.
- **All member names exchanged between Client and Server are case-sensitive** for matching.
- The terms *function*, *method*, and *procedure* are interchangeable.

## 3 Compatibility with JSON-RPC 1.0

2.0 Request/Response objects may not work with existing 1.0 clients or servers. Versions are
easy to distinguish: **2.0 always has a member `"jsonrpc"` with the String value `"2.0"`**,
whereas 1.0 does not (1.0 uses `"method"`/`"params"`/`"id"` and a 3-member array error). Most
2.0 implementations SHOULD consider trying to handle 1.0 objects, even if not the
peer-to-peer and class-hinting aspects of 1.0.

## 4 Request object

An RPC call is represented by sending a Request object to a Server.

| Member | Type | Rules |
|---|---|---|
| `jsonrpc` | String | Version of the protocol. MUST be exactly `"2.0"`. |
| `method` | String | Name of the method to invoke. Names beginning with the word `rpc` followed by a period (U+002E) are **reserved** for rpc-internal methods and extensions and MUST NOT be used for anything else. |
| `params` | Structured | Parameter values used during invocation. MAY be omitted. |
| `id` | String \| Number \| NULL | Identifier established by the Client. If not included, the object is a **notification**. Value SHOULD normally not be Null [1]; Numbers SHOULD NOT contain fractional parts [2]. Server MUST reply with the same value. Used to correlate context between the two objects. |

[1] Null as a Request `id` is discouraged because this spec uses Null `id` for Responses with
an *unknown* id, and because JSON-RPC 1.0 uses Null `id` for Notifications — both cause
confusion in handling.
[2] Fractional parts may be problematic, since many decimal fractions cannot be represented
exactly as binary fractions.

### 4.1 Notification

A **Notification** is a Request object **without an `id` member**. It signifies the Client's
lack of interest in the corresponding Response object.

- The Server **MUST NOT** reply to a Notification, including notifications inside a batch.
- Notifications are **not confirmable** by definition — the Client is unaware of any errors
  (e.g. "Invalid params", "Internal error").

### 4.2 Parameter structures

If present, parameters MUST be provided as a Structured value — either by-position or by-name:

- **by-position**: `params` MUST be an **Array**, containing the values in the order the
  Server expects.
- **by-name**: `params` MUST be an **Object**, with member names matching the Server's expected
  parameter names. Absence of expected names MAY generate an error. Names MUST match exactly,
  **including case**.

## 5 Response object

When an RPC call is made, the Server MUST reply with a Response (except for Notifications).
The Response is a single JSON Object:

| Member | Rules |
|---|---|
| `jsonrpc` | String, MUST be exactly `"2.0"`. |
| `result` | **REQUIRED on success**; MUST NOT exist if there was an error. Value is determined by the invoked method. |
| `error` | **REQUIRED on error**; MUST NOT exist if no error was triggered. Value MUST be an Error Object (§5.1). |
| `id` | **REQUIRED.** MUST equal the Request's `id`. If there was an error detecting the id (e.g. Parse error / Invalid Request), it MUST be `null`. |

**Either `result` or `error` MUST be included, but BOTH MUST NOT be included.**

### 5.1 Error object

On error, the Response's `error` member MUST be an Object with:

| Member | Rules |
|---|---|
| `code` | Number indicating the error type. **MUST be an integer.** |
| `message` | String, short description. SHOULD be a concise single sentence. |
| `data` | Primitive or Structured value with additional info (detailed error info, nested errors, etc.). MAY be omitted. Value is defined by the Server. |

**Pre-defined error codes** — codes from and including **-32768 to -32000 are reserved** for
pre-defined errors; any code in that range not defined explicitly below is reserved for future
use. (Codes are nearly the same as those suggested for XML-RPC.)

| code | message | meaning |
|---|---|---|
| -32700 | Parse error | Invalid JSON was received by the server; an error occurred on the server while parsing the JSON text. |
| -32600 | Invalid Request | The JSON sent is not a valid Request object. |
| -32601 | Method not found | The method does not exist / is not available. |
| -32602 | Invalid params | Invalid method parameter(s). |
| -32603 | Internal error | Internal JSON-RPC error. |
| -32000 to -32099 | Server error | Reserved for implementation-defined server-errors. |

The remainder of the space is available for **application-defined errors**.

## 6 Batch

To send several Request objects at once, the Client MAY send an **Array filled with Request
objects**.

- The Server SHOULD respond with an Array of the corresponding Response objects, after **all**
  batch Requests have been processed.
- A Response object SHOULD exist for each Request object, **except** there SHOULD NOT be any
  Response objects for notifications.
- The Server MAY process a batch as a set of **concurrent tasks**, in any order and with any
  width of parallelism.
- Responses MAY be returned in **any order**; the Client SHOULD match contexts between Requests
  and Responses **based on the `id` member**.
- If the batch call itself fails to be recognized as valid JSON, **or** as an Array with at
  least one value, the Server's response MUST be a **single Response object** (not an array).
- If there are no Response objects to send (e.g. an all-notification batch), the Server **MUST
  NOT return an empty Array** and should return **nothing at all**.

## 7 Examples

Syntax: `-->` data sent to Server, `<--` data sent to Client.

**Positional parameters**

```
--> {"jsonrpc": "2.0", "method": "subtract", "params": [42, 23], "id": 1}
<-- {"jsonrpc": "2.0", "result": 19, "id": 1}

--> {"jsonrpc": "2.0", "method": "subtract", "params": [23, 42], "id": 2}
<-- {"jsonrpc": "2.0", "result": -19, "id": 2}
```

**Named parameters** (order of members is irrelevant)

```
--> {"jsonrpc": "2.0", "method": "subtract", "params": {"subtrahend": 23, "minuend": 42}, "id": 3}
<-- {"jsonrpc": "2.0", "result": 19, "id": 3}

--> {"jsonrpc": "2.0", "method": "subtract", "params": {"minuend": 42, "subtrahend": 23}, "id": 4}
<-- {"jsonrpc": "2.0", "result": 19, "id": 4}
```

**Notifications** (no `id`; no response is produced)

```
--> {"jsonrpc": "2.0", "method": "update", "params": [1,2,3,4,5]}
--> {"jsonrpc": "2.0", "method": "foobar"}
```

**Non-existent method**

```
--> {"jsonrpc": "2.0", "method": "foobar", "id": "1"}
<-- {"jsonrpc": "2.0", "error": {"code": -32601, "message": "Method not found"}, "id": "1"}
```

**Invalid JSON → -32700, id null**

```
--> {"jsonrpc": "2.0", "method": "foobar, "params": "bar", "baz]
<-- {"jsonrpc": "2.0", "error": {"code": -32700, "message": "Parse error"}, "id": null}
```

**Invalid Request object** (`method` not a String, `params` not Structured)

```
--> {"jsonrpc": "2.0", "method": 1, "params": "bar"}
<-- {"jsonrpc": "2.0", "error": {"code": -32600, "message": "Invalid Request"}, "id": null}
```

**Batch with invalid JSON → single Response object**

```
--> [ {"jsonrpc": "2.0", "method": "sum", "params": [1,2,4], "id": "1"}, {"jsonrpc": "2.0", "method" ]
<-- {"jsonrpc": "2.0", "error": {"code": -32700, "message": "Parse error"}, "id": null}
```

**Empty Array → single Invalid Request (not an array)**

```
--> []
<-- {"jsonrpc": "2.0", "error": {"code": -32600, "message": "Invalid Request"}, "id": null}
```

**Invalid batch, one item** (still an Array response, one error)

```
--> [1]
<-- [ {"jsonrpc": "2.0", "error": {"code": -32600, "message": "Invalid Request"}, "id": null} ]
```

**Invalid batch, several items** (one error per element)

```
--> [1,2,3]
<-- [ {"jsonrpc": "2.0", "error": {"code": -32600, "message": "Invalid Request"}, "id": null},
     {"jsonrpc": "2.0", "error": {"code": -32600, "message": "Invalid Request"}, "id": null},
     {"jsonrpc": "2.0", "error": {"code": -32600, "message": "Invalid Request"}, "id": null} ]
```

**Mixed batch** — note: no response for the notification (`notify_hello`), one `null`-id error
for the non-Request element `{"foo":"boo"}`, and out-of-order/omitted responses allowed.

```
--> [ {"jsonrpc": "2.0", "method": "sum", "params": [1,2,4], "id": "1"},
      {"jsonrpc": "2.0", "method": "notify_hello", "params": [7]},
      {"jsonrpc": "2.0", "method": "subtract", "params": [42,23], "id": "2"},
      {"foo": "boo"},
      {"jsonrpc": "2.0", "method": "foo.get", "params": {"name": "myself"}, "id": "5"},
      {"jsonrpc": "2.0", "method": "get_data", "id": "9"} ]
<-- [ {"jsonrpc": "2.0", "result": 7, "id": "1"},
      {"jsonrpc": "2.0", "result": 19, "id": "2"},
      {"jsonrpc": "2.0", "error": {"code": -32600, "message": "Invalid Request"}, "id": null},
      {"jsonrpc": "2.0", "error": {"code": -32601, "message": "Method not found"}, "id": "5"},
      {"jsonrpc": "2.0", "result": ["hello", 5], "id": "9"} ]
```

**Batch of only notifications → nothing returned**

```
--> [ {"jsonrpc": "2.0", "method": "notify_sum", "params": [1,2,4]},
      {"jsonrpc": "2.0", "method": "notify_hello", "params": [7]} ]
<-- // Nothing is returned for all-notification batches
```

## 8 Extensions

Method names beginning with `rpc.` are reserved for system extensions and MUST NOT be used for
anything else. Each system extension is defined in a related specification. All system
extensions are **OPTIONAL**. The core 2.0 page defines none of them, and the former
`/specification/rpc_discover` and `/specification/extensions` sub-pages now redirect to the
jsonrpc.org root, so any `rpc.*` method you see (e.g. `rpc.discover` in some libraries) is a
third-party convention, not part of this specification.

## When to Use

- Building or consuming a JSON-RPC 2.0 server/client (HTTP, WebSocket, TCP socket, stdio, IPC,
  message queue) or reviewing such code for spec compliance.
- Debugging an unexpected `-32601 Method not found`, `-32600 Invalid Request`, `-32700 Parse
  error`, missing responses for notifications, or unmatched batch responses.
- Designing an RPC API: choosing by-name params, defining application error codes, deciding
  request-vs-notification.
- Implementing protocols layered on JSON-RPC (e.g. LSP, MCP, Ethereum JSON-RPC nodes) — these
  reuse the 2.0 structures and add their own transport, framing, and method namespaces.

## Procedure (core processing rules)

Client, per call: emit an Object with `jsonrpc: "2.0"`, `method`, optional `params`
(Array or Object), and `id` (omitted for notifications). Use a unique, un-reused `id` per
in-flight request; keep a map id → pending callback.

Server dispatch order:

1. Parse JSON. Failure → single Response `{jsonrpc:"2.0", error:{code:-32700,...}, id:null}`.
2. Determine whether the value is an Array (batch) or Object (single).
   - Array: if empty or non-Request elements, follow §6 rules (empty Array → single -32600;
     `[1]`-style → Array of one -32600 per element).
   - Object: validate it is a Request (has `jsonrpc=="2.0"`, `method` is String, `params` if
     present is Structured, `id` if present is String/Number/NULL). Invalid → -32600 with
     `id:null` (or the id if it could be read).
3. Look up `method`. Unknown → -32601 with the request's `id`.
4. Validate `params` against the method signature. Bad/missing → -32602.
5. Any unexpected server-side failure → -32603 (or an implementation-defined code in
   -32000..-32099).
6. If the request was a Notification, emit **no** response; otherwise emit exactly one
   Response with `result` XOR `error` and the echoed `id`.
7. For a batch, collect all Responses and return them as one Array (or nothing if empty).

## Pitfalls

- Sending `id: null` in a Request — discouraged; collides with error responses whose id is
  unknown, and with 1.0's notification convention.
- Using fractional `id` numbers (float precision) or reusing ids across concurrent calls, which
  makes correlation ambiguous.
- Including both `result` and `error` in one Response, or neither — both are illegal.
- Including `result` when there is an error, or `error` when there is success.
- Responding to a Notification, including a notification inside a batch.
- Returning an empty Array `[]` for an all-notification batch; must return nothing.
- Assuming a Response Array's order matches the batch's request order — match by `id`.
- Using method names starting with `rpc.` for application methods (reserved).
- Treating member names as case-insensitive: `method`/`params`/`jsonrpc` and by-name parameter
  names are all case-sensitive.
- Assuming `params` may be a primitive (e.g. `"params": "bar"`) — it must be Array or Object,
  or omitted.
- Omitting `"jsonrpc": "2.0"` (common cause of interop failures with strict servers).
- Expecting the spec to define HTTP details: status codes, `Content-Type: application/json`,
  SSE, CORS, `Origin` validation, and batch-over-HTTP behaviour are all **not** in the 2.0
  specification (it is transport agnostic) and come from whichever binding/docs the server
  implements.
- Application error codes: never use anything in -32768..-32000 (reserved). "The remainder of
  the space is available for application defined errors" — i.e. any integer outside that range,
  positive or negative. Bindings layered on 2.0 (LSP, MCP, Ethereum nodes) carve out their own
  application ranges within it, so check theirs before inventing codes.
- Confusing JSON-RPC 2.0 with 1.0 (1.0 has no `jsonrpc` member; errors are the array
  `[code, message, data?]`) or with XML-RPC.

## Verification

- Every Response contains exactly one of `result` / `error`, plus `jsonrpc: "2.0"` and the
  echoed `id`.
- Every error `code` is an integer; reserved ranges are not used for application errors.
- Notifications produce zero bytes of response; all-notification batches produce no response.
- Malformed JSON yields `-32700` with `id: null`; malformed-but-valid-JSON non-Requests yield
  `-32600`, with batching rules from §6 applied.
- Round-trip the §7 examples against your implementation and compare (the spec's examples are
  the canonical conformance suite); also test both by-position and by-name calls, and
  out-of-order batch responses.
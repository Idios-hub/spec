# Stream Resource Limits and Backpressure Policy

**Status:** ACCEPTED by ADR-0037  
**Applies to:** IDIOS, Shelf, Viraz, and the IDIOS same-origin integration proxy  
**Contract:** idios.product-integration 1.0.0  
**Purpose:** Bound memory, concurrency, connection lifetime and recovery behavior for event, binary, upload, snapshot and assistant-output streams.

This policy resolves CPD-013. It adds resource ceilings and stream lifecycle rules without changing ADR-0029 Operation/Task outcomes, ADR-0030 durable event/cursor semantics, ADR-0031 Shelf's immutable PDF and chunk-import model, ADR-0034 backup consistency, or ADR-0036 HTTP error/retry guarantees.

## 1. Scope and accounting boundary

A **stream** is an HTTP response body or request body that remains open while data is transferred, including SSE, PDF content, backup artifacts and import chunks. Ordinary bounded JSON requests/responses remain subject to the 8 MiB request/response body default and the CPD-012 control-plane response budget; the stream deadlines below govern streaming bodies and long-lived subscriptions, not ordinary control-plane latency.

Each product provider accounts for streams under:

**(authenticated OS principal, product_id, exact profile_id, runtime_generation)**.

- The owner product enforces quotas for its own profile. There is no shared global counter across IDIOS, Shelf and Viraz.
- IDIOS independently applies the same ceilings to each proxied product/profile stream and must preserve downstream backpressure to the owner runtime.
- Standalone and integrated clients consume the same profile quota; integration does not create a second budget.
- A per-PID/per-process-client quota is not a security or capacity boundary in v1. ADR-0025 does not authenticate a product binary or distinguish mutually untrusted processes running as the same OS user.
- Runtime replacement or generation change closes streams bound to the old generation. Durable Operations, Tasks, snapshots and accepted upload chunks retain their owner-defined durable state.

The effective profile limits are discoverable from GET /.well-known/stream-limits.json. A streaming provider advertises the stream-limits-v1 capability in its existing product descriptor. The response is bound to the exact product, build, UUIDv7 profile and active monotonic runtime_generation, is read-only and no-store. Values may be lower than the ceilings below, never higher. Clients must treat 429 and stream termination as authoritative even after reading the advertised limits.

## 2. Hard ceilings and initial v1 limits

All limits are per exact product/profile and are upper bounds. A product may configure a stricter value or report zero for an unsupported stream class.

| Resource | v1 ceiling per profile | Accounting rule |
|---|---:|---|
| Concurrent egress streams, aggregate | 8 | Includes SSE, document-content, export-artifact/reference-index and snapshot-page response streams; all class limits also apply |
| Concurrent SSE event streams | 4 | Includes durable events and any multiplexed ephemeral output |
| Concurrent document-content streams | 4 | Shelf PDF GET/Range responses |
| Concurrent export-artifact/reference-index streams | 2 | Includes backup/export archive and reference-index downloads |
| Active import sessions | 2 | Open durable Shelf import sessions, whether or not a chunk body is currently arriving |
| Concurrent upload chunk request bodies | 8 | Across all imports in the profile |
| Concurrent chunks per import | 4 | Preserves ADR-0031 |
| Active snapshot sessions | 2 | Includes event-resync and product backup/export snapshots |
| Concurrent snapshot page reads | 2 | Across active snapshots in the profile |
| Snapshot page response size | 1 MiB | Enforced by bytes and declared record-count policy; a page is immutable and repeatable |

A stream consumes every applicable class and aggregate quota. For example, an event subscription occupies one SSE slot and one aggregate egress slot. A product that does not expose a class reports zero for that class; this does not increase another class's ceiling.

### 2.1 Buffer and queue ceilings

| Buffer or queue | v1 ceiling |
|---|---:|
| Application/proxy buffer for one egress stream | 256 KiB |
| Total application/proxy stream-buffer budget per process/profile | 2 MiB |
| One durable-event envelope | 64 KiB |
| Durable-event queue per SSE stream | 128 events **and** 192 KiB, whichever is reached first |
| Ephemeral-output queue per SSE stream | 64 KiB |
| Upload receive buffer per chunk request | 64 KiB |
| Aggregate upload receive buffers per profile | 512 KiB |

The 2 MiB budget includes all application-level queued copies for inbound and outbound streams handled by that process/profile, including upload receive buffers and copies held by an integration proxy. Upload receive buffers are a sub-limit, not an additional allowance. Each hop enforces its own budget; when egress and upload contend for the aggregate budget, providers stop reading or reject new streams before unbounded memory is allocated. Kernel-managed socket buffers are outside this application-buffer counter, but implementations must still configure bounded OS/runtime transport buffers. Immutable snapshot pins and durable content stored on disk are not RAM stream buffers.

High-water behavior begins at 75% of a stream queue's byte limit; the producer pauses or stops reading upstream. It resumes after the queue falls below 50%. The aggregate 2 MiB profile budget is always enforced even when individual streams remain below their own limits. No stream may allocate an unbounded queue to avoid a quota response or a disconnect.

The durable-event queue and ephemeral queue share the 256 KiB per-stream egress budget: durable bytes are capped at 192 KiB and ephemeral bytes at 64 KiB. Both counters include serialized event envelopes and framing, so their combined maximum is exactly the per-stream ceiling. Ephemeral output is shed or coalesced before durable events. Durable events are never silently dropped, coalesced, or converted into ephemeral messages to satisfy a memory limit.

## 3. Time bounds

| Stream/session type | Idle / no-progress bound | Absolute bound |
|---|---:|---:|
| SSE event connection | 30 seconds blocked downstream after backpressure is asserted | 30 minutes per connection |
| SSE heartbeat | At least one heartbeat every 15 seconds while otherwise idle | — |
| Binary document/export response | 60 seconds without successful downstream byte progress | 2 hours per response |
| Import chunk request body | 60 seconds without accepted body-byte progress | 10 minutes per chunk request |
| Snapshot session | 30-minute default lifetime | 2 hours from creation, including explicit renewals |
| Snapshot page read | Must complete within 60 seconds | 1 MiB response maximum |

An SSE provider sends a heartbeat/comment at least every 15 seconds while the stream is otherwise idle. Heartbeats have no event ID and do not advance a durable cursor. The server may close a connection at the 30-minute lifetime boundary; the client reconnects with its last successfully processed cursor and bounded jittered backoff.

A snapshot may be explicitly renewed before expiry without changing its captured data view, event watermark or identity. Renewal never extends the absolute two-hour cap. Snapshot expiry or release does not mutate source resources; clients discard incomplete staged snapshots and retain their previous known-good projection.

Idle deadlines measure actual forward progress, not merely an open socket or a producer attempting writes. A backpressured stream that cannot make downstream progress is not kept alive by heartbeats that are themselves queued.

## 4. Slow consumers and event delivery

### 4.1 Durable event lane

- Durable events remain in the owner's append-only event log under ADR-0030. When a consumer is slow, the provider stops reading ahead from that log once the bounded queue reaches its high-water mark.
- If downstream progress does not resume within 30 seconds after the stream becomes blocked, the provider closes the SSE connection. It does not advance the consumer's durable position on the consumer's behalf.
- The consumer reconnects using the exact last successfully processed cursor. It handles duplicates and gaps under ADR-0030; it never skips an event merely because it was received or placed in a browser event queue.
- Consumers persist their application processing checkpoint only after event handling and any required authorized fetch/projection update succeeds. A browser EventSource's transport-level Last-Event-ID is not, by itself, proof that asynchronous application processing completed; clients that process events asynchronously use their own durable checkpoint (for example, the explicit cursor query) on reconnect.
- If a provider rejects a new subscription before response headers because its SSE quota is full, it returns 429 quota_exceeded, Retry-After and RFC 9457 Problem Details. No subscription or durable Operation is created.

### 4.2 Ephemeral output lane

Token/text deltas, typing state, transient diagnostics and progress samples remain ephemeral under ADR-0030. They have no durable cursor, are not replayed, and may be coalesced or dropped when the queue is pressured. They never carry authoritative completion state.

For Viraz, disconnecting an event stream does not cancel the assistant Task or Nodecode turn. Missing token deltas are not reconstructed. The UI obtains authoritative completion, failure, cancellation and final result from the Viraz Task/session APIs and durable events. Viraz remains responsible for bounding the Nodecode RPC receive queue and mapping its output into the bounded Viraz event lane; Nodecode protocol frames are never exposed directly to browser clients.

### 4.3 After response headers

A 429 or Problem Details response is available only when quota rejection occurs before response headers/body admission. Once a stream response has started, the provider cannot change its HTTP status or replace a partial binary response with an error document. It closes the stream. Clients use the class-specific resume procedure below. Providers may record a redacted diagnostic reason, but must not inject an undocumented durable event or advance a durable cursor to signal a transport failure.

## 5. Binary content, uploads and exports

### 5.1 Shelf PDF content

Shelf's immutable-content rules remain unchanged. A disconnected content response ends that read only; it creates no Operation and does not change document state. A client resumes using the same strong ETag and an exact byte Range with If-Range. The owner serves only the immutable byte sequence associated with that validator. A validator mismatch must never cause the client to append bytes from a different representation; the client restarts from the complete current representation. Existing single-range, 206, 416, HEAD and conditional semantics remain normative under ADR-0031.

The provider pauses source reads while the downstream consumer is blocked and closes the response after 60 seconds without byte progress. The client can issue a new authorized Range request. The IDIOS same-origin proxy must propagate backpressure and abort the upstream read promptly when the browser disconnects; it must not buffer the complete PDF or a whole range in memory.

### 5.2 Resumable import chunks

ADR-0031 remains normative: 4 MiB fixed-size chunks (except the final chunk), per-chunk SHA-256, server-side verification, one durable import Operation, at most four chunks in flight per import, and durable accepted-chunk state.

- At most two active import sessions and eight in-flight chunk request bodies are allowed per profile.
- The 64 KiB per-request receive buffer and 512 KiB aggregate upload buffer apply; a provider streams the chunk into bounded staging/hash processing rather than buffering the full 4 MiB body in RAM.
- A chunk body is accepted only after the complete body, exact range/length and digest have been validated and its accepted state is durably recorded.
- Disconnect, idle timeout or absolute request timeout before chunk acceptance discards the incomplete staging fragment and has no accepted-chunk effect. The client retries the exact same import/index/body digest with the same Idempotency-Key.
- A response lost after durable chunk acceptance is recovered by the existing import status/replay rules. An accepted chunk is never overwritten by a different digest. Stream disconnect does not cancel the import Operation; explicit import cancellation remains a separate idempotent API command.
- Admission rejected before body acceptance returns 429 with Retry-After and no reserved idempotency key. An incomplete pre-admission body may return 408 with effect_status=none under ADR-0036.

### 5.3 Snapshot pages and backup artifacts

Snapshot pages are immutable and may be fetched repeatedly with the same snapshot/page cursor. Each page response consumes one aggregate egress-stream slot and one snapshot-page-read slot. Disconnecting a page response does not release or cancel its snapshot. A page is limited to 1 MiB and two page reads may be active per profile.

Prepared export artifacts and reference indexes are immutable snapshot content. Their GET/HEAD endpoints support a strong SHA-256 ETag, exact Content-Length, and a single byte range with 206/416 and strong If-Range behavior. A client resumes only against the same snapshot identity and validator. HEAD returns metadata only and does not consume an egress-stream slot; GET is subject to the binary stream quota and timeout. Artifact transfer uses the binary idle/absolute limits above. A snapshot must remain valid while a transfer is active; a client that needs more time renews the snapshot before expiry, subject to the two-hour absolute lifetime. Releasing/expiring a snapshot makes later reads unavailable but does not undo a completed download.

The IDIOS backup coordinator still uses ADR-0034's 30-second bounded capture window. Stream quotas govern subsequent artifact transfer, not the snapshot consistency cut or the duration of normal product writes.

## 6. Quota errors, fairness and cancellation

- Quota exhaustion before admission returns HTTP 429 with stable code quota_exceeded, a Retry-After hint and RFC 9457 Problem Details. A read-only stream uses retry.action=retry_read; a side-effecting chunk/session command uses wait_then_retry_same_key and the exact same Idempotency-Key/fingerprint. A pre-admission rejection creates no Operation/effect and reserves no key under ADR-0036.
- When the response has already begun, the provider closes the stream instead of attempting a 429/Problem Details body. The caller follows the recovery rules for that stream class.
- Quota accounting and admission must prevent one stream class from consuming every buffer while other classes remain within their declared sublimits. Admission may fail fast; it must not create an unbounded waiting queue of accepted connections.
- Disconnect ends the transport/subscription/read only. It does not cancel durable user-requested work. Event subscriptions end; PDF/export GETs end; snapshot sessions remain until explicitly released/expired; accepted import chunks and their import Operation remain durable; Viraz Tasks continue. No v1 stream endpoint is connection-scoped cancellation.
- Explicit Operation/Task cancellation continues to use the endpoint's separate Idempotency-Key, authorization, result and reconciliation contract.

## 7. Discovery and client obligations

A streaming product descriptor advertises the stream-limits-v1 capability. The authenticated read-only endpoint GET /.well-known/stream-limits.json returns the stream-resource-limits.schema.json representation for the exact product_id, build_id and profile_id. It must not include raw paths, credentials, per-user content or private process information.

The response reports effective limits and the monotonic runtime_generation for the active writable profile runtime. The provider may reduce a limit before publishing a new generation; it may not raise any v1 ceiling. Consumers refresh it after discovery, runtime replacement or an explicit limit-change notification. A quota error remains authoritative if current load prevents admission.

The IDIOS browser proxy and every other intermediary enforce bounded buffers independently and propagate downstream backpressure end-to-end. Browser consumers maintain bounded processing queues and checkpoint durable cursors after processing. None of the proxy, browser, or product layers may read an unbounded stream into a complete in-memory object.

## 8. Conformance status

ADR-0037 is an accepted specification decision. IDIOS, Shelf and Viraz implementation evidence remains pending. Conformance must demonstrate quota accounting, rejection-before-admission, buffer ceilings at each proxy hop, slow-consumer disconnect/replay, cursor checkpoint correctness, dropped ephemeral output behavior, Range/ETag resume, interrupted chunk discard/retry, snapshot pin/renewal, cancellation isolation and cleanup on runtime-generation change. These are future implementation/conformance requirements, not tests performed by this specification update.

## Related decisions and contracts

- [ADR-0030: Durable event cursors and resynchronization](../decisions/ADR-0030-durable-event-cursors-and-resynchronization.md)
- [ADR-0031: Shelf document transfer](../decisions/ADR-0031-shelf-document-transfer.md)
- [ADR-0034: Bounded backup snapshots and reference reconciliation](../decisions/ADR-0034-bounded-backup-consistency-and-reference-reconciliation.md)
- [ADR-0036: HTTP error taxonomy and endpoint retry guarantees](../decisions/ADR-0036-http-error-taxonomy-and-endpoint-retry-guarantees.md)
- [ADR-0037: Stream backpressure and resource quotas](../decisions/ADR-0037-stream-backpressure-and-resource-quotas.md)

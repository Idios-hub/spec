# Operation and Event Semantics

**Status:** PROPOSED contract-detail specification; requires owner review before being treated as a fully frozen wire contract  
**Applies to:** IDIOS Application API and the IDIOS ↔ Shelf ↔ Viraz product-integration contract  
**Parent contract:** idios.product-integration 1.0.0  
**Purpose:** Define common request, mutation, task, operation, cancellation, concurrency, error, and event behavior. This document does not define product-specific business operations.

This document refines the already selected protocol baseline (HTTP/1.1 semantics over private OS IPC, JSON control messages, streamed binary content, SSE events, UUIDv7 identities, idempotency keys, ETags/If-Match, and RFC 9457 errors). The details below remain proposals until explicitly accepted.

## 1. Terminology

The words below represent different resources and must not be used interchangeably.

- **Request:** one protocol exchange made by an authenticated client.
- **Command:** a request asking the owning product to perform a business action.
- **Operation:** a durable record of one domain side effect, owned by the product that owns the target resource.
- **Task:** a durable record of longer-running computation/orchestration. A task may have no side effects or may create one or more operations.
- **Event:** an immutable notification that an authoritative resource, operation, task, grant, or runtime state changed.
- **Grant:** an owner-created, scoped authorization reference. It is not a resource ID and does not replace per-operation authorization.
- **Snapshot:** an owner-created consistent view used to recover a local consumer projection or to export data.

A successful HTTP response, accepted command, queued task, or model-generated answer is not proof that a domain mutation has committed.

## 2. Request identity and correlation

Every request SHOULD carry:
- X-Request-ID: caller-generated UUIDv7, unique for that request.
- Idempotency-Key: mandatory for mutations that may be retried after a timeout, disconnect, or uncertain response.
- If-Match: mandatory for updates to resources whose current version was previously read and whose update must not overwrite concurrent changes.
- Content-Type and Accept: explicit media types.

The request ID is for tracing only; it is not an authorization credential and is not an idempotency key. A request ID may be regenerated when the client makes a new attempt; the idempotency key remains the same for retries of the same intended mutation.

The idempotency key is carried in the HTTP header only. It MUST NOT be duplicated in the JSON body. Product-specific schemas validate the body; common HTTP middleware validates the header.

Timestamps in contracts use RFC 3339 with UTC normalization. Deadlines and elapsed-time calculations use a monotonic clock within the process, not wall-clock subtraction.

## 3. Idempotency

### 3.1 Proposed behavior

For every endpoint declared retriable:
1. The client generates a high-entropy key for one intended mutation and reuses it only for retries of that exact intent.
2. The provider scopes the key to the authenticated peer, product profile, HTTP method, route/operation, and key value.
3. The provider stores a canonical request fingerprint with the key before executing a side effect.
4. A repeated key with the same fingerprint returns the existing operation/task identity and the latest known result; it does not execute the side effect again.
5. A repeated key with a different fingerprint returns HTTP 409 with code idempotency_key_reused.
6. The key record remains available for at least 24 hours after a terminal result. An active operation's key remains reserved until it reaches a terminal or explicitly reconciled state, plus the retention period.
7. An operation that is outcome_unknown retains its key reservation until reconciliation; expiry must not permit an unsafe duplicate side effect.

The provider's idempotency record and the side effect must be committed atomically where they share a transactional store. If an external side effect cannot participate in the transaction, the provider uses an outbox/reconciliation mechanism and exposes outcome_unknown instead of claiming exactly-once execution.

### 3.2 Retry rules

- The client retries the same intent with the same idempotency key.
- After a timeout or broken connection, the client queries the known operation/task ID when available; otherwise it repeats the request with the same key.
- A client MUST NOT issue a new key merely because it did not receive a response.
- A provider MUST NOT interpret a timeout as proof that no side effect occurred.
- Operations that cannot be made idempotent must document that limitation and require a status/reconciliation check before another attempt.

## 4. Optimistic concurrency

A versioned resource response SHOULD contain a strong ETag representing the authoritative resource version.

For a mutation requiring concurrency protection:
- The client sends If-Match with the exact ETag it previously read.
- Missing required precondition returns HTTP 428 (precondition_required).
- A stale or mismatched ETag returns HTTP 412 (precondition_failed) and performs no mutation.
- An ordinary domain conflict that is not an HTTP precondition failure returns HTTP 409 with a stable product error code.
- A successful mutation returns the new ETag and resource version.

A provider must not silently convert an unconditional update into a last-write-wins operation where that could overwrite user-authored data.

## 5. Operation and task lifecycle

### 5.1 Operation states

The following state model is proposed for durable side effects:

| State | Meaning | Terminal |
|---|---|---|
| queued | Accepted and durably recorded; not yet executing | No |
| running | Side-effect execution has started | No |
| cancel_requested | Cancellation was requested but execution has not yet reached a safe terminal point | No |
| succeeded | Owner confirms the intended effect committed and records its result | Yes |
| failed | Owner confirms failure; result explains whether any partial effect occurred | Yes, unless reconciliation is required |
| cancelled | Owner confirms execution stopped before the effect committed, or safely compensated it | Yes |
| outcome_unknown | The owner cannot yet prove whether the external side effect occurred | No; requires reconciliation |

A provider may add product-specific states only through a versioned contract change. It must not overload these common meanings.

### 5.2 Task states

A task is a longer-running unit of work. Its state SHOULD distinguish queued, running, cancel_requested, succeeded, failed, cancelled, and outcome_unknown. A task's completion does not retroactively change the outcome of an individual operation; each side effect keeps its own durable operation record.

A task may complete successfully while containing a clearly reported partial result or failed optional step. Such partial completion must not be represented as full success without an explicit result summary.

### 5.3 Admission versus completion

- HTTP 202 means the request was durably accepted for later work; it does not mean the requested action succeeded.
- A synchronous 2xx mutation response may be returned only after the owner has committed the mutation and can report the resulting resource/version.
- Every asynchronous or externally side-effecting operation returns a durable operation ID and a query route.
- The provider records terminal state before publishing the corresponding durable completion event.

## 6. Cancellation and uncertain outcomes

Cancellation is a request to stop work, not a promise that an already committed side effect was undone.

- A cancellation endpoint returns whether cancellation was accepted for processing.
- The resource becomes cancel_requested while the provider determines whether safe cancellation is still possible.
- cancelled is allowed only when the owner can establish that the effect did not commit, or that a documented compensating action fully restored the prior state.
- If the effect already committed, the owner returns succeeded and reports that cancellation arrived too late.
- If the provider cannot establish whether a side effect committed, it returns outcome_unknown and exposes a reconciliation path.
- A disconnected client may trigger cancellation only for operations explicitly defined as connection-scoped. Durable user-requested tasks must not be cancelled merely because the UI tab or client disconnected.
- Cancellation and compensation are separate operations. A compensating action is not presumed to erase the audit/history of the original action.

## 7. Event stream semantics

### 7.1 Durable events

Durable events represent committed state changes. They:
- Are appended only after the owning transaction commits; an outbox is used when reliable publication must survive process failure.
- Have an event ID/cursor, event type, schema version, timestamp, owner product/profile, and resource or operation correlation IDs.
- Are ordered only within one product profile. There is no global total ordering across IDIOS, Shelf, and Viraz.
- Are delivered at least once. Consumers must tolerate duplicates and process them idempotently.
- Contain stable IDs and safe metadata, not unnecessary private content, PDF bytes, credentials, or secret values.
- Are retained for the baseline seven-day window. An expired cursor returns HTTP 410 event_cursor_expired.

The event ID is the resume cursor. It is opaque to consumers; consumers must not parse it or infer a cross-product order from it. A provider must not reuse an event ID within a profile.

### 7.2 Transient stream messages

High-volume, non-durable output such as token/text deltas may be streamed without a durable event ID. Such messages:
- Are not replayed after reconnect.
- Must not be used as evidence that an operation or task reached a terminal state.
- Must be followed by a durable task/operation state transition for completion, failure, or cancellation.
- May be lost during disconnect; the consumer recovers authoritative state through the task/operation query API.

### 7.3 Consumer behavior

A consumer stores the last successfully processed durable cursor and tolerates duplicate delivery. It processes events as invalidations/notifications, then reads authoritative resource state from the owning product.

If a cursor expires, the consumer discards any projection that cannot be proven complete and performs a full owner-authorized resynchronization from canonical query endpoints. A snapshot-consistent resynchronization protocol is still an open detail; see the Contract Detail Register.

Events are not a second source of truth. A consumer must not reconstruct private owner records solely from event payloads.

## 8. Common Problem Details mapping

The provider returns RFC 9457 Problem Details with a stable machine code and request ID. The following mapping is proposed as the common baseline; products may define more precise codes without changing the meanings.

| HTTP status | Common condition | Side effect |
|---|---|---|
| 400 | Malformed request or invalid framing | Not started |
| 401 | IPC peer/session identity is not authenticated | Not started |
| 403 | Authenticated peer lacks the required grant/permission | Not started |
| 404 | Resource or operation does not exist in the owner's namespace | Not started |
| 409 | Domain conflict, duplicate transition, or idempotency-key fingerprint mismatch | Not performed for this attempt |
| 410 | Event cursor or grant has expired/revoked | Not performed for this attempt |
| 412 | If-Match does not match the current resource version | Not performed |
| 413 | Request exceeds the declared body/stream limit | Not started |
| 415 | Unsupported content type or encoding | Not started |
| 422 | Well-formed request fails operation-specific semantic validation | Not started |
| 428 | Required If-Match precondition is missing | Not performed |
| 429 | Rate or concurrency limit reached | Not started or explicitly queued by contract |
| 500 | Provider internal failure; outcome must be stated | May be unknown |
| 502 | Upstream product/provider returned invalid or unusable response | Depends on operation state |
| 503 | Product/runtime unavailable, not ready, or incompatible | Not started unless an operation ID already exists |
| 504 | Deadline exceeded; the client must query operation state | May be unknown |

A Problem Details response must not expose stack traces, private paths, SQL, tokens, credentials, or internal IPC details. A 5xx response after dispatch must include a durable operation reference when one exists, or explicitly state that the outcome is unknown.

## 9. Backpressure and stream resource limits

Streaming endpoints must define:
- Maximum concurrent streams per client/profile.
- Maximum buffered bytes and bounded queue behavior.
- Whether slow consumers are paused, disconnected, or receive a retryable resource-limit error.
- Cancellation behavior on stream disconnect.
- Maximum stream duration or a renewal mechanism where needed.
- Whether the stream can resume and which state is durable.

The provider must not buffer an entire PDF, long transcript, or unbounded model output in memory to satisfy a streaming API.

## 10. Product-specific obligations

- **IDIOS:** owns the authoritative state of workspace operations and must record host-capability operation state/audit before acknowledging completion.
- **Shelf:** owns document import, content streaming, Reader writes, annotations, progress, and Shelf event cursor semantics.
- **Viraz:** owns assistant tasks/sessions and Nodecode mapping. A Nodecode command-admission frame is not task completion; durable Viraz task state is authoritative to the UI/IDIOS consumer.
- **Nodecode:** is upstream runtime behavior behind Viraz's adapter. Nodecode protocol events do not become cross-product events until Viraz validates and maps them.

## 11. Unresolved items

The following are deliberately not frozen here:
- Exact atomic snapshot/resynchronization protocol after an expired event cursor.
- Exact operation-specific request/result JSON schemas and operation registry manifest.
- Whether every product mutation needs a durable operation resource or only asynchronous/uncertain operations.
- Per-endpoint retryability and which disconnects are connection-scoped.
- Stream concurrency/queue limits by product and platform.

Track these in [Contract Detail Register](contract-detail-register.md).
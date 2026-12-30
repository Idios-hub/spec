# Operation and Event Semantics

**Status:** ACCEPTED common request, operation, task, cancellation, and idempotency semantics under ADR-0029; event replay/resynchronization and stream limits remain open under CPD-006/013  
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

## 5. Operation and task lifecycle — accepted by ADR-0029

### 5.1 Operation versus Task

- A Request is one transport exchange; a Command is the requested business intent.
- An Operation is a durable record of one side-effecting intent, owned by the product/domain that owns the target resource.
- Every mutation returns a durable Operation ID, including synchronous mutations. A synchronous success response is permitted only after commit.
- A Task is a separate durable record for longer-running orchestration or multi-step work. It may have zero or more child Operations.
- Each child Operation has its own identity, idempotency key, state, effect certainty, and audit history. A Task never replaces or rewrites a child Operation's outcome.
- Viraz owns assistant Tasks; IDIOS owns IDIOS workspace Operations; Shelf owns Reader Operations. A Viraz Task may reference an IDIOS Operation but cannot become its owner.

### 5.2 Operation states

| State | Meaning | Terminal |
|---|---|---|
| queued | Durably admitted; execution has not started | No |
| running | Execution has started | No |
| cancel_requested | Cancellation accepted; provider is stopping at a safe boundary or determining the outcome | No |
| succeeded | Complete intended effect is authoritatively committed | Yes |
| failed | Execution ended with a known outcome; zero or partial effects are reported | Yes |
| cancelled | Provider proves no intended effect committed, or a documented compensation completed and is separately recorded | Yes |
| outcome_unknown | Provider cannot establish whether an effect committed; no automatic retry is safe | No; reconciliation required |

Every Operation also reports `effect_status` independently of its state:

- `none`: no side effect committed, with evidence.
- `partial`: a subset of intended effects committed and is enumerated.
- `committed`: complete intended effect committed.
- `unknown`: provider cannot yet establish the effect.

Valid combinations: succeeded/committed; failed/none or partial; cancelled/none or a separately documented compensated outcome; outcome_unknown/unknown. queued normally begins at none. running and cancel_requested may report none, partial, or unknown as evidence evolves.

Allowed transitions:
- queued → running | cancelled | failed
- running → cancel_requested | succeeded | failed | cancelled | outcome_unknown
- cancel_requested → cancelled | succeeded | failed | outcome_unknown
- outcome_unknown → succeeded | failed | cancelled | outcome_unknown, only through owner-controlled reconciliation with evidence.

Terminal states never transition to another terminal state. Corrections are appended as new events or compensating Operations; history is not rewritten.

### 5.3 Task states and aggregation

Task states are queued, running, cancel_requested, succeeded, partially_succeeded, failed, cancelled, and outcome_unknown.

- succeeded: all required steps completed and all required child Operations succeeded.
- partially_succeeded: the workflow is terminal, at least one intended effect committed, and one or more steps failed or were cancelled. The result lists completed, failed, skipped, and compensated steps.
- failed: terminal, no intended effect committed, and no unresolved child Operation remains.
- cancelled: stopped with no intended effect committed. If an effect committed before cancellation, the Task is partially_succeeded.
- outcome_unknown: at least one required child Operation is unresolved, or the Task owner cannot establish whether its own external effect occurred. This is nonterminal.
- Task aggregation never overwrites child Operation state. A Task cannot be terminal while a required child effect remains unknown.

A Task result includes a bounded step summary and references to child Operations. A model response, stream ending, or Nodecode command-admission frame is never proof of task completion.

### 5.4 Admission and cancellation

- HTTP 202 means durably accepted, not succeeded.
- Cancellation is an idempotent request, not proof of rollback. A pending cancellation is represented by cancel_requested.
- A queued Operation may become cancelled only if the provider proves it never began.
- If the effect already committed, the Operation is succeeded and cancellation is too late.
- If the outcome cannot be proven, the Operation is outcome_unknown.
- Compensation is a separate Operation with its own authorization, idempotency, audit, and result. It never erases original history.
- Client disconnect does not cancel durable user-requested work. Only an endpoint explicitly declared connection-scoped may cancel on disconnect.

### 5.5 Idempotency and retry safety

- Every side-effecting command requires Idempotency-Key. The provider binds it to peer, product profile, operation ID, and canonical request fingerprint.
- Same key + same fingerprint returns the existing Operation/Task identity and current state; it never starts a duplicate effect.
- Same key + different fingerprint returns 409 idempotency_key_reused.
- An outcome_unknown key remains reserved until reconciliation resolves the outcome. Expiry never permits a duplicate.
- An active operation's key remains reserved until terminal state plus at least 24 hours.
- A terminal failed Operation with effect_status=none remains the result for its original key. A deliberate new attempt requires a new key and new Operation, and is allowed only after the provider proves no effect committed.
- A new attempt is forbidden while effect_status is partial or unknown; the caller must reconcile or explicitly handle the partial result first.
- Where local side effect and idempotency record share a transaction, they commit atomically. External effects use provider idempotency, outbox, or reconciliation as appropriate. Exactly-once execution is never claimed when the external system cannot provide it.

### 5.6 Reconciliation and restart

- The owning product is the sole authority that resolves its Operation outcome.
- Each operation registry entry declares whether it is local-transactional, externally idempotent, query-reconcilable, compensatable, or manual-reconciliation-only.
- On restart, the owner scans nonterminal Operations and Tasks. It resumes only work whose contract makes resume safe; otherwise it queries the external provider or enters outcome_unknown.
- Operation intent and idempotency identity are persisted before dispatching an external side effect.
- Reconciliation records evidence source, time, actor (system or owner), and resulting decision. Insufficient evidence leaves the operation outcome_unknown; there is no timeout-based guess.
- A product may become generally ready while an isolated operation remains outcome_unknown, but that operation cannot be retried and dependent workflows remain blocked until reconciled.
- Runtime generation changes do not erase operation IDs or outcomes. New runtime instances resume/reconcile using the owning store and reject stale mutating requests from old generations.

### 5.7 HTTP and durable receipts

Every side-effecting command returns a durable Operation ID, state, and effect_status. Use HTTP 202 while work remains asynchronous and 200/201 only after the represented commit is confirmed. GET of an Operation/Task is authoritative and safe to repeat. Cancellation returns 202 while pending; a terminal result may be returned directly when already known.

A timeout/504 after dispatch does not mean failure. If an Operation ID is known, query it. Otherwise retry the same intent with the same Idempotency-Key. Durable state and result persistence precede publication of the corresponding completion event.

The common machine-readable representation is [operation-task-state.schema.json](../../schemas/operation-task-state.schema.json). The normative decision is [ADR-0029](../decisions/ADR-0029-durable-operation-and-task-outcome-semantics.md).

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

## 11. Remaining open items

The common Operation/Task state model, cancellation semantics, durable receipts, idempotency and reconciliation rules are accepted by ADR-0029. The following remain open under separate contract items:
- Snapshot-consistent event replay/resynchronization after an expired cursor (CPD-006).
- Per-endpoint retryability details beyond the common idempotency baseline (CPD-012).
- Stream concurrency/queue limits by product and platform (CPD-013).
- Product-specific operation schemas and conformance fixtures beyond the initial host-operation v1 catalogue.

Track these in [Contract Detail Register](contract-detail-register.md).
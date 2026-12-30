# Operation and Event Semantics

**Status:** ACCEPTED common request, operation, task, cancellation, idempotency, event replay/resynchronization and stream resource limits under ADR-0029, ADR-0030 and ADR-0037  
**Applies to:** IDIOS Application API and the IDIOS ↔ Shelf ↔ Viraz product-integration contract  
**Parent contract:** idios.product-integration 1.0.0  
**Purpose:** Define common request, mutation, task, operation, cancellation, concurrency, error, and event behavior. This document does not define product-specific business operations.

This document refines the selected protocol baseline (HTTP/1.1 semantics over private OS IPC, JSON control messages, streamed binary content, SSE events, UUIDv7 identities, idempotency keys, ETags/If-Match, and RFC 9457 errors). Operation/Task semantics are accepted by ADR-0029; durable event and resynchronization semantics are accepted by ADR-0030. Product-specific payload schemas remain separately tracked; stream quotas and backpressure are accepted under ADR-0037.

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
- X-Request-ID: caller-generated UUIDv7, unique for that request; the response echoes it.
- Idempotency-Key: mandatory for every side-effecting command, including create/update/delete, cancellation, grants, profile lifecycle, snapshot/import/restore, sessions/turns, document-open, and accepted upload chunks. Explicit read-only POSTs do not use it.
- If-Match: mandatory when the endpoint matrix requires a previously-read versioned resource validator.
- If-None-Match: *: mandatory for declared create-only binding/resource routes.
- Content-Type and Accept: explicit media types.

The request ID is for tracing only; it is not an authorization credential and is not an idempotency key. A request ID may be regenerated for each transport attempt; the idempotency key remains the same for retries of the same intended mutation.

The idempotency key is an opaque random value with at least 128 bits of entropy. It is carried in the HTTP header only and MUST NOT be duplicated in JSON or placed in a URL. Product-specific schemas validate the body; common HTTP middleware validates headers. Exact scoping, fingerprinting and retention are normative in [ADR-0036](../decisions/ADR-0036-http-error-taxonomy-and-endpoint-retry-guarantees.md).

Timestamps in contracts use RFC 3339 with UTC normalization. Deadlines and elapsed-time calculations use a monotonic clock within the process, not wall-clock subtraction.

## 3. Idempotency

### 3.1 Accepted behavior (ADR-0029 and ADR-0036)

For every endpoint declared retriable:
1. The client generates a high-entropy key for one intended mutation and reuses it only for retries of that exact intent.
2. The provider scopes the key to the authenticated local OS principal, exact product/profile, normalized method/route, and key value. The key is not tied to PID or process lifetime.
3. After authentication, authorization, schema and conditional-header validation succeed, the provider durably stores a canonical request fingerprint with the key before dispatching a side effect. Pre-admission rejections create no Operation/effect and do not reserve the key.
4. A repeated key with the same fingerprint returns the existing operation/task identity and latest known result only after the owner re-authenticates the local principal and re-authorizes access to that exact Operation/result; it does not execute the side effect again.
5. A repeated key with a different fingerprint returns HTTP 409 with code idempotency_key_reused.
6. The key record remains available for at least 24 hours after a terminal result. An active operation's key remains reserved until it reaches a terminal state; outcome_unknown keys remain reserved until owner reconciliation establishes a terminal state, plus the 24-hour minimum.
7. An operation that is outcome_unknown retains its key reservation until reconciliation; expiry must not permit an unsafe duplicate side effect.

The provider's idempotency record and the side effect must be committed atomically where they share a transactional store. If an external side effect cannot participate in the transaction, the provider uses an outbox/reconciliation mechanism and exposes outcome_unknown instead of claiming exactly-once execution.

### 3.2 Retry rules

- The client retries the exact same method, route, semantic headers and body with the same idempotency key.
- After a timeout or broken connection, the client queries the known operation/task ID when available; otherwise it repeats the request with the same key to recover the original receipt.
- A 408 is retryable with the same key only when the owner proves the command was not admitted. A 429/503 is retryable after Retry-After only when it was rejected before admission. A 504 is treated as potentially dispatched/unknown unless owner evidence proves otherwise.
- A client MUST NOT issue a new key merely because it did not receive a response. A corrected pre-admission request is a new intent and uses a new key.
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

- Every side-effecting command requires Idempotency-Key. The provider scopes it to authenticated OS principal, exact product/profile, normalized method/route, and key value; the canonical fingerprint binds the full semantic request. It is not scoped to PID or process lifetime.
- Same key + same fingerprint returns the existing Operation/Task identity and current state after current read authorization succeeds; it never starts a duplicate effect. A replayed host-operation request does not re-execute the host action or consume a one-time Viraz decision assertion as new approval.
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

A timeout/504 after dispatch does not mean failure. If an Operation ID is known, query it. Otherwise retry the identical intent with the same Idempotency-Key to recover the original receipt; never use a new key while the outcome may be unknown. Durable state and result persistence precede publication of the corresponding completion event.

All Problem Details responses use RFC 9457 and the common [problem-details.schema.json](../../schemas/problem-details.schema.json), with stable code, echoed request_id, and a mandatory retry directive. HTTP status/error-code meanings, Retry-After behavior, request deadlines and the per-endpoint header/retry mapping are normative in [ADR-0036](../decisions/ADR-0036-http-error-taxonomy-and-endpoint-retry-guarantees.md) and [Endpoint Error and Retry Matrix](endpoint-error-retry-matrix.md).

The common machine-readable representation is [operation-task-state.schema.json](../../schemas/operation-task-state.schema.json). The normative decision is [ADR-0029](../decisions/ADR-0029-durable-operation-and-task-outcome-semantics.md).

## 6. HTTP error taxonomy and endpoint retry matrix — accepted by ADR-0036

All endpoints use the accepted status and code map, mandatory retry directives in Problem Details, pre-admission versus post-dispatch effect guarantees, and per-endpoint Idempotency-Key/conditional-header declarations. In brief:
- 400/401/403/404/405/412/413/415/416/422/428 are not automatically retried unchanged.
- 408 is retryable with the same key only when no command was admitted.
- 409 requires code-specific conflict resolution; `idempotency_key_reused` is never repaired by changing the body under the same key.
- 410 requires owner snapshot/replay recovery, not cursor fabrication.
- 429/503 are retryable only when rejected before admission and after Retry-After.
- 500/502/504 may carry uncertain effect status; query/reconcile or replay the same key, never make a new attempt while outcome is unknown.

The control-plane response budget is 15 seconds by default; synchronous mutations must return a receipt or durable 202 before the 30-second hard ceiling. Product stream/body timeouts and concurrency quotas are normative under ADR-0037.

The route-level declarations are in [Endpoint Error and Retry Matrix](endpoint-error-retry-matrix.md). The machine-readable error response is [Problem Details](../../schemas/problem-details.schema.json). This section does not alter ADR-0029 operation/effect state transitions or ADR-0030 cursor semantics.

## 7. Event stream and resynchronization semantics — accepted by ADR-0030

### 7.1 Durable event log and ordering

Each product maintains an append-only durable event log per product profile. Every durable event receives a monotonically increasing 64-bit sequence within (product_id, profile_id, stream_epoch). Sequence allocation and the associated domain state change are committed atomically in the same local transaction or through a transactional outbox.

stream_epoch is a random UUID for one logical event-log lineage. It changes only when continuity cannot be proven, including destructive restore/rebuild or unrecoverable event-log loss. Routine restart and continuity-preserving compaction do not change it. Event ID is a globally unique UUIDv7 for deduplication and diagnostics. Ordered position is (stream_epoch, sequence), not timestamp or UUID order. There is no global order across products or profiles.

The provider commits the event/outbox record before publication. Delivery is at least once; consumers deduplicate by event ID and/or ordered position. A sequence gap within one epoch is a recovery signal: stop cursor advancement and replay/resynchronize rather than silently skipping.

### 7.2 Durable and ephemeral messages

Durable events represent committed owner-authoritative changes, including resource changes, operation/task transitions, grant/revocation changes, and relevant runtime lifecycle. They have durable IDs, epoch/sequence and replay semantics.

Ephemeral messages include token/text deltas, progress samples, transient diagnostics, typing indicators and other high-volume presentation output. They have no durable cursor, are not retained/replayed and may be dropped on disconnect. They MUST NOT imply a committed state transition. A durable Operation/Task event or authoritative query is required for completion evidence. A durable event type cannot be downgraded to ephemeral without a major contract change.

### 7.3 Envelope and privacy

Every durable event contains event_id, event_type, event_schema_version, product_id, profile_id, stream_epoch, sequence and occurred_at, plus resource or operation/task correlation references where applicable. The common envelope is defined in [durable-event-envelope.schema.json](../../schemas/durable-event-envelope.schema.json).

Payloads contain stable identifiers and minimal safe invalidation metadata, not full private resource bodies, PDF bytes, credentials, secret values or unrestricted filesystem paths. Event subscription is not a resource-read grant. Consumers treat events as invalidations and fetch authoritative state through the owner's normal authorized API.

### 7.4 Opaque cursor semantics

A cursor is an opaque provider-issued token representing product, profile, stream epoch, sequence, exact subscription-scope fingerprint and cursor format version. Consumers store and return the exact string; they MUST NOT parse, construct, edit or infer sequence from it.

A cursor is valid only for the product/profile, epoch and exact subscription scope/filter for which it was issued. The baseline retention window is seven days from event commit time. If its epoch is no longer current, position has been pruned, scope differs or format is unsupported, the provider returns HTTP 410 with a stable code: event_cursor_expired, event_epoch_changed, event_scope_changed or event_cursor_unsupported. Malformed cursors return 400; unauthorized subscriptions return 403. Cursor errors never mutate domain state.

A cursor returned with an event represents the position after that event. Heartbeats do not advance cursors. The provider may issue a cursor at the current high-watermark when no events are available.

### 7.5 Snapshot-consistent resynchronization

Each product exposes a snapshot-resynchronization API for owner-controlled collections the caller is authorized to project.

1. Consumer requests a snapshot for a named, bounded set of collections and scope.
2. Provider creates one consistent database read snapshot and captures the durable event high-watermark H and stream_epoch from the same consistency boundary.
3. Provider returns snapshot_id, expiry, epoch, watermark H, an opaque watermark cursor C(H), and the first page. Subsequent pages use the snapshot ID and opaque page cursor. All pages belong to the same immutable view and have deterministic pagination.
4. Consumer stages the complete projection locally. It does not expose a partial snapshot or overwrite its last known-good projection before all pages and completion metadata validate.
5. After final-page completion proof, consumer atomically swaps the staged projection into active use and stores C(H) for the exact subscription scope.
6. Consumer opens the event stream at C(H), processes every durable event after H, and continues into live delivery on that same stream. Changes committed while pages were read are therefore replayed; duplicates are deduplicated.

The provider retains events after H for the snapshot-session lifetime plus the normal replay guarantee, or returns an explicit resync-expired response. If replay cannot complete because events were pruned, the consumer abandons the staged snapshot and starts a new one. It never treats the old snapshot as current.

Snapshot pages are independently authorized under the current peer/session and resource scope. A snapshot ID is not a bearer grant. Revoked access terminates the snapshot.

### 7.6 Snapshot lifecycle and bounds

Snapshot sessions are read-only, immutable and profile-bound. Default lifetime is 30 minutes from creation; products may declare shorter limits. Explicit renewal before expiry does not change the captured watermark or data view. Providers enforce bounded page sizes, concurrent snapshots, total bytes and per-client/profile quotas; exact quotas are normative in [Stream Resource Limits and Backpressure Policy](stream-resource-limits.md) under ADR-0037.

Expired, completed, cancelled or revoked sessions are eligible for cleanup. Cleanup never mutates source resources. A consumer abandoning a snapshot retains its previous projection and may retry. Snapshot consistency is per product/profile; there is no distributed atomic snapshot across IDIOS, Shelf and Viraz. Cross-product consumers record each product's independent epoch, watermark and snapshot time.

### 7.7 Consumer processing and cursor advancement

Consumers process events idempotently. The durable cursor advances only after invalidation handling and any required authoritative fetch/projection update has completed successfully. If processing fails, the consumer retains the previous cursor and retries with bounded backoff. It must not advance past the failed event.

Consumers persist cursor and projection changes atomically where possible. Otherwise they save the cursor only after projection update and safely replay duplicates after a crash. A sequence gap, epoch change, scope mismatch or expired cursor triggers resynchronization. Event delivery is not an authorization cache; every resource read and mutation rechecks current authorization.

### 7.8 Retention, compaction and restore

The baseline durable event retention is seven days. The provider publishes its actual minimum guaranteed retention in product descriptor/capability metadata. Compaction may remove payloads only after the retention guarantee and while preserving a verifiable sequence floor and epoch continuity. A cursor before the retained floor returns 410.

Event retention is independent of resource retention/deletion. A deleted resource may be represented by a minimal tombstone/invalidation event, never deleted private content. Restore/rebuild that cannot preserve a continuous event sequence creates a new stream epoch. Backup/restore must either restore event log and epoch consistently with owner data or deliberately rotate the epoch and require resynchronization.

### 7.9 Logical endpoints and SSE behavior

- POST /v1/sync/snapshots — create a scoped immutable snapshot session; requires Idempotency-Key and returns snapshot ID, durable Operation ID/state/effect_status, epoch, watermark cursor, expiry, and first page. Return 201 after the snapshot session/first page is committed, or 202 + Location while preparation remains asynchronous. Same-key/same-request returns the same snapshot session/Operation.
- GET /v1/sync/snapshots/{snapshot_id}?page_cursor=... — read the next immutable page; safe to repeat and creates no Operation.
- DELETE /v1/sync/snapshots/{snapshot_id} — abandon/release a snapshot session with Idempotency-Key; returns a durable Operation receipt and safe replay returns the same release result.
- GET /v1/events?cursor=... — replay after the cursor and continue with live durable events.

These are logical routes; product adapters may map them to product-specific prefixes without changing semantics. Exact collection names and page schemas are product-specific and declared by each owner.

For SSE, each durable event's id: is its opaque cursor. Consumers reconnect using the exact last successfully processed cursor (Last-Event-ID or explicit cursor query). Ephemeral messages and heartbeats have no event ID and do not advance durable cursor state. A request without a cursor requires an explicit start policy (new subscription from now or snapshot-required); it must never silently replay unbounded history.

### 7.10 Failure and recovery

| Condition | Required behavior |
|---|---|
| Connection drops during replay | Reconnect from last successfully processed cursor; duplicates allowed |
| Duplicate event | Deduplicate; never repeat non-idempotent consumer effects |
| Sequence gap | Stop cursor advancement; replay or fresh snapshot |
| Cursor older than retention | 410; run snapshot protocol |
| Epoch changes after restore | 410; discard stale projection and take fresh snapshot |
| Snapshot expires mid-pagination | Discard staged snapshot; retain last good projection; restart |
| Authorization revoked mid-snapshot | Stop page access and discard incomplete snapshot |
| Event log pruned before replay completes | Abandon snapshot and restart from a new watermark |
| Consumer crashes after projection update before cursor save | Replay duplicate safely; projection update is idempotent |
| Consumer crashes after cursor save before projection update | Forbidden by save ordering; cursor is saved after projection |
| Provider crashes after domain commit | Transactional event/outbox ensures event is later published |
| Event payload is insufficient for private update | Fetch resource through authorized owner API |

There is no cross-product global event order, permanent event history, event-sourced domain model, or exactly-once delivery promise. Ephemeral output is never replayed.

## 8. Common Problem Details mapping — accepted by ADR-0036

All API errors use RFC 9457 Problem Details with `Content-Type: application/problem+json`, stable `urn:idios:problem:{code}` type, stable machine `code`, actual HTTP `status`, echoed/generated `request_id`, and mandatory `retry.action`. Optional fields include redacted `invalid_params`, `effect_status`, `operation_id`, and `task_id`. The normative response schema is [problem-details.schema.json](../../schemas/problem-details.schema.json).

The accepted HTTP status/code/retry mapping is maintained in [ADR-0036](../decisions/ADR-0036-http-error-taxonomy-and-endpoint-retry-guarantees.md) and route by route in [Endpoint Error and Retry Matrix](endpoint-error-retry-matrix.md). Common status semantics are:

| HTTP status | Common condition | Admission/effect guarantee |
|---:|---|---|
| 400 | Malformed request/header/query/cursor | Not admitted; no effect |
| 401 | Required authenticated session absent/expired | Not admitted; no effect |
| 403 | Authenticated principal lacks grant/permission/policy | Not admitted; no effect |
| 404 | Resource/operation/profile absent or concealed | No effect for this request |
| 405 | Method unsupported; include Allow | Not admitted |
| 408 | Request body incomplete before admission | No Operation/effect |
| 409 | Domain/state conflict or idempotency fingerprint mismatch | No new effect for the conflicting request |
| 410 | Event cursor/snapshot expired or no longer valid | No domain mutation; resync/restart |
| 412 | If-Match/If-None-Match condition false | No mutation |
| 413 | Request exceeds declared body limit | Not admitted |
| 415 | Unsupported media type/encoding | Not admitted |
| 416 | Unsatisfiable byte range | Read-only; no mutation |
| 422 | Schema/domain/state validation fails | Not admitted |
| 428 | Required conditional precondition absent | Not admitted |
| 429 | Rate/quota rejection | Not admitted; Retry-After when retry is possible |
| 500 | Internal provider failure | Effect may be none, partial, or unknown; state must be explicit |
| 502 | Dependency failure/invalid dependency response | Effect may be uncertain after dispatch |
| 503 | Product/service unavailable before admission | No effect; Retry-After when recovery is expected |
| 504 | Request/proxy deadline after dispatch may have occurred | Unknown unless owner evidence proves otherwise |

A 5xx response after dispatch must include a durable operation reference when known or explicitly report uncertainty. Products may use more specific stable codes without changing common status semantics. Error details must not expose stack traces, private paths, SQL, tokens, credentials, or internal IPC details.

## 9. Backpressure and stream resource limits — accepted by ADR-0037

The normative per-profile ceilings, effective-limit discovery response, timeout values, bounded queues, slow-consumer behavior, resume rules and disconnect semantics are defined in [Stream Resource Limits and Backpressure Policy](stream-resource-limits.md) and [ADR-0037](../decisions/ADR-0037-stream-backpressure-and-resource-quotas.md).

The common v1 ceilings are:
- Eight concurrent egress streams per profile, including at most four SSE streams, four document-content streams, two export-artifact/reference-index streams and two snapshot-page responses, subject to the aggregate cap.
- Two active import sessions, eight concurrent upload chunk request bodies per profile, and four in-flight chunks per import.
- Two active snapshot sessions, two concurrent page reads, and a 1 MiB maximum snapshot page.
- A 256 KiB egress buffer per stream and a 2 MiB aggregate application/proxy stream-buffer budget per process/profile.
- Durable event queues are bounded to 128 events and 192 KiB per SSE stream; one event envelope is at most 64 KiB. Ephemeral output has a separate 64 KiB queue within the 256 KiB per-stream egress budget.
- SSE heartbeat is at most 15 seconds, a connection lasts at most 30 minutes, blocked downstream progress is limited to 30 seconds, binary streams have a 60-second idle and two-hour absolute limit, and upload chunk bodies have 60-second idle and ten-minute absolute limits.

Limits are enforced per authenticated OS principal, exact product/profile and runtime generation. There is no shared cross-product quota or per-PID identity claim. Runtime-effective limits may be lower than the hard ceilings and are reported by the authenticated read-only GET /.well-known/stream-limits.json response.

When a durable-event queue fills, the provider pauses reading ahead from its append-only log. If downstream progress does not resume within the bounded stall interval, it closes the stream; the client resumes from its last successfully processed opaque cursor. Durable events are never silently dropped or coalesced. Ephemeral token/progress output may be coalesced or dropped and has no cursor.

Disconnect ends the transport stream, not the durable work. Accepted upload chunks, import Operations, snapshots, backup exports, Viraz Tasks and Nodecode turns remain governed by their owner state. An unaccepted partial chunk is discarded and retried with the same idempotency key. PDF and immutable export artifacts resume using their strong ETag and byte Range/If-Range; snapshot pages repeat with the same immutable cursor.

Quota exhaustion before response admission returns 429 quota_exceeded, Retry-After and RFC 9457 Problem Details. Once headers/body have started, the provider closes the stream rather than changing status or embedding a Problem Details document in a binary body. IDIOS and every intermediary enforce their own bounded buffers and propagate backpressure; no layer buffers a complete PDF, export archive or unbounded transcript.

## 10. Product-specific obligations

- **IDIOS:** owns the authoritative state of workspace operations and must record host-capability operation state/audit before acknowledging completion.
- **Shelf:** owns document import, content streaming, Reader writes, annotations, progress, and Shelf event cursor semantics.
- **Viraz:** owns assistant tasks/sessions and Nodecode mapping. A Nodecode command-admission frame is not task completion; durable Viraz task state is authoritative to the UI/IDIOS consumer. Token/progress output is ephemeral; disconnect does not cancel the Task, and Nodecode RPC queues must obey ADR-0037.
- **Nodecode:** is upstream runtime behavior behind Viraz's adapter. Nodecode protocol events do not become cross-product events until Viraz validates and maps them.

## 11. Remaining open items

The common Operation/Task state model, cancellation semantics, durable receipts, idempotency and reconciliation rules are accepted by ADR-0029. The following remain open under separate contract items:
- Product discovery descriptor binding to installed executable/build and integrity (CPD-014).
- Event-to-UI projection freshness and reconciliation cadence (CPD-015).
- Product-specific operation schemas and conformance fixtures beyond the initial host-operation v1 catalogue.

Track these in [Contract Detail Register](contract-detail-register.md).
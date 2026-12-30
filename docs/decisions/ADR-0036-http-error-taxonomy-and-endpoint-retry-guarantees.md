# ADR-0036: HTTP error taxonomy, retry directives, and endpoint guarantees

- **Status:** Accepted
- **Date:** 2026-12-30
- **Decision owner:** IDIOS system specification; each endpoint owner implements its own guarantees
- **Scope:** IDIOS, Shelf, and Viraz APIs over private OS IPC
- **Related:** ADR-0025–ADR-0035, especially ADR-0029 (durable Operations/Tasks), ADR-0030 (events), ADR-0031 (Shelf transfer), ADR-0034 (backup), and ADR-0035 (profiles)
- **Contracts:** `idios.product-integration` 1.0.0; `idios.product-profiles` 1.0.0
- **Schema:** [Problem Details](../../schemas/problem-details.schema.json)

## Context

The common contract already requires RFC 9457 Problem Details, owner-scoped durable Operations, idempotency keys, ETags/If-Match, and honest `outcome_unknown` handling. Endpoint-specific status codes, the distinction between pre-admission and post-dispatch failures, idempotency reservation on validation failures, retry decisions, and the per-endpoint header contract were incomplete. This leaves clients at risk of turning a timeout, stale ETag, partial transfer, or external dependency failure into a duplicate side effect.

## Decision

Accept one common HTTP error/retry protocol and a normative endpoint matrix. The owning product remains authoritative for resource state and effect certainty. A transport status is never a substitute for an Operation/Task result.

## 1. Endpoint contract declaration

Every public endpoint MUST declare, in its operation contract/registry:

1. provider and owning product/profile;
2. method, path, request/response media type, and maximum body/stream class;
3. whether the endpoint is read-only, a durable mutation, or a connection-scoped stream;
4. required request headers, including Idempotency-Key and conditional headers;
5. success status(es), resource/Operation/Task receipt, and Location/ETag behavior;
6. every endpoint-specific Problem Details code and HTTP status;
7. retry class: `read_safe`, `same_key`, `refresh_then_reissue`, `resume_same_resource`, or `reconcile_first`;
8. cancellation behavior and effect/reconciliation strategy where the endpoint mutates state;
9. default/maximum synchronous response budget and any product-specific stream deadline/limit.

An endpoint without an explicit entry in the matrix MUST NOT be exposed as a production integration capability.

## 2. Response and request envelope

- All API errors use `Content-Type: application/problem+json` and RFC 9457 Problem Details. Required base members are `type`, `title`, and `status`; common extensions are `code`, `request_id`, `retry`, optional `effect_status`, `operation_id`, `task_id`, and redacted `invalid_params`.
- `type` is a stable `urn:idios:problem:{code}` identifier. `code` is a stable lowercase machine code; human text in `title/detail` is not for program logic.
- The response echoes the caller's `X-Request-ID`; if absent, the server creates a UUIDv7. Request IDs are trace identifiers, not credentials or idempotency keys.
- Products MUST NOT put raw secrets, capability handles, credential values, private paths, or user content in `detail`, `invalid_params`, server error messages, or logs. Invalid-parameter entries identify the field/path and reason code, not the rejected raw value.
- A response carrying a known durable Operation/Task includes its ID and current `effect_status` where relevant. It MUST NOT claim `none` unless the owning provider has evidence that no effect was committed.
- API endpoints MUST NOT use redirects (3xx) as a retry or version-negotiation mechanism. Compatibility failure is a typed 409/503 response and a safe-disable outcome.

### 2.1 Required headers

| Header | Request | Response | Rule |
|---|---|---|---|
| `X-Request-ID` | SHOULD | MUST | Caller UUIDv7 for tracing; response echoes it. |
| `Idempotency-Key` | MUST on every side-effecting command | — | Opaque random value with at least 128 bits of entropy; header only, never body/query. |
| `If-Match` | MUST where endpoint matrix declares an update/destructive transition | — | Exact strong ETag observed from the current owner representation. |
| `If-None-Match: *` | MUST for create-only binding/resource routes where declared | — | Fails if target exists; no implicit replacement. |
| `ETag` | — | MUST on versioned resources | Strong validator for authoritative resource version. |
| `Location` | — | MUST on 201 resource creation and 202 durable Operation/Task admission | URI to the created resource or authoritative Operation/Task. |
| `Retry-After` | — | MUST on 429/503 when retry is expected; SHOULD on 202 polling responses | Standard HTTP delta-seconds or HTTP-date; guidance, not a success guarantee. |
| `Content-Type` / `Accept` | MUST as applicable | MUST | JSON control data uses application/json; errors use application/problem+json; binary transfer uses its declared media type. |

Request headers with semantic effect (including If-Match, If-None-Match, Content-Range and content digests) are part of the idempotency fingerprint. `X-Request-ID`, connection headers, and tracing headers are excluded.

## 3. Idempotency and admission

1. **Every side-effecting command requires Idempotency-Key**, not only commands whose caller expects to retry. This includes create/update/delete, cancellation, grant create/revoke, profile lifecycle, snapshot preparation/release, import/restore/activate, session/turn submission, document open, and every accepted upload chunk. Explicitly read-only POST routes (search, deep-link resolution, import validation) do not require a key and MUST NOT create an Operation.
2. The key is scoped to the authenticated local OS principal, exact `product_id`, exact `profile_id`, normalized method/route, and key value. It is not scoped to PID or process lifetime, so a client can recover after restart. Any session, grant, resource, profile, task or operation identity in the request remains part of its request fingerprint.
3. Before admission, the owner validates authentication/authorization, content type/size, schema/domain preconditions, and conditional headers. A rejected request creates no Operation and commits no effect. The key is not reserved on these pre-admission rejections; a corrected intent uses a new key.
4. On admission, the owner durably reserves the key and canonical request fingerprint before dispatching any side effect. JSON bodies are fingerprinted using RFC 8785 canonical JSON; binary bodies are fingerprinted by SHA-256 plus their route/range/digest headers. The fingerprint includes method, normalized path, semantically relevant query values, media type, body digest, If-Match/If-None-Match and endpoint-specific semantic headers.
5. Same key + same fingerprint returns the original Operation/Task/resource identity and its latest authoritative state. Before revealing it, the provider re-authenticates the OS principal and re-authorizes the caller to read that exact Operation/result; a revoked grant/session may produce 403 without changing the existing Operation. An active/uncertain result is returned as 202 (or the same terminal result when terminal); no duplicate effect starts.
6. Same key + different fingerprint returns 409 `idempotency_key_reused`; include the original Operation ID only when safe for the same authenticated principal/profile and route. The client must not alter payload and retry with that key.
7. The key remains reserved while an Operation is active or `outcome_unknown`. After a terminal result, retain it for at least 24 hours. An unresolved `outcome_unknown` key MUST NOT expire or become reusable until owner reconciliation establishes a terminal result, then the 24-hour minimum applies.
8. An idempotency lookup/replay returns the original result, not a new Operation. The owner never claims exactly-once behavior for an external system that cannot provide it; it uses provider idempotency, transactional outbox, query reconciliation or `outcome_unknown` as specified by ADR-0029.
9. A new key is allowed only for a new intentional attempt after the prior Operation is terminal with `effect_status=none`, or after the user has explicitly resolved a partial effect. It is forbidden while effect status is partial/unknown.

## 4. Conditional requests and conflicts

- A required but missing `If-Match` returns 428 `precondition_required`; the request is not admitted and has `effect_status=none`.
- A stale/weak/mismatched validator returns 412 `precondition_failed`; no mutation occurs. Return the current strong ETag when the caller is authorized to see it. The client must GET the current representation, reconcile/merge, and issue a new intentional request with a new Idempotency-Key and current ETag. Never retry a stale If-Match unchanged.
- Create-only endpoints use `If-None-Match: *` where listed. Existing resource returns 412 `precondition_failed` or 409 with the endpoint's stable conflict code as specified by that endpoint; it never silently replaces.
- HTTP 409 is for a domain/state conflict or idempotency fingerprint reuse, not a stale HTTP validator. The response has a stable code such as `profile_binding_conflict`, `operation_state_conflict`, `snapshot_barrier_conflict`, `chunk_conflict`, or `idempotency_key_reused`.
- A 422 validation/state error is not retried until the request is corrected. Authentication/authorization failures are not retried automatically.

## 5. Common HTTP status and error code map

| HTTP | Stable code(s) | Meaning / effect guarantee | Default client action |
|---:|---|---|---|
| 400 | `malformed_request`, `invalid_query`, `invalid_cursor`, `invalid_header` | Request syntax/header/query invalid; no admission/effect. | Fix request; no retry unchanged. |
| 401 | `authentication_required`, `session_expired` | Required authenticated session absent/expired; no admission. OS peer-auth failures may be rejected by IPC before HTTP. | Re-establish authenticated session, then create a new request. |
| 403 | `access_denied`, `grant_expired`, `grant_revoked`, `policy_denied` | Principal lacks required scope/policy; no admission. | Do not retry until authorization changes. |
| 404 | `resource_not_found`, `operation_not_found`, `profile_not_found` | Resource absent or deliberately concealed across profile/authorization boundaries. | No automatic retry; verify exact owner/profile identity. |
| 405 | `method_not_allowed` | Method unsupported; include Allow. | Do not retry with same method. |
| 408 | `request_body_timeout` | Request body incomplete before command admission; no effect and no Operation. | Retry same intent with same key after reconnect. |
| 409 | `idempotency_key_reused`, `resource_conflict`, `operation_state_conflict`, `profile_binding_conflict`, `snapshot_barrier_conflict`, `chunk_conflict`, `integration_build_changed` | Domain/state conflict or same key with a different fingerprint. | Follow code-specific resolution; never blind-retry. |
| 410 | `event_cursor_expired`, `event_epoch_changed`, `event_scope_changed`, `event_cursor_unsupported`, `snapshot_expired` | Replay/snapshot resource no longer usable; no domain mutation. | Start a new owner snapshot/resync; do not alter cursor. |
| 412 | `precondition_failed` | If-Match/If-None-Match condition false; no mutation. | Refetch, merge, issue new intent/key. |
| 413 | `content_too_large` | Request body exceeds endpoint limit; not admitted. | Do not retry unchanged; use a supported bounded/streaming route. |
| 415 | `unsupported_media_type` | Media type unsupported; not admitted. | Correct Content-Type; new request. |
| 416 | `range_not_satisfiable` | Requested byte range invalid/unsatisfiable; read-only. | Refetch metadata/range; do not retry unchanged. |
| 422 | `validation_failed`, `invalid_state_transition`, `unsupported_operation` | Valid syntax violates schema/domain/state constraints; no admission. | Correct input/state; new intent/key. |
| 428 | `precondition_required` | Required If-Match/If-None-Match absent; no admission. | Fetch validator, retry as new conditional intent. |
| 429 | `rate_limited`, `quota_exceeded` | Rejected before admission; no effect. Retry-After required when retry is possible. | Wait at least Retry-After plus jitter; retry same intent/key. |
| 500 | `internal_error` | Unexpected owner failure; effect may be none, partial or unknown and MUST be reported truthfully. | Query known Operation; otherwise same key or reconcile as directed. |
| 502 | `dependency_failure`, `invalid_dependency_response` | Dependency failed/violated contract; effect can be uncertain if dispatch occurred. | Query/reconcile Operation; never create a new key while uncertain. |
| 503 | `temporarily_unavailable`, `product_unavailable`, `maintenance` | Request not admitted; no effect. Retry-After required when recovery is expected. | Wait at least Retry-After plus jitter; retry same intent/key. |
| 504 | `request_deadline_exceeded` | Request/proxy deadline expired after dispatch may have occurred; outcome unknown unless owner proves otherwise. | Query operation_id or repeat same intent/key to recover receipt; never use a new key. |

The response's `effect_status` and `retry.action` refine the default action. A 500/502/504 response MUST include `effect_status` (`none`, `partial`, or `unknown`) and an Operation/Task ID when one exists. A 408/429/503 response MUST include `effect_status=none` because these statuses are pre-admission only. If effect/retry metadata is absent or contradictory, the client chooses the safer action: do not create a new side effect; query/reconcile with the owner.

## 6. Retry directive and decision table

Every Problem Details response includes a `retry` object:

| `retry.action` | Meaning |
|---|---|
| `never` | Do not resend automatically. |
| `retry_read` | Safe to repeat because endpoint is read-only. |
| `retry_same_key` | Repeat identical method/path/query/headers/body with the same Idempotency-Key. |
| `wait_then_retry_same_key` | Wait at least Retry-After/`retry_after_ms`, add bounded jitter, then repeat exact request with same key. |
| `query_operation` | GET the known operation/task resource; do not submit a new command. |
| `reconcile_operation` | Use owner reconciliation or ask the owner/user to resolve uncertainty; no new key. |
| `refetch_and_reissue` | Refetch latest resource, reconcile/merge, then issue a new intentional request with a new key. |
| `restart_snapshot` | Discard incomplete local snapshot projection and start a new owner snapshot/resync. |

For a retriable read or a request rejected before admission (408/429/503), backoff uses exponential delay with full jitter and honors Retry-After as a minimum. Clients MUST cap retries and stop at caller cancellation/deadline. For side-effecting requests, every retry uses exactly the same idempotency key and semantic request fingerprint. Do not retry 401/403/404/405/412/413/415/416/422 unchanged. A 409 requires code-specific resolution.

A 202 response is not an error: it contains an Operation/Task receipt and Location; clients poll/query that resource rather than resubmitting the command. Retry-After is a polling hint only.

## 7. Deadlines, timeout, and transport loss

- Default control-plane request/response budget is 15 seconds after the complete request body has been received. An endpoint may declare a shorter budget. Synchronous mutations MUST commit and return a durable receipt within the declared budget or durably admit and return 202; a command MUST NOT remain synchronously blocking beyond 30 seconds.
- Long-running work returns 202 as soon as durable Operation/Task admission is committed. A client timeout/disconnect does not cancel it unless that endpoint is explicitly connection-scoped.
- 408 is allowed only when the complete request has not been admitted and the provider proves no effect occurred.
- 504 may be generated only when a response deadline expires after the command may have been dispatched, or a host proxy cannot obtain a timely owner response. It MUST NOT be translated to a failed/none result without owner evidence. Include the Operation ID when known; otherwise allow receipt recovery by replaying the same request with the same key.
- A client-side timeout with no HTTP response is treated like 504: query known Operation/Task, otherwise replay same key to obtain the original receipt. Do not cancel or create a new key.
- Product stream/body idle/absolute deadlines and concurrency quotas remain subject to CPD-013 and the endpoint-specific stream contract; the 15/30-second control-plane limits do not truncate a declared binary stream after its headers have been accepted.

## 8. Endpoint-specific retry map

The complete route-by-route map is [Endpoint Error and Retry Matrix](endpoint-error-retry-matrix.md). Key invariants:
- GET/HEAD and explicitly identified read-only POST endpoints are safe to repeat and create no Operation.
- Every state-changing endpoint requires Idempotency-Key and returns an Operation receipt (synchronous 200/201 after commit, otherwise 202 with Location).
- Versioned/destructive updates require If-Match; create-only routes require If-None-Match: * where stated.
- Upload chunks are idempotent per exact import ID/index/body digest; conflicts do not replace accepted bytes.
- Snapshot, import, profile restore and event-resync operations never auto-fallback to another profile or combine separate attempt identities.

## 9. Conformance

Each provider/consumer pair must exercise:
- same key/same fingerprint under sequential and concurrent requests; exactly one Operation/effect;
- same key/different fingerprint → 409, original Operation identity preserved;
- validation/auth/precondition failures before admission → no Operation/effect;
- key persistence across process restart and at least 24-hour terminal retention;
- outcome_unknown key retention, reconciliation and prohibition of a new key;
- ETag missing/stale/strong-vs-weak and create-only If-None-Match behavior;
- 408/429/503 pre-admission behavior versus 500/502/504 post-dispatch uncertainty;
- Retry-After parsing, backoff/jitter and retry caps;
- 202 Location/Operation polling, cancel_requested and authoritative terminal state;
- each route's declared status/error/retry class in the endpoint matrix;
- error redaction, stable code, actual status match, request ID echo and application/problem+json.

No implementation/conformance claim is implied by acceptance of this ADR.

## Consequences

- CPD-012 is resolved as a specification decision. All product owners must implement and prove the common error envelope and endpoint matrix before claiming conformance.
- ADR-0029 remains authoritative for effect certainty and Operation/Task transitions; this ADR makes its HTTP behavior actionable and does not weaken any state rule.
- CPD-013 still owns stream concurrency/queue/backpressure quotas. This ADR defines control-plane deadlines and error/retry semantics only.

## Related

- [Operation and Event Semantics](../contracts/operation-semantics.md)
- [Endpoint Error and Retry Matrix](../contracts/endpoint-error-retry-matrix.md)
- [Product Integration Contract](../contracts/product-integration.md)
- [Problem Details schema](../../schemas/problem-details.schema.json)
- [ADR-0029](ADR-0029-durable-operation-and-task-outcome-semantics.md)

# Endpoint Error and Retry Matrix

**Status:** Normative under [ADR-0036](../decisions/ADR-0036-http-error-taxonomy-and-endpoint-retry-guarantees.md)  
**Applies to:** `idios.product-integration` 1.0.0 and `idios.product-profiles` 1.0.0

This matrix is the endpoint-level retry declaration required by ADR-0036. `K` means Idempotency-Key (MUST); `M` means If-Match (MUST); `N` means If-None-Match: * (MUST). X-Request-ID is SHOULD for tracing unless an endpoint contract explicitly requires it. Last-Event-ID is required when resuming an existing event cursor; a new subscription must declare an explicit start policy. All mutations return an owner Operation receipt; a 202 response includes Location to the Operation/Task. GET/HEAD and explicitly read-only POST routes do not create Operations. Common HTTP codes are in [operation-semantics.md](operation-semantics.md); product-specific codes may extend the common taxonomy without changing common status meanings.

## 1. Profile catalog and lifecycle

| Endpoint | Class | Required headers | Retry/recovery |
|---|---|---|---|
| GET /v1/profiles | Read-only catalog | X-Request-ID (SHOULD) | Safe repeat; catalog_revision/ETag is authoritative. |
| POST /v1/profiles | Create profile | K | Same key only; same key returns the owner-minted profile ID/Operation. |
| GET /v1/profiles/{profile_id} | Read-only, returns strong ETag | X-Request-ID (SHOULD) | Safe repeat; exact owner/profile only. |
| PATCH /v1/profiles/{profile_id} | Rename/update metadata | K + M | Same key; stale M → 412/refetch/merge/new key. |
| PUT /v1/profiles/{profile_id}/default | Change default | K + M (catalog ETag) | Same key; stale catalog ETag → 412/refetch and explicit selection. |
| POST /v1/profiles/{profile_id}/archive | Archive | K + M | Same key; profile busy/invalid state → 409. |
| POST /v1/profiles/{profile_id}/restore | Unarchive/recover | K + M | Same key; expired Trash → 410/404 per owner retention visibility. |
| DELETE /v1/profiles/{profile_id} | Move to Trash | K + M | Same key; busy/nonterminal work → 409, no implicit lock stealing. |
| DELETE /v1/profiles/{profile_id}/permanent | Permanent purge | K + M + explicit owner confirmation | Same key; irreversible result is authoritative, never automatic retry with a new key. |

Owner profile catalog/list mutations and metadata carry ETag and monotonic catalog_revision. A profile identity is never guessed from display name or default profile.

## 2. IDIOS workspace bindings

| Endpoint | Class | Required headers | Retry/recovery |
|---|---|---|---|
| GET /v1/workspaces/{workspace_id}/profile-bindings | Read-only, returns binding ETags/catalog revisions | X-Request-ID (SHOULD) | Safe repeat; exact workspace. |
| PUT /v1/workspaces/{workspace_id}/profile-bindings/{product_id} (new binding) | Create-only binding | K + N | Same key; existing/claimed target → 409 profile_binding_conflict. |
| PUT /v1/workspaces/{workspace_id}/profile-bindings/{product_id} (replace) | Replace exact binding | K + M | Same key; stale M → 412/refetch; never detach/replace implicitly. |
| DELETE /v1/workspaces/{workspace_id}/profile-bindings/{product_id} | Detach binding | K + M | Same key; already detached is an idempotent no-op receipt. External profile/data are preserved. |

Both uniqueness constraints are transactionally enforced by IDIOS. A profile catalog revision mismatch causes revalidation, not fallback to default/last-used.

## 3. Backup, export and restore

| Endpoint | Class | Required headers | Retry/recovery |
|---|---|---|---|
| POST /v1/exports/snapshots | Prepare immutable snapshot | K | Same key returns same snapshot/Operation; never combine barrier IDs. |
| GET /v1/exports/snapshots/{snapshot_id} | Read-only status, returns strong ETag | X-Request-ID (SHOULD) | Safe repeat; authoritative owner state. |
| GET/HEAD /v1/exports/snapshots/{snapshot_id}/artifact | Read-only immutable binary stream (HEAD is metadata-only) | GET: Range/If-Range; HEAD: X-Request-ID | GET safe repeat; resume with exact snapshot/strong SHA-256 ETag; HEAD consumes no egress-stream slot; expiry → 410. |
| GET/HEAD /v1/exports/snapshots/{snapshot_id}/reference-index | Read-only immutable content-free stream (HEAD is metadata-only) | GET: Range/If-Range; HEAD: X-Request-ID | GET safe repeat; resume with exact snapshot/strong SHA-256 ETag; HEAD consumes no egress-stream slot. |
| DELETE /v1/exports/snapshots/{snapshot_id} | Release snapshot | K + M | Same key; release idempotent; expired/deleted is terminal. |
| POST /v1/imports/validate | Read-only validation | Content-Type/Accept | Safe repeat; MUST NOT allocate a profile or alter data. |
| POST /v1/imports/restore | Restore into a new staging profile | K | Same key returns same restore Task/target staging IDs; never restore over active profile. |
| GET /v1/imports/{restore_id} | Read-only restore status, returns strong ETag | X-Request-ID (SHOULD) | Safe repeat. |
| POST /v1/imports/{restore_id}/activate | Activate validated staged workspace | K + M | Same key; precondition/state conflict → 412/409, refetch and verify all products. |
| DELETE /v1/imports/{restore_id} | Discard staging restore | K + M | Same key; does not delete source archive or active workspace. |

A restore command binds its fingerprint to the exact archive digest, source profile set, selected product set, target staging IDs and full source-to-target mapping. Replaying a restore cannot allocate a second staging workspace.

## 4. Shelf Reader API

| Endpoint | Class | Required headers | Retry/recovery |
|---|---|---|---|
| GET /v1/library; GET /v1/documents; GET /v1/documents/{document_id} | Read-only | X-Request-ID | Safe repeat. |
| POST /v1/documents/imports | Create import/Operation | K | Same key returns same import_id and Operation. |
| GET /v1/documents/imports/{import_id} | Read-only status, returns import-session ETag | X-Request-ID (SHOULD) | Safe repeat; verify accepted chunk ranges. |
| PUT /v1/documents/imports/{import_id}/chunks/{index} | Accept one chunk | K + Content-Range + X-Chunk-SHA256 + Content-Length | Retry exact bytes/index with same key; same accepted digest is idempotent; different digest at accepted index → 409 chunk_conflict. |
| POST /v1/documents/imports/{import_id}/complete | Commit imported document | K + M (import-session ETag) | Same key returns original commit/document outcome; outcome_unknown must be reconciled, never create a second import. |
| DELETE /v1/documents/imports/{import_id} | Cancel uncommitted import | K + M | Same key; committed import → 409/too_late or authoritative succeeded receipt. |
| GET /v1/documents/{document_id}/content | Read-only PDF/range | Range/If-Range/If-Match as declared | Safe repeat/resume on same immutable ETag; 416 is not blindly retried. |
| HEAD /v1/documents/{document_id}/content | Read-only metadata | X-Request-ID | Safe repeat. |
| POST /v1/documents/{document_id}/open | Record/open reading session | K | Same key returns same open/session receipt; no duplicate session/event. |
| POST /v1/deep-links/resolve | Read-only resolution | Content-Type/Accept | Safe repeat; deleted/stale/missing target is a typed result, not a retryable failure. |
| GET /v1/documents/{document_id}/progress | Read-only | X-Request-ID | Safe repeat. |
| PUT /v1/documents/{document_id}/progress | Replace reading progress | K + M | Same key; stale M → 412/refetch and merge. |
| GET /v1/annotations; GET /v1/bookmarks; GET /v1/quotes | Read-only collections | X-Request-ID | Safe repeat. |
| POST /v1/annotations; POST /v1/bookmarks; POST /v1/quotes | Create resource | K | Same key returns same owner object/Operation. |
| PATCH /v1/annotations/{annotation_id}; DELETE /v1/annotations/{annotation_id} | Update/delete annotation | K + M | Same key; stale M → 412/refetch; absent object follows 404/idempotent delete policy. |
| POST /v1/search | Read-only search | Content-Type/Accept | Safe repeat; no Operation. |
| GET /v1/events | Read-only durable/ephemeral stream | Last-Event-ID when resuming | Reconnect with exact opaque cursor; 410 → snapshot resync, never fabricate cursor. |

For document imports, the upload Operation exists from session creation through commit/cancel/failure. Chunk acceptance, completion and cancellation refer to that one Operation; they do not create independent document Operations. Binary body/stream timeout and slow-consumer limits follow the accepted [ADR-0037](../decisions/ADR-0037-stream-backpressure-and-resource-quotas.md) and [Stream Resource Limits Policy](stream-resource-limits.md).

## 5. Viraz assistant API

| Endpoint | Class | Required headers | Retry/recovery |
|---|---|---|---|
| GET /v1/assistant/profile | Read-only | X-Request-ID | Safe repeat. |
| POST /v1/sessions | Create assistant session | K | Same key returns same session ID/Operation. |
| GET /v1/sessions/{session_id} | Read-only | X-Request-ID | Safe repeat. |
| POST /v1/sessions/{session_id}/turns | Submit turn/create Task | K | Same key returns same Task/turn receipt; never submit duplicate turn with a new key after timeout. |
| GET /v1/tasks/{task_id} | Read-only | X-Request-ID | Safe repeat; query authoritative Task and child Operations. |
| POST /v1/tasks/{task_id}/cancel | Request cancellation | K | Same key; cancellation status is not proof of rollback. |
| GET /v1/events | Read-only stream | Last-Event-ID when resuming | Reconnect exact cursor; 410 → snapshot resync. |

Provider calls/Nodecode handoff may have external uncertainty. A timed-out turn is queried/reconciled under the owning Viraz Task and child Operation states; no new turn is submitted until the original turn is resolved or the user explicitly starts a distinct new intent.

## 6. IDIOS host-capability API

| Endpoint | Class | Required headers | Retry/recovery |
|---|---|---|---|
| GET /v1/integrations/viraz/host/operations | Read-only registry | X-Request-ID | Safe repeat. |
| POST /v1/integrations/viraz/host/scopes | Create grant | K | Same key returns same scope/Operation; grant expiry/revocation is authoritative. |
| GET /v1/integrations/viraz/host/scopes/{scope_id} | Read-only grant state | X-Request-ID | Safe repeat. |
| DELETE /v1/integrations/viraz/host/scopes/{scope_id} | Revoke grant | K | Same key; already revoked is an idempotent no-op receipt. |
| POST /v1/integrations/viraz/host/operations | Execute typed host operation | K + one-time decision assertion | Same key returns same IDIOS Operation; challenge/decision is bound to exact request digest and cannot be replayed for another intent. |
| GET /v1/integrations/viraz/host/operations/{operation_id} | Read-only operation state | X-Request-ID | Safe repeat; owner-authoritative. |
| POST /v1/integrations/viraz/host/operations/{operation_id}/cancel | Request cancellation | K | Same key; query Operation if response lost. |

## 7. Runtime and discovery

| Endpoint | Class | Required headers | Retry/recovery |
|---|---|---|---|
| GET /.well-known/product.json; GET /.well-known/integrated-ui.json; GET /healthz; GET /readyz | Read-only | X-Request-ID (SHOULD) | Safe repeat with bounded backoff. Runtime readiness is not profile binding authority. |
| GET /integrations/{product_id}/{build_id}/sha256/{digest}/{asset_path} | Read-only immutable content-addressed integrated UI asset | X-Request-ID (SHOULD) | Safe repeat/cache by digest; build mismatch → 409 integration_build_changed and reload through IDIOS shell; unavailable/failed integrity → typed safe-disable response, never load unverified bytes. |

## 8. Event snapshot resynchronization (all products)

| Endpoint | Class | Required headers | Retry/recovery |
|---|---|---|---|
| POST /v1/sync/snapshots | Create immutable snapshot session/read view | K | 201 after the snapshot session/first page is committed; 202 + Location if preparation remains asynchronous. Same key returns the same snapshot ID, stream epoch and watermark. |
| GET /v1/sync/snapshots/{snapshot_id}?page_cursor=... | Read immutable snapshot page | X-Request-ID (SHOULD) | Safe repeat for exact page cursor; page/snapshot expiry → 410 and restart snapshot. |
| DELETE /v1/sync/snapshots/{snapshot_id} | Release/abandon snapshot session | K | Same key returns same release result; no source resource mutation. |
| GET /v1/events?cursor=... | Read durable event replay/live stream | Last-Event-ID when resuming | Reconnect with the exact last successfully processed opaque cursor; 410 → new snapshot/resync, never fabricate or advance a cursor. |

Snapshot creation/release are control-resource mutations and use durable owner receipts; reading a page/event stream is read-only. Page cursors remain opaque and bound to the exact product/profile/epoch/scope.

## 9. Endpoint-specific Problem Details codes

These are the expected owner-visible error codes in addition to the generic transport/authentication errors in ADR-0036. A provider may add a more specific code, but MUST preserve the listed HTTP status class and retry/effect semantics. A code is emitted only when its condition applies; it is not an exhaustive list of every generic 401/403/429/500 response.

| Endpoint group | HTTP status → stable code(s) |
|---|---|
| Profile catalog read | 401 `authentication_required`; 403 `access_denied`; 429 `rate_limited`; 503 `temporarily_unavailable` |
| Profile create | 409 `profile_name_conflict`; 422 `validation_failed`; 413 `content_too_large` (when metadata/request limit exceeded) |
| Profile rename/default/archive/restore/Trash/purge | 404 `profile_not_found`; 409 `profile_busy`, `profile_state_conflict`; 410 `profile_trash_expired`; 412 `precondition_failed`; 422 `invalid_state_transition`; 428 `precondition_required` |
| Workspace binding GET/PUT/DELETE | 404 `workspace_not_found`, `profile_binding_not_found`, `profile_not_found`; 409 `profile_binding_conflict`, `profile_already_bound`; 412 `precondition_failed`; 422 `invalid_binding_target`; 428 `precondition_required` |
| Snapshot prepare/status/release | 404 `snapshot_not_found`; 409 `snapshot_barrier_conflict`, `snapshot_state_conflict`; 410 `snapshot_expired`; 412 `precondition_failed`; 422 `invalid_snapshot_request`; 503 `product_unavailable`; 504 `request_deadline_exceeded` |
| Snapshot artifact/reference-index stream | 404 `snapshot_not_found`; 410 `snapshot_expired`; 416 `range_not_satisfiable`; 503 `temporarily_unavailable` |
| Import validation | 400 `malformed_archive`; 413 `content_too_large`; 415 `unsupported_media_type`; 422 `backup_validation_failed`, `backup_incompatible`; it is read-only and creates no Operation |
| Import restore/activate/discard | 404 `restore_not_found`; 409 `restore_state_conflict`, `restore_busy`; 410 `restore_expired`; 412 `precondition_failed`; 422 `reference_reconciliation_failed`, `backup_incompatible`; 428 `precondition_required`; 504 `request_deadline_exceeded` |
| Shelf import create/status/chunk/complete/cancel | 404 `import_not_found`; 409 `chunk_conflict`, `import_state_conflict`, `import_already_committed`; 410 `import_expired`; 412 `precondition_failed`; 413 `content_too_large`; 415 `unsupported_media_type`; 416 `range_not_satisfiable` (only where byte-range semantics apply); 422 `chunk_checksum_mismatch`, `invalid_pdf`, `invalid_content_range`; 428 `precondition_required`; 429 `quota_exceeded` |
| Shelf document metadata/content | 404 `document_not_found`; 410 `document_deleted` where deletion is an HTTP error rather than typed stale result; 412 `precondition_failed`; 416 `range_not_satisfiable`; 422 `invalid_range` only if the range syntax is invalid under the endpoint's declared rules |
| Shelf progress/annotation/bookmark/quote mutations | 404 `resource_not_found`; 409 `resource_conflict`; 412 `precondition_failed`; 422 `validation_failed`; 428 `precondition_required` |
| Shelf document open/deep-link resolve/search | 400 `malformed_request`, `invalid_query`; 403 `access_denied`; 404 `resource_not_found`; 409 `open_state_conflict` only for an idempotent open command conflict. Deep-link resolve/search are read-only and create no Operation. Deleted deep-link targets may be returned as a typed stale result rather than an HTTP error. |
| Shelf events/snapshot resync | 400 `invalid_cursor`; 403 `access_denied`; 410 `event_cursor_expired`, `event_epoch_changed`, `event_scope_changed`, `event_cursor_unsupported`, `snapshot_expired` |
| Viraz assistant profile/session/turn/task/cancel | 404 `session_not_found`, `task_not_found`; 409 `session_state_conflict`, `turn_conflict`, `cancellation_too_late`; 422 `invalid_turn`, `invalid_state_transition`; 429 `rate_limited`; 502 `dependency_failure`; 503 `provider_unavailable`; 504 `request_deadline_exceeded` |
| Viraz events | 400 `invalid_cursor`; 403 `access_denied`; 410 `event_cursor_expired`, `event_epoch_changed`, `event_scope_changed`, `event_cursor_unsupported` |
| IDIOS host scope create/read/revoke | 401 `authentication_required`; 403 `access_denied`, `policy_denied`, `grant_expired`, `grant_revoked`; 404 `scope_not_found`; 409 `scope_state_conflict`; 422 `invalid_scope_request` |
| IDIOS host operation registry/execute/read/cancel | 400 `malformed_request`; 401 `authentication_required`; 403 `access_denied`, `grant_expired`, `grant_revoked`, `policy_denied`; 404 `operation_not_found`, `resource_not_found`; 409 `idempotency_key_reused`, `operation_state_conflict`, `decision_replay`, `challenge_mismatch`; 412 `precondition_failed`; 422 `unsupported_operation`, `validation_failed`; 428 `precondition_required`; 504 `request_deadline_exceeded` |
| Product discovery/health/readiness and integrated UI assets | 404 `resource_not_found`, `asset_not_found`; 409 `integration_build_changed`; 429 `rate_limited`; 502 `integration_ui_integrity_failed`; 503 `product_unavailable`, `integration_ui_unavailable`, `temporarily_unavailable`; incompatible descriptor/build/UI state is typed by the affected integration and never silently downgraded. |

For a status code with multiple codes, the owner MUST choose the most specific stable code. Do not overload `resource_not_found` if a more precise code is safe to disclose; cross-profile/unauthorized existence remains concealed where the security policy requires it.

## 10. Common failure interpretation

- Missing/stale If-Match, invalid profile/binding, invalid request schema, denied authorization, unknown operation ID and expired grant are pre-admission failures: no new Operation/effect.
- `outcome_unknown` is never inferred from an HTTP status alone; it is the owning Operation/Task state and must be reconciled by the owner.
- A failed chunk response does not imply the chunk was rejected unless the owner says no acceptance occurred. Repeat the exact chunk with the same key/digest or GET the import session to verify accepted ranges.
- A proxy/runtime 504 is never converted into `failed/none`; query the Operation/Task or replay the same key.
- Resource absence in a different profile must not leak cross-profile existence; use 404 where concealment is required.

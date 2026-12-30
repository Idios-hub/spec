# Endpoint Error and Retry Matrix

**Status:** Normative under [ADR-0036](../decisions/ADR-0036-http-error-taxonomy-and-endpoint-retry-guarantees.md)  
**Applies to:** `idios.product-integration` 1.0.0 and `idios.product-profiles` 1.0.0

This matrix is the endpoint-level retry declaration required by ADR-0036. `K` means Idempotency-Key; `M` means If-Match; `N` means If-None-Match: *. All mutations return an owner Operation receipt; a 202 response includes Location to the Operation/Task. GET/HEAD and explicitly read-only POST routes do not create Operations. Common HTTP codes are in [operation-semantics.md](operation-semantics.md); product-specific codes may extend the common taxonomy without changing common status meanings.

## 1. Profile catalog and lifecycle

| Endpoint | Class | Required headers | Retry/recovery |
|---|---|---|---|
| GET /v1/profiles | Read-only catalog | X-Request-ID | Safe repeat; catalog_revision/ETag is authoritative. |
| POST /v1/profiles | Create profile | K | Same key only; same key returns the owner-minted profile ID/Operation. |
| GET /v1/profiles/{profile_id} | Read-only | X-Request-ID | Safe repeat; exact owner/profile only. |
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
| GET /v1/workspaces/{workspace_id}/profile-bindings | Read-only | X-Request-ID | Safe repeat; exact workspace. |
| PUT /v1/workspaces/{workspace_id}/profile-bindings/{product_id} (new binding) | Create-only binding | K + N | Same key; existing/claimed target → 409 profile_binding_conflict. |
| PUT /v1/workspaces/{workspace_id}/profile-bindings/{product_id} (replace) | Replace exact binding | K + M | Same key; stale M → 412/refetch; never detach/replace implicitly. |
| DELETE /v1/workspaces/{workspace_id}/profile-bindings/{product_id} | Detach binding | K + M | Same key; already detached is an idempotent no-op receipt. External profile/data are preserved. |

Both uniqueness constraints are transactionally enforced by IDIOS. A profile catalog revision mismatch causes revalidation, not fallback to default/last-used.

## 3. Backup, export and restore

| Endpoint | Class | Required headers | Retry/recovery |
|---|---|---|---|
| POST /v1/exports/snapshots | Prepare immutable snapshot | K | Same key returns same snapshot/Operation; never combine barrier IDs. |
| GET /v1/exports/snapshots/{snapshot_id} | Read-only status | X-Request-ID | Safe repeat; authoritative owner state. |
| GET /v1/exports/snapshots/{snapshot_id}/artifact | Read-only binary stream | Range/If-Range as supported | Safe repeat; resume against immutable snapshot/ETag; expiry → 410. |
| GET /v1/exports/snapshots/{snapshot_id}/reference-index | Read-only binary/JSON stream | Range only if declared | Safe repeat; exact immutable index digest. |
| DELETE /v1/exports/snapshots/{snapshot_id} | Release snapshot | K + M | Same key; release idempotent; expired/deleted is terminal. |
| POST /v1/imports/validate | Read-only validation | Content-Type/Accept | Safe repeat; MUST NOT allocate a profile or alter data. |
| POST /v1/imports/restore | Restore into a new staging profile | K | Same key returns same restore Task/target staging IDs; never restore over active profile. |
| GET /v1/imports/{restore_id} | Read-only restore status | X-Request-ID | Safe repeat. |
| POST /v1/imports/{restore_id}/activate | Activate validated staged workspace | K + M | Same key; precondition/state conflict → 412/409, refetch and verify all products. |
| DELETE /v1/imports/{restore_id} | Discard staging restore | K + M | Same key; does not delete source archive or active workspace. |

A restore command binds its fingerprint to the exact archive digest, source profile set, selected product set, target staging IDs and full source-to-target mapping. Replaying a restore cannot allocate a second staging workspace.

## 4. Shelf Reader API

| Endpoint | Class | Required headers | Retry/recovery |
|---|---|---|---|
| GET /v1/library; GET /v1/documents; GET /v1/documents/{document_id} | Read-only | X-Request-ID | Safe repeat. |
| POST /v1/documents/imports | Create import/Operation | K | Same key returns same import_id and Operation. |
| GET /v1/documents/imports/{import_id} | Read-only status | X-Request-ID | Safe repeat; verify accepted chunk ranges. |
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
| GET /v1/events | Read-only durable/ephemeral stream | Last-Event-ID | Reconnect with exact opaque cursor; 410 → snapshot resync, never fabricate cursor. |

For document imports, the upload Operation exists from session creation through commit/cancel/failure. Chunk acceptance, completion and cancellation refer to that one Operation; they do not create independent document Operations. Binary body/stream timeout and slow-consumer limits remain bounded by the product stream contract/CPD-013.

## 5. Viraz assistant API

| Endpoint | Class | Required headers | Retry/recovery |
|---|---|---|---|
| GET /v1/assistant/profile | Read-only | X-Request-ID | Safe repeat. |
| POST /v1/sessions | Create assistant session | K | Same key returns same session ID/Operation. |
| GET /v1/sessions/{session_id} | Read-only | X-Request-ID | Safe repeat. |
| POST /v1/sessions/{session_id}/turns | Submit turn/create Task | K | Same key returns same Task/turn receipt; never submit duplicate turn with a new key after timeout. |
| GET /v1/tasks/{task_id} | Read-only | X-Request-ID | Safe repeat; query authoritative Task and child Operations. |
| POST /v1/tasks/{task_id}/cancel | Request cancellation | K | Same key; cancellation status is not proof of rollback. |
| GET /v1/events | Read-only stream | Last-Event-ID | Reconnect exact cursor; 410 → snapshot resync. |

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
| GET /.well-known/product.json; GET /.well-known/integrated-ui.json; GET /healthz; GET /readyz | Read-only | X-Request-ID | Safe repeat with bounded backoff. Runtime readiness is not profile binding authority. |

## 8. Common failure interpretation

- Missing/stale If-Match, invalid profile/binding, invalid request schema, denied authorization, unknown operation ID and expired grant are pre-admission failures: no new Operation/effect.
- `outcome_unknown` is never inferred from an HTTP status alone; it is the owning Operation/Task state and must be reconciled by the owner.
- A failed chunk response does not imply the chunk was rejected unless the owner says no acceptance occurred. Repeat the exact chunk with the same key/digest or GET the import session to verify accepted ranges.
- A proxy/runtime 504 is never converted into `failed/none`; query the Operation/Task or replay the same key.
- Resource absence in a different profile must not leak cross-profile existence; use 404 where concealment is required.

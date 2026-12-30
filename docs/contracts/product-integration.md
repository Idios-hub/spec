# Product Integration Contract: IDIOS, Shelf, and Viraz

**Status:** ACCEPTED architecture and protocol baseline; v1 payload details are normative drafts for implementation  
**Contract family:** idios.product-integration  
**Version:** 1.0.0  
**Date:** 2026-12-30

## 1. Ownership

| Product | Authoritative ownership |
|---|---|
| IDIOS | Workspace identity, personal/work/knowledge records, projects, plans, notes, cross-domain links, IDIOS policy and backup coordination |
| Shelf | Reader library/profile, documents, imported PDF bytes, external document locators, bookmarks, annotations, quotes, progress, Reader export/import |
| Viraz | Assistant identity, sessions, task orchestration, conversations, durable assistant memory, provider configuration, approvals, audit, Nodecode supervision and export/import |
| Nodecode Core | Agent runtime state required by upstream; never the authority for IDIOS or Shelf data |

No product reads another product's private database, schema, files, credentials, or source packages. Cross-product references are identifiers, not permissions. Mutations are executed by the owning product.

## 2. Runtime topology

IDIOS remains a Go modular monolith. Viraz and Shelf are optional, separately supervised local runtimes.

- IDIOS starts or discovers Shelf and Viraz lazily when the selected workspace enters the integrated feature that needs them.
- Standalone product and IDIOS integration attach to the same exact owner product profile/runtime. They do not create a second profile or database.
- Each product owns a profile catalog and may have zero or more profiles. Multiple profiles are supported in v1. A catalog has at most one default profile; default means standalone launch convenience, not an implicitly active or integrated profile.
- The IDIOS workspace ID is exactly the IDIOS product `profile_id`. Shelf and Viraz `profile_id` values are independent owner-generated UUIDv7 identities. The namespaced identity is `(product_id, profile_id)`; IDs must never be treated as interchangeable across products.
- IDIOS persists an explicit binding from each workspace profile to zero or one Shelf profile and zero or one Viraz profile. A Shelf/Viraz profile may be actively bound to at most one IDIOS workspace in v1. A workspace can exist without either integration.
- A binding identifies a profile; it is not an access grant. Owner authentication, profile ACL, current runtime generation, Viraz grants and IDIOS authorization remain separate checks.
- During first-run/migration, IDIOS may bind the user's explicitly accepted initial workspace to the product's unique designated default profile. Creating any additional workspace requires an explicit per-product choice: create a new profile, attach an eligible unbound existing profile, or leave the product unbound. The default recommendation is a new isolated profile. No last-opened, same-name, path or implicit-default fallback is allowed.
- At most one writable runtime exists for a local product profile. A kernel-managed exclusive OS lock held for the full writable lifetime is the sole ownership authority; the monotonic runtime generation fences stale sessions and operations. See [ADR-0026](../decisions/ADR-0026-single-writer-runtime-lock-and-generation-fencing.md).
- Writable profiles are supported only on tested local filesystems. Linux/macOS use a stable lock file with non-blocking exclusive `flock`; Windows uses `LockFileEx` on a stable one-byte range. The lock file is never deleted/recreated for normal release; unsupported storage or lock semantics fail closed.
- Each session, grant, admitted operation, and mutation is bound to product, exact profile, and active runtime generation. A replacement runtime increments generation under the lock, reconciles nonterminal work before readiness, and invalidates prior sessions/grants. A paused process that still holds the lock is not replaced on timeout; recovery is explicit stop/restart or OS-level termination.
- Closing IDIOS must not terminate a runtime still used by a standalone client. Different product profiles may have separate runtime instances subject to resource limits; the lock is per profile, not global to a product.
- IDIOS startup and non-integrated workflows do not wait for Shelf, Viraz, or Nodecode.
- The browser never receives an IPC endpoint, handle, or child-process credential.

### 2.1 Profile catalog, lifecycle and workspace bindings

The full normative profile and binding contract is [Product Profile Management](profile-management.md).


Every product that supports integrated profile management advertises `idios.product-profiles` 1.0.0 in its descriptor `supported_contracts` and exposes an owner-controlled profile catalog. The catalog is stored under the authenticated local OS principal in the owner's launcher/supervisor control plane, separate from the user-data store of any single profile, so it remains discoverable before a profile runtime is attached and when a profile is archived, trashed or deleted. These catalog operations do not require a selected profile; the control plane validates the OS principal and invokes the owner Application service for any lifecycle mutation. IDIOS uses one canonical SQLite workspace store per IDIOS profile; its existing database becomes the initial/default workspace store, and the user-level catalog/binding registry is a separate control store. The catalog validates against [product-profile-catalog.schema.json](../../schemas/product-profile-catalog.schema.json); each newly created normal profile request validates against [product-profile-create-request.schema.json](../../schemas/product-profile-create-request.schema.json). The catalog reports a monotonically increasing `catalog_revision`, atomically incremented for every profile/default/lifecycle mutation. IDIOS remembers the last observed revision and revalidates exact bindings against the owner catalog before attachment/use; any notifications are redacted invalidation hints only.

| Method | Path | Purpose |
|---|---|---|
| GET | /v1/profiles | List profile IDs, display names, lifecycle states and optional default profile ID; returns catalog ETag/revision |
| POST | /v1/profiles | Create a new empty profile or a restore-staging profile; owner mints the UUIDv7 |
| GET | /v1/profiles/{profile_id} | Read safe metadata for the exact owner profile |
| PATCH | /v1/profiles/{profile_id} | Rename/update owner-managed profile metadata; requires If-Match |
| PUT | /v1/profiles/{profile_id}/default | Set the sole optional default profile |
| POST | /v1/profiles/{profile_id}/archive | Make the profile read-only and unavailable for normal attachment |
| POST | /v1/profiles/{profile_id}/restore | Unarchive or recover a trashed profile within retention |
| DELETE | /v1/profiles/{profile_id} | Move the profile to owner-managed Trash (30-day default) |
| DELETE | /v1/profiles/{profile_id}/permanent | Permanently purge only after separate explicit confirmation |

Mutating profile requests use an Idempotency-Key and a durable owner-scoped Operation. Rename, default selection, archive, unarchive/recovery, Trash and purge require If-Match against the owner profile/catalog ETag as declared in the endpoint matrix. The profile metadata GET returns a strong ETag. The catalog has zero or one default profile; the default must be active. A first active profile becomes default unless the owner receives an explicit alternative. Deleting/archiving a default profile clears the default; no other profile is silently promoted. A product may have zero profiles, in which case it reports first-run/setup-required instead of silently recreating a deleted profile.

Profile display names are labels only: 1–80 Unicode code points, nonempty, free of control characters, normalized to NFC and unique per product catalog after case folding. Names are not filesystem paths or cross-product identity. Rename never changes the UUIDv7.

Profile lifecycle states are `active`, `archived`, `trashed`, and `staging`. Archive is reversible and read-only; Trash is reversible for 30 days by default; permanent purge is separate and owner-confirmed. A profile with active runtime attachments, nonterminal work or pending writes cannot be silently stopped or removed. The owner returns a stable conflict or performs an explicitly requested safe drain under ADR-0029 while retaining the per-profile OS lock. No timeout or profile switch permits lock stealing.

### 2.2 IDIOS workspace binding contract

IDIOS is the only owner of workspace-to-product-profile bindings. Its local binding record validates against [workspace-product-profile-binding.schema.json](../../schemas/workspace-product-profile-binding.schema.json). A workspace has at most one non-detached binding per external product. A product profile can have at most one active/unavailable binding across IDIOS workspaces in v1. IDIOS enforces both uniqueness constraints transactionally.

| Method | Path | Purpose |
|---|---|---|
| GET | /v1/workspaces/{workspace_id}/profile-bindings | List exact Shelf/Viraz bindings for the IDIOS workspace; returns binding ETags/catalog revisions |
| PUT | /v1/workspaces/{workspace_id}/profile-bindings/{product_id} | Bind an explicitly selected owner profile (new binding requires Idempotency-Key + If-None-Match: *; replacement requires Idempotency-Key + If-Match) after owner-side existence/state validation |
| DELETE | /v1/workspaces/{workspace_id}/profile-bindings/{product_id} | Detach the mapping with Idempotency-Key + If-Match, without deleting or changing the product profile |

A binding may be `bound`, `detached`, or `unavailable`. Absent binding means unconfigured. If a target is missing, archived, trashed, deleted or incompatible, IDIOS marks the persisted binding unavailable and reports why; it never falls back to default/last-used. Product runtime unavailability is a separate readiness state and does not by itself invalidate an otherwise verified profile binding. Detaching preserves the owner profile and allows the user to bind it to a different workspace after the prior active binding is released.

Changing a workspace binding revokes workspace/session-bound Viraz grants, closes the old workspace's client attachments and resolves the newly selected owner profile by its exact ID. Already-admitted durable Operations continue or reconcile under ADR-0029; a binding change does not replay or repeat a non-idempotent side effect.

Archiving an IDIOS workspace preserves its Shelf/Viraz binding reservations but disables integrated use while archived. Moving an IDIOS workspace to Trash detaches and releases its external bindings; recovering it requires explicit rebinding and never silently reuses the old selection. It does not delete Shelf/Viraz profiles. Deletion of external product data is a separate owner-side action with its own confirmation. An external profile may also be archived/trashed/deleted through its standalone product; the owner increments its catalog revision and may emit a redacted profile-lifecycle invalidation. IDIOS re-queries the exact owner catalog, marks the matching binding unavailable when appropriate, and never cascades deletion elsewhere.

### 2.3 Restore into new profile identities

Restore never overwrites an active profile. IDIOS allocates its new workspace profile and asks each included external product owner to allocate a new `staging` profile, collecting all target IDs before any product imports records. It creates a source-to-target mapping keyed by `(product_id, source_profile_id)`, including the IDIOS source workspace/profile to the new IDIOS workspace/profile, validated by [profile-restore-mapping.schema.json](../../schemas/profile-restore-mapping.schema.json).

Each product receives the complete mapping when importing its own artifact and rewrites only the cross-product profile references in records it owns. Object IDs may be preserved within the new profile when valid; profile IDs are new, owner-generated UUIDv7 values. References to profiles outside the restore set retain their original identities and remain explicitly external/unresolved. The owner reports its target staging profile ID and restore outcome; IDIOS records the new workspace ID and binding map. The target becomes attachable only after owner validation and final cross-product reference checks pass. In-place schema migration preserves the existing profile ID.


## 3. IPC transport

### 3.1 Selected transport

Use **HTTP/1.1 semantics over a private OS IPC byte stream**. This reuses a broadly supported request/response, streaming, error, and event model while keeping the channel off the network.

- Linux and macOS: Unix domain socket.
- Windows: named pipe.
- The transport adapter exposes the same HTTP method, path, headers, status, body, and streaming semantics on every platform.
- No TCP loopback fallback is allowed for product-to-product communication.
- No product IPC endpoint may bind to LAN or public interfaces.

### 3.2 Peer authentication

The accepted baseline authenticates the local OS principal and profile boundary under [ADR-0025](../decisions/ADR-0025-local-ipc-os-user-trust-boundary.md). CPD-014 adds a separate release/build identity check under [ADR-0038](../decisions/ADR-0038-product-runtime-identity-and-discovery-integrity.md): the IDIOS host verifies the detached signature of product lock schema 1.2.0, obtains the actual connected peer process identity from the OS, verifies its image against the signed launch pin, then compares the product descriptor and runtime-identity response on the same connection. This is a build-consistency and stale-process check, **not** a new adversarial boundary against malicious processes running as the same interactive OS user with full privileges; that threat remains outside ADR-0025. Other OS users and remote peers are rejected. Nodecode/Cells remain subject to a separate, stricter OS sandbox and may not access product IPC endpoints or profile resources.

- Linux/macOS Unix socket parent directories are private to the profile owner (mode 0700); socket permissions are restricted to that owner (normally 0600). The server verifies peer credentials on the accepted socket and compares them with the profile owner.
- Windows named-pipe DACL grants access only to the intended profile owner SID and required system principals. The server validates the client token/SID.
- UID/SID authenticate the owner principal; the OS-derived PID is only a connection-scoped process locator. Socket pathname, pipe name, PID file, command line and product descriptor are not, alone, proof of installed product-build identity. For managed-host products, the host also compares OS-inspected live process launch arguments with the signed application-entrypoint path and verifies the entrypoint bytes; a self-reported argv field is never accepted.
- The accepted process/build identity procedure is normative in [Runtime Identity and Discovery Integrity](runtime-identity.md): Linux SO_PEERCRED + stable process reference + /proc executable digest; macOS getpeereid/LOCAL_PEERPID + Security code validation; Windows named-pipe peer PID + retained process handle/image digest + Authenticode validation when pinned.
- Managed launch/discovery uses the signed lock's exact package/executable/entrypoint pins. Descriptor data is compared only after the actual connected process image has been checked; it is never self-authenticating.
- Child processes receive a minimal environment, explicit profile path, and only the handles required for IPC. Provider tokens, master keys, and broad workspace paths are not passed as environment variables or command-line arguments.
- The runtime rejects a peer from a different OS user/profile and fails closed if peer identity cannot be established.
- Do not use a reusable bearer token as a substitute for OS peer authentication on local IPC.
- Nodecode/Cells workers are not trusted product peers and must be denied access to product IPC endpoints and profile resources by their separate OS sandbox; the isolation gate remains mandatory before real interactive sessions.

### 3.3 Request and body limits

- JSON request/response bodies: 8 MiB maximum by default; endpoints may declare a smaller limit.
- HTTP header block: 32 KiB maximum.
- Binary document/content transfer MUST stream; never base64-encode a PDF or large binary object into JSON.
- Streaming APIs use bounded HTTP streaming with end-to-end backpressure and class-specific cancellation/resume rules under [ADR-0037](../decisions/ADR-0037-stream-backpressure-and-resource-quotas.md).
- A client disconnect does not implicitly cancel a durable user-requested task or operation. Connection-scoped work may be cancelled on disconnect only when that endpoint explicitly declares this behavior. A committed or uncertain side effect is queried through its durable operation/task resource and is never silently repeated. See operation-semantics.md.

### 3.4 Required headers

- X-Request-ID: SHOULD be a caller-generated UUIDv7 for tracing; the response MUST echo it or generate a UUIDv7 when absent.
- Idempotency-Key: required for every side-effecting command (including cancellation, grants, profile lifecycle, snapshot/import/restore, sessions/turns, document-open, and accepted upload chunks); at least 128 bits of entropy; header only; retained at least 24 hours after terminal outcome and while outcome_unknown is unresolved.
- If-Match: required for every versioned update/destructive transition declared by the endpoint matrix.
- If-None-Match: *: required for declared create-only resource/binding routes; no implicit replacement.
- Last-Event-ID: event cursor when resuming an event stream.
- Content-Type / Accept: explicit media type. JSON uses application/json; errors use application/problem+json.
- ETag: strong validator on versioned resource responses.
- Location: authoritative resource URI on 201 creation and Operation/Task URI on 202 durable admission.
- Retry-After: server wait/polling hint; required for retryable 429/503 and recommended on 202 polling responses.

No secret, session credential, or capability token may be placed in a URL, query string, log, or analytics event.

## 4. Discovery and compatibility handshake

Each runtime MUST serve:

- GET /.well-known/product.json
- GET /.well-known/integrated-ui.json (optional; required when the product descriptor advertises the `idios.integrated-ui` contract)
- GET /healthz
- GET /readyz
- GET /.well-known/stream-limits.json (required when the descriptor advertises stream-limits-v1)
- GET /.well-known/runtime-identity.json (required when the product descriptor advertises idios.product-runtime-identity 1.0.0 and the active signed product lock is schema 1.2.0)

The product descriptor contains product_id (idios, shelf, or viraz), product_version (SemVer), build_id (immutable commit/build identifier), protocol_family (idios.product-integration), protocol_version (SemVer), supported_contracts, profile_id (the exact immutable owner profile ID attached to this runtime, not a default/last-used selector or another product's ID), capabilities, and readiness (starting, ready, degraded, unavailable). For IDIOS, this profile ID is the workspace ID. The signed lock also carries a monotonic unsigned-64-bit `lock_generation`; the installation control plane persists the active generation and lock digest in private installation metadata conforming to [product-runtime-lock-state.schema.json](../../schemas/product-runtime-lock-state.schema.json), commits that state only after the new peer passes runtime identity/readiness admission, rejects lower-generation replay or changed content under the same generation, and requires a newly signed higher-generation lock for intentional binary rollback. The existing product descriptor schema and JSON shape remain unchanged. For runtime identity, a provider advertises `idios.product-runtime-identity` 1.0.0 in `supported_contracts`, pinned by the signed product lock's host/product contract lists. It then serves `GET /.well-known/runtime-identity.json` with the required `X-IDIOS-Discovery-Challenge`; the response conforms to [runtime-identity.schema.json](../../schemas/runtime-identity.schema.json), is `no-store`, and reports its exact runtime instance/generation and product/profile/build identity. The runtime response is not a signature and does not replace OS-derived peer-image verification. A runtime advertising `stream-limits-v1` MUST serve authenticated, read-only `GET /.well-known/stream-limits.json`; the response conforms to [stream-resource-limits.schema.json](../../schemas/stream-resource-limits.schema.json) and binds effective values to product ID, build ID, exact profile ID and the active monotonic runtime generation. The returned ceilings may be stricter than, but never exceed, ADR-0037.

When a product exposes an integrated browser UI, its `supported_contracts` array MUST include `idios.integrated-ui` at the supported SemVer. It then serves `GET /.well-known/integrated-ui.json` over the authenticated private IPC channel. This read-only response reports the product/build identity, UI contract ID/version and exact UI-manifest SHA-256. It is not a bearer grant and is never exposed directly to browser JavaScript. The response schema is [integrated-ui-runtime-descriptor.schema.json](../../schemas/integrated-ui-runtime-descriptor.schema.json). The endpoint is optional; a product without the advertised UI contract is API-only in IDIOS's integrated browser.

The complete signed-lock verification, launch-image pinning, platform peer-process verification, same-connection descriptor comparison, runtime-generation binding, legacy-lock behavior and fail-closed mismatch responses are normative in [Runtime Identity and Discovery Integrity](runtime-identity.md) and [ADR-0038](../decisions/ADR-0038-product-runtime-identity-and-discovery-integrity.md). Integrated Shelf/Viraz runtime admission requires signed product-lock manifest schema 1.2.0; 1.0.0/1.1.0 locks remain inspectable but cannot authorize a new attachment.

IDIOS checks the descriptor before enabling a product integration. An unknown required major version, invalid product identity, missing capability, or failed integrity check disables only that integration and reports why. There is no silent protocol downgrade.

## 5. Common API rules

- Resource identifiers are UUIDv7, immutable and opaque. Filesystem paths and document URIs are locators, never identity.
- Mutations are owner-only. Consumers cannot write a product-owned database.
- Every side-effecting command requires Idempotency-Key. Mutations define validation, ETag/If-Match or If-None-Match, cancellation, and uncertain-outcome behavior by the [Endpoint Error and Retry Matrix](endpoint-error-retry-matrix.md).
- All errors use RFC 9457 Problem Details with stable `urn:idios:problem:{code}` type, stable machine `code`, actual HTTP `status`, human-readable title/detail, originating `request_id`, and a mandatory `retry.action`; optional `invalid_params`, `effect_status`, `operation_id` and `task_id` follow [problem-details.schema.json](../../schemas/problem-details.schema.json).
- Long-running work returns a durable task resource. The accepted common Operation/Task model (including cancel_requested, partially_succeeded, effect_status, and outcome_unknown) is normative in [operation-semantics.md](operation-semantics.md) and [ADR-0029](../decisions/ADR-0029-durable-operation-and-task-outcome-semantics.md).
- Event streams use Server-Sent Events. Each durable event has a stable monotonically increasing per-profile cursor, event ID, event type, schema version, timestamp, and resource/operation correlation. The cursor is opaque to consumers and is bound to product, profile, stream epoch and exact subscription scope. Durable events have monotonically increasing per-profile sequence numbers within an epoch and are delivered at least once; consumers deduplicate and never infer cross-product order. Retention is at least 7 days as declared by the provider. Expired, pruned, epoch-mismatched or scope-mismatched cursors return 410. Snapshot-consistent resynchronization is normative under [ADR-0030](../decisions/ADR-0030-durable-event-cursors-and-resynchronization.md): the owner captures a snapshot and event watermark from one consistency boundary, consumers stage and atomically install it, then replay after that watermark before continuing live on the same stream. Heartbeats have no cursor and are sent at least every 15 seconds; event connections last at most 30 minutes. Per-profile SSE slots, queue bounds, slow-consumer disconnect and resume behavior follow [Stream Resource Limits and Backpressure Policy](stream-resource-limits.md) and ADR-0037.
- Every side-effecting command MUST return a durable owner-scoped Operation ID and current state, including synchronous mutations. Long-running orchestration uses a separate Task ID and may reference child Operations. See ADR-0029. A 200/201 means the represented commit is confirmed; a 202 means durably admitted but not complete and MUST include Location. The provider persists and exposes the final state. A timeout does not imply failure; the consumer queries the operation or replays the exact request with the same key before any new attempt.


Shared semantics for idempotency, operation lifecycle, cancellation, optimistic concurrency, durable event replay, snapshot resynchronization and bounded streaming are specified in [Operation and Event Semantics](operation-semantics.md), [ADR-0029](../decisions/ADR-0029-durable-operation-and-task-outcome-semantics.md), [ADR-0030](../decisions/ADR-0030-durable-event-cursors-and-resynchronization.md), and [ADR-0037](../decisions/ADR-0037-stream-backpressure-and-resource-quotas.md). Remaining details are tracked in [Contract Detail Register](contract-detail-register.md).

### 5.1 HTTP status and retry guarantees

The common HTTP status/code map, pre-admission versus post-dispatch guarantees, mandatory retry directives, Retry-After handling, idempotency fingerprinting/retention, and 15-second default/30-second maximum synchronous control-plane response budget are normative in [ADR-0036](../decisions/ADR-0036-http-error-taxonomy-and-endpoint-retry-guarantees.md) and [Operation and Event Semantics](operation-semantics.md). The route-by-route required headers, success responses, error/retry class and recovery procedure are normative in [Endpoint Error and Retry Matrix](endpoint-error-retry-matrix.md).

API errors MUST use `application/problem+json`, conform to [problem-details.schema.json](../../schemas/problem-details.schema.json), and echo X-Request-ID. API routes do not redirect. 202 always means a durable Operation/Task exists; 504 after dispatch never means failed/none unless the owner has evidence. A caller that loses the response reuses the same Idempotency-Key and identical semantic request to recover the original receipt.

## 6. Product-owned export/import API

Every product exposes the same owner-controlled export/import lifecycle so IDIOS can create standalone exports and an integrated workspace archive without opening private databases. The common API routes are:

| Method | Path | Purpose |
|---|---|---|
| POST | /v1/exports/snapshots | Prepare one immutable product/profile snapshot for a backup ID and barrier ID; return snapshot ID, durable Operation ID, snapshot time, stream epoch/watermark, artifact inventory and reference-index digest |
| GET | /v1/exports/snapshots/{snapshot_id} | Read authoritative snapshot state and exact capture metadata; returns strong ETag for snapshot state |
| GET/HEAD | /v1/exports/snapshots/{snapshot_id}/artifact | Stream the product-owned immutable export archive; supports strong ETag and single-range resume |
| GET/HEAD | /v1/exports/snapshots/{snapshot_id}/reference-index | Stream the immutable content-free object/reference/tombstone index captured with the export; supports strong ETag and single-range resume |
| DELETE | /v1/exports/snapshots/{snapshot_id} | Release a prepared snapshot and its pinned content generations with Idempotency-Key + If-Match; returns durable Operation receipt |
| POST | /v1/imports/validate | Read-only validation of a product-owned export archive and compatibility/data preflight; no Idempotency-Key or Operation |
| POST | /v1/imports/restore | Restore the export into a new staging profile; returns a durable restore task ID |
| GET | /v1/imports/{restore_id} | Read restore validation/progress/final state; returns strong ETag for staging/restore state |
| POST | /v1/imports/{restore_id}/activate | Activate a successfully restored staging profile with Idempotency-Key + If-Match; returns durable Operation receipt |
| DELETE | /v1/imports/{restore_id} | Discard an unactivated staging restore after explicit confirmation with Idempotency-Key + If-Match |

### 6.1 Snapshot preparation request and state

`POST /v1/exports/snapshots` requires `Idempotency-Key` and a JSON request with:
- `backup_id`: UUIDv7 created by IDIOS;
- `barrier_id`: UUIDv7 shared by every product participating in this capture attempt;
- `profile_id`: the exact owner profile selected by the coordinator;
- `include_external_reference_ids`: optional explicit list of external-reference IDs the user selected for inclusion.

The request conforms to [product-backup-snapshot-request.schema.json](../../schemas/product-backup-snapshot-request.schema.json). The owner returns a durable Operation ID and, when ready, a snapshot ID. A ready snapshot reports `product_id`, `product_version`, `profile_id`, `snapshot_at`, `stream_epoch`, `watermark_sequence`, export-format version, export artifact size/SHA-256, reference-index size/SHA-256, content inventory summary, and snapshot expiry. The snapshot ID is not a bearer token; every status, artifact, reference-index, and release request is authenticated over private IPC and checked against the exact profile.

The database view, managed-content inventory, outgoing reference index, owned-object inventory and retained tombstones MUST be derived from one owner-side consistency boundary. The owner pins the exact immutable managed-content generations or makes a stable copy before returning ready. It MUST NOT expose a moving export. `GET .../reference-index` streams the content-free [product-backup-reference-index.schema.json](../../schemas/product-backup-reference-index.schema.json) document captured at that same boundary. The export archive and reference index are each independently checksummed. Artifact and reference-index GET/HEAD responses use a strong SHA-256 ETag and exact Content-Length; GET supports single byte ranges with 206/416 and strong If-Range semantics, and resumes only the same immutable snapshot artifact under ADR-0037. HEAD returns metadata only and does not consume an egress-stream slot.

### 6.2 Bounded cross-product capture

IDIOS dispatches the three product prepare requests concurrently. The capture window is measured by IDIOS's monotonic clock from immediately before the first dispatch until all required products are ready or the 30-second deadline closes the attempt. It MUST be no greater than 30,000 ms. For a PARTIAL candidate, it ends at the attempt closure/deadline and includes only snapshots ready before closure. This duration is a conservative upper bound on the skew between independent product capture points; `snapshot_at` values are descriptive UTC timestamps, not the clock used to calculate the bound.

There is no distributed database transaction and no global write lock. Each product resumes normal writes immediately after its own immutable local snapshot and managed-content inventory are pinned. Later writes do not mutate that snapshot. Long-running Operations/Tasks are exported exactly as they stood at the captured event watermark; subsequent transitions belong to later state.

All snapshots in one candidate use the same `backup_id` and `barrier_id`; a coordinator retry MUST use a new barrier ID and MUST NOT combine products from different attempts. The window closes when all required products are ready or at the 30-second deadline; partial candidates include only snapshots ready before closure. If not all products are ready within 30 seconds, IDIOS may retry once with a new barrier ID; it releases prior-attempt snapshots before retry and rejects/releases late responses. If retry also fails, only snapshots that became ready within that retry's 30-second window may be retained for a PARTIAL archive after explicit user confirmation. Missing/invalid reference indexes are listed in the coordinator report's `unavailable_indexes`; the report itself must be produced and checksummed or no 1.1.0 archive is published. Snapshots from separate attempts are never mixed.

### 6.3 Reference reconciliation and backup status

Each product index contains the stable IDs/types/versions of objects included in its snapshot, cross-product references originating in its records, and retained content-free tombstones. It contains no object body, PDF bytes, raw path, credentials or secret. IDIOS compares outgoing references against the included target product/profile index from the same barrier; it MUST NOT perform later live lookups and claim that they describe the earlier snapshot.

Target states are:
- `present`: target object is in the captured owner index;
- `version_changed`: target exists, but differs from the source's optional expected object version;
- `known_deleted`: target is absent and an owner tombstone exists in the captured target index;
- `unresolved`: target is absent and no retained tombstone proves its deletion;
- `out_of_scope`: target profile was not part of this archive's selected profile set.

IDIOS stores all results in `coordinator/reference-reconciliation.json`, validates it against [backup-reference-reconciliation.schema.json](../../schemas/backup-reference-reconciliation.schema.json), and includes its size/SHA-256 in the archive artifact inventory. The report lists any unavailable/invalid product reference indexes separately; it never equates an uninspected index with zero references. A known-deleted reference is faithfully preserved and does not by itself make the archive PARTIAL. Version-changed is reported but remains resolvable. Any unresolved/out-of-scope reference makes the archive PARTIAL; dropping the source reference is forbidden.

A COMPLETE archive requires all three complete product exports, all product-managed content, a capture window no greater than 30 seconds, valid snapshot reference indexes/report, zero unavailable indexes and zero unresolved/out-of-scope references. A PARTIAL archive lists every missing product, content item, or unresolved/out-of-scope reference. External references are a separate portability dimension: a COMPLETE archive may be `external-dependencies` when external files are omitted or unavailable, provided their status is listed. Missing product-managed bytes always make it PARTIAL.

### 6.4 Restore and event continuity

Restore validates all product exports, reference indexes, the capture metadata and reconciliation report before activation. IDIOS creates its new workspace profile and asks each included product owner to allocate a new staging profile, collecting every target profile ID before importing any product records. It builds the complete [profile-restore-mapping.schema.json](../../schemas/profile-restore-mapping.schema.json) source-to-target mapping, including the IDIOS workspace/profile mapping, and supplies that same mapping to each owner with its restore request. Each owner rewrites only the cross-product profile references in its own records that are covered by the map. Each owner imports only its own archive to its new staging profile. Known-deleted references remain stale/deleted and are not recreated. Unresolved references remain visible as unresolved; they are not silently dropped or followed by cascading deletion.

The source `stream_epoch` and `watermark_sequence` describe the backup cut. Profile restore identity remapping follows §§2.3 and the [profile-restore-mapping schema](../../schemas/profile-restore-mapping.schema.json): IDIOS allocates its target workspace, collects new owner-generated target profile IDs from Shelf/Viraz before import, and passes the complete source-to-target map to each owner. An owner may preserve an active event cursor lineage only if it restores the matching event log and proves sequence continuity. Otherwise it rotates its event epoch on restore under ADR-0030 and consumers resynchronize. The backup coordinator does not assume that copying a watermark alone makes an event cursor valid.

Restore is staged into new product profiles. IDIOS activates the integrated workspace only after every required product restore and final cross-product reference checks pass. A PARTIAL archive may be staged for inspection/extraction after explicit user action but cannot activate as a complete integrated workspace in v1. The APIs never expose private database files.


## 7. Shelf v1 integration API

Shelf is the provider and sole owner. IDIOS is an integrated consumer and same-owner host.

| Method | Path | Purpose |
|---|---|---|
| GET | /v1/library | Library profile, summary, and document-transfer capability limits |
| GET | /v1/documents | Paginated document metadata |
| POST | /v1/documents/imports | Create a durable resumable import session and its Shelf Operation |
| GET | /v1/documents/imports/{import_id} | Read authoritative session state and received chunk ranges; returns session ETag |
| PUT | /v1/documents/imports/{import_id}/chunks/{index} | Stream one independently checksummed binary chunk with Idempotency-Key bound to exact import/index/body digest |
| POST | /v1/documents/imports/{import_id}/complete | Verify and commit the complete PDF with Idempotency-Key + If-Match against import-session ETag |
| DELETE | /v1/documents/imports/{import_id} | Cancel an uncommitted import with Idempotency-Key + If-Match and clean its staging data |
| GET | /v1/documents/{document_id} | Document metadata and state |
| GET/HEAD | /v1/documents/{document_id}/content | Stream full PDF or one HTTP byte range; HEAD returns metadata only |
| POST | /v1/documents/{document_id}/open | Record/open a reading session and return a canonical Shelf deep link 
| POST | /v1/deep-links/resolve | Resolve a canonical or supported legacy Shelf URI into an authorized typed navigation target |
| GET | /v1/documents/{document_id}/progress | Current reading progress |
| PUT | /v1/documents/{document_id}/progress | Replace progress using Idempotency-Key and mandatory If-Match optimistic concurrency |
| GET/POST | /v1/annotations | List annotations (read-only) / create annotation (Idempotency-Key) |
| PATCH/DELETE | /v1/annotations/{annotation_id} | Update/delete annotation with Idempotency-Key and mandatory If-Match |
| GET/POST | /v1/bookmarks | List bookmarks (read-only) / create bookmark (Idempotency-Key) |
| GET/POST | /v1/quotes | List quotes (read-only) / create quote (Idempotency-Key) |
| POST | /v1/search | Search Shelf-owned library and Reader records |
| GET | /v1/events | Bounded SSE event stream for documents, annotations, quotes, bookmarks, progress and deletion; ADR-0037 limits concurrency, queue bytes and lifetime |

### 7.1 Document transfer

The `GET /v1/library` response includes `document_transfer` limits: `chunk_size_bytes=4194304`, `max_import_bytes` (effective per-profile policy), `max_parallel_chunks_per_import=4`, `max_active_import_sessions_per_profile=2`, `max_parallel_chunks_per_profile=8`, `session_idle_ttl_seconds=86400`, `session_max_ttl_seconds=259200`, `range_supported=true`, and `single_range_only=true`. The common profile ceilings are discoverable from `/.well-known/stream-limits.json`; Shelf may report lower effective values.

Import creation requires `Idempotency-Key`. It returns a durable Shelf Operation ID and an import session. The session persists across Shelf runtime restarts. Chunks are zero-based, fixed-size except the final chunk, and use `Idempotency-Key`, `Content-Range`, exact `Content-Length`, `Content-Type: application/octet-stream`, and a 64-character lowercase-hex `X-Chunk-SHA256`. Each chunk key is bound to the exact import ID/index and byte digest; replaying the identical chunk is safe, but a different payload for an already accepted index returns 409 `chunk_conflict`. The server verifies each chunk before recording it. Up to four chunks per import may be in flight; no more than two import sessions and eight chunk request bodies may be active per profile. Upload receive buffering is limited to 64 KiB per request and 512 KiB per profile. Status reports compressed received chunk-index ranges. The same accepted chunk is idempotent; different bytes at the same accepted index return 409. A dropped, unaccepted in-progress chunk is discarded and may be retried.

One import session represents one durable Operation from creation to terminal state. Chunk requests update that Operation's durable transfer progress; they do not create one Operation per chunk. Completion and cancellation require Idempotency-Key and are idempotent transitions on the same import/Operation identity. Shelf calculates whole-file SHA-256, compares an optional expected client hash, validates PDF structure, and atomically/recoverably commits bytes plus document metadata before assigning the visible UUIDv7 document ID. A failed/incomplete upload never appears as a complete Document. Staging expires 24 hours after the last newly accepted, verified chunk and no later than 72 hours after creation; status polling and duplicate-chunk retries do not extend the idle TTL. Expiry fails the import Operation with effect_status=none and triggers idempotent cleanup. An ambiguous post-crash commit remains outcome_unknown and is resolved on the same Operation, never by creating a second import.

Content reads use a strong byte-derived ETag, `Accept-Ranges: bytes`, exact `Content-Length`, and `Content-Range` for 206 responses. A satisfiable single byte range returns 206; a valid unsatisfiable range returns 416 with `Content-Range: bytes */<total>`. Malformed or multi-range requests are ignored and served as a full 200 response. `If-Match`, `If-None-Match`, and strong-`If-Range` semantics are defined by ADR-0031. Shelf streams with bounded buffers and backpressure under [ADR-0037](../decisions/ADR-0037-stream-backpressure-and-resource-quotas.md); at most four document-content responses are concurrent per profile. The integrated IDIOS proxy enforces its own 256 KiB per-stream/2 MiB per-profile buffer ceilings, propagates backpressure, and preserves exact byte and validator semantics without full-document buffering or content transformation.

Document bytes are immutable after commit. Replacing the content creates a new document ID rather than changing the bytes behind existing references or ETags. Identical hashes do not merge distinct import intents, although Shelf may deduplicate physical storage internally. The import request/session machine-readable forms are [shelf-document-import-request.schema.json](../../schemas/shelf-document-import-request.schema.json) and [shelf-document-import-session.schema.json](../../schemas/shelf-document-import-session.schema.json). Full normative behavior is in [ADR-0031](../decisions/ADR-0031-shelf-document-transfer.md).

### 7.2 Shelf identities and events

Page indexes are zero-based. Document, annotation, bookmark, quote, and reading-session IDs are stable UUIDv7 identifiers.

Canonical v1 deep links bind every object to its Shelf profile:
- `shelf://document/{document_id}?profile_id={profile_id}&page={zero_based_page}`
- `shelf://document/{document_id}?profile_id={profile_id}` (saved reading position)
- `shelf://annotation/{annotation_id}?profile_id={profile_id}`
- `shelf://quote/{quote_id}?profile_id={profile_id}`

Shelf owns the `shelf://` OS URI scheme. The integrated IDIOS UI uses same-origin routes (`/shelf/open/{document|annotation|quote}/{object_id}?profile_id=...`) and resolves through the Shelf API over private IPC; it does not register a competing OS handler. Standalone Shelf web/PWA uses relative `/open/{document|annotation|quote}/{object_id}` routes on its own origin. All three entry points use the same owner resolver. Legacy links without `profile_id` resolve automatically only when exactly one accessible Shelf profile exists; otherwise the user must select explicitly. See [ADR-0032](../decisions/ADR-0032-shelf-deep-link-resolution.md).

The resolver route is read-only and returns a typed target, not a redirect URL or access token. Document links open at the supplied zero-based page, otherwise saved progress/page zero. Annotation and quote links open their Shelf-owned parent document and focus the owner's stored anchor. Missing external sources remain resolvable metadata with a repair/permission state; deleted resources return a stale/deleted result; unavailable Shelf runtime is retryable and is never misreported as deletion. A reference, URI, profile ID, or object ID never grants access.

Shelf events include document.created, document.updated, document.deleted, annotation.created, annotation.updated, annotation.deleted, bookmark.changed, quote.changed, and reading_progress.changed. Events contain IDs and version markers, not PDF bytes or full private note text. Import progress may be ephemeral; document.created is emitted only after the canonical document commit succeeds.

An imported source is managed by Shelf. An external source remains external and may become unavailable. Deleting a Shelf record does not delete an external file. IDIOS stores only a cross-product reference and an optional non-authoritative display snapshot.

## 8. Viraz assistant API and IDIOS host-capability API

The two directions are separate contracts hosted by different products. **Viraz owns the assistant API. IDIOS owns the workspace-capability API.** The API that authorizes or mutates IDIOS resources is served by the IDIOS host over its private product IPC endpoint; it is not a Viraz endpoint.

### 8.1 Viraz-owned assistant API

Viraz is the provider. IDIOS is an integrated consumer and UI host.

| Method | Path | Purpose |
|---|---|---|
| GET | /v1/assistant/profile | Assistant identity and available interfaces |
| POST | /v1/sessions | Create an assistant session with Idempotency-Key and durable Operation receipt |
| GET | /v1/sessions/{session_id} | Read session state |
| POST | /v1/sessions/{session_id}/turns | Submit a user turn with Idempotency-Key and receive durable Task/Operation receipt |
| GET | /v1/tasks/{task_id} | Query durable task state |
| POST | /v1/tasks/{task_id}/cancel | Request cancellation with Idempotency-Key |
| GET | /v1/events | Bounded SSE stream for session, task, approval and lifecycle events; ephemeral token/progress output may be coalesced or dropped |

Creating a Viraz session is a durable side effect and requires Idempotency-Key; it returns a durable Operation receipt and the owner-generated session ID. Submitting a turn also requires Idempotency-Key and returns the same Task/turn receipt on replay. Cancellation requests require Idempotency-Key and remain cancellation requests, not proof of rollback. Creating a Viraz session does not automatically grant workspace context. Its initial workspace context is empty. IDIOS may attach an explicit context-grant reference to the session only after a user-selected grant has been created by the IDIOS host. Event-stream disconnect does not cancel the Viraz Task or Nodecode turn; token deltas are ephemeral and final Task/session state is authoritative. Viraz bounds its Nodecode RPC receive queue and exposes only the bounded Viraz event lane under ADR-0037.

### 8.2 IDIOS-owned host-capability API

IDIOS is the provider and system of record for its own workspace resources. Viraz is a consumer of this API. These routes are served by the **IDIOS host**, on the private product-integration IPC endpoint. They are not served by the Viraz runtime and are never exposed directly to browser JavaScript.

| Method | Path | Purpose |
|---|---|---|
| GET | /v1/integrations/viraz/host/operations | List the closed, versioned IDIOS operation registry and enabled entries for this IDIOS build |
| POST | /v1/integrations/viraz/host/scopes | Create a narrowly scoped grant after explicit owner selection/approval; requires Idempotency-Key |
| GET | /v1/integrations/viraz/host/scopes/{scope_id} | Read grant state, effective scope, expiry and revocation status |
| DELETE | /v1/integrations/viraz/host/scopes/{scope_id} | Revoke a grant with Idempotency-Key |
| POST | /v1/integrations/viraz/host/operations | Request one typed IDIOS operation using a valid grant and Idempotency-Key |
| GET | /v1/integrations/viraz/host/operations/{operation_id} | Read durable operation state and result |
| POST | /v1/integrations/viraz/host/operations/{operation_id}/cancel | Request cancellation with Idempotency-Key where supported |

A scope grant is created by IDIOS, never by Nodecode or a model. It is bound to the authenticated Viraz product peer, the IDIOS workspace profile, the Viraz profile, one Viraz session, an explicit set of resource references and/or named collection scopes, exact operation IDs, and permitted data classifications, a policy/grant generation, and an expiry. Wildcard resource access is not a valid grant. A grant can be revoked before its expiry; revocation blocks new operations and cancels in-flight work where cancellation is still safe. The owner selects exact resources or named collection scopes and exact operation IDs; wildcard scopes are forbidden. Collection scopes are explicitly named and bounded, with issue collections restricted to one exact project. The opaque handle has at least 256 bits of entropy, is delivered only over private IPC, and is never exposed to browser JavaScript, URLs, model context, argv, Nodecode/Cells, or logs. The maximum absolute grant lifetime is 30 minutes with no silent renewal. Grants are invalidated by session termination, profile switch, runtime/policy generation change, owner revocation, or peer loss beyond the attachment lease. Grant and decision schema details are in [ADR-0027](../decisions/ADR-0027-session-bound-workspace-grants-and-operation-decisions.md).

The normal hand-off is:

1. Viraz creates a session and obtains its stable session ID.
2. The owner selects the exact IDIOS context/resources and permitted operation categories in the IDIOS interface.
3. The IDIOS host validates that selection and creates a grant bound to that Viraz session and authenticated peer. The opaque grant handle is delivered to the Viraz process over private IPC; the browser never receives it.
4. Viraz may request typed operations using the grant handle. Each request is independently validated by IDIOS at execution time.
5. IDIOS resolves the operation in its explicit capability registry, validates the operation-specific schema, re-reads current resource state, and re-evaluates authorization and data classification.
6. Before the operation request, IDIOS issues a one-time challenge bound to the exact canonical operation and request digest. Viraz returns an allow/deny decision assertion on the same authenticated IPC connection, echoing the challenge nonce and binding the decision to that challenge, peer instance, grant, session, task, runtime generation, resource, and policy version. IDIOS rejects replay, mismatch, expiry, or missing decisions. This is an authenticated-peer assertion under ADR-0025, not a digital signature or proof of executable identity. See [ADR-0027](../decisions/ADR-0027-session-bound-workspace-grants-and-operation-decisions.md).
7. IDIOS executes the operation through the owning domain Application service and returns a durable operation ID and truthful state/result.

The grant, challenge, and Viraz decision assertion envelopes are described by [workspace-capability-grant](../../schemas/workspace-capability-grant.schema.json), [viraz-policy-decision-challenge](../../schemas/viraz-policy-decision-challenge.schema.json), and [viraz-policy-decision](../../schemas/viraz-policy-decision.schema.json). The operation request envelope is described by the host-capability-request schema. It contains no caller-authoritative risk, classification, approval, or summary fields. IDIOS derives effective classification and risk from the closed registry, target resource and typed arguments, and generates canonical confirmation text. The v1 allowlist and per-operation policy are normative in [Host Operation Registry v1](host-operation-registry.md) and [ADR-0028](../decisions/ADR-0028-idios-host-operation-registry.md). Unknown operation IDs, unsupported contract versions, invalid schemas, expired/revoked grants, stale policy generations, replayed decisions and unauthorized resources fail closed.

The operation registry is IDIOS-owned and closed for v1. Every operation has a stable operation ID, contract version, typed request/result schemas, allowed target kinds, required grant scope, host-derived classification/risk/confirmation policy, idempotency and cancellation semantics, bounded sizes/deadline, and audit category. The host resolves the owning IDIOS Application service; it never exposes generic SQL, arbitrary shell, unrestricted file paths, arbitrary network access, secret retrieval, or untyped execution.

IDIOS never gives Viraz direct database access, a raw workspace directory, or ambient credentials. Viraz never becomes the source of truth for IDIOS-owned records. The request's resource reference is an identifier, not a permission.

### 8.3 Integrated UI asset delivery

The standalone products own their UI source and build outputs. An integrated browser UI is optional per product release: Shelf provides its integrated Reader surface; Viraz may provide an integrated assistant surface when that surface is included in the selected release. A product without an integrated UI manifest remains API-only; IDIOS does not infer a UI from files found in an installation directory.

The canonical contract is [ADR-0033](../decisions/ADR-0033-integrated-ui-asset-contract.md) and [integrated-ui-asset-manifest.schema.json](../../schemas/integrated-ui-asset-manifest.schema.json).

#### Product and route ownership

| Product | UI routes | API proxy | Static asset prefix |
|---|---|---|---|
| Shelf | `/shelf` | `/api/integrations/shelf/` | `/integrations/shelf/{build_id}/sha256/{digest}/` |
| Viraz | `/viraz` | `/api/integrations/viraz/` | `/integrations/viraz/{build_id}/sha256/{digest}/` |

- IDIOS owns the HTML shell, global navigation, authentication, workspace/profile selection, cross-product navigation, host routes, same-origin routing, and security headers.
- A product owns only its fixed feature route subtree and its mountable module/stylesheet entrypoints. Product UI never supplies a top-level HTML document or replaces the host shell.
- Product routes are reserved by the host and may not overlap one another or IDIOS-reserved routes. Direct navigation/reload returns the IDIOS shell and revalidates the selected product build.
- The API prefixes above are same-origin host routes. The host checks browser session, Host/Origin and CSRF requirements, then proxies authorized requests over private OS IPC. Browser code never sees IPC addresses, socket/pipe handles, OS peer credentials, or reusable product tokens.

#### Manifest and exact build identity

Each UI-enabled product artifact contains `ui-manifest.json`. The IDIOS signed product lock pins its package-relative path, byte size, SHA-256, `idios.integrated-ui` contract ID and contract version. The product descriptor advertises `idios.integrated-ui` in `supported_contracts`; the optional `/.well-known/integrated-ui.json` response supplies the exact UI contract version and manifest SHA-256. The UI manifest also identifies product ID/version/build ID, product-integration contract version, fixed route/API prefixes, entrypoints, every transitive asset, and the fixed host security profile.

Before an integrated UI is enabled, IDIOS verifies the signed release lock, exact product artifact digest, UI-manifest digest, product/build/contract equality with both runtime descriptors, every asset's byte size/SHA-256, safe package-relative paths, allowed MIME types, complete asset graph and entrypoint references. The lock is the trust root; a live product descriptor or manifest cannot self-authorize a bundle. IDIOS computes browser Subresource Integrity metadata from the verified bytes for module/style entrypoints and serves only declared assets.

A missing manifest means no integrated UI. A missing/mismatched advertised UI contract, UI runtime descriptor, manifest, entrypoint, or asset disables the affected product UI with a safe `integration_ui_unavailable` or `integration_ui_integrity_failed` state. No floating `latest` asset, partial build, or unpinned fallback is loaded. A valid product runtime/API may remain available to non-UI clients when only its UI surface is disabled.

#### Asset URLs, headers, cache and CSP

The host constructs immutable asset URLs as:

`/integrations/{product_id}/{build_id}/sha256/{asset_sha256}/{asset_path}`

Successful asset responses include the manifest-declared Content-Type, exact Content-Length, strong digest ETag, `X-Content-Type-Options: nosniff`, `Cross-Origin-Resource-Policy: same-origin`, and `Cache-Control: private, max-age=31536000, immutable, no-transform`. The host never dynamically transforms an asset after integrity verification. A changed byte sequence must have a new digest URL. Old assets remain available while referenced by an active or rollback-eligible release or live UI session.

The IDIOS host emits the final enforced CSP; product manifests cannot add arbitrary sources or directives. The v1 policy is:

`default-src 'self'; script-src 'self'; style-src 'self'; img-src 'self'; font-src 'self'; connect-src 'self'; worker-src 'self' blob:; frame-src 'none'; object-src 'none'; base-uri 'self'; form-action 'self'; frame-ancestors 'none'`

No remote UI scripts, styles, fonts, images, frames or browser-side provider calls are permitted. No `unsafe-inline`, `unsafe-eval`, wildcard origin, data-script, plugin object or third-party iframe is permitted. Browser provider access is mediated by the owning backend/provider adapter. Local PDF.js workers must be declared assets or host-approved blob workers. A future requirement for another CSP source needs a separate security decision.

Integrated bundles may not ship/register a service worker. The IDIOS host does not emit `Service-Worker-Allowed` for integrated assets. Standalone Shelf PWA remains on its own origin and is governed by Shelf's standalone web contract.

| Resource | Cache behavior |
|---|---|
| Hashed, verified static assets | `private, max-age=31536000, immutable, no-transform` |
| IDIOS HTML shell and product mount bootstrap | `no-store` |
| UI manifest, runtime descriptor, and integration-session descriptor | `no-store` |
| Product API responses | `no-store` by default |

An authenticated host-mediated session descriptor may expose non-secret presentation context such as product/build ID, selected profile ID, locale and enabled UI capabilities. It contains no grant handle, IPC credential, provider secret, raw path or workspace authorization token. It is not a bearer credential and is held in page memory only—not in URLs, localStorage, sessionStorage, IndexedDB, service-worker cache or logs. API authorization is rechecked by the host on every request.

#### Update and rollback

A product runtime and its integrated UI manifest/assets are one release unit for that product. Shelf and Viraz can still be updated independently of each other.

- Install a new build side-by-side; never overwrite active asset files.
- Verify lock, artifact, manifest, descriptor, assets and contract compatibility before exposure.
- Health-check the staged runtime and verify UI entrypoint/route readiness.
- Atomically promote the runtime, descriptor, UI manifest and asset set as one product integration generation.
- Existing pages bound to the old generation receive `409 integration_build_changed` on their next proxied interaction, discard in-memory bootstrap context, and reload through the IDIOS shell.
- If checks fail, keep or restore the previous runtime+UI generation together. Never pair a new runtime with old UI assets or old runtime with new UI assets.
- Keep the previous complete generation until the release/rollback policy makes it ineligible. A Shelf update failure does not roll back an independent Viraz generation, or vice versa.

This retains one coherent IDIOS origin without private UI package imports or version-skew between runtime and browser assets.

## 9. Identity and profile mapping

There is no shared multi-user account system.

- IDIOS owns a stable workspace_id.
- Shelf owns a stable shelf_profile_id; Viraz owns a stable viraz_profile_id.
- The IDIOS host stores corresponding product profile IDs for discovery and linking.
- A same-owner integration session is established by OS-authenticated local IPC and an expiring host session descriptor. It is not a shared login/password or reusable bearer token.
- The first release uses one default profile per OS user unless the user explicitly creates another profile.
- Cross-product references identify the owning product and its profile. They never imply access.

## 10. Lifecycle, leases, and failure behavior

- Runtime manager holds one per-profile lock/lease and exposes readiness only after migrations and integrity checks succeed.
- Clients acquire a lease and heartbeat every 10 seconds; a lease expires after 30 seconds without renewal.
- When the final lease is released, a 5-minute idle timer begins. An active task, open document stream, or pending durable write prevents shutdown.
- Runtime update is staged side-by-side, verified, started for a health check, and promoted only after readiness. Keep the previous binary until the first successful launch and data-integrity check.
- Shelf failure affects Reader features only. Viraz failure affects assistant features only. IDIOS-owned workflows remain usable.
- Viraz failure never bypasses IDIOS authorization; Shelf failure never causes IDIOS to create substitute authoritative Reader writes.
- On restart, query durable task/operation state before retrying. Never repeat a non-idempotent side effect on the assumption that a timeout means it did not happen.

## 11. Versioning and support

All contracts use SemVer:

- MAJOR: incompatible operation, field, lifecycle or security change.
- MINOR: backward-compatible operation/field/event addition.
- PATCH: backward-compatible clarification or correction.

Providers MUST ignore unknown optional fields and MUST NOT repurpose existing fields. Consumers MUST validate required fields and reject unknown enum values for security-sensitive decisions.

A provider supports the current major and the immediately previous major for 12 months after a new major is released. During that period it MUST provide a migration guide and conformance fixtures. A breaking security fix may shorten support only with a documented security advisory and a safe-disable path.

IDIOS pins exact Shelf and Viraz product versions, build IDs, and contract versions in its product lock manifest. A user-initiated product update is allowed only if the installed host contract range remains satisfied. Otherwise the previous compatible runtime remains active or the affected integration is disabled with an explanation.

## 12. Conformance gates

A product is not called integration-ready until automated tests prove:

1. Same OS-user/profile peer authentication and rejection of other users.
2. Version handshake, unknown-major rejection, and capability negotiation.
3. Process lease exclusivity, attach-to-existing, idle shutdown, and restart behavior.
4. Shelf data authority and same-library use from standalone and IDIOS without duplicate files/records.
5. Viraz context scoping, session-bound handles, operation authorization, approval and audit correlation.
6. Idempotency, optimistic concurrency, cancellation, backpressure, stale cursor and uncertain-outcome behavior.
7. Product-unavailable and incompatible-version isolation.
8. No IPC exposure on TCP/LAN and no secret in argv, URL, logs, or browser storage.
9. Product-owned export/import and integrated backup/restore.
10. Per-platform tests on supported Windows, Linux and macOS versions.
11. Verify RFC 9457 Problem Details schema, stable codes/statuses, request ID echo, mandatory retry directive, Retry-After, no API redirects, idempotency key fingerprint/replay/retention, If-Match/If-None-Match preconditions, pre-admission 408/429/503 versus uncertain 500/502/504, 202 Location/Operation polling, and every endpoint row in endpoint-error-retry-matrix.md.

Implementation issues: [IDIOS #170](https://github.com/Idios-hub/idios/issues/170), [Shelf #76](https://github.com/Idios-hub/shelf/issues/76), [Viraz #37](https://github.com/Idios-hub/viraz/issues/37).

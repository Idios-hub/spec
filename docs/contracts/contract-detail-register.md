# Cross-Product Contract Detail Register

**Status:** OPEN — specification work  
**Scope:** Fine-grained contract details for IDIOS, Shelf, and Viraz  
**Owner:** IDIOS system specification; each product owns its own implementation contract  
**Last reviewed:** 2026-12-30
**Tracking issue:** [spec #5 — Close P0 cross-product contract details before v1 wire freeze](https://github.com/Idios-hub/spec/issues/5)

## Purpose

The system-level product boundaries and transport direction are accepted. This register records details that are not yet sufficiently specified to freeze every wire contract or claim integration readiness.

This register does not authorize implementation. Rows may be resolved by an accepted ADR or explicit owner-approved contract; unresolved recommendations remain proposals, not accepted requirements.

## Priority meaning

- **P0 — contract blocker:** must be resolved before the affected protocol is frozen or the relevant integration is enabled.
- **P1 — release blocker:** may be designed after the first contract slice, but must be resolved before a production release relies on it.
- **P2 — follow-up:** can remain outside the first integration baseline if a safe limitation is documented.

## Open details

| ID | Priority | Area | Current gap | Owner(s) | Required resolution |
|---|---|---|---|---|---|
| CPD-001 | P0 | Local IPC peer identity | **RESOLVED — ADR-0025 accepted.** The interactive OS user is the local owner/trust principal; malicious same-user processes with full account privileges are outside the IPC guarantee. Other OS users, network peers and Nodecode/Cells remain in scope for independent controls. | IDIOS, Shelf, Viraz, spec | Enforce per-user endpoint/profile ACLs and authenticate the OS principal on every connection; document that this does not authenticate a signed product binary. Keep Nodecode/Cells behind their separate OS isolation boundary. |
| CPD-002 | P0 | Runtime single-writer / lease fencing | **RESOLVED — ADR-0026 accepted.** OS-held exclusive profile lock is the sole ownership authority; generation fences stale sessions/operations; client leases are liveness metadata only. | IDIOS runtime supervisor, Shelf, Viraz | Implement and prove per-platform lock, generation, crash/pause recovery, and fail-closed behavior; conformance remains pending. |
| CPD-003 | P0 | Viraz workspace grant lifecycle | **RESOLVED — ADR-0027 accepted.** IDIOS-issued explicit session grant, one-time operation-bound Viraz decision assertion, independent IDIOS authorization and owner confirmation. | IDIOS, Viraz, spec | Implement the grant/challenge lifecycle and audit correlation; implementation/conformance remains pending. |
| CPD-004 | P0 | Host operation registry | **RESOLVED — ADR-0028 accepted.** IDIOS exposes a closed, versioned allowlist with typed operation contracts; effective risk/classification/confirmation are host-derived. | IDIOS domains, Viraz, spec | Implement the registry and each enabled operation through its owning Application service; publish discovery and prove per-operation authorization/conformance. |
| CPD-005 | P0 | Operation/task outcome model | **RESOLVED — ADR-0029 accepted.** Every side-effecting command has a durable Operation; Tasks are separate orchestration records; cancellation, partial effects, outcome_unknown, retry safety and reconciliation are normative. | All product API owners | Implement owner-scoped durable records, transitions, idempotency and reconciliation; conformance remains pending. |
| CPD-006 | P0 | Event replay and resynchronization | **RESOLVED — ADR-0030 accepted.** Per-profile event sequence/epoch, opaque scope-bound cursors, at-least-once delivery, durable/ephemeral separation, snapshot watermark, staged snapshot installation, replay handoff, retention and restore behavior are normative. | IDIOS, Shelf, Viraz | Implement owner-specific event logs and snapshot APIs; prove crash-safe replay, scope enforcement, retention and recovery conformance. |
| CPD-007 | P0 | Shelf document transfer | **RESOLVED — ADR-0031 accepted.** Immutable PDF byte-range reads and resumable, checksummed import sessions are normative. | Shelf, IDIOS, spec | Implement the import/read protocols and prove browser, crash-recovery, checksum, cleanup and proxy conformance; implementation remains pending. |
| CPD-008 | P1 | Deep-link resolution | **RESOLVED — ADR-0032 accepted.** Canonical profile-bound Shelf URIs, one owner-side resolver, Shelf-owned OS scheme registration, IDIOS same-origin route, standalone browser route, and stale/unavailable behavior are normative. | Shelf, IDIOS, spec | Implement the resolver and per-shell dispatch; prove OS handler, malformed URI, multi-profile, deleted target, browser/PWA and same-origin conformance. |
| CPD-009 | P1 | Integrated UI asset contract | **RESOLVED — ADR-0033 accepted.** Optional per-product UI manifests, signed-lock/runtime-descriptor binding, complete asset hashes, immutable URLs, fixed route/API prefixes, cache, CSP, bootstrap and runtime/UI atomic rollback are normative. | IDIOS, Shelf, Viraz, spec | Publish manifests for UI-enabled builds and prove signature/hash, MIME/path, CSP, browser cache, route, update and rollback conformance; implementation remains pending. |
| CPD-010 | P1 | Cross-product backup consistency | **RESOLVED — ADR-0034 accepted.** Backup 1.1 uses bounded per-product snapshots (30-second maximum skew, no global atomic claim), per-product event watermarks, pinned managed content, and snapshot-bound reference/tombstone reconciliation. | IDIOS, Shelf, Viraz, spec | Implement owner snapshot/reference-index export, coordinator reconciliation/report, truthful COMPLETE/PARTIAL rules, and staged restore; prove concurrency, crash, deletion, missing-product and recovery conformance. |
| CPD-011 | P1 | Product profile lifecycle | **RESOLVED — ADR-0035 accepted.** Multiple owner-managed profiles are supported per product; an IDIOS workspace is its IDIOS profile and has explicit one-to-one Shelf/Viraz profile bindings. Owner-side catalogs, create/rename/default/archive/Trash/restore/purge, selection, detach/delete semantics and restore profile-ID remapping are normative. | IDIOS, Shelf, Viraz, spec | Implement each owner profile catalog/lifecycle API, IDIOS binding persistence/selection and safe deletion/restore remapping; prove profile isolation, binding uniqueness, standalone attachment, migration, deletion recovery and multi-profile conformance. |
| CPD-012 | P1 | Common HTTP/error and retry map | **RESOLVED — ADR-0036 accepted.** RFC 9457 error envelope, stable status/code taxonomy, mandatory retry directives, pre-admission versus post-dispatch certainty, Idempotency-Key scope/fingerprint/retention, If-Match/If-None-Match, Retry-After, control-plane deadlines, and route-by-route retry/error behavior are normative. | IDIOS, Shelf, Viraz, spec | Implement the common Problem Details response and each endpoint matrix row; prove same-key replay, conflicting-key rejection, conditional concurrency, pre/post-admission failures, unknown-outcome recovery, deadlines, redaction and retry/backoff conformance. |
| CPD-013 | P1 | Stream backpressure and quotas | **RESOLVED — ADR-0037 accepted.** Per-profile concurrency ceilings, queue/buffer bounds, timeouts, slow-consumer policy, stream discovery, disconnect semantics and class-specific resume behavior are normative. | IDIOS, Shelf, Viraz | Implement provider and proxy accounting, bounded buffers, effective-limit discovery, slow-consumer handling, Range/cursor resume and disconnect isolation; prove cross-platform conformance. |
| CPD-014 | P1 | Product discovery integrity | **RESOLVED — ADR-0038 accepted.** Signed lock schema 1.2.0, Ed25519/JCS detached signature, exact launch-image pins, OS-derived live peer-image verification, same-connection runtime identity and fail-closed mismatch behavior are normative. | IDIOS supervisor, Shelf, Viraz, spec | Implement release-key rotation/signature verification, launch-image and process-handle inspection on each OS, runtime-identity endpoint, standalone exact-build attach, and mismatch/generation fencing; prove cross-platform conformance. |
| CPD-015 | P2 | Event-to-UI projection freshness | The contracts say IDIOS refreshes display snapshots but do not define allowed staleness, coalescing, offline UX, or reconciliation cadence. | IDIOS, Shelf | Define user-visible freshness states and when a display snapshot must be revalidated before action. |

## Existing decisions that must not be reopened accidentally

The gaps above do not reopen these accepted architecture choices:
- IDIOS remains a Go modular monolith and the integrated host/composition root.
- Shelf and Viraz remain independent products with separate persistence and lifecycles.
- Nodecode remains the upstream agent runtime consumed by Viraz, not by IDIOS.
- Product-to-product IPC uses HTTP/1.1 semantics over private OS IPC; no TCP fallback.
- Browser traffic reaches product integrations through the IDIOS same-origin host/proxy; browser code never receives private IPC handles.
- Shelf owns canonical Reader data and IDIOS uses stable public references.
- Viraz owns assistant data/policy; IDIOS independently authorizes access to IDIOS-owned workspace resources.
- Nodecode model-driven host automation remains blocked until per-OS isolation proof.
- Product-owned export/import is coordinated by IDIOS without cross-product database access.

## Review workflow

For each item:
1. Inspect the affected product's current specification and verified repository state.
2. Write the concrete alternatives and their trade-offs.
3. Identify which product owns the source of truth and enforcement.
4. Obtain owner approval for any new binding choice.
5. Update the canonical contract and relevant schemas.
6. Update the product-specific specification and contract catalog.
7. Record conformance evidence as future implementation work; do not claim it exists while only specified.

The current working mode is specification and architecture only.

## Technical references for CPD-001

These sources establish what the platform primitives expose and inform the accepted OS-user trust boundary:

- Linux [unix(7)](https://www.man7.org/linux/man-pages/man7/unix.7.html): SO_PEERCRED returns the connected peer process credentials in a ucred structure, including process/user/group identity at connection time.
- Windows [GetNamedPipeClientProcessId](https://learn.microsoft.com/en-us/windows/win32/api/winbase/nf-winbase-getnamedpipeclientprocessid): retrieves the client PID for a named-pipe instance. Microsoft's [Named Pipes overview](https://learn.microsoft.com/en-us/windows/win32/ipc/named-pipes) explains that any process may act as a named-pipe client/server subject to the pipe's security checks; PID alone is not proof of executable identity.
- macOS [getpeereid(3)](https://developer.apple.com/library/archive/documentation/System/Conceptual/ManPages_iPhoneOS/man3/getpeereid.3.html): returns effective UID/GID of a Unix-domain peer. Apple's [XPC peer PID API](https://developer.apple.com/documentation/xpc/xpc_connection_get_pid%28_%3A%29) exposes a PID for XPC connections and explicitly warns that PIDs can become stale/recycled; XPC is an alternative to evaluate, not a change to the currently selected Unix-domain-socket transport.

**Decision recorded in ADR-0025:** the required first-release IPC principal is the interactive OS user, not an independently verified product process or signed binary. Do not equate any single PID with a stable product identity. Stronger same-user process/build isolation remains a possible future hardening decision, not a v1 guarantee.


## Contract design analysis

The following notes narrow the decision space. They are recommendations for owner review, not accepted architecture decisions.

### CPD-001 — Accepted local IPC trust boundary

The selected socket/pipe ACLs establish a local OS-user boundary. The platform primitives differ:

| Platform | Selected IPC primitive | Peer information available from the referenced primitive | Limitation relevant to this decision |
|---|---|---|---|
| Linux | Unix domain socket | SO_PEERCRED returns a connected peer's PID, UID and GID credentials | PID identifies a process instance, not a durable signed product identity. UID alone groups all processes of the same user. |
| Windows | Named pipe | Pipe ACL and client-token impersonation support OS access checks; GetNamedPipeClientProcessId returns the client PID | A user-SID ACL allows processes running as that user. PID alone does not establish the executable's trusted identity. |
| macOS | Unix domain socket | getpeereid returns the peer's effective UID and GID | This primitive does not provide a product-binary identity. XPC has richer peer information/entitlement APIs, but replacing the selected UDS transport would be a separate decision. |

Alternatives considered:

- **A — OS-user trust boundary:** Processes running as the same interactive OS user are part of the owner's trust domain. The product IPC boundary protects against other OS users and accidental remote access, not malicious code already running as the owner. Under this model, UID/SID ACLs are the primary peer boundary; the system must state this limitation plainly.
- **B — product-process identity boundary:** Same-user processes that are not an approved IDIOS/Shelf/Viraz build must be rejected. This requires platform-specific process/build verification and race-resistant binding to the live IPC connection. PID checks alone are insufficient.
- **C — separate service identities:** Each product runtime or privileged broker runs under a distinct restricted OS identity/AppContainer/service entitlement. This creates a stronger OS boundary but increases installation, profile permissions, file ownership, update and support complexity.

**Accepted choice (ADR-0025):** select option A, the OS-user trust boundary. Processes running with the same interactive OS user's full privileges are within the owner's trust domain and are not distinguished as product binaries by the IPC layer. Other OS users and remote peers are rejected. Nodecode/Cells remain outside this trust boundary and must be denied product IPC, profile paths, credentials and host-control handles by their independent OS sandbox; the per-OS isolation gate remains mandatory.

### CPD-002 — Runtime lease and single-writer authority

The current 10-second heartbeat and 30-second lease expiry describe liveness, not sufficient split-brain prevention by themselves.

**Proposed recommendation:**
1. Hold an OS-enforced exclusive per-profile lock for the entire lifetime of the writable product runtime. The lock, not a heartbeat record or PID file, is the single-writer authority.
2. Keep the heartbeat lease as client attachment/liveness metadata and as the basis for the five-minute idle shutdown timer.
3. If heartbeats stop but the OS lock is still held, report the runtime as unresponsive/degraded; do not launch a second writer. Recovery requires verified termination/release of the lock or explicit owner action.
4. After acquiring the lock, increment a persisted profile-generation/fencing value. Bind new client sessions and write requests to that generation. Reject stale generations after a runtime replacement.
5. The same profile lock serializes schema migrations, restore activation, and any exclusive maintenance operation.
6. On process crash, the OS releases its held lock; the next runtime verifies the store, acquires the lock, increments generation, and only then advertises readiness.

The remaining decision is the exact platform mechanism and failure recovery UX. A lock file containing a PID is discovery metadata only; it is not the lock itself and must not be trusted as proof that a process is alive or dead.


### CPD-003 — Accepted session grant and per-operation decision

**Status: ACCEPTED — ADR-0027.** Three independent gates are mandatory: (1) an explicit IDIOS-issued access grant, (2) a one-time Viraz policy decision bound to the exact operation, and (3) IDIOS authorization plus any required IDIOS owner confirmation.

- IDIOS alone creates/revokes grants after the owner selects exact resource IDs, operation IDs, and a maximum data-classification level. Wildcards are forbidden.
- A grant is bound to authenticated Viraz peer connection/launch instance, workspace profile, Viraz profile/session, active runtime generation, policy generation, exact resources/operations, and expiry.
- Grant handle: at least 256 bits of cryptographic randomness; opaque; delivered only over private authenticated IPC; never exposed to browser JS, URLs, model context, argv, Nodecode/Cells, or logs. Store a verifier/hash where practical.
- Maximum absolute grant lifetime is 30 minutes. No silent renewal. Regrant requires owner selection/approval.
- Revoke on owner action, session termination, profile switch, runtime/policy generation change, or authenticated peer loss beyond the 30-second attachment lease.
- Before an operation request, IDIOS issues a single-use challenge bound to the authenticated IPC connection, grant/session/task/request IDs, runtime generation, operation ID, canonical arguments digest, resource identity/version, and maximum 60-second expiry.
- Viraz returns a typed allow/deny assertion on that same connection, including challenge/decision IDs, exact bound identifiers/digest, policy version, decision basis, and issue/expiry times. It is an authenticated-peer assertion, not a digital signature or proof of executable identity; this limitation follows ADR-0025.
- IDIOS accepts only a matching live challenge and active grant/session/generation; challenge and decision IDs are single-use. Any mismatch, replay, expiry, deny, or missing assertion fails closed.
- IDIOS independently resolves the operation registry, validates typed arguments, re-reads resource state, computes risk/classification, and applies its own policy. High/critical, destructive, irreversible, security/credential, and sensitive-data-egress operations require IDIOS-owned confirmation even if Viraz reports owner approval.
- The effective allow condition is: valid grant AND valid Viraz allow assertion AND IDIOS authorization AND any required IDIOS owner confirmation.
- Revocation blocks new work immediately; safe in-flight work is cancelled, otherwise reconciled under the operation-outcome contract. Audit records each gate and policy version without storing grant handles or sensitive arguments.

Schemas: [workspace-capability-grant](../../schemas/workspace-capability-grant.schema.json), [viraz-policy-decision-challenge](../../schemas/viraz-policy-decision-challenge.schema.json), and [viraz-policy-decision](../../schemas/viraz-policy-decision.schema.json). Full rationale: [ADR-0027](../decisions/ADR-0027-session-bound-workspace-grants-and-operation-decisions.md).

### CPD-006 — Accepted durable event replay and snapshot resynchronization

**Status: ACCEPTED — ADR-0030.** Each product owns an append-only per-profile durable event log with monotonically increasing sequence numbers within a stream epoch. Cursors are opaque and bound to the exact product/profile/epoch/subscription scope. Delivery is at least once; consumers deduplicate and never skip sequence gaps. Durable state-change events are distinct from ephemeral token/progress output.

A product creates a consistent immutable snapshot and captures its event high-watermark from the same consistency boundary. Consumers stage all pages, atomically install the completed projection, then replay after the returned watermark and continue on the same event stream. This avoids both snapshot-before-subscribe and subscribe-before-snapshot races. Epoch changes or expired cursors require a fresh snapshot; no global ordering or cross-product atomic snapshot is implied.

Normative details: [ADR-0030](../decisions/ADR-0030-durable-event-cursors-and-resynchronization.md), [Operation and Event Semantics](operation-semantics.md), [durable-event-envelope.schema.json](../../schemas/durable-event-envelope.schema.json), and [resync-snapshot.schema.json](../../schemas/resync-snapshot.schema.json).

**Conformance remains pending:** IDIOS, Shelf and Viraz must implement their own owner-scoped event logs/snapshot APIs and prove replay, retention, authorization and crash recovery. ADR-0037 now owns accepted stream quotas/backpressure; runtime implementation and conformance remain pending. CPD-015 owns user-visible projection freshness.

### CPD-007 — Accepted Shelf PDF content transfer

**Status: ACCEPTED — ADR-0031.** Shelf v1 uses immutable PDF representations with strong content-derived ETags and single byte-range reads; imports use durable owner-scoped sessions, fixed 4 MiB chunks, per-chunk SHA-256 verification, server-computed whole-object SHA-256, recoverable commit, and bounded cancellation/expiry cleanup.

- PDF reads support GET/HEAD, single `bytes` ranges, 206 for satisfiable ranges, 416 plus `Content-Range: bytes */N` for unsatisfiable ranges, strong ETags, If-Match/If-None-Match/If-Range, exact Content-Length, and bounded streaming. Multi-range and malformed Range requests are ignored and receive the full 200 representation.
- Content bytes are immutable after commit; replacing content creates a new UUIDv7 document identity. Same-hash imports remain distinct document records unless Shelf internally deduplicates physical storage.
- Import sessions persist across runtime restart, expire after 24 hours idle and 72 hours absolute, and are resumed from server-reported received chunk ranges. Every chunk has an exact Content-Range/length and required SHA-256 digest; accepted chunks cannot be overwritten with different bytes.
- One import is one durable Shelf Operation from session creation through commit/cancel/failure. Chunk PUTs update that Operation's durable progress; they do not create one Operation per chunk. Completion is idempotent by import/Operation identity and publishes a Document only after complete-byte and PDF validation plus recoverable content/metadata commit.
- Incomplete, cancelled, failed, and expired staging is private, never appears as a complete Document, and is removed by bounded idempotent cleanup. Browser access remains through the IDIOS same-origin proxy in integrated mode; no raw path or IPC endpoint is exposed.

Normative details: [ADR-0031](../decisions/ADR-0031-shelf-document-transfer.md), [Product Integration Contract](product-integration.md), [shelf-document-import-request.schema.json](../../schemas/shelf-document-import-request.schema.json), and [shelf-document-import-session.schema.json](../../schemas/shelf-document-import-session.schema.json).

**Conformance remains pending:** Shelf must prove interrupted upload/resume, duplicate/chunk-conflict handling, checksum mismatch rejection, crash recovery around commit, cleanup, PDF.js partial loading, exact HTTP headers and proxy streaming in actual browser builds. ADR-0037 now defines global stream quota ceilings and per-owner enforcement; runtime implementation and conformance remain pending. CPD-012 owns the wider endpoint retry/error matrix.

### CPD-010 — Accepted bounded cross-product backup consistency

**Status: ACCEPTED — ADR-0034.** Format `org.idios.workspace-backup` 1.1.0 uses independent owner snapshots captured within a coordinator-measured 30-second window. This is a conservative bound on cross-product snapshot skew, not a globally atomic instant or distributed transaction. Each product records its profile ID, snapshot ID/time, event stream epoch/watermark, immutable managed-content inventory and snapshot-bound reference/tombstone index. Normal writes continue after the local snapshot and content generations are pinned.

- IDIOS dispatches all three product snapshot requests concurrently. A retry uses a new barrier ID; snapshots from separate attempts are never mixed.
- Each owner streams its product export and content-free `reference-index.json` from the exact same consistency boundary. The index lists owned object IDs/versions, outgoing cross-product references and retained deletion tombstones. It contains no content bodies, paths, PDF bytes, secrets or credentials.
- IDIOS reconciles every outgoing reference against target-owner object/tombstone indexes from that same barrier; it never consults live state after capture to retroactively validate the backup.
- `present`, `version_changed`, and `known_deleted` targets are represented. Known deletion preserves a tombstone and does not by itself make the backup partial. Missing targets without a retained tombstone and references outside selected profiles are unresolved and force PARTIAL status.
- A COMPLETE archive requires all three complete product exports, all managed content, a capture window no greater than 30 seconds, verified artifact/index/report checksums, and zero unresolved/out-of-scope references. External dependencies are a separate portability dimension and may coexist with COMPLETE.
- If the full capture fails, the coordinator may retry once. After retry, a PARTIAL archive may be assembled only from snapshots in that one attempt and only after explicit user choice. Otherwise no integrated archive is published.
- Restore preserves known-deleted references, reports unresolved ones, and rotates an event epoch unless the matching event log/sequence continuity is restored and proven under ADR-0030.

Normative details: [ADR-0034](../decisions/ADR-0034-bounded-backup-consistency-and-reference-reconciliation.md), [Backup Format 1.1](backup-format.md), [Product Integration Contract §6](product-integration.md), [product-backup-snapshot-request.schema.json](../../schemas/product-backup-snapshot-request.schema.json), [product-backup-reference-index.schema.json](../../schemas/product-backup-reference-index.schema.json), [backup-reference-reconciliation.schema.json](../../schemas/backup-reference-reconciliation.schema.json), and [workspace-backup-manifest.schema.json](../../schemas/workspace-backup-manifest.schema.json).

**Conformance remains pending:** IDIOS/Shelf/Viraz must prove snapshot and reference-index boundary equality, immutable blob pinning during concurrent writes/deletes, ≤30-second dispatch/capture, tombstone/out-of-scope handling, reconciliation report integrity, partial backup UX, crash recovery, event-epoch restore behavior and staged cross-product restore.

### CPD-011 — Accepted product profile lifecycle and workspace bindings

**Status: ACCEPTED — ADR-0035.** Every product may own multiple independent profiles in v1. The IDIOS workspace is exactly its IDIOS product profile (`workspace_id = idios.profile_id`). Shelf and Viraz profile IDs are separately owner-generated UUIDv7s and never aliases of the IDIOS workspace or of one another. Each workspace has zero or one active binding per optional product; each Shelf/Viraz profile can be bound to at most one IDIOS workspace in v1. Standalone clients may still attach to the same owner runtime/profile.

- Profile catalogs are product-owned, local to the authenticated OS principal, and separate from individual profile data stores. A product catalog may have zero or one default profile; default is a launch convenience only and never an integration fallback.
- The initial default workspace may attach to a user's explicitly accepted unique designated product defaults. Every additional workspace requires an explicit choice to create a new product profile, attach an eligible unbound profile, or leave that integration unconfigured. "Last opened", profile name, path and other heuristics never select an identity.
- Profile identity is immutable. Rename changes only the owner display label. Create creates an empty profile; archive is reversible/read-only; deletion enters 30-day owner Trash by default; permanent purge requires separate explicit confirmation. A product may have zero profiles and must show first-run setup rather than auto-recreate a deliberately deleted profile.
- IDIOS owns binding records and the workspace-binding API; it does not own Shelf/Viraz profile catalogs, storage or deletion. Deleting an IDIOS workspace detaches its external bindings but never cascades to delete those product profiles. Deleting a bound external profile in its own product marks the IDIOS binding unavailable and cross-product references stale; no other product data is cascaded.
- Each product profile keeps its own ADR-0026 OS lock/generation fence. Switching workspaces selects exact bound profile IDs, revokes old workspace grants/attachments, and never falls back to default/last-used. Durable operations already admitted are reconciled under ADR-0029.
- Restore creates new owner-generated staging profile IDs. IDIOS collects a complete `(product_id, source_profile_id) → target_profile_id` mapping before import, passes it to each owner, and records the result. Owners rewrite only their own in-scope cross-product references; references outside the restore set remain explicit external/unresolved. In-place schema migration preserves the existing profile ID.

Normative details: [ADR-0035](../decisions/ADR-0035-product-profile-lifecycle-and-workspace-bindings.md), [Product Profile Management Contract](profile-management.md), [Product Integration Contract §§2.1–2.3](product-integration.md), [product-profile-catalog.schema.json](../../schemas/product-profile-catalog.schema.json), [product-profile-create-request.schema.json](../../schemas/product-profile-create-request.schema.json), [workspace-product-profile-binding.schema.json](../../schemas/workspace-product-profile-binding.schema.json), and [profile-restore-mapping.schema.json](../../schemas/profile-restore-mapping.schema.json).

**Conformance remains pending:** IDIOS/Shelf/Viraz must prove multi-profile catalog consistency, unique/default constraints, explicit binding and detach, no fallback on missing profile, owner-only rename/delete, 30-day recovery/permanent purge, per-profile runtime lock behavior, profile switch grant revocation, standalone/integrated attach to one profile, source-to-target mapping on restore, tombstone/reference behavior and deletion isolation.

### CPD-012 — Accepted HTTP error taxonomy and endpoint retry guarantees

**Status: ACCEPTED — ADR-0036.** Every API endpoint now declares whether it is read-only or side-effecting, its required headers, success/receipt behavior, stable Problem Details codes/statuses, retry class, and cancellation/effect-reconciliation behavior.

- All errors use RFC 9457 `application/problem+json`, conforming to [problem-details.schema.json](../../schemas/problem-details.schema.json). Every error includes stable `code`, actual `status`, echoed/generated `request_id`, and `retry.action`.
- Every side-effecting command requires Idempotency-Key. The key is scoped to authenticated OS principal + exact product/profile + normalized method/route; fingerprint includes semantic headers and canonical request/body digest. Same key/same fingerprint returns the original Operation/Task; same key/different fingerprint returns 409. Active/unknown keys remain reserved; terminal keys are retained for at least 24 hours.
- Pre-admission validation, authentication, authorization and conditional failures create no Operation/effect. Missing If-Match returns 428; stale If-Match returns 412 and requires refetch/merge/new key. Create-only routes use If-None-Match: *.
- 408 is only an incomplete pre-admission request with proven no effect. 429/503 are pre-admission and carry Retry-After when retry is expected. 500/502/504 may be post-dispatch/uncertain and require operation query/reconciliation or same-key receipt recovery. No new key while effect is partial/unknown.
- Default control-plane response budget is 15 seconds; synchronous blocking may not exceed 30 seconds. Long-running commands durably admit and return 202 + Location. Stream/body quotas are accepted under ADR-0037.
- The complete endpoint table covers profile catalog/lifecycle, workspace bindings, backup/export/restore, Shelf Reader, Viraz assistant, IDIOS host-capability, runtime discovery and events.

Normative details: [ADR-0036](../decisions/ADR-0036-http-error-taxonomy-and-endpoint-retry-guarantees.md), [Operation and Event Semantics](operation-semantics.md), [Endpoint Error and Retry Matrix](endpoint-error-retry-matrix.md), and [problem-details.schema.json](../../schemas/problem-details.schema.json).

**Conformance remains pending:** IDIOS/Shelf/Viraz must prove key fingerprint/replay/concurrency/retention, pre-admission no-effect guarantees, 412/428 conditional writes, 429/503 Retry-After, 500/502/504 uncertainty, Operation receipt recovery, backoff caps, response redaction, request-ID echo, and every endpoint row.

### CPD-014 — Accepted product runtime identity and discovery integrity

**Status: ACCEPTED — ADR-0038.** The product descriptor remains a self-reported compatibility document, not executable proof. New integrated releases use signed product lock schema 1.2.0. The detached signature is Ed25519 over RFC 8785 canonical JSON and is verified against the trusted public-key set embedded in the installed IDIOS release verifier. The lock carries a monotonic unsigned-64-bit `lock_generation`; lower-generation replay and changed content under the active generation are rejected, and an intentional rollback is a newly signed higher-generation lock referencing prior known-good artifacts. Product entries pin exact executable images and, for managed-host products, the separate application entrypoint by package-relative path, size and SHA-256.

- The new versioned contract is `idios.product-runtime-identity` 1.0.0. Products advertise it in their existing descriptor `supported_contracts`; the signed lock pins it in host `supported_contracts` and each product's `additional_contracts`. The existing `product.json` schema and `idios.product-integration` 1.0.0 shape remain unchanged.
- The runtime identity endpoint is `GET /.well-known/runtime-identity.json`, private-IPC-only, no-store, challenge-bound and validated by [runtime-identity.schema.json](../../schemas/runtime-identity.schema.json). Runtime generation is encoded as an unsigned decimal string; each process lifetime has a UUIDv7 `runtime_instance_id`.
- A detached lock signature follows [product-runtime-lock-signature.schema.json](../../schemas/product-runtime-lock-signature.schema.json). Its `manifest_sha256` is over the canonical JCS bytes; the signature covers the fixed `IDIOS-PRODUCT-LOCK/v1\\n` prefix plus those bytes. The verifier never trusts keys supplied by the manifest/signature file. Persisted active-lock state conforms to [product-runtime-lock-state.schema.json](../../schemas/product-runtime-lock-state.schema.json) and is committed only after all runtime admission checks succeed.
- The OS—not a PID field or runtime response—identifies the connected peer process. Linux verifies SO_PEERCRED and the actual /proc executable image with a stable process reference; macOS verifies getpeereid/LOCAL_PEERPID and the live code object; Windows verifies named-pipe peer PID, retained process handle/image and locked digest, with Authenticode validation when a signer is pinned.
- Process verification, `product.json`, `runtime-identity.json`, contract comparisons and readiness must use the same authenticated IPC connection. Reconnects require fresh verification. Runtime sessions bind product/profile/generation/instance; restart requires a new instance and strictly greater generation.
- Existing standalone runtimes may be attached only if their exact build/process image matches the active signed lock. A mismatch is not killed or replaced and does not permit a second writer. The affected integration fails closed; IDIOS core and unrelated products continue.
- Lock schemas 1.0.0/1.1.0 remain readable for inspection/migration but cannot authorize new integrated runtime attachment. Schema 1.2.0 is mandatory for admission.

Normative details: [ADR-0038](../decisions/ADR-0038-product-runtime-identity-and-discovery-integrity.md), [Runtime Identity Contract](runtime-identity.md), [Product Integration Contract](product-integration.md), [product-runtime-manifest.schema.json](../../schemas/product-runtime-manifest.schema.json), [runtime-identity.schema.json](../../schemas/runtime-identity.schema.json), and [product-runtime-lock-signature.schema.json](../../schemas/product-runtime-lock-signature.schema.json).

**Conformance remains pending:** verify trust-key rotation/revocation, malformed/invalid signature rejection, process-image hash on every supported OS, PID reuse and process exit races, managed runtime entrypoint identity, stale standalone build handling, restart generation fencing, rollback and safe redacted mismatch state. No implementation evidence is implied.

### CPD-013 — Accepted stream backpressure and resource quotas

**Status: ACCEPTED — ADR-0037.** All streaming classes have explicit per-profile ceilings, bounded buffers/queues, no-progress and absolute deadlines, slow-consumer behavior, retry/resume rules, and disconnect-versus-cancellation semantics.

- Quotas are scoped to authenticated OS principal + exact product/profile + runtime generation. Each product owns its own counters; no cross-product global quota or PID-based client identity is claimed. IDIOS applies the same ceilings at each same-origin proxy hop.
- Egress ceiling: 8 simultaneous streams per profile, including at most 4 SSE, 4 document-content, 2 export-artifact/reference-index and 2 snapshot-page responses, all subject to the aggregate. Upload ceiling: 2 active import sessions, 8 concurrent chunk bodies per profile and 4 per import. Snapshot ceiling: 2 active sessions, 2 concurrent page reads, 1 MiB per page.
- Buffer ceilings: 256 KiB per egress stream, 2 MiB total application/proxy stream buffers per process/profile, durable-event queue 128 events/192 KiB, one event ≤64 KiB, ephemeral queue 64 KiB within the 256 KiB per-stream budget, upload receive buffer 64 KiB/chunk and 512 KiB/profile. Producers pause at 75% and resume below 50%.
- SSE heartbeat ≤15 seconds; connection ≤30 minutes; blocked downstream progress ≤30 seconds. Binary streams use 60-second idle and two-hour absolute limits. Upload chunk bodies use 60-second idle and ten-minute absolute limits. Snapshot default TTL remains 30 minutes; explicit renewal cannot exceed two hours from creation.
- Durable events are never dropped; a slow consumer is disconnected and resumes from its last successfully processed opaque cursor. Ephemeral token/progress output may be coalesced or dropped. A stream disconnect never cancels a durable Task/Operation or releases a snapshot; an unaccepted partial chunk is discarded and retried with the same idempotency key.
- PDF and immutable export artifacts use strong ETag + single-range/If-Range resume. Snapshot pages repeat with their immutable page cursor. Quota exhaustion before response admission returns 429 quota_exceeded with Retry-After and the ADR-0036 retry directive; a stream already in progress is closed rather than given a new HTTP error body.
- Streaming products advertise stream-limits-v1 and expose authenticated read-only GET /.well-known/stream-limits.json, validated by [stream-resource-limits.schema.json](../../schemas/stream-resource-limits.schema.json).

Normative details: [ADR-0037](../decisions/ADR-0037-stream-backpressure-and-resource-quotas.md), [Stream Resource Limits and Backpressure Policy](stream-resource-limits.md), [Operation and Event Semantics](operation-semantics.md), and [Product Integration Contract](product-integration.md).

**Conformance remains pending:** IDIOS/Shelf/Viraz must prove quota accounting, memory bounds at every proxy hop, slow-consumer disconnect/replay, application cursor checkpointing, ephemeral-drop behavior, Range/ETag resume, interrupted chunk handling, snapshot pin/renewal, cancellation isolation and generation-change cleanup.

### CPD-009 — Accepted integrated UI asset delivery

**Status: ACCEPTED — ADR-0033.** Integrated Web UI is optional per product release. When a product exposes one, its package contains a complete UI asset manifest, the signed product lock pins the manifest path/size/SHA-256/UI contract, and the runtime descriptor reports the exact same manifest digest and UI contract. IDIOS verifies the complete transitive asset closure before mounting the UI.

- IDIOS owns the HTML shell, global navigation, same-origin route dispatch, session hand-off, CSP and asset-serving boundary.
- Shelf owns `/shelf` and `/api/integrations/shelf/`; Viraz may own `/viraz` and `/api/integrations/viraz/` only when its release has an integrated UI manifest. Both load static assets under build- and SHA-256-addressed `/integrations/{product}/{build_id}/...` URLs.
- The UI manifest declares product/build/contract identity, entrypoints, route/API prefixes, every transitive JS/CSS/worker/WASM/font/image/data asset, exact size, digest, MIME and role. Paths are safe and package-relative; no arbitrary URLs or HTML shell are accepted.
- Asset responses use exact Content-Type/Length, strong SHA-256 ETag, `nosniff`, same-origin resource policy and private immutable no-transform caching. HTML/session bootstrap and API responses are no-store by default.
- IDIOS emits a strict local-only CSP. UI manifests cannot expand CSP or authorize remote browser requests. Integrated bundles cannot register service workers. Provider/network interactions stay behind the owning backend.
- Product runtime + descriptor + UI manifest + asset inventory are promoted/rolled back as one product integration generation. A mismatch disables only that UI surface; an independently healthy API/CLI runtime may remain available.

Normative details: [ADR-0033](../decisions/ADR-0033-integrated-ui-asset-contract.md), [Product Integration Contract §8.3](product-integration.md), and [integrated-ui-asset-manifest.schema.json](../../schemas/integrated-ui-asset-manifest.schema.json).

**Conformance remains pending:** release packaging, signed-lock binding, asset graph completeness, digest/MIME/path denial, actual CSP and SRI browser checks, cache behavior, direct/reload route handling, update skew, stale-page invalidation and runtime/UI rollback must be demonstrated.

### CPD-008 — Accepted Shelf deep-link resolution

**Status: ACCEPTED — ADR-0032.** Shelf v1 uses canonical `shelf://` URIs for documents, annotations, and quotes, and every newly generated link contains both the UUIDv7 object ID and Shelf profile ID. The URI is only a reference; Shelf resolves it under current authentication and authorization.

- Shelf alone registers the `shelf` OS scheme on supported desktop platforms. IDIOS never registers a competing handler.
- IDIOS integrated links use its own same-origin `/shelf/open/...` routes and resolve through the Shelf API over private IPC. Standalone Shelf web/PWA uses relative `/open/...` routes on its own origin.
- Legacy profile-less links resolve automatically only with exactly one accessible Shelf profile; multiple profiles require explicit selection. Resolution never searches all profiles or substitutes the active profile.
- Document links open a page or saved progress; annotation/quote links resolve their parent document and owner-held anchor. Missing external sources show a repair/permission state; deleted resources are stale; unavailable runtime is retryable.
- Unsupported browsers without a registered scheme handler have no universal HTTP fallback in v1. Link-producing UI offers copy-link and an IDIOS integrated route where available.
- The owner resolver is read-only and returns typed navigation data, not a redirect URL, storage path, or access capability.

Normative details: [ADR-0032](../decisions/ADR-0032-shelf-deep-link-resolution.md), [Product Integration Contract](product-integration.md), [shelf-deep-link-resolve-request.schema.json](../../schemas/shelf-deep-link-resolve-request.schema.json), and [shelf-deep-link-resolution.schema.json](../../schemas/shelf-deep-link-resolution.schema.json).

**Conformance remains pending:** Windows/macOS/Linux URI registration, browser/PWA route reload, integrated same-origin dispatch, malformed URI rejection, profile mismatch/selection, deleted and missing source states, and authorization rechecks must be proven in the actual packages.
 

## CPD-001 and CPD-002 accepted decisions

### A. CPD-001 — Accepted local IPC trust boundary

The interactive OS user is the local owner/trust principal for IDIOS, Shelf, and Viraz host processes. Malicious same-user code with full privileges is outside the IPC security guarantee. Other OS users, network peers, and Nodecode/Cells remain subject to independent controls. See [ADR-0025](../decisions/ADR-0025-local-ipc-os-user-trust-boundary.md).

### B. CPD-002 — Accepted single-writer authority and fencing

**Status: ACCEPTED — ADR-0026.** A kernel-managed exclusive OS lock held for the entire writable runtime lifetime is the sole authority for profile ownership. Runtime generation is the logical fencing epoch; client leases describe attachment liveness only.

#### B.1 Supported storage and lock files

- Writable profiles are supported only on tested local filesystems with validated locking and durability semantics. Network shares, cloud-sync roots, removable media, and unverified filesystems are unsupported in v1.
- The per-profile runtime directory and lock/control files are private to the profile owner. Reject symlink/reparse-point substitution and verify the opened lock-file identity.
- The lock file is stable and is never deleted/recreated during normal release.
- Unsupported lock semantics, lock contention, or untrustworthy generation metadata fail closed. No PID-file or heartbeat-only fallback is permitted.

#### B.2 Platform lock primitives

| Platform | Required primitive | Notes |
|---|---|---|
| Linux | `flock(LOCK_EX | LOCK_NB)` | Advisory; every cooperating profile writer must acquire the lock. |
| macOS | `flock(LOCK_EX | LOCK_NB)` | Advisory; descriptor remains open for the writable runtime lifetime. |
| Windows | `LockFileEx(LOCKFILE_EXCLUSIVE_LOCK | LOCKFILE_FAIL_IMMEDIATELY)` | Exclusive one-byte range; handle remains open for the writable runtime lifetime. |

The adapter exposes acquire, held, release, and contention/error outcomes only. It must not implement lease-based takeover.

#### B.3 Acquisition and readiness

1. Resolve the canonical profile/runtime-control path and reject unsupported path types or symlink/reparse substitution.
2. Open/create the stable owner-private lock file and acquire the platform lock non-blockingly.
3. On contention, attach to the authenticated existing runtime if supported; otherwise report unavailable. Never start another writer.
4. While holding the lock, validate the product store and runtime-control metadata.
5. Atomically and durably increment the runtime generation before publishing readiness.
6. Reconcile nonterminal durable operations and complete migrations/integrity checks.
7. Keep the same OS lock handle open until writes stop, work drains/reconciles, stores close, and the endpoint is withdrawn.

#### B.4 Generation and fencing

- Store a monotonic unsigned 64-bit generation in product-owned local runtime-control metadata, separate from user-data databases and excluded from backup/restore payloads.
- Persist through an OS-appropriate atomic and durable replacement procedure. Never wrap or reset silently.
- Missing-after-initialization, corrupt, or untrustworthy generation metadata fails closed; only an explicit recovery procedure may repair it.
- Bind sessions, grants, operation admission, and mutations to `product_id`, `profile_id`, and `runtime_generation`.
- Check generation at operation admission and mutation commit. Reject stale generations.
- Durable asynchronous work records its admission generation. A replacement runtime reconciles nonterminal work before readiness and never blindly repeats uncertain non-idempotent effects.
- Sessions and grants from an earlier generation are invalid; clients reconnect and obtain fresh sessions/grants.
- A runtime that loses the lock stops accepting requests and writing. Generation complements, but never replaces, the OS lock.

#### B.5 Lease and recovery semantics

- Client heartbeat interval: 10 seconds. Client lease expiry: 30 seconds. Last-client idle shutdown: five minutes, subject to active-work/stream/write guards.
- Lease expiry removes the client attachment; it never releases profile ownership or permits takeover while the OS lock remains held.
- A paused/unresponsive lock holder remains the sole owner. Recovery requires explicit stop/restart or OS-level termination, not timeout-based stealing.
- Use monotonic time for in-process lease deadlines; after host sleep/resume, clients revalidate health and generation.
- Crash recovery: acquire the released OS lock, validate store/control metadata, increment generation, reconcile durable work, then publish readiness.
- Migration and restore use the same exclusive profile lock.
- Stale PID/heartbeat metadata is diagnostic only and never determines ownership.

See [ADR-0026](../decisions/ADR-0026-single-writer-runtime-lock-and-generation-fencing.md) for the full decision and rationale.

### C. References

- Linux `flock(2)`: https://man7.org/linux/man-pages/man2/flock.2.html — advisory lock semantics and descriptor lifetime.
- Apple `flock(2)`: https://developer.apple.com/library/archive/documentation/System/Conceptual/ManPages_iPhoneOS/man2/flock.2.html — advisory lock associated with an open file.
- Microsoft `LockFileEx`: https://learn.microsoft.com/en-us/windows/win32/api/fileapi/nf-fileapi-lockfileex — exclusive byte-range locking and immediate-failure option.
- Linux `SO_PEERCRED`: https://man7.org/linux/man-pages/man7/unix.7.html — local peer credentials, not signed product identity.
- Windows `GetNamedPipeClientProcessId`: https://learn.microsoft.com/en-us/windows/win32/api/winbase/nf-winbase-getnamedpipeclientprocessid — PID correlation, not executable identity.
- macOS `getpeereid(3)`: https://developer.apple.com/library/archive/documentation/System/Conceptual/ManPages_iPhoneOS/man3/getpeereid.3.html — effective UID/GID, not product-binary identity.


### CPD-004 — Accepted bounded host-operation registry

**Status: ACCEPTED — ADR-0028.** IDIOS v1 exposes a closed, versioned allowlist of typed operations. Unknown or disabled operations fail closed; registry discovery does not grant access. Every operation is executed by its owning IDIOS Application service and is independently checked against the exact session grant, Viraz decision assertion, IDIOS policy, current resource state, and any required owner confirmation.

The v1 catalogue, target/scope rules, bounded results, error codes, audit requirements, and explicit exclusions are normative in [Host Operation Registry v1](host-operation-registry.md). The common request envelope is in [host-capability-request.schema.json](../../schemas/host-capability-request.schema.json); registry descriptors are defined by [host-operation-descriptor.schema.json](../../schemas/host-operation-descriptor.schema.json).

The grant model now distinguishes exact object references from explicitly selected named collection scopes. Collection scopes are not workspace wildcards and cannot be widened through search filters or pagination. See the updated grant schema and ADR-0027 addendum.

**Conformance remains pending:** the accepted registry is specification, not evidence that the operations are implemented or enabled.


### CPD-005 — Accepted durable Operation and Task semantics

**Status: ACCEPTED — ADR-0029.** Every side-effecting command has a durable owner-scoped Operation receipt, including synchronous mutations. A Task is a separate long-running orchestration record and may reference multiple child Operations without taking ownership of their outcomes.

The normative state machine distinguishes queued, running, cancel_requested, succeeded, failed, cancelled, and outcome_unknown. Effect certainty is separately represented as none/partial/committed/unknown. Task aggregation includes partially_succeeded. Cancellation is a request, compensation is a separate Operation, and outcome_unknown remains non-retryable until owner-controlled reconciliation establishes evidence. Idempotency keys remain reserved while an outcome is unresolved.

See [ADR-0029](../decisions/ADR-0029-durable-operation-and-task-outcome-semantics.md), [Operation and Event Semantics](operation-semantics.md), and [operation-task-state.schema.json](../../schemas/operation-task-state.schema.json).

**Conformance remains pending:** the accepted state machine does not imply implementation, crash-recovery proof, or external-provider reconciliation support.

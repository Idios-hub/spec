# Changelog

All notable changes to this specification are recorded here.

## 2026-12-30 — CPD-014 / ADR-0038

- Accepted the `idios.product-runtime-identity` 1.0.0 contract and signed product lock schema 1.2.0 for new integrated Shelf/Viraz runtime admission.
- Defined Ed25519 detached signatures over RFC 8785 canonical lock JSON, with trust keys embedded in the installed IDIOS release verifier and no self-supplied key fallback.
- Added exact product executable and managed application-entrypoint path/size/SHA-256 pins to the signed runtime lock, plus optional pinned platform signer identity.
- Added private-IPC-only `GET /.well-known/runtime-identity.json`, a 256-bit discovery challenge, runtime-instance UUIDv7 and decimal-string runtime generation; preserved the existing `product.json` schema and base integration contract version.
- Defined OS-derived live peer-process verification for Linux, macOS and Windows and required descriptor/runtime-identity/health checks over the same authenticated IPC connection.
- Defined exact-build standalone attachment, restart/generation fencing, legacy-lock migration-only behavior, and fail-closed product-local mismatch handling.
- Added monotonic `lock_generation` anti-rollback: old signed locks cannot be replayed as a rollback; intentional binary rollback creates a new signed higher-generation lock that pins the previous known-good artifact.
- Added runtime identity, detached lock signature and persisted anti-rollback lock-state schemas; aligned product integration, release/update policy, catalog/register, status and documentation indexes.
- CPD-014 is resolved as specification only. Release signing, installed-image verification, process inspection, PID-reuse handling, standalone attach and platform conformance remain pending.

## 2026-12-30 — CPD-013 / ADR-0037

- Accepted per-profile stream concurrency ceilings for SSE, Shelf PDF content, export artifacts, import sessions/chunk bodies and immutable snapshot paging.
- Defined per-stream and aggregate application/proxy buffer ceilings, bounded durable/ephemeral queues, upload receive buffers, high/low water behavior, SSE heartbeat/lifetime, binary and upload idle/absolute timeouts, and snapshot renewal cap.
- Defined slow-consumer behavior: pause upstream reads, disconnect stalled streams, preserve durable events and resume from the last successfully processed cursor; ephemeral tokens/progress may be coalesced or dropped.
- Clarified that disconnect ends transport only and never implicitly cancels durable Operations/Tasks, import sessions or snapshots; partial unaccepted chunks retry with the same idempotency key.
- Defined PDF and immutable backup artifact Range/ETag resume, 429 pre-admission quota behavior, effective-limit discovery through stream-limits-v1 and GET /.well-known/stream-limits.json, and bounded backpressure at each IDIOS proxy hop.
- Added the Stream Resource Limits Policy and JSON Schema; aligned Operation/Event Semantics and Product Integration Contract. CPD-013 is resolved as specification only; runtime implementation and conformance remain pending.

## 2026-12-30 — CPD-007 / ADR-0031

- Accepted Shelf's immutable PDF content-read contract: strong SHA-256 ETags, single byte ranges, 206/416 semantics, conditional requests, HEAD, bounded streaming, and IDIOS same-origin proxy behavior.
- Defined durable resumable imports with 4 MiB chunks, per-chunk SHA-256, server-computed whole-file checksum, PDF validation, one durable import Operation, idempotent retry, crash recovery, cancellation, 24-hour idle/72-hour absolute expiry, and bounded cleanup.
- Added request/session JSON Schemas and aligned Shelf integration, file-reference, catalog, status, and contract-detail documents.
- CPD-007 is resolved as specification only; product implementation, PDF.js browser validation, crash-recovery and cross-platform conformance remain pending.

## 2026-12-30 — CPD-008 / ADR-0032

- Accepted one canonical, profile-bound Shelf deep-link namespace for documents, annotations and quotes.
- Made Shelf the sole OS `shelf://` scheme registrant; IDIOS uses same-origin `/shelf/open/...` routes and standalone Shelf web/PWA uses relative `/open/...` routes.
- Added a read-only Shelf resolver API and schemas for request and typed navigation result.
- Defined legacy profile-less link behavior, explicit multi-profile selection, anchor recovery, unknown/deleted/source-missing outcomes, unsupported browser fallback, and URI input-security requirements.
- Updated IDIOS and Shelf integration specs, file references, contract catalog, schema index, status and Issue #5.
- CPD-008 is resolved as specification only; desktop OS registration, real browser/PWA and integrated-route conformance remain pending.

## 2026-12-30 — CPD-009 / ADR-0033

- Accepted the optional per-product integrated UI asset contract with a versioned manifest, signed product-lock pin, runtime-descriptor digest match, and complete transitive asset inventory.
- Defined fixed Shelf/Viraz route and API prefixes, IDIOS-owned HTML shell and static asset host, content-addressed URLs, SHA-256/SRI verification, MIME/path validation, and fail-closed UI activation.
- Defined private immutable asset caching, no-store session/bootstrap/API defaults, strict host-owned CSP, no remote browser provider calls, and no integrated service workers.
- Bound product runtime, descriptor, UI manifest and assets into one atomic per-product update/rollback generation.
- Extended product runtime lock and product descriptor schemas and added integrated-ui-asset-manifest.schema.json.
- CPD-009 is resolved as specification only; build packaging, actual browser/CSP/SRI, cache, update-skew and rollback conformance remain pending.

## 2026-12-30 — CPD-012 / ADR-0036

- Accepted common RFC 9457 Problem Details envelope with stable type/code/status, echoed request ID, redacted invalid parameters, effect certainty, optional Operation/Task IDs and mandatory retry directive.
- Defined the complete HTTP status/error-code taxonomy, distinguishing pre-admission no-effect errors from post-dispatch/uncertain outcomes.
- Required Idempotency-Key on every side-effecting command; scoped keys to OS principal + product/profile + normalized route, defined RFC 8785 JSON/binary digest fingerprinting, same-key replay, conflicting-key 409, unknown-key retention, and 24-hour minimum terminal retention.
- Defined If-Match/If-None-Match behavior, 412/428 handling, Retry-After, bounded jitter/backoff, 202 Location/Operation polling, and 408/429/503 versus 500/502/504 guarantees.
- Set default control-plane response budget to 15 seconds and hard synchronous ceiling to 30 seconds; streamed body/queue/backpressure limits remain CPD-013.
- Added the route-by-route Endpoint Error and Retry Matrix covering profile lifecycle, workspace binding, backup/export/restore, Shelf Reader, Viraz assistant, IDIOS host-capability, runtime discovery and events.
- Added Problem Details JSON Schema and aligned Operation semantics, Product Integration, contract register/catalog, status and documentation indexes.
- CPD-012 is resolved as specification only; provider/consumer retry, idempotency, timeout, redaction and error conformance remains pending.

## 2026-12-30 — CPD-011 / ADR-0035

- Accepted multiple owner-managed profiles per product in v1; the IDIOS workspace is the IDIOS profile, while Shelf and Viraz keep independent UUIDv7 profile identities.
- Defined explicit one-to-one integrated bindings: each IDIOS workspace may bind at most one Shelf and one Viraz profile; each external product profile may be bound to at most one workspace. Defaults never silently select an integrated profile.
- Defined owner-side profile catalogs and lifecycle APIs for create, rename, set default, archive, restore, Trash/recovery and separately confirmed permanent purge.
- Archiving an IDIOS workspace keeps its Shelf/Viraz binding reservations while disabling integrated use; moving it to Trash detaches/releases those bindings, and recovery requires explicit rebinding. No workspace action cascades into Shelf/Viraz data. External profile archive/Trash makes its exact binding unavailable but reserves the identity; restoring that same profile may reactivate it after revalidation.
- Defined workspace switching, explicit standalone profile selection, per-profile runtime locking, initial provisioning and no-fallback behavior. Each IDIOS workspace has an independent SQLite store; the existing database remains the initial/default workspace, while the user-level catalog/binding registry lives in a separate control store.
- Defined restore into new owner-generated profile IDs and a source-to-target profile map so each owner rewrites only references in its own records.
- Added a separately versioned `idios.product-profiles` 1.0.0 contract and product profile catalog/create, workspace binding and restore mapping schemas.
- CPD-011 is resolved as specification only; multi-profile catalog, binding, deletion recovery, UI and restore remapping conformance remain pending.
- Extended the signed product lock schema to pin IDIOS host contracts in `host.supported_contracts` and external-product contracts in `additional_contracts`, separately from the primary runtime contract; additional pins require manifest schema 1.1.0.

## 2026-12-30 — CPD-010 / ADR-0034

- Accepted bounded per-product point-in-time backup snapshots; the coordinator dispatches IDIOS/Shelf/Viraz concurrently and enforces a 30-second capture window, without claiming a global atomic instant or pausing all product writes.
- Defined per-product snapshot IDs/times/profile IDs/event stream epoch and watermark, immutable managed-content pinning, and a shared barrier ID.
- Added product-owned content-free reference indexes with owned object IDs, outgoing cross-product references and retained tombstones.
- Added IDIOS snapshot-bound reference reconciliation and report artifact. Present, version-changed and known-deleted targets are accounted for; unresolved/out-of-scope references force PARTIAL status.
- Extended .idiosbackup to format 1.1.0 while retaining legacy 1.0.0 recognition; added bounded consistency metadata and reference-index/report artifact hashes.
- Added product snapshot request, reference-index, reconciliation-report and updated backup manifest schemas.
- CPD-010 is resolved as specification only; owner snapshot implementation, concurrent-write/blob-pin proof, reference validation, fault-injection and restore conformance remain pending.

## 2026-12-29

- Accepted [ADR-0025](docs/decisions/ADR-0025-local-ipc-os-user-trust-boundary.md): local IPC trusts the interactive OS-user principal; malicious processes with full privileges in that same account are outside the IPC guarantee, while other OS users, network peers, and Nodecode/Cells remain independently constrained.
- Accepted [ADR-0026](docs/decisions/ADR-0026-single-writer-runtime-lock-and-generation-fencing.md): an OS-held exclusive profile lock is the sole writable ownership authority; Linux/macOS use `flock`, Windows uses `LockFileEx`, and a monotonic 64-bit generation fences stale sessions and operations. Client leases are liveness metadata only; unsupported storage and ambiguous recovery fail closed.
- Accepted [ADR-0027](docs/decisions/ADR-0027-session-bound-workspace-grants-and-operation-decisions.md): IDIOS-issued exact-scope grants, one-time challenge-bound Viraz policy decisions, independent IDIOS authorization/owner confirmation, 30-minute maximum grants, and replay/revocation/generation fencing. Added JSON Schemas for grants and Viraz decision assertions.
- Clarified in the Product Integration Contract that OS peer credentials authenticate a local principal, not a signed product binary, and that heartbeat expiry cannot authorize a second writer while the OS lock remains held.

### Contract audit

- Clarified API ownership and direction: Viraz provides the Assistant API; the IDIOS host provides the IDIOS workspace-capability API. Workspace operations are no longer ambiguously listed as Viraz-owned endpoints.
- Added explicit session-bound IDIOS grant lifecycle expectations, owner-side risk/classification derivation, a registered operation model, and a two-authority authorization flow.
- Added the proposed [Operation and Event Semantics](docs/contracts/operation-semantics.md) covering idempotency, task/operation lifecycle, cancellation, optimistic concurrency, Problem Details, event replay, and backpressure.
- Added the [Cross-Product Contract Detail Register](docs/contracts/contract-detail-register.md) with prioritized gaps for IPC peer identity, single-writer fencing, grants, operation schemas, event resynchronization, Shelf document transfer, UI delivery, backup consistency, and profile lifecycle.
- Aligned host-capability request schema with the common HTTP contract by keeping idempotency in the Idempotency-Key header rather than duplicating it in the JSON body; documented caller-provided risk/classification/summary as untrusted hints.
- Corrected status reporting: high-level architecture decisions remain accepted, but fine-grained protocol details remain open/proposed. Current authorized work is specification/architecture only; the implementation roadmap is future sequencing, not active authorization.

## 2026-12-29

### Added

- Accepted IDIOS product vision: comprehensive personal life-management system, peer-level life domains, risk-based autonomy, integrated-by-default/separable-by-design modules, single-owner initial scope, local-first operation, data ownership, privacy, desktop platforms, and LAN-accessible Web interface.
- Accepted project-management semantics for Repositories, Projects, Issues, shared Labels, Repository and Global Milestones, and automatic progress aggregation.
- Accepted one-level Sub-issue model and [ADR-0001](docs/decisions/ADR-0001-issue-sub-issues.md), including parent relationship constraints, reparenting, cascading deletion, status behavior, progress presentation, ordering, UI discoverability, and bulk attachment of existing Issues.
- Accepted cross-Repository, extensible Issue relationships and non-blocking status semantics, with related-Issue details and a graph view; see [ADR-0002](docs/decisions/ADR-0002-cross-repository-issue-relationships.md).
- Accepted Issue assignment (one primary assignee plus multiple contributors), fixed-level Priority, optional Start/Due Dates, multiple terminal outcomes, and recent-change Activity; see [ADR-0003](docs/decisions/ADR-0003-issue-fields-and-lifecycle.md).
- Accepted Markdown descriptions, no separate Comment system, direct attachments and IDIOS file links, internal Checklists alongside Sub-issues, and no Issue Watch/Subscribe feature; see [ADR-0004](docs/decisions/ADR-0004-issue-content-and-interactions.md).
- Accepted Checklist Items with title/completion state only, single-level structure, no per-item assignee, and direct contribution to Issue progress; see [ADR-0005](docs/decisions/ADR-0005-checklist-structure-and-progress.md).
- Accepted ordered Issue Priority levels (Low, Medium, High, Urgent) with no default value and fully optional/unsettable Priority, optional primary assignee, and permission for the primary assignee to also be a contributor; see [ADR-0006](docs/decisions/ADR-0006-issue-priority-and-assignment.md).
- Accepted Due Date validation (Due Date cannot precede Start Date), automatic transition to a distinct Overdue status for eligible Issues, exclusion of Done/Cancelled/Rejected Issues from overdue handling and approaching-Due-Date reminders, and reminder settings with a global default plus per-Issue overrides. An Overdue Issue leaves that status only through a manual status change, and may be moved directly to Done without first correcting its Due Date. Workspace timezone and exact reminder offsets remain OPEN. See [ADR-0007](docs/decisions/ADR-0007-issue-scheduling-and-overdue.md).
- Accepted delegated defaults for Issue notifications and recent Activity: newest-first filtered Activity with 90-day rolling retention; assignment-based notification recipients; in-app and optional OS desktop delivery; no email or Issue subscriptions; global preferences and per-Issue mute; material event coverage; and no recurring reminders after Overdue. See [ADR-0008](docs/decisions/ADR-0008-issue-notifications-and-activity.md).
- Verified the existing Issue status values in the current implementation and recorded them separately from target statuses. Issue-management decisions and implementation gaps are consolidated in [spec Issue #1](https://github.com/Idios-hub/spec/issues/1).
- Accepted the modular-monolith/local-host architecture baseline and repository/product responsibility boundaries through [ADR-0009](docs/decisions/ADR-0009-modular-monolith-and-local-host.md) and [ADR-0010](docs/decisions/ADR-0010-repository-responsibilities.md). Added [system context](docs/architecture/system-context.md), an initial [logical domain map](docs/architecture/domain-map.md), and a verified [repository inventory](docs/repositories/inventory.md).
- Accepted one canonical local SQLite structured-data authority for the initial IDIOS host, domain-owned schema/write boundaries, and host-client access (including LAN clients) through [ADR-0011](docs/decisions/ADR-0011-local-persistence-ownership.md). File/blob ownership, classification, backup and secret lifecycle are further specified in ADR-0016/0017/0021.
- Added a proposed [logical domain map](docs/architecture/domain-map.md) and [cross-component contract catalog](docs/contracts/catalog.md) to identify ownership and integration seams without inventing APIs or wire schemas.
- Accepted [ADR-0012](docs/decisions/ADR-0012-three-product-composition.md): IDIOS, Viraz, and Shelf are three distinct products; Viraz replaces Mimi; Viraz and Shelf are both independently distributable and integrated into IDIOS. Shelf owns canonical Reader records; Viraz owns the assistant product/runtime; IDIOS authorizes access to IDIOS-owned workspace data.
- Added [Product Data Ownership and Lifecycle](docs/architecture/data-lifecycle.md) with product-owned canonical records, cross-product references, managed/external files, backup/export/restore, and deletion boundaries.
- Added [System Quality Attributes](docs/architecture/quality-attributes.md) with offline, privacy/security, portability, reliability, resource, usability, and compatibility gates.
- Accepted [ADR-0013](docs/decisions/ADR-0013-cross-product-contract-versioning.md): public cross-product contracts use semantic versioning, consumers declare tested compatibility ranges, and IDIOS releases pin exact compatible Viraz/Shelf versions and contract versions.
- Accepted [ADR-0014](docs/decisions/ADR-0014-explicit-lan-device-access.md): LAN access remains opt-in, loopback-only by default, uses explicit pairing and per-device revocable credentials, and requires protected transport and browser-origin protections.
- Updated system context, domain map, repository inventory, and contract catalog to reflect the three-product model. The process topology, Shelf ownership, and cross-product compatibility baseline were subsequently accepted in ADR-0015/0016/0013 and are no longer architecture-choice blockers.

- Accepted [ADR-0015](docs/decisions/ADR-0015-separate-product-runtimes.md): Viraz and Shelf run as separately supervised, lazy-started local runtimes over private OS IPC; IDIOS proxies their integrated UI/API through same-origin routes. Nodecode remains a further isolated worker.
- Accepted [ADR-0016](docs/decisions/ADR-0016-shelf-library-ownership-and-sharing.md): the standalone Shelf app and IDIOS attach to one Shelf-owned library/profile and runtime; IDs are stable opaque references, documents are not duplicated, and browser-only IndexedDB profiles are not silently synchronized.
- Accepted [ADR-0017](docs/decisions/ADR-0017-coordinated-workspace-backups.md): complete integrated backup uses a versioned ZIP64 .idiosbackup archive with manifest.json, product-owned immutable exports, checksums, staged restore, explicit partial status, and credentials excluded by default.
- Accepted [ADR-0018](docs/decisions/ADR-0018-initial-resource-budgets.md): provisional 8 GB/four-core/SSD reference profile and initial idle RSS/startup/CPU targets are established pending benchmark evidence.
- Accepted [ADR-0019](docs/decisions/ADR-0019-retire-engine-repository.md): the empty Engine repository has no role and must be archived; the IDIOS Go Engine remains inside idios. Added a retirement README because the repository administrative archive toggle is not exposed by the current GitHub connector.
- Refined [ADR-0014](docs/decisions/ADR-0014-explicit-lan-device-access.md) with QR pairing defaults, two-minute one-time challenge, host-approved enrollment, local CA trust bootstrap, per-device credentials, and selected private-interface binding.

- Accepted [ADR-0020](docs/decisions/ADR-0020-product-integration-contract.md): one v1 local product integration contract using HTTP semantics over OS-authenticated private IPC, common discovery/health, UUIDv7 identity, idempotency, ETags, RFC 9457 errors, resumable events, runtime leases, same-origin UI proxying, and provider-specific Shelf/Viraz API baselines.
- Accepted [ADR-0021](docs/decisions/ADR-0021-data-classification-and-retention.md): PUBLIC/PRIVATE/SENSITIVE/SECRET classification, explicit agent/provider context, protected storage, Trash/deletion, 90-day activity and 365-day security-audit retention defaults, and cross-product tombstones.
- Accepted [ADR-0022](docs/decisions/ADR-0022-nodecode-upstream-and-fork-policy.md): initial Nodecode upstream pin v0.1.23 at commit 4512b74b29585f9d1260edfc60c444ddaa99037e; Idios-hub/nodecode is mirror/patch staging only, with verified SHA-256 asset digests recorded in nodecode-supply-chain.md.
- Accepted [ADR-0023](docs/decisions/ADR-0023-product-release-and-rollback.md): default integrated bundle composition, exact product lock manifest, side-by-side installation, owner-run migrations, staged updates, health checks and rollback.
- Added the canonical [Product Integration Contract](docs/contracts/product-integration.md), [Data Classification and Retention](docs/contracts/data-classification.md), [Backup Format v1](docs/contracts/backup-format.md), and JSON Schema Draft 2020-12 contracts for product descriptors, product locks, cross-product references, host capability requests, and workspace backup manifests.
- Added [Nodecode Upstream and Fork Policy](docs/architecture/nodecode-supply-chain.md) and [Product Release and Update Policy](docs/architecture/release-and-update.md). Updated IDIOS migration documentation to keep legacy Mimi/Reader data paths explicit and preserve data before retirement.
- Closed the system-architecture decision queue in [spec Issue #2](https://github.com/Idios-hub/spec/issues/2). Remaining product-specific work is tracked in IDIOS #170, Shelf #76, Viraz #37, and Viraz #21/#22.

- Accepted [ADR-0024](docs/decisions/ADR-0024-nodecode-platform-isolation.md): selected Windows AppContainer + Job Object, Linux Landlock + seccomp + namespaces, and macOS App Sandbox helper isolation targets for Nodecode and Cells. Host automation remains disabled on each OS until its actual packaged runtime passes hostile-process denial tests.

- Added the cross-repository [Integrated Product Delivery Roadmap](docs/implementation/roadmap.md) and master execution Epic [spec #4](https://github.com/Idios-hub/spec/issues/4), sequencing Phase 1 runtime/security proofs, Phase 2 local runtimes/IPC, Phase 3 data migrations/authorization, Phase 4 integrated workflows, Phase 5 backup/recovery/release, and platform beta/1.0 gates.
- Reconciled the old IDIOS Mimi issues: #151 and #152 were closed as superseded by Viraz; #130 is now IDIOS-owned Project Intelligence/context services; #107 is IDIOS host-side resource authorization; #108 is product-owned .idiosbackup v1 implementation; #86 now targets the launcher/resident local-host lifecycle rather than a native WebView/second agent host.
- Updated Shelf #30/#31 from architecture research to implementation of the selected local runtime, OS IPC, profile and package adapters. Updated IDIOS #170, Shelf #76 and Viraz #37 as product execution packages under spec #4.
- Tightened Viraz execution gates: Nodecode RPC feasibility may run only in a disposable restricted test environment; no interactive model-driven Nodecode session runs on an OS until that OS passes its isolation proof. Updated Viraz roadmap, implementation plan, Issues #21/#22/#29/#30 and master roadmap accordingly.

### Notes

- The system-architecture decision baseline is complete. Product implementation, migration, platform security proof, benchmarks and release conformance remain in progress.
- Details marked OPEN remain implementation or conformance work unless a later ADR explicitly reopens the architecture choice.
- Existing implementation behavior is not implied by accepted target requirements.


## 2026-12-30 — CPD-004 / ADR-0028

- Accepted the closed, versioned IDIOS host-operation registry for Viraz requests.
- Added the normative v1 operation catalogue, target/grant constraints, host-derived risk/classification/confirmation, bounded result rules, failure codes, audit fields, and explicit exclusions.
- Added the host-operation descriptor schema and replaced caller-supplied risk/classification/summary hints in the host-capability request envelope with operation contract version and typed target.
- Updated product integration, contract catalog, and CPD register. Implementation and conformance remain pending.


## 2026-12-30 — CPD-005 / ADR-0029

- Accepted the distinction between durable side-effect Operations and longer-running Tasks.
- Defined operation/task states, partial effect certainty, cancellation semantics, safe retry/idempotency behavior, owner-controlled reconciliation, and restart rules.
- Added the operation/task state schema and aligned Operation and Event Semantics and Product Integration Contract.
- CPD-005 is resolved as specification only; implementation and recovery conformance remain pending.


## 2026-12-30 — CPD-006 / ADR-0030

- Accepted per-profile durable event logs with monotonic sequence and explicit stream epoch.
- Defined opaque scope-bound cursors, at-least-once delivery, deduplication, gap detection, and durable versus ephemeral messages.
- Defined race-free snapshot/watermark staging, atomic projection installation, replay-after-watermark and continuous live handoff.
- Added durable event envelope and snapshot response schemas.
- Defined cursor invalidation on restore/epoch change, seven-day baseline retention and independent per-product snapshot consistency.
- CPD-006 is resolved as specification only; product implementation and conformance remain pending.

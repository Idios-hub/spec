# Specification Status

**State:** SYSTEM ARCHITECTURE BASELINE ACCEPTED — CONTRACT DETAIL AUDIT IN PROGRESS  
**Normative baseline:** Product and repository boundaries, ownership, local runtime topology, and transport direction are accepted. Fine-grained wire semantics and several security/lifecycle details remain open or proposed; implementation conformance is pending.  
**Accepted system architecture:** IDIOS, Viraz, and Shelf product boundaries; local runtime topology; data ownership; backup/restore direction and bounded cross-product snapshot/reference guarantees; LAN security direction; privacy/retention; Nodecode supply chain; release/rollback direction; and provisional resource budgets are specified. The top-level composition is settled; not every product-specific API payload or implementation-conformance detail is frozen; stream resource limits and backpressure are accepted under ADR-0037.

## Status meanings

| Status | Meaning |
|---|---|
| EXISTING | Verified in a named implementation/revision; evidence required |
| ACCEPTED | Explicitly approved decision; normative |
| PROPOSED | Awaiting owner approval; non-binding |
| DEFERRED | Intentionally postponed |
| REJECTED | Considered and not selected |
| SUPERSEDED | Replaced by a later accepted decision |

## Work areas

| Area | Status | Notes |
|---|---|---|
| Product definition and scope | PARTIALLY ESTABLISHED | Accepted product vision recorded; detailed workflows remain open |
| Product requirements and feature inventory | PARTIALLY ESTABLISHED | Project and Issue management semantics recorded |
| System principles and global rules | PARTIALLY ESTABLISHED | Local-first, privacy, ownership, risk-based autonomy, and integrated-by-default/separable-by-design accepted |
| Logical architecture and domain boundaries | ESTABLISHED | IDIOS modular monolith plus supervised local Viraz/Shelf runtimes over OS IPC; Product Integration Contract v1 and logical domain map accepted. Platform implementation/tests pending |
| Repository responsibilities and ownership | ESTABLISHED | IDIOS, Viraz, Shelf, spec, and Nodecode ownership defined; Engine retired (GitHub archive toggle still administrative); Nodecode upstream/fork policy accepted |
| Cross-repository contracts and communication | BASELINE ACCEPTED; DETAIL AUDIT OPEN | Ownership and transport direction are established. The host-capability API direction, durable Operation/Task lifecycle, event replay/resynchronization, Shelf PDF transfer, Shelf deep-link resolution, integrated UI asset delivery, bounded cross-product backup consistency, product profile lifecycle/workspace bindings, HTTP error/retry guarantees, stream limits/backpressure, and signed product runtime identity/discovery integrity are accepted in ADR-0028 through ADR-0038. Remaining P1 wire details and implementation conformance are tracked in [contract-detail-register.md](docs/contracts/contract-detail-register.md) and [spec Issue #5](https://github.com/Idios-hub/spec/issues/5); CPD-001 through CPD-014 are resolved by accepted ADR-0025 through ADR-0038; implementation, packaging, browser and platform conformance remain pending |
| Data ownership and persistence boundaries | ESTABLISHED | Product-owned stores/migrations, shared Shelf profile, UUIDv7 references, classification, encryption, retention, tombstones, staged ZIP64 backup and age v1 encryption specified; implementation/restore drills pending |
| Quality attributes and conformance | TARGETS ESTABLISHED | 8 GB/four-core/SSD reference profile and startup/RAM/CPU/latency targets specified; measured benchmarks and release conformance remain pending |
| Architecture decision records | ESTABLISHED | ADR-0001 through ADR-0038 record the accepted project and system decisions, including three-product runtime, integration contract, privacy, Nodecode pin, backup, LAN, resource and release policies |

## Explicitly open project-management details

- Priority effects on sorting, filtering, automation, and other workflows.
- Complete target status catalog, transition/reopening rules, and status-to-progress contribution.
- Workspace timezone/date-only semantics, exact Due Date reminder offsets/custom schedules, and whether per-Issue mute suppresses due reminders.
- Exact Issue progress formula, including Checklist and Sub-issue contribution and propagation into Projects/Milestones.
- Project, Repository Milestone, and Global Milestone aggregation, weighting, status mapping, and overlap/double-counting.
- Attachment storage, export/backup, size/type limits, previews, versioning, permissions, and behavior when a referenced file is moved or deleted.
- Assignment permissions.
- Validation and failure handling for bulk attachment of existing Issues.
- Deletion permanence, recovery, and general confirmation behavior.
- Label hierarchy, namespaces, ownership, color, and applicability.
- Pull Request's future semantics and lifecycle (DEFERRED).
- Exact Sub-issue visual treatment and same-Repository versus cross-Repository parentage.
- Initial Issue relationship types, directionality, cycle/duplicate constraints, relationship metadata, and graph details.
- Detailed status lifecycle and edge cases for automatic parent Done/restoration.

## Owner review

All remaining project-management decisions, suggested defaults, and implementation-conformance gaps are consolidated in [Issue #1](https://github.com/Idios-hub/spec/issues/1), intentionally left open for owner review.


## System architecture and repository review

The top-level architecture decision queue is complete and closed in [Issue #2](https://github.com/Idios-hub/spec/issues/2). Fine-grained product-integration protocol details are tracked separately in [Issue #5](https://github.com/Idios-hub/spec/issues/5). The execution sequence is the [Integrated Product Delivery Roadmap](docs/implementation/roadmap.md), tracked by [Issue #4](https://github.com/Idios-hub/spec/issues/4). Canonical decisions are ADR-0009 through ADR-0037; the main integration contracts and schemas are indexed in [docs/contracts](docs/contracts/README.md). Project/Issue-specific product-management semantics remain separately tracked in [Issue #1](https://github.com/Idios-hub/spec/issues/1).


## Current authorized work stage

**Specification and architecture only — detailed cross-product contract audit.** Current work is limited to clarifying ownership, API direction, IPC trust, grants, operation semantics, event recovery/resynchronization, Shelf document transfer/deep links, integrated UI asset delivery, stream backpressure/quotas, data lifecycle, and repository guidance in this specification repository. Do not start product implementation, runtime development, implementation tests, or coding PRs until the owner explicitly changes this authorization.

The [Integrated Product Delivery Roadmap](docs/implementation/roadmap.md) and [spec Issue #4](https://github.com/Idios-hub/spec/issues/4) remain the future delivery sequence and dependency map. Their Phase 1 implementation wave is planned work, not the currently authorized work mode. The Nodecode isolation gate remains mandatory before real model-driven sessions or host automation.

## Product implementation and validation queue

The architecture is specified; product implementation remains in [IDIOS Issue #170](https://github.com/Idios-hub/idios/issues/170), [Shelf Issue #76](https://github.com/Idios-hub/shelf/issues/76), [Viraz Issue #37](https://github.com/Idios-hub/viraz/issues/37), [Viraz Nodecode RPC Issue #21](https://github.com/Idios-hub/viraz/issues/21), and [Viraz isolation Issue #22](https://github.com/Idios-hub/viraz/issues/22). These are implementation/security/validation work, not undecided product architecture.


## Architecture closure

The top-level delegated system-architecture choices are recorded in ADR-0014 through ADR-0024, including product composition, local runtime direction, and platform-specific Nodecode isolation targets. This does not mean every protocol detail is closed: the [Contract Detail Register](docs/contracts/contract-detail-register.md) records remaining P0/P1 questions that must be resolved before affected wire contracts are frozen. Future implementation sequencing remains in spec Issue #4. The Engine repository is marked retired; only its GitHub administrative archived flag remains to be enabled.


## Cross-product contract decisions (2026-12-30)

- **ADR-0025 — Accepted:** local IPC trusts the interactive OS user as the owner/trust principal; same-user malicious processes with full privileges are outside the IPC guarantee. Nodecode/Cells remain separately sandboxed.
- **ADR-0026 — Accepted:** OS-held exclusive profile lock is the single-writer authority; runtime generation fences stale sessions/operations; client leases are liveness metadata only.
- **ADR-0027 — Accepted:** exact session-bound IDIOS grants, one-time operation-bound Viraz decision assertions, and independent IDIOS authorization/owner confirmation.
- **ADR-0028 — Accepted:** IDIOS v1 uses a closed, typed, versioned host-operation allowlist; IDIOS derives effective risk/classification/confirmation and invokes only owning domain Application services.
- CPD-001 through CPD-004 are resolved as specification decisions. Platform proofs, implementation, and runtime conformance are not implied.
- CPD-005 through CPD-007 were subsequently resolved by ADR-0029 through ADR-0031; P1 details CPD-009 through CPD-015 remained open at that point; CPD-008 was later resolved by ADR-0032 and CPD-009 by ADR-0033.


- **ADR-0029 — Accepted:** every side-effecting command returns a durable owner-scoped Operation; long-running orchestration uses a separate Task. Cancellation, partial effects, outcome_unknown, idempotency and owner-controlled reconciliation have normative semantics. CPD-005 is resolved as specification; implementation/conformance pending.
- CPD-001 through CPD-005 are resolved as specification decisions. CPD-006 and CPD-007 were the next P0 items at that point and are now resolved by ADR-0030/0031.


- **ADR-0030 — Accepted:** durable per-profile event sequence and epoch, opaque scope-bound cursors, at-least-once delivery, durable/ephemeral separation, consistent snapshot watermark, staged atomic projection replacement, replay/live handoff, retention and restore semantics. CPD-006 is resolved as specification; product implementation and recovery conformance pending.
- CPD-001 through CPD-014 are resolved as specification decisions. Product implementation and conformance remain pending; CPD-015 remains open for event-to-UI freshness.


- **ADR-0031 — Accepted:** Shelf-managed PDF content is immutable and served with strong SHA-256 ETags and single byte ranges; resumable imports use durable sessions, 4 MiB verified chunks, whole-object checksum/PDF validation, one durable import Operation, atomic/recoverable publication, cancellation and bounded expiry cleanup. CPD-007 is resolved as specification; Shelf implementation and browser/crash-recovery conformance remain pending.


- **ADR-0032 — Accepted:** Shelf owns the `shelf://` URI scheme and its strict profile-bound resolver. IDIOS uses a same-origin `/shelf/open/...` route; standalone Shelf web/PWA uses its own `/open/...` route. Legacy profile-less links require exactly one accessible profile; deleted, missing-source, unauthorized, malformed, and unavailable states have deterministic outcomes. CPD-008 is resolved as specification; implementation and OS/browser conformance remain pending.


- **ADR-0033 — Accepted:** UI-enabled product builds publish a complete hashed asset manifest pinned by the signed product lock and matched by the runtime descriptor. IDIOS owns the HTML shell, route/API proxy, CSP and asset server; immutable digest URLs, no-store bootstrap/session data, no integrated service workers, and runtime/UI atomic promotion/rollback are normative. CPD-009 is resolved as specification; product packaging and browser/update conformance remain pending.


- **ADR-0034 — Accepted:** Integrated backup 1.1 uses bounded per-product point-in-time snapshots captured within a coordinator-measured 30-second window; it explicitly does not claim global atomicity. Each product exports its profile/event watermark and snapshot-bound content-free reference/tombstone index. IDIOS produces a reconciliation report; known-deleted targets remain represented, while unresolved/out-of-scope targets force PARTIAL status. Normal writes continue after each local immutable snapshot is pinned. CPD-010 is resolved as specification; implementation, crash-recovery and restore conformance remain pending.


- **ADR-0035 — Accepted:** Each product owns multiple independently identified profile records in v1. The IDIOS workspace is the IDIOS profile; Shelf/Viraz mappings are explicit, exclusive per workspace and product-profile, and stored by IDIOS. Owner APIs manage create, rename, default, archive, Trash/recovery and purge. Workspace deletion detaches but never cascades into Shelf/Viraz data. Restore allocates new product-owned profile IDs and uses an explicit source-to-target mapping. CPD-011 is resolved as specification; product profile catalogs, binding storage, UI, lifecycle recovery and restore remapping remain unimplemented.


- **ADR-0036 — Accepted:** All API endpoints declare a read-only/mutation class, required headers, success/Operation receipt, stable Problem Details code/status and retry/reconciliation path. Every side-effecting command uses a durable Idempotency-Key scoped to OS principal + product/profile + route, with canonical request fingerprint, replay semantics, no new key while effect is partial/unknown, and at least 24-hour terminal retention. Conditional writes use If-Match/If-None-Match; 408/429/503 are pre-admission only, while post-dispatch 500/502/504 preserve effect uncertainty. RFC 9457 Problem Details has a mandatory retry directive. Control-plane budget is 15 seconds by default/30 seconds hard ceiling; stream quotas/backpressure are separately accepted by ADR-0037 (CPD-013). CPD-012 is resolved as specification; product implementation/conformance remains pending.


- **ADR-0037 — Accepted:** Stream concurrency, buffer/queue ceilings, per-profile accounting, slow-consumer policy, maximum lifetimes, class-specific resume and disconnect semantics are normative. Durable events are preserved and resumed from the last processed cursor; ephemeral output may be dropped; disconnect does not cancel durable work. Effective limits are exposed through stream-limits-v1 and GET /.well-known/stream-limits.json. CPD-013 is resolved as specification; product implementation and conformance remain pending.


- **ADR-0038 — Accepted:** New integrated installs require signed schema 1.2.0 product locks, Ed25519/JCS detached signatures from an embedded trust store, monotonically increasing lock_generation anti-rollback, exact launch executable/managed-entrypoint pins, OS-derived live peer-process verification, and same-connection runtime identity/generation checks. Existing runtime descriptor shape and OS-user trust boundary remain unchanged. CPD-014 is resolved as specification; product signing, peer-image verification and cross-platform conformance remain pending.

# Specification Status

**State:** SYSTEM ARCHITECTURE BASELINE COMPLETE — PRODUCT IMPLEMENTATION IN PROGRESS  
**Normative baseline:** Product and architecture decisions established; implementation conformance pending  
**Accepted system architecture:** IDIOS, Viraz, and Shelf product boundaries; local runtime topology; cross-product protocol; data ownership; backup/restore; LAN security; privacy/retention; Nodecode supply chain; release/rollback; and provisional resource budgets are all specified. No owner architecture or contract-boundary choice remains open.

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
| Cross-repository contracts and communication | ESTABLISHED | All 11 catalog contracts have normative ownership/boundary documents; v1 Shelf/Viraz API, backup, file reference, runtime, device access and provider adapter schemas/policies are published; implementation conformance pending |
| Data ownership and persistence boundaries | ESTABLISHED | Product-owned stores/migrations, shared Shelf profile, UUIDv7 references, classification, encryption, retention, tombstones, staged ZIP64 backup and age v1 encryption specified; implementation/restore drills pending |
| Quality attributes and conformance | TARGETS ESTABLISHED | 8 GB/four-core/SSD reference profile and startup/RAM/CPU/latency targets specified; measured benchmarks and release conformance remain pending |
| Architecture decision records | ESTABLISHED | ADR-0001 through ADR-0024 record the accepted project and system decisions, including three-product runtime, integration contract, privacy, Nodecode pin, backup, LAN, resource and release policies |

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

The architecture decision queue is complete and closed in [Issue #2](https://github.com/Idios-hub/spec/issues/2). The execution sequence is the [Integrated Product Delivery Roadmap](docs/implementation/roadmap.md), tracked by [Issue #4](https://github.com/Idios-hub/spec/issues/4). Canonical decisions are ADR-0009 through ADR-0024; the main integration contracts and schemas are indexed in [docs/contracts](docs/contracts/README.md). Project/Issue-specific product-management semantics remain separately tracked in [Issue #1](https://github.com/Idios-hub/spec/issues/1).


## Current execution stage

**Phase 1 — critical runtime and security proofs, plus executable foundations.** This is the first active implementation wave in the [Integrated Product Delivery Roadmap](docs/implementation/roadmap.md) and [spec Issue #4](https://github.com/Idios-hub/spec/issues/4). It runs in parallel across Viraz Nodecode RPC/isolation, Shelf 0.1 release/runtime and the IDIOS supervisor. Real Nodecode model turns are blocked on the relevant OS isolation proof.

## Product implementation and validation queue

The architecture is specified; product implementation remains in [IDIOS Issue #170](https://github.com/Idios-hub/idios/issues/170), [Shelf Issue #76](https://github.com/Idios-hub/shelf/issues/76), [Viraz Issue #37](https://github.com/Idios-hub/viraz/issues/37), [Viraz Nodecode RPC Issue #21](https://github.com/Idios-hub/viraz/issues/21), and [Viraz isolation Issue #22](https://github.com/Idios-hub/viraz/issues/22). These are implementation/security/validation work, not undecided product architecture.


## Architecture closure

All delegated system-architecture questions are closed by ADR-0014 through ADR-0024, including platform-specific Nodecode isolation targets. Open work is limited to building, migrating, testing, measuring, and releasing the accepted design. The cross-repository execution queue is organized by spec Issue #4. The empty Engine repository is marked retired; only its GitHub administrative archived flag remains to be enabled.

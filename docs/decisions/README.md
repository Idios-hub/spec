# Architecture Decisions

This section records the reasoning behind substantive product and architecture choices. Each decision has a stable identifier and records its context, selected option, rationale, consequences, affected requirements, and follow-up questions.

## Accepted decisions

- [ADR-0001: One-level Issue Sub-issues](ADR-0001-issue-sub-issues.md)
- [ADR-0002: Cross-repository extensible Issue relationships](ADR-0002-cross-repository-issue-relationships.md)
- [ADR-0003: Issue assignment, priority, scheduling, outcomes, and activity](ADR-0003-issue-fields-and-lifecycle.md)
- [ADR-0004: Issue content and interactions](ADR-0004-issue-content-and-interactions.md)
- [ADR-0005: Checklist structure and progress](ADR-0005-checklist-structure-and-progress.md)
- [ADR-0006: Issue Priority and assignment](ADR-0006-issue-priority-and-assignment.md)
- [ADR-0007: Issue scheduling, overdue behavior, and reminders](ADR-0007-issue-scheduling-and-overdue.md)
- [ADR-0008: Issue notifications and recent Activity](ADR-0008-issue-notifications-and-activity.md)
- [ADR-0009: Modular monolith and local application host](ADR-0009-modular-monolith-and-local-host.md)
- [ADR-0010: Repository responsibilities and product boundaries](ADR-0010-repository-responsibilities.md)
- [ADR-0011: Local persistence ownership and domain writes](ADR-0011-local-persistence-ownership.md)
- [ADR-0012: Three first-party products with integrated IDIOS composition](ADR-0012-three-product-composition.md)
- [ADR-0013: Versioned cross-product contracts and compatible releases](ADR-0013-cross-product-contract-versioning.md)
- [ADR-0014: Explicit same-owner LAN device access](ADR-0014-explicit-lan-device-access.md)
- [ADR-0015: Supervised local runtimes for integrated products](ADR-0015-separate-product-runtimes.md)
- [ADR-0016: One Shelf-owned library shared by Shelf and IDIOS](ADR-0016-shelf-library-ownership-and-sharing.md)
- [ADR-0017: Coordinated product-owned workspace backups](ADR-0017-coordinated-workspace-backups.md)
- [ADR-0018: Initial resource and responsiveness budgets](ADR-0018-initial-resource-budgets.md)
- [ADR-0019: Retire the unused Engine repository](ADR-0019-retire-engine-repository.md)
- [ADR-0020: One versioned local integration contract](ADR-0020-product-integration-contract.md)
- [ADR-0021: Data classification, retention, and deletion](ADR-0021-data-classification-and-retention.md)
- [ADR-0022: Nodecode upstream and fork policy](ADR-0022-nodecode-upstream-and-fork-policy.md)
- [ADR-0023: Product release, compatibility, and rollback](ADR-0023-product-release-and-rollback.md)
- [ADR-0024: Per-platform Nodecode isolation architecture](ADR-0024-nodecode-platform-isolation.md)
- [ADR-0025: Local IPC uses the interactive OS-user trust boundary](ADR-0025-local-ipc-os-user-trust-boundary.md)
- [ADR-0026: Single-writer runtime ownership and generation fencing](ADR-0026-single-writer-runtime-lock-and-generation-fencing.md)
- [ADR-0027: Session-bound workspace grants and per-operation Viraz decisions](ADR-0027-session-bound-workspace-grants-and-operation-decisions.md)
- [ADR-0028: Bounded IDIOS host-operation registry](ADR-0028-idios-host-operation-registry.md)
- [ADR-0029: Durable Operation and Task outcome semantics](ADR-0029-durable-operation-and-task-outcome-semantics.md)
- [ADR-0030: Durable event cursors and snapshot-consistent resynchronization](ADR-0030-durable-event-cursors-and-resynchronization.md)
- [ADR-0031: Shelf document transfer, resumable import, and byte-range reads](ADR-0031-shelf-document-transfer.md)
- [ADR-0032: Canonical Shelf deep links and deterministic resolution](ADR-0032-shelf-deep-link-resolution.md)
- [ADR-0033: Verified integrated UI assets, routing, cache, CSP, and rollback](ADR-0033-integrated-ui-asset-contract.md)
- [ADR-0034: Bounded cross-product backup snapshots and reference reconciliation](ADR-0034-bounded-backup-consistency-and-reference-reconciliation.md)
- [ADR-0035: Product profile lifecycle and IDIOS workspace bindings](ADR-0035-product-profile-lifecycle-and-workspace-bindings.md)
- [ADR-0036: HTTP error taxonomy and endpoint retry guarantees](ADR-0036-http-error-taxonomy-and-endpoint-retry-guarantees.md)

Unresolved questions remain explicitly OPEN; they are not silently converted into requirements. The open review queues are [spec Issue #1](https://github.com/Idios-hub/spec/issues/1) for Project/Issue details and [spec Issue #2](https://github.com/Idios-hub/spec/issues/2) for system architecture and repository boundaries.

# Changelog

All notable changes to this specification are recorded here.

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
- Accepted one canonical local SQLite structured-data authority for the initial IDIOS host, domain-owned schema/write boundaries, and host-client access (including LAN clients) through [ADR-0011](docs/decisions/ADR-0011-local-persistence-ownership.md). Complete file/blob and backup/secret lifecycle details remain open.
- Added a proposed [logical domain map](docs/architecture/domain-map.md) and [cross-component contract catalog](docs/contracts/catalog.md) to identify ownership and integration seams without inventing APIs or wire schemas.
- Accepted [ADR-0012](docs/decisions/ADR-0012-three-product-composition.md): IDIOS, Viraz, and Shelf are three distinct products; Viraz replaces Mimi; Viraz and Shelf are both independently distributable and integrated into IDIOS. Shelf owns canonical Reader records; Viraz owns the assistant product/runtime; IDIOS authorizes access to IDIOS-owned workspace data.
- Added [Product Data Ownership and Lifecycle](docs/architecture/data-lifecycle.md) with product-owned canonical records, cross-product references, managed/external files, backup/export/restore, and deletion boundaries.
- Added [System Quality Attributes](docs/architecture/quality-attributes.md) with offline, privacy/security, portability, reliability, resource, usability, and compatibility gates.
- Accepted [ADR-0013](docs/decisions/ADR-0013-cross-product-contract-versioning.md): public cross-product contracts use semantic versioning, consumers declare tested compatibility ranges, and IDIOS releases pin exact compatible Viraz/Shelf versions and contract versions.
- Accepted [ADR-0014](docs/decisions/ADR-0014-explicit-lan-device-access.md): LAN access remains opt-in, loopback-only by default, uses explicit pairing and per-device revocable credentials, and requires protected transport and browser-origin protections.
- Updated system context, domain map, repository inventory, and contract catalog to reflect the three-product model. Exact process composition, Shelf hosted-mode storage, identity hand-off, and cross-product compatibility remain open in [spec Issue #2](https://github.com/Idios-hub/spec/issues/2).

- Accepted [ADR-0015](docs/decisions/ADR-0015-separate-product-runtimes.md): Viraz and Shelf run as separately supervised, lazy-started local runtimes over private OS IPC; IDIOS proxies their integrated UI/API through same-origin routes. Nodecode remains a further isolated worker.
- Accepted [ADR-0016](docs/decisions/ADR-0016-shelf-library-ownership-and-sharing.md): the standalone Shelf app and IDIOS attach to one Shelf-owned library/profile and runtime; IDs are stable opaque references, documents are not duplicated, and browser-only IndexedDB profiles are not silently synchronized.
- Accepted [ADR-0017](docs/decisions/ADR-0017-coordinated-workspace-backups.md): complete integrated backup uses a versioned ZIP64 .idiosbackup archive with manifest.json, product-owned immutable exports, checksums, staged restore, explicit partial status, and credentials excluded by default.
- Accepted [ADR-0018](docs/decisions/ADR-0018-initial-resource-budgets.md): provisional 8 GB/four-core/SSD reference profile and initial idle RSS/startup/CPU targets are established pending benchmark evidence.
- Accepted [ADR-0019](docs/decisions/ADR-0019-retire-engine-repository.md): the empty Engine repository has no role and must be archived; the IDIOS Go Engine remains inside idios. Added a retirement README because the repository administrative archive toggle is not exposed by the current GitHub connector.
- Refined [ADR-0014](docs/decisions/ADR-0014-explicit-lan-device-access.md) with QR pairing defaults, two-minute one-time challenge, host-approved enrollment, local CA trust bootstrap, per-device credentials, and selected private-interface binding.

### Notes

- This is a partial normative baseline, not a completed system architecture.
- Details marked OPEN remain implementation or conformance work unless a later ADR explicitly reopens the architecture choice.
- Existing implementation behavior is not implied by accepted target requirements.

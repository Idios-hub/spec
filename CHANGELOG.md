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
- Accepted Due Date validation (Due Date cannot precede Start Date), automatic transition to a distinct Overdue status for eligible Issues, exclusion of Done/Cancelled/Rejected Issues from overdue handling and approaching-Due-Date reminders, and reminder settings with a global default plus per-Issue overrides. An Overdue Issue leaves that status only through a manual status change, and may be moved directly to Done without first correcting its Due Date. Timezone and reminder delivery details, including behavior after entering Overdue, remain OPEN. See [ADR-0007](docs/decisions/ADR-0007-issue-scheduling-and-overdue.md).

### Notes

- This is a partial normative baseline, not a completed system architecture.
- Details marked OPEN remain undecided and must be resolved explicitly.
- Existing implementation behavior is not implied by accepted target requirements.

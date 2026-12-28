# Specification Status

**State:** INITIAL BASELINE IN PROGRESS  
**Normative baseline:** Partially established  
**Accepted system architecture:** Not established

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
| Logical architecture and domain boundaries | NOT STARTED | No system architecture accepted |
| Repository responsibilities and ownership | NOT STARTED | No repository split or ownership map accepted |
| Cross-repository contracts and communication | NOT STARTED | No cross-repository contracts accepted |
| Data ownership and persistence boundaries | PARTIALLY ESTABLISHED | Product-level ownership and local-first principles accepted; technical boundaries open |
| Quality attributes and conformance | NOT STARTED | Detailed measurable criteria and tests not yet established |
| Architecture decision records | PARTIALLY ESTABLISHED | ADR-0001 through ADR-0008 record accepted Sub-issue, Issue relationship, lifecycle, content, Checklist, Priority, assignment, scheduling, notification, and Activity decisions |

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

# Specification Status

**State:** INITIAL BASELINE IN PROGRESS  
**Normative baseline:** Partially established  
**Accepted system architecture:** System-level baseline established; detailed component and contract architecture remains open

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
| Logical architecture and domain boundaries | PARTIALLY ESTABLISHED | Modular-monolith baseline and three-product composition (IDIOS, Viraz, Shelf) accepted; exact runtime composition and detailed domain APIs remain open |
| Repository responsibilities and ownership | PARTIALLY ESTABLISHED | ADR-0010/0012 and inventory.md define IDIOS, Viraz, and Shelf product ownership; Engine and Nodecode fork policies remain open |
| Cross-repository contracts and communication | PARTIALLY MAPPED | Contract catalog and ADR-0013 establish versioning/compatibility defaults; operation schemas, auth, conformance suites, and release manifest implementation remain open |
| Data ownership and persistence boundaries | PARTIALLY ESTABLISHED | IDIOS owns workspace records; Shelf owns Reader records; Viraz owns assistant data. data-lifecycle.md defines categories and backup direction; exact storage adapters and export formats remain open |
| Quality attributes and conformance | PARTIALLY MAPPED | quality-attributes.md defines target quality gates; numeric budgets, reference hardware, and conformance suites remain open |
| Architecture decision records | PARTIALLY ESTABLISHED | ADR-0001 through ADR-0014 record Project/Issue requirements, modular-monolith/repository boundaries, local persistence, three-product composition, contract versioning, and LAN device access |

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

The accepted baseline and current repository inventory are documented in [system-context.md](docs/architecture/system-context.md) and [inventory.md](docs/repositories/inventory.md). Remaining owner-review decisions are consolidated in [Issue #2](https://github.com/Idios-hub/spec/issues/2). Project/Issue-specific details remain in [Issue #1](https://github.com/Idios-hub/spec/issues/1).

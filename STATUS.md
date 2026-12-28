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
| Architecture decision records | PARTIALLY ESTABLISHED | ADR-0001 through ADR-0007 record accepted Sub-issue, Issue relationship, lifecycle, content, Checklist, Priority, assignment, and scheduling decisions |

## Explicitly open project-management details

- Priority effects on sorting, filtering, automation, and other workflows.
- Timezone/date-only semantics and the exact timing options/delivery behavior for configurable Due Date reminders.
- Behavior after a Due Date has passed, including how an Issue leaves Overdue when completed, rescheduled, or reopened.
- Treatment of any additional terminal statuses beyond Done, Cancelled, and Rejected in overdue/reminder processing.
- Complete terminal status list, transition/reopening rules, and progress contribution.
- Recent Activity retention window and included change categories.
- Checklist ordering and editing/deletion behavior.
- Exact Issue progress formula, including combination of Checklist and Sub-issue contributions and propagation into Projects/Milestones.
- Attachment storage, limits, previews, versioning, and file-reference behavior.
- Assignment/contributor notification events, channels, preferences, and controls.

- Project, Milestone, and parent Issue progress formulas and weighting.
- Exact existing Issue status values (must be verified against implementation).
- Detailed status lifecycle and edge cases for automatic parent Done/restoration.
- Validation and failure handling for bulk attachment of existing Issues.
- Deletion permanence, recovery, and general confirmation behavior.
- Label hierarchy, namespaces, ownership, and applicability.
- Pull Request's future semantics and lifecycle (DEFERRED).
- Exact Sub-issue visual treatment.
- Initial Issue relationship types and their semantics; relationship directionality, constraints, metadata, and graph details.

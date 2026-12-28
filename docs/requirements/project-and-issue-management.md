# Project and Issue Management

**Status:** ACCEPTED, with explicitly OPEN details  
**Scope:** IDIOS project-management domain  
**Last updated:** 2026-12-29

This document defines accepted product semantics for Repositories, Projects, Issues, Labels, Milestones, and Sub-issues. It does not assert that every behavior is already implemented.

Normative terms such as MUST and MUST NOT describe accepted requirements. Items marked OPEN require a later explicit decision.

## Domain model

### Repository

A Repository is an independent workspace for a subject, domain, or long-running activity. It has its own Issues, files, Labels, Milestones, and Activity.

A Repository is not necessarily a Git repository.

### Project

A Project is a higher-level grouping of related Issues. It may group Issues from one or more Repositories.

Project progress is automatically calculated from the statuses/progress of its member Issues and updates when those Issues change.

**OPEN:** exact progress formula, weighting, status-to-progress mapping, treatment of blocked/cancelled Issues, and behavior when membership changes.

### Issue

An Issue is a trackable unit of work, problem, or activity. It may be independent or depend on other Issues.

The current Issue types (Task, Bug, Feature, Research) are retained. The type system is extensible; additional types may be introduced when justified. No additional type names are accepted by this document.

The current `Idios-hub/idios` implementation defines these existing status values: `open`, `in_progress`, `done`, and `cancelled` (displayed as Open, In Progress, Done, and Cancelled). The target product baseline preserves those outcomes and adds the distinct `Overdue` status. Rejected is also an accepted terminal outcome in the target lifecycle, although it is not present in the current implementation.

Overdue is a non-terminal active status. Done, Cancelled, and Rejected are terminal outcomes. The complete extensible status catalog, exact transition matrix, and reopening behavior remain **OPEN**.

### Issue relationships and dependencies

Issues may be related to other Issues across any IDIOS Repository. Relationship scope is product-wide, not restricted to a single Repository.

The relationship model MUST be extensible: the system must not be limited to a permanently fixed pair or list of relationship types. The initial built-in relationship types and their precise semantics remain **OPEN**.

A blocking relationship does not hard-lock the blocked Issue's workflow status. A user may manually move an Issue that is blocked by another Issue to In Progress or Done. Blocking is relationship/coordination information; it does not, by itself, prohibit status transitions.

The Issue page must show related Issues with at least their title, current status, and a navigable link. A graph view for Issue relationships is also accepted.

**OPEN:** initial built-in relationship types, directionality and inverse representation, duplicate/cycle constraints, relationship metadata, and graph scope/layout/filtering. Relationship changes appear in Activity.

### Pull Request

The current implementation has a Pull Request record used to review/accept completed work inside IDIOS. It is not a GitHub Pull Request and does not merge code.

The future product semantics and lifecycle of Pull Requests are **DEFERRED** pending a separate design decision. The current behavior is an implementation fact, not an accepted future workflow.


### Assignment

An Issue has one primary assignee and may have multiple additional contributors. The primary assignee is optional. The primary assignee may also be listed among the contributors.

The primary assignee is the person accountable for the Issue; contributors are additional people participating in its work.

**OPEN:** assignment permissions.

### Priority

Every Issue supports a fixed, ordered set of Priority levels:

1. Low
2. Medium
3. High
4. Urgent

There is no default Priority value. Priority is optional: an Issue may be created without one, and its Priority may remain unset or be cleared later.

**OPEN:** how Priority affects sorting, filtering, automation, and other workflows.

### Scheduling dates

Issues support optional Start Date and Due Date fields. Either date may be absent. A Due Date MUST NOT be earlier than the Start Date. When both dates are present and Due Date is earlier, the system MUST reject the invalid date combination.

When an Issue's Due Date passes while the Issue is not Done, Cancelled, or Rejected, the system MUST automatically change its status to the distinct Issue status **Overdue**. Overdue is a workflow status, not merely a visual flag.

Cancelled and Rejected Issues are excluded from overdue processing because they are terminal outcomes. They do not transition to Overdue and do not receive approaching-Due-Date reminders. Done Issues are also excluded from overdue processing and deadline reminders.

An Issue in Overdue MUST remain in that status until a user manually changes its status. Changing the Due Date alone MUST NOT automatically remove the Issue from Overdue or restore a previous status. A user MAY transition an Overdue Issue directly to Done without first changing or correcting its Due Date.

The system MUST support notifications as a Due Date approaches. Reminder configuration has a global default, with the ability to override reminder settings for an individual Issue.

Approaching-Due-Date reminders MUST stop once the Due Date passes and the Issue enters Overdue. Entering Overdue produces one status/notification event; the baseline does not send recurring overdue reminders. Done, Cancelled, and Rejected Issues do not receive approaching-deadline reminders.

**OPEN:** date-only and workspace-timezone semantics; the available reminder offsets/custom schedule; and whether an Issue-level notification mute also suppresses its deadline reminders.

### Terminal outcomes

The Issue lifecycle supports multiple terminal outcomes, not only Done. Cancelled and Rejected are examples of accepted terminal outcomes; the final list and exact names are **OPEN**.

**OPEN:** full status list, terminal/non-terminal classification, reopening rules, transition permissions, and how terminal outcomes contribute to Project, Milestone, and parent progress.

### Activity history

An Issue exposes a recent-changes Activity view. The requirement is to show recent changes, not to promise a complete, permanently retained audit history.

The Activity feed is ordered newest first, supports optional filtering by event category, and retains a rolling 90-day window. It is a recent-activity feature, not a complete permanent audit history.

**OPEN:** pagination details and any additional event categories beyond those defined in ADR-0008.

### Description

The Issue description is authored and edited as Markdown. A dedicated Rich Text editor is not required by this decision.

### Comments and discussion

The Issue model does not include a separate Comment or threaded discussion system. The Issue description is the editable content field for its explanatory text.

**OPEN:** whether other domain-specific communication or collaboration mechanisms are needed outside the Issue Comment model rejected here.

### Attachments and file references

An Issue supports both:
- direct file attachments associated with the Issue; and
- links/references to files already stored elsewhere in IDIOS.

**OPEN:** attachment storage location, size/type limits, preview behavior, versioning, permissions, and behavior when a referenced file is moved or deleted.

### Checklists

An Issue supports lightweight internal Checklists as well as Sub-issues. Checklists are intended for small steps that do not need the identity and independent lifecycle of a separate Issue. Sub-issues remain available for independently trackable work.

Each Checklist Item has only:
- a title; and
- a completion state (complete or incomplete).

Checklist Items form a single flat level; nested Checklist Items are not supported. Individual Checklist Items do not have assignees.

Completion of Checklist Items contributes directly to the containing Issue's progress. Changes to Checklist completion MUST cause the Issue's progress to be recalculated.

Users can manually reorder Checklist Items, edit their titles, mark them complete/incomplete, and delete them. Changes to the Checklist Item set or completion state MUST recalculate the containing Issue's progress. Completing every Checklist Item does not by itself force the Issue status to Done; workflow status and numeric progress are separate.

**OPEN:** the exact progress formula; how Checklist progress is combined with Sub-issue progress; and the precise propagation/aggregation behavior into Projects and Milestones.

### Watching and subscriptions

There is no Issue Watch/Subscribe feature in the accepted baseline. Users do not subscribe to arbitrary Issues for change notifications through a dedicated follow/watch mechanism.

Notifications are sent to the primary assignee and contributors, with duplicate recipients deduplicated. The actor does not receive a notification for their own change. Material events include status, assignment, Priority, scheduling, relationship, attachment, Checklist, and Sub-issue changes, plus deadline/Overdue events. Ordinary description text edits do not generate notifications.

In-app notifications are the canonical channel. Native desktop notifications are optional and subject to user settings and OS permission. Email notifications are not part of the baseline. Users have global notification preferences and may mute notifications for an individual Issue. Muting does not create a Watch/Subscribe relationship.

The exact assignment permissions and whether per-Issue mute also suppresses deadline reminders remain **OPEN**. See [ADR-0008](../decisions/ADR-0008-issue-notifications-and-activity.md).

## Labels

Labels form one shared product-wide classification system usable across IDIOS domains, including technical projects, learning, books, and notes.

Labels must not be designed as disconnected, incompatible classification systems owned independently by each module.

**OPEN:** hierarchy, namespaces, ownership, color, applicability rules, and whether every domain object can be labeled.

## Milestones

IDIOS supports both Repository-scoped and Global Milestones.

### Repository Milestones

A Repository Milestone groups goals or targets within one Repository.

### Global Milestones

A Global Milestone is an IDIOS-level grouping for larger goals. It may directly include Issues from different Repositories and complete Projects.

An Issue or Project may belong to multiple Global Milestones simultaneously.

Milestone progress is calculated automatically from the status/progress of its member Issues and Projects and updates when those members change.

**OPEN:** exact aggregation formula, weights, overlap and double-counting behavior, nested Project/Issue overlap, status mapping, blocked/cancelled semantics, dates, and lifecycle.

## Issue Sub-issues

### Relationship and cardinality

An Issue may have zero or more Sub-issues.

A Sub-issue:
- MUST belong to exactly one parent Issue;
- MUST NOT exist independently or without a parent;
- MUST NOT itself have Sub-issues (nesting is limited to one level);
- MUST NOT have direct membership in a Project, Milestone, or other grouping available to ordinary parent Issues.

The parent Issue may belong to Projects, Milestones, and other supported groupings. The Sub-issue participates in those groupings only through its parent; it is not independently added to them.

### Ordinary Issue capabilities

A Sub-issue has the same ordinary fields and capabilities as a regular Issue, including description, assignee, scheduling, due date, and its own status.

Its special constraints are the parent relationship, one-level nesting limit, and lack of direct Project/Milestone membership.

### Creation and bulk attachment

Users MUST be able to create a new Sub-issue directly from the parent Issue page.

Users MUST also be able to select multiple existing Issues and attach them to one parent Issue as Sub-issues in a single bulk operation. The selected Issues become Sub-issues of that parent and are subject to all Sub-issue constraints in this document.

**OPEN:** validation rules and failure handling for bulk operations, including how to handle a selection containing an Issue that already has a parent or has children of its own.

### Reparenting

A Sub-issue may be moved from one parent Issue to another.

It must always have exactly one parent. Moving it changes the parent relationship; it does not create direct Project or Milestone membership.

When a Sub-issue is moved, the progress of both the old and new parent Issues MUST be recalculated automatically.

### Deletion

Deleting a parent Issue normally deletes all of its Sub-issues as part of the same operation. No separate confirmation specifically for child Issues is required; ordinary parent-Issue deletion behavior governs the operation.

Deleting a Sub-issue does not by itself undo a parent's Done status if other Sub-issues remain and all remaining Sub-issues are Done.

If deleting a Sub-issue leaves its parent with no Sub-issues, the parent MUST no longer remain Done solely because of the Sub-issue completion rule. The parent returns to the status it had before being automatically set to Done. If that prior status is unavailable, the parent status becomes In Progress.

**OPEN:** soft versus permanent deletion, recovery, and general confirmation behavior for deleting an Issue.

### Number and ordering

There is no product-level fixed limit on the number of Sub-issues a parent may have. Practical implementation limits, if any, are not a product-defined cap.

Users can manually reorder Sub-issues within their parent Issue, including through drag-and-drop. Ordering is for presentation and organization; it does not affect status or progress calculations.

### Status independence and automatic parent status

Each Sub-issue has its own status, independent from its parent Issue's status. A parent and its Sub-issues may have different statuses simultaneously.

When all Sub-issues of a parent Issue are Done, the parent Issue's status automatically changes to Done.

When a parent is automatically changed to Done by this rule, its status from immediately before that automatic transition MUST be preserved. If any Sub-issue later leaves Done, the parent automatically returns to that preserved status.

A parent Issue may also be manually set to Done even when one or more Sub-issues are not Done. The same prior-status preservation applies to a manual transition to Done while its Sub-issues are incomplete. If a Sub-issue's status later changes, the parent leaves Done and returns to the preserved pre-Done status.

This means a parent may be Done while children remain incomplete, but a subsequent Sub-issue status change triggers restoration of the saved prior parent status.

**OPEN:** exact trigger semantics for which child status changes cause restoration, how to handle repeated manual parent status changes before restoration, and how the saved status is represented/persisted.

If a parent has no Sub-issues because its last Sub-issue was deleted, the zero-child rule above applies: restore the pre-automatic-Done status, or use In Progress if no prior status is available.

### Progress calculation and presentation

Parent Issue progress is automatically calculated from its Sub-issues and updates when Sub-issues change. The parent Issue's progress must be recalculated when a Sub-issue is added, removed, moved, or otherwise changes in a way that affects its contribution.

The parent Issue's Sub-issues section must display:
- each Sub-issue, including its status and progress;
- aggregate completion count, such as 3/5 completed; and
- a progress bar.

**OPEN:** exact progress formula, weighting, whether non-Done statuses contribute partial progress, and the precise mapping from child completion to the parent progress value.

The status rule (all children Done causes parent Done) is distinct from the numerical progress formula.

### User interface and discoverability

Sub-issues appear in the general Issues list, like ordinary Issues.

They must be visually distinguishable as Sub-issues, for example by a marker or indicator, and the list must provide a reference/link to their parent Issue.

The exact visual treatment remains **OPEN**.

The parent Issue page must include a dedicated Sub-issues section with each child's status and progress, aggregate completion count, and a progress bar.

## Cross-cutting progress behavior

Project progress and Global Milestone progress update automatically when their member Issues or Projects change.

Sub-issue changes update their parent Issue's progress and may trigger the parent status rules above. Since Sub-issues do not have direct Project or Milestone membership, higher-level grouping includes them through the parent Issue.

**OPEN:** aggregation formulas, weights, overlap/double-counting rules, and exact propagation behavior across nested grouping relationships.


## Remaining owner-review queue

Unresolved decisions and suggested defaults are collected in [spec Issue #1](https://github.com/Idios-hub/spec/issues/1). That issue also records implementation-conformance gaps discovered while checking the current `Idios-hub/idios` source.
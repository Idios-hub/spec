# ADR-0008: Issue notifications and recent Activity

**Status:** ACCEPTED (delegated defaults)  
**Date:** 2026-12-29  
**Scope:** Issue Activity and notifications

## Context

The Issue requirements establish a recent Activity view, assign one primary assignee plus contributors, reject a separate Watch/Subscribe feature, and require configurable Due Date reminders. The owner explicitly delegated the remaining routine product decisions to the assistant, with genuinely unresolved choices collected in [spec Issue #1](https://github.com/Idios-hub/spec/issues/1).

These defaults favor useful coordination without introducing a team-discussion system, notification noise, or an implied subscription feature.

## Decision

### Activity feed

1. An Issue's Activity feed is ordered newest first.
2. The default view shows a concise chronological feed. Users may optionally filter it by event category.
3. The baseline retention window is a rolling 90 days. This is a recent-activity feature, not a complete permanent audit log.
4. Activity records meaningful events: Issue creation; status changes (including automatic Overdue and parent/Sub-issue status effects); assignee/contributor changes; Priority and scheduling changes; relationship changes; attachment changes; and Checklist/Sub-issue lifecycle or completion changes.
5. Text edits may appear as a single “description updated” event, but Activity does not retain or expose a full historical copy/diff of the description or attached-file contents.

### Recipients and event scope

1. Issue-change notifications go to the primary assignee and contributors.
2. If the primary assignee is also a contributor, they receive only one notification for the event.
3. The person who performed the change does not receive a notification for their own action.
4. Material notification events include status, assignment, Priority, Start/Due Date, relationship, attachment, Checklist, and Sub-issue changes, plus approaching-deadline and Overdue events.
5. Ordinary description text edits do not generate notifications. The Activity feed may still record that the description changed.
6. No notification is sent to people merely because they can view an Issue. There is no Watch/Subscribe mechanism.

### Delivery and preferences

1. In-app notifications are the canonical delivery channel.
2. Native desktop notifications are supported as an optional channel, subject to the user's settings and operating-system permission.
3. Email notifications are not part of the baseline.
4. Users have global notification preferences, including event-category and channel controls.
5. A user may mute notifications for an individual Issue. Muting does not create a subscription or alter assignment.

### Due Date reminders

1. The accepted global-default/per-Issue-override model remains in force.
2. Approaching-deadline reminders stop when the Due Date passes and the Issue enters Overdue.
3. Entering Overdue creates one status/notification event; the system does not send recurring “still overdue” reminders by default.
4. Done, Cancelled, and Rejected Issues do not receive approaching-deadline reminders.

### Checklist interaction details

1. Checklist Items can be manually reordered.
2. A Checklist Item's title can be edited; it can be marked complete/incomplete and deleted.
3. Every Checklist Item mutation that changes the set or completion state recalculates the containing Issue's progress.
4. Completing every Checklist Item does not by itself force the Issue's workflow status to Done. Workflow status and numeric progress remain distinct.

## Rationale

- Assignment already expresses who is responsible and who is participating; a separate Watch mechanism would duplicate that model.
- In-app delivery works offline/local-first. Optional OS delivery provides desktop awareness without requiring an external email service or remote account.
- Suppressing self-notifications avoids noise while preserving the Activity record.
- A bounded recent Activity feed matches the accepted requirement and avoids implying a full audit/compliance log.
- Stopping reminders at the overdue transition avoids repeated reminders after the due date has already passed.
- Lightweight Checklist editing and ordering complete the accepted Checklist model without adding per-item owners, nesting, or discussion.

## Consequences

- Notification recipients are derived from Issue assignment, not a watcher list.
- The application must deduplicate recipients and suppress notifications to the actor.
- Desktop delivery must respect OS permission and user preferences; lack of desktop permission must not prevent in-app delivery.
- The 90-day retention policy must be applied consistently to the Issue Activity feed.
- The exact reminder offsets, date/time interpretation, and workspace timezone remain open.
- Progress formulas and aggregation across Checklists, Sub-issues, Projects, and Milestones remain open.

## Follow-up

See [spec Issue #1](https://github.com/Idios-hub/spec/issues/1) for the remaining owner-review decisions, proposed defaults, and implementation-conformance gaps.

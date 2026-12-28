# ADR-0007: Issue scheduling, overdue behavior, and reminders

- **Status:** Accepted, with explicitly OPEN details
- **Date:** 2026-12-29
- **Decision area:** Issue scheduling and lifecycle

## Context

Issues support optional Start Date and Due Date values. The specification needs to define date validation, what happens when work passes its deadline, and whether deadline reminders are available.

## Accepted decisions

1. **Both dates are optional.** An Issue may have a Start Date, a Due Date, both, or neither.
2. **Date ordering is validated.** A Due Date MUST NOT be earlier than the Start Date. If both are present and Due Date is earlier, the system MUST reject that date combination.
3. **Overdue is a distinct Issue status.** When an Issue's Due Date passes while it is not Done, Cancelled, or Rejected, the system MUST automatically change its status to **Overdue**. Overdue is a workflow status, not merely a visual indicator.
4. **Terminal outcomes are excluded.** Cancelled and Rejected Issues do not enter Overdue and do not receive approaching-Due-Date reminders. Done Issues are likewise excluded from overdue processing and deadline reminders.
5. **Reminder configuration has two scopes.** The system MUST support a global default for approaching-Due-Date reminders and allow an individual Issue to override that default.
6. **Leaving Overdue requires a manual status change.** An Issue in Overdue remains there until a user manually changes its status. Changing the Due Date alone MUST NOT automatically remove the Issue from Overdue or restore a previous status.
7. **Direct completion is allowed.** A user MAY transition an Overdue Issue directly to Done without first changing or correcting its Due Date.

## Rationale

Optional dates avoid forcing scheduling metadata onto every Issue. Rejecting an impossible date range preserves a coherent schedule. Representing Overdue as a distinct workflow status makes lapsed deadlines explicit in the Issue lifecycle. Excluding completed, cancelled, and rejected work avoids continuing deadline handling for Issues that no longer require execution. Requiring a manual status change prevents a Due Date edit from silently changing workflow state, while allowing direct completion avoids making deadline correction a prerequisite for recording finished work. A global reminder default with per-Issue overrides provides consistent behavior while allowing exceptions for individual Issues.

## OPEN follow-ups

- Timezone and date-only semantics.
- Available reminder timing choices and delivery channels.
- Whether reminder notifications should continue or change after an Issue has entered Overdue.
- How any additional terminal statuses beyond Done, Cancelled, and Rejected are treated.

## Consequences

- Implementations MUST validate Start Date and Due Date ordering.
- Implementations MUST expose an Overdue indication when the accepted overdue condition is met.
- Implementations MUST automatically transition eligible Issues to the distinct Overdue status when their Due Date passes.
- An Issue in Overdue MUST remain there until a user manually changes its status; changing the Due Date alone MUST NOT automatically clear Overdue or restore a prior status.
- Implementations MUST allow a user to transition an Overdue Issue directly to Done without first changing or correcting its Due Date.
- Cancelled, Rejected, and Done Issues MUST be excluded from overdue processing and approaching-Due-Date reminders.
- Implementations MUST provide a global default for Due Date reminders and allow per-Issue overrides; detailed timing choices and delivery contracts remain OPEN.
- The canonical Issue status model MUST include Overdue as a distinct status.

## Affected requirements

- [Project and Issue Management](../requirements/project-and-issue-management.md#scheduling-dates)

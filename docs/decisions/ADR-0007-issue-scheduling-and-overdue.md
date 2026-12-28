# ADR-0007: Issue scheduling, overdue behavior, and reminders

- **Status:** Accepted, with explicitly OPEN details
- **Date:** 2026-12-29
- **Decision area:** Issue scheduling and lifecycle

## Context

Issues support optional Start Date and Due Date values. The specification needs to define date validation, what happens when work passes its deadline, and whether deadline reminders are available.

## Accepted decisions

1. **Both dates are optional.** An Issue may have a Start Date, a Due Date, both, or neither.
2. **Date ordering is validated.** A Due Date MUST NOT be earlier than the Start Date. If both are present and Due Date is earlier, the system MUST reject that date combination.
3. **Overdue marking and status transition both occur.** When an Issue's Due Date passes while the Issue is not Done, the system MUST mark it as Overdue and MUST automatically change its status. The Overdue indication and the status transition are distinct behaviors.
4. **Configurable reminders are supported.** The system MUST support notifications as a Due Date approaches, with user-configurable reminder timing.

## Rationale

Optional dates avoid forcing scheduling metadata onto every Issue. Rejecting an impossible date range preserves a coherent schedule. Separating the Overdue indication from the status transition makes lateness visible without conflating a time-derived condition with the Issue's workflow status. Configurable reminders allow different work rhythms without imposing one universal notification schedule.

## OPEN follow-ups

- The target status for the automatic overdue transition.
- Which non-Done statuses are eligible for automatic overdue transition, including how other terminal outcomes such as Cancelled or Rejected are treated.
- Timezone and date-only semantics.
- Available reminder timing choices, delivery channels, and behavior after the Due Date has passed.
- Whether reminder preferences are configured globally, per Repository, per Issue, or through a combination of scopes.

## Consequences

- Implementations MUST validate Start Date and Due Date ordering.
- Implementations MUST expose an Overdue indication when the accepted overdue condition is met.
- Implementations MUST perform an automatic status transition for eligible non-Done Issues once the target status and eligibility rules are resolved.
- Implementations MUST provide configurable Due Date-approach notifications; detailed configuration and delivery contracts remain OPEN.
- The system architecture must be able to represent overdue state separately from the canonical Issue status, unless a later explicit decision supersedes this ADR.

## Affected requirements

- [Project and Issue Management](../requirements/project-and-issue-management.md#scheduling-dates)

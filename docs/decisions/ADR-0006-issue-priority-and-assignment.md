# ADR-0006: Issue Priority and assignment

- **Status:** Accepted with open details
- **Date:** 2026-12-29
- **Decision owners:** IDIOS product owner

## Context

Issues need a consistent way to communicate urgency and accountability without forcing every Issue to have an assigned person. The assignment model must also allow the accountable person to participate as one of several contributors.

## Decisions

1. Issue Priority uses a fixed, ordered set of four levels: `Low`, `Medium`, `High`, and `Urgent`, in ascending order.
2. A newly created Issue has no default Priority value. The user selects the Priority rather than having the system silently assign one.
3. An Issue has at most one primary assignee. The primary assignee is optional.
4. An Issue may have multiple contributors in addition to its primary assignee.
5. The primary assignee may also appear in the contributor list. These roles are not mutually exclusive.

## Consequences

- Priority values are consistent across Issues and are not user-defined per Issue.
- The absence of a default avoids silently assigning an urgency level.
- Issues can exist without a primary assignee.
- The accountable person may also be represented as a contributor without requiring duplicate person records or disallowing the overlap.

## Open questions

- Must a Priority be selected when creating an Issue, or may it remain unset? Can it be cleared after creation?
- How does Priority affect sorting, filtering, automation, reminders, or other workflows?
- What permissions govern assignment and contributor changes?
- Which notifications, if any, are sent to assignees and contributors, and how are preferences controlled?

## Affected requirements

- [Project and Issue Management](../requirements/project-and-issue-management.md)
- [ADR-0003: Issue assignment, priority, scheduling, outcomes, and activity](ADR-0003-issue-fields-and-lifecycle.md)

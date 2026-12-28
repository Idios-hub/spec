# ADR-0003: Issue assignment, priority, scheduling, outcomes, and activity

- **Status:** Accepted with open details
- **Date:** 2026-12-29
- **Decision owners:** IDIOS product owner

## Context

The Issue model needs a consistent baseline for accountability, urgency, scheduling, lifecycle outcomes, and visibility into recent changes.

## Decisions

1. An Issue has one primary assignee and may have multiple additional contributors.
2. An Issue has a Priority field with a fixed set of levels.
3. Start Date and Due Date are both supported and optional.
4. The lifecycle supports multiple terminal outcomes beyond Done. Cancelled and Rejected are accepted examples, but the complete set is not yet fixed.
5. The Issue page provides a recent-changes Activity view. This does not imply a complete permanent audit history.

## Consequences

- The data model must distinguish the accountable primary assignee from additional contributors.
- Priority is a first-class Issue attribute rather than being represented only through Labels.
- Scheduling must support either date independently.
- Progress aggregation must eventually define how each terminal outcome contributes; this is not decided here.
- Activity presentation and retention must not be specified as a complete immutable audit log without a further decision.

## Open questions

- Is a primary assignee required, and may the primary assignee also appear among contributors?
- What are the fixed Priority levels, their ordering, and the default/unset behavior?
- What validation and timezone semantics apply to Start Date and Due Date?
- What is the complete set of terminal statuses, and what are the reopening and transition rules?
- How do terminal outcomes affect Project, Milestone, and parent Issue progress?
- What does “recent” mean for Activity retention, and which change types are shown?

## Affected requirements

- [Project and Issue Management](../requirements/project-and-issue-management.md)

# ADR-0005: Checklist structure and progress

- **Status:** Accepted with open details
- **Date:** 2026-12-29
- **Decision owners:** IDIOS product owner

## Context

An Issue needs a lightweight way to track small steps that do not warrant the independent identity and lifecycle of a Sub-issue. The Checklist model should remain simpler than a full Issue.

## Decisions

1. Each Checklist Item has only a title and a completion state.
2. Checklists are single-level. A Checklist Item cannot contain nested items.
3. Checklist Items do not have individual assignees.
4. Completion of Checklist Items contributes directly to the containing Issue's progress. A Checklist change must trigger recalculation of that Issue's progress.

## Consequences

- Checklist Items are lightweight completion markers, not miniature Issues.
- Independent work with its own status, assignment, or lifecycle should be represented by a Sub-issue rather than expanded Checklist Item fields.
- Issue progress must account for Checklist completion as well as any applicable Sub-issue contributions.
- Projects and Milestones continue to derive progress from their member Issues/Projects; the exact propagation and aggregation formula remains open.

## Open questions

- What ordering, editing, and deletion operations are supported for Checklist Items?
- What is the exact Issue progress formula?
- How are Checklist contributions combined with Sub-issue contributions?
- How does Issue progress propagate into Project and Milestone progress, including overlap and weighting?

## Affected requirements

- [Project and Issue Management](../requirements/project-and-issue-management.md)
- [ADR-0004: Issue content and interactions](ADR-0004-issue-content-and-interactions.md)

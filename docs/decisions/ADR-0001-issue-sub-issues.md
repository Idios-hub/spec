# ADR-0001: One-level Issue Sub-issues

**Status:** ACCEPTED  
**Date:** 2026-12-29  
**Decision owner:** IDIOS product owner

## Context

Issues need to support decomposition into smaller trackable units while preserving a simple project-management model. Sub-issues should remain part of the parent Issue's work rather than becoming independent members of higher-level groupings.

## Decision

1. An Issue may have multiple Sub-issues.
2. Every Sub-issue belongs to exactly one parent Issue; orphan Sub-issues are not allowed.
3. Nesting is limited to one level. A Sub-issue cannot itself have Sub-issues.
4. A Sub-issue has ordinary Issue fields and capabilities, but cannot independently belong to Projects, Milestones, or other parent-level groupings.
5. Users can create a Sub-issue from its parent page or select multiple existing Issues and attach them to one parent in a bulk operation.
6. Sub-issues can be moved between parent Issues. Both affected parents' progress is recalculated.
7. Deleting a parent Issue normally deletes all its Sub-issues in the same operation, without a separate child-deletion confirmation.
8. Sub-issues have independent statuses. When all children are Done, the parent becomes Done automatically. The parent's pre-Done status is preserved and restored if a child later leaves Done. A parent may also be manually set to Done while children remain incomplete; a later child status change restores the preserved pre-Done status.
9. If deletion of the last child leaves the parent with no Sub-issues, restore the pre-automatic-Done status; if unavailable, use In Progress.
10. There is no product-level fixed child-count limit. Child order is manually configurable, including drag-and-drop.
11. Sub-issues appear in the general Issues list with a visual distinction and a parent reference. The parent page has a dedicated Sub-issues section showing child status/progress, aggregate completion count, and a progress bar.

## Consequences

- The domain model needs a strict single-parent relationship for Sub-issues.
- The system must prevent child-of-child relationships.
- Project and Milestone membership is resolved through the parent Issue, not directly on the Sub-issue.
- Parent progress and status behavior must be kept distinct: numeric progress aggregation is not the same rule as automatic Done transitions.
- Parent status restoration requires preserving the status that preceded Done.
- Moving, adding, removing, or changing children may require recalculating parent progress and status.
- The UI must expose the relationship in both the general Issues list and the parent Issue page.

## Open follow-up decisions

- Exact numerical progress formula and weighting.
- Exact child status-change triggers and behavior under repeated manual parent transitions.
- Validation and failure handling for bulk attachment of existing Issues.
- Deletion permanence, recovery, and general confirmation behavior.
- Exact visual marker and parent-reference presentation.

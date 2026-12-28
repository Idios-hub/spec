# ADR-0002: Cross-repository extensible Issue relationships

**Status:** ACCEPTED  
**Date:** 2026-12-29  
**Decision owner:** IDIOS product owner

## Context

Issues can depend on or otherwise relate to work in other parts of IDIOS. Restricting relationships to a single Repository would prevent coordination across the product's shared project-management space.

## Decision

1. Issue relationships may connect Issues across all IDIOS Repositories.
2. The relationship model is extensible; it is not permanently limited to a fixed set of relationship types.
3. An Issue that is blocked by another Issue may still be manually moved to In Progress or Done. A blocking relationship does not hard-lock status transitions.
4. An Issue page displays related Issues with their title, status, and a navigable link.
5. A graph view for Issue relationships is desired as part of the product experience.

## Consequences

- Relationship references must work across Repository boundaries.
- Relationship type semantics must be represented in a way that permits future types.
- Workflow status transitions must not be rejected solely because an Issue has an unresolved blocker.
- The Issue detail experience must expose related Issues; a graph presentation must be supported by the eventual design.

## Open follow-up decisions

- Which relationship types ship initially and the exact semantics of each.
- Directionality, inverse labels, and how relationships are stored/displayed.
- Whether duplicate relationships or cycles are permitted.
- Relationship metadata and Activity behavior.
- Graph scope, layout, filtering, and navigation behavior.

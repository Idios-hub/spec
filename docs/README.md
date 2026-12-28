# Specification Map

This directory contains the normative specification, organized by subject.

| Area | Responsibility |
|---|---|
| [Product](product/README.md) | What IDIOS is, its scope, users, product principles, and product-level behavior |
| [Requirements](requirements/README.md) | Atomic functional and non-functional requirements, feature definitions, and acceptance criteria |
| [Architecture](architecture/README.md) | System structure, domains, components, runtime topology, and internal boundaries |
| [Repositories](repositories/README.md) | Repository responsibilities, ownership, dependency rules, and source distribution |
| [Contracts](contracts/README.md) | Interfaces and protocols between components/repositories, including data and lifecycle contracts |
| [Rules](rules/README.md) | Organization-wide and system-wide normative engineering rules |
| [Decisions](decisions/README.md) | Architecture Decision Records and unresolved decision register |

## Current accepted baseline

- [Product vision](product/vision.md)
- [Project and Issue management requirements](requirements/project-and-issue-management.md)
- [System context and architecture baseline](architecture/system-context.md)
- [Initial logical domain map](architecture/domain-map.md)
- [Repository inventory and responsibility boundaries](repositories/inventory.md)
- [Cross-component contract catalog](contracts/catalog.md)
- [ADR-0009: Modular monolith and local application host](decisions/ADR-0009-modular-monolith-and-local-host.md)
- [ADR-0010: Repository responsibilities and product boundaries](decisions/ADR-0010-repository-responsibilities.md)

Open review queues: [Project/Issue details — Issue #1](https://github.com/Idios-hub/spec/issues/1) · [System architecture and repository boundaries — Issue #2](https://github.com/Idios-hub/spec/issues/2)

The specification is developed incrementally. Each document identifies accepted target decisions, verified implementation facts, proposed defaults, and unresolved details separately.

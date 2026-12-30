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
- [ADR-0012: Three first-party products — IDIOS, Viraz, and Shelf](decisions/ADR-0012-three-product-composition.md)
- [Product Integration Contract](contracts/product-integration.md)
- [Product Runtime Identity and Discovery Integrity](contracts/runtime-identity.md)
- [IDIOS Host Operation Registry v1](contracts/host-operation-registry.md)
- [Operation and Event Semantics](contracts/operation-semantics.md)
- [Stream Resource Limits and Backpressure Policy](contracts/stream-resource-limits.md) — normative per-profile limits, buffer bounds, slow-consumer recovery and stream disconnection semantics.
- [Cross-Product Contract Detail Register — open questions](contracts/contract-detail-register.md)
- [Data Classification and Retention](contracts/data-classification.md)
- [IDIOS Application Client API](contracts/idios-client-api.md)
- [Internal Domain and Persistence Boundaries](contracts/internal-boundaries.md)
- [File and Document Reference Contract](contracts/file-reference.md)
- [ADR-0031: Shelf document transfer and resumable import](decisions/ADR-0031-shelf-document-transfer.md)
- [ADR-0032: Canonical Shelf deep links and deterministic resolution](decisions/ADR-0032-shelf-deep-link-resolution.md)
- [ADR-0033: Verified integrated UI assets, routing, cache, CSP, and rollback](decisions/ADR-0033-integrated-ui-asset-contract.md)
- [ADR-0034: Bounded cross-product backup snapshots and reference reconciliation](decisions/ADR-0034-bounded-backup-consistency-and-reference-reconciliation.md)
- [ADR-0035: Product profile lifecycle and IDIOS workspace bindings](decisions/ADR-0035-product-profile-lifecycle-and-workspace-bindings.md)
- [ADR-0036: HTTP error taxonomy and endpoint retry guarantees](decisions/ADR-0036-http-error-taxonomy-and-endpoint-retry-guarantees.md)
- [ADR-0037: Stream backpressure and bounded resource quotas](decisions/ADR-0037-stream-backpressure-and-resource-quotas.md)
- [ADR-0038: Product runtime identity and discovery integrity](decisions/ADR-0038-product-runtime-identity-and-discovery-integrity.md)
- [Provider Adapter Contract](contracts/provider-adapter.md)
- [Integrated Backup Format v1](contracts/backup-format.md)
- [ADR-0020: Local product integration contract](decisions/ADR-0020-product-integration-contract.md)
- [ADR-0021: Data classification and retention](decisions/ADR-0021-data-classification-and-retention.md)
- [ADR-0022: Nodecode pin and fork policy](decisions/ADR-0022-nodecode-upstream-and-fork-policy.md)
- [ADR-0023: Product release and rollback](decisions/ADR-0023-product-release-and-rollback.md)
- [ADR-0024: Per-platform Nodecode isolation](decisions/ADR-0024-nodecode-platform-isolation.md)
- [ADR-0015: Supervised local product runtimes](decisions/ADR-0015-separate-product-runtimes.md)
- [ADR-0016: Shared Shelf library ownership](decisions/ADR-0016-shelf-library-ownership-and-sharing.md)
- [ADR-0017: Coordinated workspace backup](decisions/ADR-0017-coordinated-workspace-backups.md)
- [ADR-0018: Initial resource budgets](decisions/ADR-0018-initial-resource-budgets.md)
- [ADR-0019: Retire Engine repository](decisions/ADR-0019-retire-engine-repository.md)

Open review queues: [Project/Issue details — Issue #1](https://github.com/Idios-hub/spec/issues/1) · [Top-level architecture decisions — Issue #2](https://github.com/Idios-hub/spec/issues/2) · [Cross-product contract details — Issue #5](https://github.com/Idios-hub/spec/issues/5)

The specification is developed incrementally. Each document identifies accepted target decisions, verified implementation facts, provisional quantitative targets, and remaining implementation details separately.

- [ADR-0025–0038: IPC trust, runtime fencing, workspace grants, host-operation registry, operation lifecycle, event resynchronization, Shelf document transfer, deep-link resolution, integrated UI assets, backup consistency, stream backpressure, and product runtime identity](decisions/README.md)

- [Product Profile Management Contract](contracts/profile-management.md) — `idios.product-profiles` 1.0.0, independent product profile catalogs and IDIOS workspace bindings.

- [Endpoint Error and Retry Matrix](contracts/endpoint-error-retry-matrix.md) — normative route-by-route error, idempotency, precondition and retry guarantees.

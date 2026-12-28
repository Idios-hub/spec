# ADR-0010: Repository Responsibilities and Product Boundaries

**Status:** ACCEPTED BASELINE, with explicitly OPEN integration details  
**Date:** 2026-12-29  
**Scope:** Repositories currently visible under the `Idios-hub` organization

## Context

The IDIOS product vision says the modules should be integrated by default and separable by design. It also explicitly says module independence does not imply a separate Git repository. The organization currently has a mix of the IDIOS application, a standalone reading product, a separate assistant product, a fork of an upstream runtime, a specification repository, and an empty repository.

Without explicit boundaries, organizational co-location can be mistaken for product ownership or runtime dependency.

## Decision

1. `Idios-hub/spec` is the normative specification/governance repository. It is not linked into runtime binaries.
2. `Idios-hub/idios` is the IDIOS product composition root and initial implementation home. It owns product assembly and the local host, including application services, local persistence for IDIOS-owned records, API, CLI, and integrated Web experience.
3. `Idios-hub/shelf` owns the standalone Shelf reading product and its Reader-domain semantics/data lifecycle. It may integrate with IDIOS only through an explicit public contract. It must not be coupled through private database tables or UI internals.
4. `Idios-hub/viraz` is a separate product. It is not part of the IDIOS build, runtime, or mandatory dependency graph. Any future integration requires a separate explicit contract.
5. `Idios-hub/nodecode` is a fork of `nodecode-ai/nodecode`, not an IDIOS domain module. The baseline is to consume a reviewed pinned upstream runtime through an adapter. Use the organizational fork only when an explicit, reviewed patch requires it.
6. Mimi is a first-party harness project intended for an IDIOS-first host integration and possible future independent extraction. Its precise source/product ownership and release boundary are not inferred from the current repository inventory; IDIOS integrates it through an explicit host adapter.
7. `Idios-hub/engine` is currently empty and has no accepted responsibility. No IDIOS source code is moved there and no dependency is introduced until a concrete reusable boundary and release need are approved.
8. A repository boundary is a source ownership/versioning boundary only. It does not automatically imply a separate process, service, database, deployment, or user-facing product.
9. Do not create additional frontend/backend/notes repositories merely to mirror internal folders. A Mimi repository may be justified by the independently distributable harness boundary, but only after its API, ownership, tests, and release requirements are explicit. Extraction follows the criteria in [inventory.md](../repositories/inventory.md).

## Rationale

- The IDIOS product must remain unified while allowing real independent modules to mature.
- Shelf has its own standalone product requirements and therefore needs explicit Reader data ownership.
- Viraz has its own host, interfaces, data model, and security model; importing it into IDIOS would create unwanted coupling.
- Nodecode is upstream agent-runtime technology, not product-domain code.
- The empty Engine repository does not establish a meaningful boundary by itself.

## Consequences

- The repository responsibility table in [inventory.md](../repositories/inventory.md) is the authoritative current inventory.
- IDIOS remains the only product composition root for the IDIOS application.
- Shelf/IDIOS data authority and integration topology remain OPEN.
- Viraz and IDIOS may independently use upstream Nodecode, but neither depends on the other's adapter or application code.
- Nodecode source/runtime revision and patch provenance must be explicit wherever it is consumed.
- The Engine repository remains unassigned until its role is approved.

## Open decisions

See [spec Issue #2](https://github.com/Idios-hub/spec/issues/2) for Shelf integration, Engine repository purpose, Nodecode fork policy, LAN identity/security, persistence ownership, packaging, contract versioning, and future extraction criteria.

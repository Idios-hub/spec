# ADR-0019: Retire the unused Engine repository

**Status:** ACCEPTED — REPOSITORY ARCHIVAL REQUIRED  
**Date:** 2026-12-29

## Context

The organization has an `Idios-hub/engine` repository with no source files, no README, no language, no release, and no current consumers. The actual IDIOS Go Engine is already part of the `Idios-hub/idios` application and is a product-owned internal architecture layer.

A repository named `engine` is not evidence that a separately versioned shared engine is needed. There is no second product host consuming a common IDIOS engine, and extracting it now would create an artificial abstraction and release boundary.

## Decision

1. **Do not move the IDIOS Go Engine out of the `idios` repository.** Its domain/application/ports/storage layers remain part of the IDIOS modular monolith.
2. **Do not place generic shared code, cross-product contracts, Viraz runtime code, or Shelf Reader code in `Idios-hub/engine`.** Cross-product contracts belong in `spec`; product implementations remain in their product repositories.
3. **Retire `Idios-hub/engine` and archive it.** It has no active product responsibility and must not become a dependency of any product.
4. A future shared engine may be proposed only when at least two independently owned products need the same stable capability, the API can be versioned without exposing private product data, and measured reuse justifies a separate release lifecycle. Such a proposal must be a new ADR and must not silently reactivate this repository.

## Consequences

- No product may add a dependency on `Idios-hub/engine`.
- The organization should set the repository's GitHub archived state. Until that administrative toggle is applied, the repository README must state that it is retired and not for new code.
- The empty repository is retained only to preserve its name/history until archived; this does not imply a future commitment to build a shared engine.

## Related documents

- [ADR-0009: Modular monolith and local host](ADR-0009-modular-monolith-and-local-host.md)
- [ADR-0010: Repository responsibilities](ADR-0010-repository-responsibilities.md)
- [Repository inventory](../repositories/inventory.md)
- [Architecture review Issue #2](https://github.com/Idios-hub/spec/issues/2)

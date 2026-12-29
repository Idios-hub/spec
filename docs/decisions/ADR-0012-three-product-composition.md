# ADR-0012: Three first-party products with integrated IDIOS composition

**Status:** ACCEPTED  
**Date:** 2026-12-29

## Context

The organization maintains three related but independently meaningful products:

- IDIOS: the integrated personal information and life-management environment.
- Viraz: the personal AI assistant, formerly described in IDIOS architecture as Mimi.
- Shelf: the focused local-first reading workspace.

The previous architecture treated Mimi as an IDIOS-first harness with possible future extraction, and treated Shelf integration/data ownership as unresolved. That no longer matches the product direction. Viraz and Shelf are both standalone products, and both are also available as integrated capabilities inside IDIOS.

A product boundary and a repository boundary must remain meaningful even when the products are composed into one user experience.

## Decision

### Product model

1. **IDIOS, Viraz, and Shelf are three distinct first-party products.**
2. **IDIOS is the integrated product and composition environment.** It presents its own life-management domains together with Viraz assistant capabilities and Shelf reading capabilities.
3. **Viraz is independently distributable and integrated into IDIOS.** Viraz replaces Mimi; Mimi is superseded as a product/architecture name.
4. **Shelf is independently distributable and integrated into IDIOS.** Shelf is the canonical owner of the Reader domain.
5. Integration does not transfer product ownership, erase independent release boundaries, or authorize private source/database coupling.

### Ownership

- **IDIOS** owns its workspace identity, personal/work/knowledge domains other than the Reader domain, application host, domain APIs, and authorization for operations on IDIOS-owned resources.
- **Viraz** owns assistant identity and UX, agent/task/session lifecycle, orchestration, durable assistant memory, Nodecode supervision and RPC, Viraz policy/approvals/audit, provider configuration, and Viraz data lifecycle.
- **Shelf** owns Reader-domain identity and lifecycle: library/document records, reading progress, bookmarks, annotations, quotes, and Reader-specific import/export.
- **Nodecode Core** remains an external agent runtime managed by Viraz. It is not an IDIOS domain and does not receive direct access to IDIOS storage.
- **IDIOS Notes, Projects, Plans, and relationships** may reference stable Shelf identifiers, but do not become owners of Shelf records.

### Integration rules

1. IDIOS integrates Viraz through a versioned public contract. Viraz remains usable independently through its own interfaces.
2. IDIOS integrates Shelf through a versioned public contract. Shelf remains usable independently through its own interfaces.
3. No product reads or writes another product's private database or private implementation packages.
4. Viraz requests IDIOS-owned data/actions through typed, scoped operations. IDIOS validates the request and executes it through the owning domain Application API.
5. Viraz policy determines whether the assistant may propose/request an action; IDIOS independently authorizes access to IDIOS-owned resources. Both checks are required and neither substitutes for the other.
6. Shelf is authoritative for Reader records in both standalone and IDIOS-integrated use. The same library must be usable without duplicate authoritative annotations, reading progress, or copied source PDFs.
7. Product composition should preserve offline/local-first operation and should not require a remote hosted service.

### Runtime composition remains deliberately open

The decision does not yet select whether IDIOS composes Viraz and Shelf through in-process packages, bundled/supervised local runtimes, or local IPC. Choose the simplest mechanism that preserves independent releases, clear data ownership, security boundaries, failure behavior, and acceptable resource use. A repository boundary alone does not require a separate process.

Viraz's Nodecode execution remains subject to its OS-enforced isolation and broker release gates. IDIOS must not enable an unisolated agent runtime merely to make the integrated UI appear functional.

## Consequences

- The former Mimi architecture is superseded. New IDIOS architecture work must refer to Viraz, not Mimi.
- The IDIOS repository owns integration adapters and product composition, not Viraz or Shelf internals.
- The Shelf repository owns Reader-domain implementation and data semantics; IDIOS must not maintain a competing authoritative Reader implementation.
- Cross-product contracts, compatibility testing, identity hand-off, deep links, event correlation, and backup/export behavior must be specified.
- The exact process topology and storage adapters for hosted mode remain open and are tracked in spec Issue #2.

## Alternatives considered

- **Keep Mimi as an IDIOS subsystem and optionally extract later:** rejected because the assistant is now a separate product named Viraz with its own repository and architecture.
- **Make Shelf only an IDIOS module:** rejected because Shelf is independently distributable and owns its Reader product semantics.
- **Integrate by directly sharing databases or private packages:** rejected because it couples release cycles and creates ambiguous data authority.
- **Make every product a remote service:** rejected because local-first operation, resource use, and single-owner workflows do not justify mandatory network/service deployment.

## Related documents

- [System context](../architecture/system-context.md)
- [Logical domain map](../architecture/domain-map.md)
- [Repository inventory](../repositories/inventory.md)
- [Contract catalog](../contracts/catalog.md)
- [ADR-0010: Repository responsibilities](ADR-0010-repository-responsibilities.md)
- [ADR-0011: Local persistence ownership](ADR-0011-local-persistence-ownership.md)
- [Architecture review Issue #2](https://github.com/Idios-hub/spec/issues/2)

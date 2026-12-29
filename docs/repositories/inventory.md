# Repository Inventory and Responsibility Boundaries

**Status:** ACCEPTED repository inventory and product-boundary baseline; implementation conformance pending  
**Verified:** 2026-12-29  
**Scope:** Repositories currently visible under the `Idios-hub` organization

This document distinguishes verified repository facts from target ownership decisions. A repository's existence or name does not imply a process, service, database, or product boundary.

## Organization inventory

The following six repositories were returned by the organization repository listing on 2026-12-29.

| Repository | Verified current state | Product/architecture role |
|---|---|---|
| [`spec`](https://github.com/Idios-hub/spec) | Specification and governance documents; no runtime application code | Normative source of truth for IDIOS product, architecture, repository, and contract decisions |
| [`idios`](https://github.com/Idios-hub/idios) | Go application; SQLite storage; CLI; local HTTP server; embedded Web client; single `idios` executable release shape | IDIOS product composition root and initial implementation home |
| [`shelf`](https://github.com/Idios-hub/shelf) | Independent local-first PDF-reading product; product/architecture specifications and foundation work | Standalone Reader product and canonical owner of the Reader domain; integrated as IDIOS's reading experience through a public contract |
| [`viraz`](https://github.com/Idios-hub/viraz) | Separate Rust personal assistant; specification-first; upstream Nodecode RPC direction; security/platform validation pending | Independent assistant product, also integrated into IDIOS through a public contract |
| [`nodecode`](https://github.com/Idios-hub/nodecode) | GitHub fork of [`nodecode-ai/nodecode`](https://github.com/nodecode-ai/nodecode) | Upstream runtime fork/maintenance surface; not an IDIOS-owned domain module |
| [`engine`](https://github.com/Idios-hub/engine) | Retired repository; README prohibits code/dependencies; GitHub archive flag still pending | No active product role; archival required by ADR-0019 |

IDIOS, Viraz, and Shelf are three distinct products. Viraz and Shelf are independently distributable and are also integrated into the IDIOS product. Product integration does not erase repository ownership or require private source/database coupling.

No separate `frontend`, `backend`, or `notes` repository is currently present in the visible organization inventory. Mimi is superseded by Viraz and must not be treated as a current product or target architecture.

## Accepted ownership boundaries

### `Idios-hub/spec`

Owns:
- normative product vision and requirements;
- accepted, proposed, deferred, and rejected decisions;
- logical architecture and runtime topology;
- repository responsibility and dependency policy;
- cross-repository contracts and conformance requirements.

Must not own runtime code or become a source dependency of production binaries. Implementations reference its published contracts and requirement identifiers.

### `Idios-hub/idios`

Owns the IDIOS product and its initial composition:
- local application lifecycle and product assembly;
- IDIOS domain and application services;
- local persistence and migrations for IDIOS-owned records;
- CLI and local HTTP/API adapters;
- integrated Web experience and desktop distribution composition;
- first-party integration adapters and policy enforcement.

The current implementation is a modular application inside one repository. Keep its Web, CLI, Go application and storage together until a real extraction decision is accepted. Do not create `frontend`, `backend`, or `notes` repositories merely to mirror internal folders.

### `Idios-hub/shelf`

Owns the standalone Shelf reading product and its Reader-domain semantics, including document identity, reading state, bookmarks, annotations, quotes, and its own portability lifecycle as specified in Shelf's repository.

Shelf remains independently distributable and is the canonical owner of Reader-domain records in both standalone and IDIOS-integrated use. Its integration into IDIOS must use a documented boundary. Neither IDIOS nor Shelf may reach into the other's private database/schema.

**Accepted:** Shelf owns all Reader-domain records and is the canonical authority for documents, annotations, quotes, bookmarks, and reading progress. IDIOS integrates Shelf as its reading experience and may link Shelf records to IDIOS-owned records. Both products must access the same library without duplicating source documents or authoritative Reader records.

**Accepted:** Shelf uses a separately supervised local runtime over private OS IPC; standalone Shelf and integrated IDIOS attach to the same Shelf-owned local library/profile. IDIOS uses stable opaque Shelf IDs and the public API; no duplicate PDFs or Reader records. See [ADR-0015](../decisions/ADR-0015-separate-product-runtimes.md) and [ADR-0016](../decisions/ADR-0016-shelf-library-ownership-and-sharing.md). Exact operations/events and per-platform implementation remain tracked in [Issue #2](https://github.com/Idios-hub/spec/issues/2).

### `Idios-hub/viraz`

Owns the Viraz assistant product: Rust host, interfaces, policy, approvals, audit, data lifecycle, and its explicit Nodecode/provider integration.

Viraz is not an IDIOS-private subsystem. It is a standalone assistant product and is also integrated into IDIOS. IDIOS and Viraz communicate only through an explicit public integration contract. Viraz owns assistant identity, sessions, task orchestration, memory, Nodecode runtime, policy/approval/audit, and its product data. IDIOS owns its workspace data and domain APIs, and authorizes every request to access or mutate IDIOS-owned resources. The selected runtime composition is a separately supervised local process over private OS IPC; see [ADR-0015](../decisions/ADR-0015-separate-product-runtimes.md). Exact contract schemas, process discovery, and per-platform implementation remain tracked in Issue #2.

### `Idios-hub/nodecode`

Is verified as a GitHub fork of `nodecode-ai/nodecode`. It is not a domain module owned by IDIOS.

Viraz uses the upstream Nodecode project behind its own runtime adapter and a reviewed, pinned release/commit, not an unpinned moving branch of the organizational fork. The organizational fork may be used for experiments or narrowly scoped reviewed patches, but must not silently become the runtime source of truth.

Any consumed build must identify upstream origin, exact revision, patch set, license/notice obligations, artifact integrity, and compatibility tests. Viraz must retain a replaceable runtime adapter and must not depend on IDIOS or Mimi internals.

**Accepted:** official upstream immutable releases are the production source. The organizational fork is mirror/patch staging only; temporary fork patches require explicit review, provenance, digest pinning, and upstream submission or documented exception. See [ADR-0022](../decisions/ADR-0022-nodecode-upstream-and-fork-policy.md).

### `Idios-hub/engine`

Retired. Its README prohibits new code and dependencies. The current IDIOS Go Engine remains inside `Idios-hub/idios`; there is no shared Engine product or runtime. ADR-0019 requires the GitHub archived state to be enabled. The current repository-content connector cannot change that administrative setting, so the README marks the repository retired until an organization administrator archives it.

## Dependency rules

1. `spec` is a normative source, not a runtime dependency.
2. `idios` owns the integrated IDIOS product and is the composition root.
3. IDIOS modules depend on public Application/domain contracts, not on another module's private files or SQL.
4. Cross-repository integration uses documented, versioned public APIs, packages, events, or file formats.
5. Cross-repository consumers MUST NOT directly access another repository's private database, schema, UI internals, or build output paths.
6. Viraz is an independent product integrated into IDIOS through a public contract; neither product imports the other's private internals. Viraz and Shelf remain independent of each other.
7. Shelf is integrated into IDIOS but owns its Reader domain and canonical Reader records. Standalone and integrated entry points attach to one Shelf-owned runtime/profile over private OS IPC; see ADR-0015/0016.
8. Nodecode is consumed as an external runtime through an adapter and a pinned/verified version; it is not linked as an uncontrolled source-level dependency.
9. `engine` is retired and must be archived; no product may depend on it. The IDIOS Go Engine remains inside `idios`.
10. A repository split does not imply a process or service split. A module extraction must be justified by ownership, contract stability, independent verification, and release benefit.

## Extraction criteria

A module SHOULD remain inside `idios` until all of these are true:

- its domain and data authority are clear;
- its public API/contract is stable and documented;
- it does not import private internals from its former host or other modules;
- it can build and pass tests independently;
- migrations, configuration, permissions, backup/export, and failure behavior are defined;
- there is a real independent release, reuse, security, or ownership reason.

Do not create a repository for every feature, UI layer, data layer, or internal package.

## Remaining repository implementation work

The remaining work is tracked in [spec Issue #2 — Define IDIOS system architecture and repository responsibilities](https://github.com/Idios-hub/spec/issues/2): Nodecode fork/patch policy, contract schemas and conformance, per-platform IPC/process management, LAN certificate bootstrap tests, coordinated backup/restore, measured resource budgets, and the administrative archive toggle for Engine.


## Accepted integration runtime boundary

The accepted runtime and operation baseline is in [Product Integration Contract](../contracts/product-integration.md). Shelf and Viraz are independently supervised local runtimes, started lazily and reached over OS-authenticated private IPC. IDIOS uses same-origin proxy routes for browser integration. Product-owned data, migrations, UI source, and exports remain in each product repository. No cross-product SQL/database access or private source imports are permitted.

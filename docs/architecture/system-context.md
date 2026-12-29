# IDIOS System Context and Architecture Baseline

**Status:** ACCEPTED BASELINE, with explicitly PROPOSED implementation details and OPEN decisions  
**Scope:** The IDIOS product and its first-party runtime  
**Last updated:** 2026-12-29

This document records the system-level direction derived from the accepted product vision, the verified `Idios-hub/idios` implementation, and the owner's explicit delegation to resolve remaining decisions using those constraints. It does not claim that every target capability is implemented.

See:
- [ADR-0009: Modular monolith and local application host](../decisions/ADR-0009-modular-monolith-and-local-host.md)
- [ADR-0012: Three first-party products with integrated IDIOS composition](../decisions/ADR-0012-three-product-composition.md)
- [Repository inventory and responsibility boundaries](../repositories/inventory.md)
- [Architecture and repository review queue — spec Issue #2](https://github.com/Idios-hub/spec/issues/2)

## 1. Product and system boundary

IDIOS is one integrated personal product for one owner and their devices. Its three peer domains—intellectual life, everyday management, and wider personal life—belong to one coherent user experience and one user-controlled workspace.

The target is not a collection of separately operated micro-applications that happen to share a brand. Internal modules may be independently maintainable and extractable, but the end user should experience one integrated IDIOS product.

The product is local-first. Core data and essential workflows do not require a remote IDIOS service or an internet connection. Remote AI, external repository providers, and other network integrations are optional capabilities subject to explicit data-flow and permission controls.

## 2. Accepted architecture style

### Modular monolith first

The initial IDIOS runtime is a **modular monolith**:

- One local application host owns the product's application services and domain workflows.
- Domain modules have explicit responsibilities and public internal APIs.
- The host composes those modules into one application.
- Ordinary features do not become separate processes, network services, or repositories by default.
- Process separation is introduced only where there is a concrete boundary requirement, such as an untrusted agent runtime that must be OS-isolated.

This is the best fit for a single-owner, local-first application: it preserves integrated workflows and a coherent data model without imposing distributed deployment, service discovery, network failure, and multi-service versioning on core offline functionality.

### Integrated by default, separable by design

A module should be extractable only after it has:
- a stable, documented public contract;
- clear ownership of its data and lifecycle;
- no dependency on another module's private internals;
- tests/builds that can validate its behavior independently; and
- a real product, release, or reuse reason to justify extraction.

The existence of a folder, a feature, or a separately named Git repository is not by itself a reason to create a process or service boundary.

## 3. Logical topology

~~~text
Owner's devices
  ├── Desktop application / shell
  ├── CLI
  └── Browser on the host or same local network
          │
          ▼
IDIOS Local Application Host
  ├── Application API / use cases
  ├── Domain modules
  │     ├── Projects and work management
  │     ├── Knowledge, notes and graph
  │     ├── Reading integration
  │     ├── Planning and activities
  │     ├── Notifications and scheduled work
  │     └── Viraz integration adapter
  ├── Domain-owned persistence ports/adapters
  ├── External integration adapters
  └── Local Web asset server
          │
          ├── Local structured storage
          ├── User-managed file/document storage
          ├── Optional external providers
          ├── Shelf Reader integration
          └── Optional product runtimes (only behind their public contracts)
~~~

This is a logical system-context diagram, not a requirement that every box become a Go package or separate repository. The exact module list and package boundaries continue to evolve.

## 4. Runtime and client composition

### Local host

The `idios` repository is the initial composition root and distribution unit. The verified implementation is a Go application with domain/application/SQLite layers, CLI and local HTTP adapters, and a static Web application embedded into the release executable.

The target should preserve one canonical local application host. It owns application lifecycle, use-case orchestration, persistence access, and the HTTP/API boundary. The Web client is an API client; it must not become a second source of truth or implement domain rules independently.

### Clients

- **Desktop:** the primary desktop experience on Windows, macOS, and Linux. It may use a native shell/launcher around the local host; the exact shell/process arrangement is still under review.
- **Web:** the local Web interface served by the host. A browser on the same host is supported; same-owner devices on the LAN must also be able to connect without internet.
- **CLI:** a supported client/adapter over the same application services, not a second implementation of business logic.

The target is one integrated product and one coherent local workspace. Native Android/iOS applications are not in the current IDIOS scope.

### LAN access and security default

The Web interface must support same-owner LAN access as an explicit access mode. LAN availability does not imply collaboration or multiple user accounts.

The safe default remains loopback-only. LAN access must require explicit user enablement and an authenticated, revocable device-access mechanism. Anonymous exposure of the local application host is not acceptable. The security properties are accepted in [ADR-0014](../decisions/ADR-0014-explicit-lan-device-access.md); pairing UX, certificate bootstrap, interface selection, and credential lifetime remain **OPEN** in [Issue #2](https://github.com/Idios-hub/spec/issues/2).

## 5. Internal dependency direction

The baseline dependency direction is:

1. Client adapters (Web, CLI, desktop shell) call the public Application/API boundary.
2. Application services orchestrate use cases and transaction boundaries.
3. Domain types and invariants do not depend on UI, network handlers, or storage drivers.
4. Ports describe required persistence, runtime, clock, file, and provider capabilities.
5. Adapters implement those ports (SQLite, filesystem, HTTP, OS, AI/provider integrations).

A client must not bypass Application services to write the database. SQL belongs to the storage adapter. Cross-feature Web dependencies use public feature entry points rather than another feature's private implementation.

## 6. Data ownership and persistence direction

**Existing:** the current IDIOS application uses SQLite and private/local file storage for some imported content. The Go Engine, Application layer, and SQLite adapter are kept separate; Web and CLI are adapters over Application.

**Accepted direction:** IDIOS retains one canonical local structured-data authority per workspace. For the initial implementation this is the existing SQLite database. All clients use the same host-owned workspace; LAN clients connect to that host rather than maintaining peer-to-peer or multi-master database copies. Each domain owns its business invariants, write operations, and schema/migrations for its records, even when those tables reside in the shared database. Other domains and repositories use the owning domain's public application contract, not its private tables or SQL schema.

Large binary files, external documents, credentials, indexes, caches, and derived data have explicit lifecycles separate from ordinary structured records. The exact managed-file layout, external-reference semantics, complete backup/export bundle, and secret transfer/recovery policy remain OPEN in Issue #2. The workspace must not be described as fully backed up unless associated user-owned content is included or explicitly identified as external.

A repository boundary must never be treated as permission to open another repository's database or couple directly to its private schema.

## 7. External runtime and integrations

### Viraz assistant product

Viraz replaces the former Mimi concept as the first-party assistant product. Viraz is an independently owned and distributable product in the Idios-hub/viraz repository; it is not an IDIOS subsystem and IDIOS must not import Viraz private implementation details.

Viraz is also an integrated capability inside the IDIOS product. Users can reach Viraz through the IDIOS experience, while Viraz remains independently usable through its own desktop, voice, and CLI interfaces. Integration must use a versioned public host/integration contract, not shared private packages or database access.

Ownership is split by product:
- **Viraz** owns assistant identity and UX, agent/task/session lifecycle, durable assistant memory, Nodecode runtime supervision and RPC, Viraz policy/approvals/audit, provider configuration, and Viraz data lifecycle.
- **IDIOS** owns IDIOS workspace identity and data, domain APIs, workspace-scoped capabilities, and authorization for access to IDIOS-owned resources.
- **Nodecode Core** remains the external agent runtime used by Viraz; it is not embedded as an IDIOS domain and does not receive direct access to the IDIOS database or raw workspace.

When Viraz acts on IDIOS data, it requests a typed, scoped operation through the IDIOS integration boundary. IDIOS validates the workspace permission and performs the domain operation through its owning application service. Viraz's own policy remains responsible for whether the assistant may propose/request an action; IDIOS remains authoritative for whether the requested IDIOS resource operation is allowed. The two checks are complementary, not interchangeable.

The exact composition mechanism (embedded library/package, supervised local process, or local RPC) remains open. Prefer the least complex boundary that preserves independent releases, clear ownership, failure isolation, and the security requirements. Model-driven execution remains disabled until Viraz's OS isolation and broker gates are demonstrated on each supported platform.

Mimi is a superseded name and architecture direction. Do not introduce new Mimi packages, contracts, product surfaces, or repository responsibilities.

### Other providers

AI providers, remote code-hosting providers, and other integrations are accessed through explicit adapters. Remote access is optional and user-controlled. Provider output and remote content are untrusted data; they do not grant authority or alter local policy.

### Shelf Reader product

Shelf is an independently owned and distributable Reader product in the Idios-hub/shelf repository. Its Reader domain owns document identity, library lifecycle, reading progress, bookmarks, annotations, quotes, and its own import/export semantics.

Shelf is also integrated into IDIOS as the reading experience, not duplicated by an IDIOS-owned second Reader implementation. IDIOS may provide navigation, global search entry points, links from Projects/Notes/Plans, and cross-domain workflows, but it must call Shelf's public contract for Shelf-owned records. IDIOS must not directly read or write Shelf's private database.

The same Shelf library should be usable from the standalone Shelf product and from the integrated IDIOS experience without copying the PDF or creating duplicate authoritative annotations/progress records. Shelf remains the authority for its Reader records. IDIOS remains the authority for IDIOS Notes, Projects, Plans, relationships, and other non-Reader records. Cross-product links use stable public identifiers and deep links.

The exact runtime composition (shared in-process modules, a bundled Shelf runtime, or local IPC) and the storage adapter selected when Shelf is hosted by IDIOS remain open. The integration must preserve Shelf's standalone operation and must not require a remote service or internet access for core reading.

## 8. Repository is not runtime

A Git repository is a source ownership, review, and versioning boundary. It does not automatically imply:
- a separate process;
- a network service;
- a separate database;
- an independently deployed runtime; or
- a separately branded end-user application.

Likewise, two modules in one repository may have clear internal contracts without requiring a repository split.

## 9. Explicitly open architecture decisions

The following remain open and are collected in [spec Issue #2](https://github.com/Idios-hub/spec/issues/2):

- Shelf composition mechanism (in-process versus local IPC), storage adapter in hosted mode, identity mapping, document linking, and event/API contract.
- The future purpose of the empty `Idios-hub/engine` repository.
- Nodecode fork maintenance policy and Viraz's exact pin/packaging boundary.
- LAN device pairing, authentication, transport protection, access scope, and host lifecycle.
- SQLite and file/blob ownership, database migrations, complete backup/export/restore consistency.
- Desktop shell versus host process packaging and update/rollback compatibility.
- Versioning and conformance rules for cross-repository contracts.
- Evidence required before extracting any additional module or repository.

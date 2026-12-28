# IDIOS System Context and Architecture Baseline

**Status:** ACCEPTED BASELINE, with explicitly PROPOSED implementation details and OPEN decisions  
**Scope:** The IDIOS product and its first-party runtime  
**Last updated:** 2026-12-29

This document records the system-level direction derived from the accepted product vision, the verified `Idios-hub/idios` implementation, and the owner's explicit delegation to resolve remaining decisions using those constraints. It does not claim that every target capability is implemented.

See:
- [ADR-0009: Modular monolith and local application host](../decisions/ADR-0009-modular-monolith-and-local-host.md)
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
  │     └── Agent/harness integration
  ├── Domain-owned persistence ports/adapters
  ├── External integration adapters
  └── Local Web asset server
          │
          ├── Local structured storage
          ├── User-managed file/document storage
          ├── Optional external providers
          ├── Optional Shelf integration boundary
          └── Isolated Nodecode runtime (only after security gates)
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

The safe default remains loopback-only. LAN access must require explicit user enablement and an authenticated, revocable device-access mechanism. Anonymous exposure of the local application host is not acceptable. Device pairing, transport protection, token lifecycle, and privilege scope are **OPEN** in [Issue #2](https://github.com/Idios-hub/spec/issues/2).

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

### Agent runtime

Mimi is a first-party agent/harness project intended to be hosted by IDIOS first, while keeping a boundary that could support independent extraction/distribution later. Do not assume that Mimi is merely a private IDIOS feature or that it must immediately become a separate repository. The exact product governance, source ownership, release boundary, and division of responsibilities between Mimi and the IDIOS host remain open.

The current IDIOS architecture records Nodecode as the intended primary Mimi agent runtime behind a replaceable runtime interface. Mimi owns its harness concerns (agent identity/UX, sessions, task presentation, user-owned agent memory, and runtime-facing behavior); the IDIOS host owns IDIOS domain integration, workspace permissions, host policy, brokered capabilities, persistence adapters, and OS integration. The exact API split must be finalized as a contract.

Nodecode must run as a separate, supervised and externally isolated runtime when enabled; it must not inherit ambient host-user authority or direct access to the raw user workspace. All host capabilities remain brokered by the IDIOS host policy and execution adapters.

Nodecode integration is a security-gated optional runtime, not a reason to split IDIOS into microservices. Until a production OS-enforced isolation boundary and required tests pass, model-driven Nodecode execution remains disabled.

### Other providers

AI providers, remote code-hosting providers, and other integrations are accessed through explicit adapters. Remote access is optional and user-controlled. Provider output and remote content are untrusted data; they do not grant authority or alter local policy.

### Shelf

Shelf is an independently distributable reading product. IDIOS also has a reading/library capability. Their exact integration shape and the canonical ownership of document/annotation data are not yet settled. The baseline forbids direct cross-repository database access; the integration must use a versioned public contract or an explicitly embedded, independently testable module boundary.

### Viraz

Viraz is a separate assistant product. It is not part of the IDIOS distribution and IDIOS must not depend on Viraz internals. Any future cooperation must use an explicitly accepted public contract.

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

- Shelf integration: embedded module/package versus separately running local product, data authority, identity, document linking, and event/API contract.
- The future purpose of the empty `Idios-hub/engine` repository.
- Nodecode fork maintenance policy and the exact pin/packaging boundary for Mimi.
- LAN device pairing, authentication, transport protection, access scope, and host lifecycle.
- SQLite and file/blob ownership, database migrations, complete backup/export/restore consistency.
- Desktop shell versus host process packaging and update/rollback compatibility.
- Versioning and conformance rules for cross-repository contracts.
- Evidence required before extracting any additional module or repository.

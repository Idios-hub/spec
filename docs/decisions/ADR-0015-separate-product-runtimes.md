# ADR-0015: Supervised local runtimes for integrated products

**Status:** ACCEPTED  
**Date:** 2026-12-29

## Context

IDIOS, Viraz, and Shelf are distinct products in distinct repositories. IDIOS is a Go modular monolith; Viraz is a Rust assistant host; Shelf has a TypeScript application core and product-owned local persistence adapters. They must be independently usable and releasable while appearing as one integrated IDIOS experience.

In-process reuse would couple source languages, dependencies, release cycles, and failure/security boundaries. Turning every IDIOS domain into a process would create unnecessary distributed-system complexity.

## Decision

1. **Keep IDIOS itself a modular monolith.** Its ordinary domains remain in the IDIOS host and are not split into services.
2. **Run Viraz and Shelf as separate local product runtimes.** IDIOS integrates their public APIs and does not load their private packages into its process or merge their databases.
3. **Start product runtimes lazily.** The first access to Shelf or Viraz starts or discovers the corresponding runtime. IDIOS startup and core workflows do not require either product to be running.
4. **Use private OS IPC** between IDIOS and each product runtime: Unix-domain sockets on Unix-like systems and Windows named pipes on Windows. Endpoints are per-user/per-profile and protected by OS permissions. The versioned product contract defines request/response and event semantics independently of the transport.
5. **Proxy integrated browser traffic through the IDIOS host.** The browser talks to same-origin IDIOS routes. IDIOS forwards permitted requests and streams to the relevant product runtime. Browser code never receives IPC credentials or direct process-control authority.
6. **Keep product-owned UI and static assets in their source repositories.** IDIOS provides global navigation, workspace context, cross-product links, and host-level composition; it does not fork or privately import another product's UI.
7. **Use one runtime owner per local product profile.** If the standalone product is already running, IDIOS attaches to that runtime; if IDIOS starts it first, a later standalone launch attaches to the existing runtime. A per-profile process lease/lock prevents a second writer or competing migration.
8. **Let each product own its lifecycle and migrations.** IDIOS may supervise launch, health, shutdown, restart, and compatibility checks, but it does not run Shelf or Viraz private migrations.
9. **Package compatible product runtimes alongside IDIOS for the integrated distribution.** IDIOS pins exact compatible product releases and contract versions in its product manifest. Products may update independently only when the installed IDIOS compatibility range remains valid.
10. **Keep Nodecode further isolated.** Viraz supervises Nodecode as a separate, OS-restricted worker behind Viraz's runtime adapter. A separate Viraz process does not itself satisfy Nodecode's sandbox requirement. Nodecode must not receive ambient host authority, direct access to product databases, or raw workspace access.

## Runtime failure behavior

- If Viraz is stopped, incompatible, or crashes, IDIOS and Shelf continue to work. Assistant features show an unavailable/retry state.
- If Shelf is stopped, incompatible, or crashes, IDIOS and Viraz continue to work. Reader features show an unavailable/retry state.
- A child-process restart must not replay non-idempotent operations blindly. Requests carry operation identifiers/idempotency keys where retries could duplicate effects.
- Product shutdown and upgrade must leave each product's own persistent data recoverable.

## Integrated request path

```text
IDIOS Web UI
    │ same-origin request
    ▼
IDIOS local host / integration adapter
    │ private OS IPC
    ├──────────────► Shelf runtime ─────► Shelf-owned DB + document store
    │
    └──────────────► Viraz runtime ─────► Viraz-owned data
                                            │
                                            └── restricted worker IPC
                                                └── Nodecode sandbox
```

Viraz requests to modify IDIOS records are routed back through a typed, scoped IDIOS capability API. Shelf requests and writes to Reader records are performed only by Shelf.

## Consequences

- Product boundaries, independent ownership, and failure isolation are preserved without turning all IDIOS features into services.
- IDIOS's distribution must include and pin compatible runtime artifacts for integrated offline use.
- Windows named-pipe and Unix-domain-socket adapters, process discovery, profile locking, same-origin proxying, and integration health reporting are required implementation work.
- Local IPC is not a network API and must not be exposed over LAN. LAN browser access terminates at the IDIOS host.
- A PWA-only Shelf profile backed solely by browser IndexedDB is a separate local profile until it explicitly connects to or imports into the canonical Shelf runtime. It is not silently synchronized with the desktop Shelf library.

## Alternatives considered

- **In-process private package reuse:** rejected; it couples distinct products and cannot provide a uniform boundary across Go, Rust, and TypeScript.
- **Merge Shelf/Viraz schemas into IDIOS SQLite:** rejected; it transfers ownership and binds their release/migration lifecycles to IDIOS.
- **Remote services or mandatory cloud:** rejected; it violates local-first/offline requirements.
- **Separate processes for every IDIOS domain:** rejected; the modular monolith remains the simpler architecture for IDIOS-owned domains.

## Related documents

- [ADR-0012: Three first-party products](ADR-0012-three-product-composition.md)
- [ADR-0013: Cross-product contract versioning](ADR-0013-cross-product-contract-versioning.md)
- [System context](../architecture/system-context.md)
- [Product data lifecycle](../architecture/data-lifecycle.md)
- [Contract catalog](../contracts/catalog.md)
- [Architecture review Issue #2](https://github.com/Idios-hub/spec/issues/2)

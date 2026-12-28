# ADR-0009: Modular Monolith and Local Application Host

**Status:** ACCEPTED  
**Date:** 2026-12-29  
**Scope:** IDIOS logical and runtime architecture

## Context

The accepted product vision defines IDIOS as one integrated, local-first personal system for one owner and their devices. Core functionality must work without an internet connection. The current `idios` implementation already has one Go application, domain/application/SQLite boundaries, CLI and HTTP adapters, and an embedded static Web client. Its engineering guide requires the Web client to use the HTTP API rather than become a second source of truth.

A distributed fleet of services would add deployment, network, failure, migration, and synchronization complexity to the core of a single-user local application without a current requirement that justifies it.

## Decision

1. IDIOS uses a **modular monolith as its default architecture**.
2. One local application host is the initial composition root for IDIOS domain/application services, persistence adapters, CLI, HTTP/API, and integrated Web experience.
3. Ordinary product features remain logical modules in the application, not separate microservices or mandatory independent processes.
4. The end-user product remains one integrated IDIOS product and one desktop distribution per supported desktop OS.
5. CLI, Web, and desktop-shell clients use the same application services and public API boundaries. They do not duplicate domain rules or own a second source of truth.
6. Internal modules must have explicit responsibilities and public boundaries so they can be extracted later. Extraction requires a stable contract, clear data ownership, independent verification, and a concrete benefit.
7. Separate processes are allowed where a real isolation or runtime requirement exists. In particular, a model-driven Nodecode runtime must be isolated as an untrusted process behind OS-enforced controls and a narrow broker before activation. This does not turn IDIOS into a microservice architecture.
8. The local host remains loopback-only by default. Same-owner LAN access is a target capability but must be explicitly enabled and protected by a revocable authenticated device-access mechanism before exposure.
9. Preserve the existing Go/SQLite host as the initial implementation path. This ADR does not freeze every domain schema or forbid a future persistence adapter where a documented requirement justifies it.

## Rationale

- One local host is consistent with offline-first operation and a single personal data authority.
- A modular monolith supports integrated workflows without network calls between ordinary features.
- Explicit module APIs allow future extraction without prematurely paying the operational cost of distributed services.
- Separate security-sensitive runtimes when required, not by default.
- One client-facing application contract prevents Web/CLI/desktop behavior from diverging.

## Consequences

- The `idios` repository remains the initial product composition root.
- Web, CLI, and desktop shell are adapters/clients of Application services.
- Domain rules and persistence writes stay on the host side of the Application boundary.
- No separate frontend/backend microservice or one-repository-per-feature architecture is required.
- Local HTTP, database migration, desktop packaging, and LAN security remain host-level responsibilities.
- Cross-repository integrations must use explicit contracts; repository boundaries are not service boundaries.

## Open decisions

See [spec Issue #2](https://github.com/Idios-hub/spec/issues/2) for the exact desktop shell/process model, LAN pairing/authentication, data/file ownership, Shelf integration, Nodecode fork policy, and cross-repository versioning details.

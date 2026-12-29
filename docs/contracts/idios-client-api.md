# IDIOS Application Client API

**Status:** ACCEPTED internal application contract  
**Owner:** IDIOS application host  
**Consumers:** IDIOS Web client, CLI, desktop launcher and same-owner LAN browser

## 1. Scope

This API is the adapter boundary for clients of the IDIOS product. It is not a cross-repository API and does not create another data authority. Web and CLI must call the same application services and domain operations.

The current implementation uses an HTTP API adapter for Web and an in-process application-service adapter for the CLI. Keep this arrangement: the CLI should not launch or call a second business-logic implementation. A desktop launcher starts the same local IDIOS host and opens its Web UI.

## 2. Stability

- The HTTP route set is private to the matching IDIOS host/UI release. The host serves matching Web assets and API handlers from one release.
- The internal client API is versioned together with the IDIOS product build, not independently as a cross-product SemVer contract.
- An IDIOS update must update host and embedded Web assets atomically. A mismatched Web build is rejected or reloaded; it must not write through an incompatible API.
- Third-party integrations must use explicit provider contracts or product integration contracts. They must not treat private IDIOS routes as a stable public API.
- A future external public API requires a separate ADR, auth model, versioned schema and support window.

## 3. Application boundary

- HTTP handlers and CLI commands are thin adapters.
- Each command/query calls the owning domain's Application service.
- Domain invariants, validation, authorization and transaction boundaries live in the owning Application/Domain layer, not UI handlers.
- Web and CLI cannot access SQLite directly.
- A client cannot bypass a domain write through a different route, SQL statement or file operation.
- Long-running operations expose durable task/operation IDs and actual terminal state; a response being generated is not proof of persistence.

## 4. HTTP behavior

- Existing route namespaces remain grouped by workspace domain and are registered by the IDIOS server adapter.
- State-changing calls validate input at the protocol and application boundaries.
- New endpoints use typed JSON request/response shapes and reject unsupported values, unknown security-sensitive fields, invalid references, and oversized payloads.
- Errors use RFC 9457 Problem Details with a stable machine-readable code and request ID.
- Retriable mutations use idempotency keys; updates to versioned records use ETags/If-Match.
- Binary files stream through explicit file/content endpoints; they are not base64-embedded into JSON.
- Long-running operations support cancellation and report queued/running/succeeded/failed/cancelled state.
- Same-owner LAN browsers use the same host API over the authenticated LAN session; LAN does not create a second workspace or user account.

## 5. Browser security

- The default server binding remains loopback-only.
- LAN mode is opt-in and follows ADR-0014.
- Validate Host and Origin; use CSRF protection for state-changing requests; reject unexpected cross-origin access; apply request-size and rate limits.
- Browser session credentials are never placed in URLs or localStorage. Secrets and OS-level capabilities are not exposed to browser JavaScript.
- The browser is not granted shell, arbitrary filesystem, process control, or IPC access.

## 6. Adding or changing an endpoint

1. Identify the owning domain and its application operation.
2. Define request/response/error shapes and required permissions.
3. Implement/reuse the application operation before writing the handler.
4. Register the HTTP adapter route and preserve same semantics for CLI use.
5. Define idempotency, concurrency, cancellation and uncertain-outcome behavior where applicable.
6. Add handler and application tests, including authorization failures.
7. Update the API route reference and affected user guide.

## 7. Related contracts

- [Internal Domain and Persistence Boundaries](internal-boundaries.md)
- [Product Integration Contract](product-integration.md)
- [Data Classification and Retention](data-classification.md)
- [ADR-0009: Modular monolith](../decisions/ADR-0009-modular-monolith-and-local-host.md)
- [ADR-0011: Local persistence ownership](../decisions/ADR-0011-local-persistence-ownership.md)

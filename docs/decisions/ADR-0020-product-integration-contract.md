# ADR-0020: One versioned local integration contract for first-party products

**Status:** ACCEPTED  
**Date:** 2026-12-29

## Context

IDIOS, Shelf, and Viraz are three independent products. They must work together locally without private source imports, database sharing, or a mandatory remote service. Their implementation languages and release cycles differ, so an interface tied to one language or private package is not a suitable boundary.

## Decision

1. Use the contract family idios.product-integration, initial version 1.0.0.
2. Use HTTP/1.1 semantics over private OS IPC: Unix domain sockets on Linux/macOS and Windows named pipes on Windows. Do not use loopback TCP as a product IPC fallback.
3. Authenticate local IPC peers through OS identity/ACLs: Unix UID and restrictive socket permissions; Windows current-user SID and named-pipe ACL. Do not use a reusable bearer token on this local channel.
4. Expose a product descriptor at /.well-known/product.json and health/readiness endpoints. IDIOS validates product ID, build identity, protocol version, required capability IDs, and compatibility before enabling an integration.
5. Use JSON for control operations, normal streamed HTTP responses for PDF/binary content, Server-Sent Events for resumable event streams, UUIDv7 for resource identifiers, idempotency keys for mutations, ETags/If-Match for optimistic concurrency, and RFC 9457 Problem Details for errors.
6. IDIOS proxies integrated browser traffic through same-origin routes. Browser code does not connect directly to IPC or receive IPC credentials.
7. Shelf provides the Reader API and remains the only writer/owner of Reader data. Viraz provides the Assistant API and requests IDIOS workspace operations only through the typed, scoped host capability API.
8. The provider owns its migrations, persistence, lifecycle and export/import. No consumer opens another product's database.
9. Public operation and event schemas are defined in the canonical [Product Integration Contract](../contracts/product-integration.md). Machine-readable descriptor, capability-request, and cross-product-reference schemas live under schemas/.
10. Runtime leases use 10-second heartbeats and a 30-second expiry. A runtime may shut down five minutes after the last lease is released, unless an active task/stream/write exists. One writable runtime is allowed per product profile.

## Clarification — ownership of the workspace-capability API

The assistant API and workspace-capability API are two different provider/consumer directions:

- Viraz serves its assistant profile, session, turn, task, and assistant-event API to IDIOS.
- IDIOS serves the workspace-capability API to Viraz. These routes are hosted by the IDIOS application host over private product IPC; they are not endpoints implemented by the Viraz runtime.
- IDIOS creates and revokes explicit session-bound grants for selected IDIOS resources and operation IDs. Viraz cannot issue its own IDIOS grant.
- Viraz policy/approval and IDIOS resource authorization are independent mandatory checks. IDIOS executes IDIOS-owned operations through its owning Application services.
- Browser JavaScript never receives the private IPC channel or the grant handle.

The route ownership, grant hand-off, and operation request direction are detailed in the Product Integration Contract. Shared idempotency, cancellation, operation/event semantics and remaining protocol questions are tracked in the contract documents; this clarification does not claim those lower-level wire details are fully frozen.
 
## Consequences

- API schema and conformance tests can be shared across Go, Rust, and TypeScript implementations.
- Product runtimes can be independently packaged and supervised without becoming network microservices.
- Exact local IPC adapters, endpoint implementations and platform peer-identity tests remain implementation work.
- A failed product disables only its own integrated feature.

## Alternatives considered

- In-process private package reuse: rejected; incompatible language/runtime boundaries and coupled product releases.
- Shared private database: rejected; ambiguous ownership and migration coupling.
- Localhost TCP with a static token: rejected; weaker local peer identity and unnecessary network exposure.
- Remote microservices: rejected; unnecessary for single-owner local-first operation.

## Related documents

- [ADR-0012: Three first-party products](ADR-0012-three-product-composition.md)
- [ADR-0015: Supervised local runtimes](ADR-0015-separate-product-runtimes.md)
- [Product Integration Contract](../contracts/product-integration.md)
- [Contract Catalog](../contracts/catalog.md)

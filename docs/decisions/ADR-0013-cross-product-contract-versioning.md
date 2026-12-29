# ADR-0013: Versioned cross-product contracts and compatible releases

**Status:** ACCEPTED  
**Date:** 2026-12-29

## Context

IDIOS, Viraz, and Shelf are independently maintained products that are also composed into one integrated IDIOS experience. Independent repositories and release cycles require an explicit compatibility policy. Private source imports and implicit "latest" dependencies would undermine the product boundaries in ADR-0012.

## Decision

### Public contract versioning

1. Every cross-product API, event schema, import/export format, and other compatibility-sensitive interface has an explicit contract identifier and version.
2. Use semantic versioning for public contracts:
   - **Major:** incompatible change, removal, or changed semantics.
   - **Minor:** backward-compatible capability or optional-field addition.
   - **Patch:** backward-compatible correction or clarification.
3. Consumers declare the supported contract major and tested minor range. Providers support the current and immediately previous major for 12 months after a new major is released. Deprecation requires one full minor release with warnings and at least 90 days notice before removal; removal waits until the previous-major support window ends, except urgent documented security fixes.
4. Unknown major versions, malformed messages, and unsupported required capabilities fail closed with typed errors. They must not be silently ignored when doing so could change user data or security behavior.
5. Contract changes require provider-side and consumer-side conformance tests plus migration notes.

### Product release compatibility

1. Each product remains independently versioned and releasable.
2. An IDIOS release that bundles or launches Viraz and/or Shelf records an explicit compatibility manifest containing exact product versions, contract versions, and required runtime/artifact digests.
3. Do not resolve integrated product dependencies to an unpinned moving branch or "latest" at runtime.
4. IDIOS must be able to report the installed product version, contract compatibility, and unavailable/incompatible state to the user.
5. A product may be updated independently only when the installed IDIOS integration contract remains within its declared compatibility range; otherwise the update is held or the integration is disabled safely.
6. Nodecode version pinning remains owned by Viraz, not IDIOS. The IDIOS manifest records the compatible Viraz release and may record a reported runtime identity, but must not independently override Viraz's runtime policy.

### Source and storage boundaries

- No cross-product private source imports, private UI reuse, or direct database access.
- Shared code may be published only when it is a deliberately versioned public package with an independent owner and tests; do not create a shared package solely to avoid defining a contract.
- Product-owned data migrations are executed by the owning product. The integrated host coordinates lifecycle but does not execute another product's private migrations.

## Consequences

- The integration catalog must identify contract versions, providers, consumers, and compatibility tests.
- IDIOS release engineering must generate and validate a product compatibility manifest.
- Shelf and Viraz can ship independently while IDIOS validates a known compatible set.
- The selected local IPC and runtime topology is defined in [ADR-0015](ADR-0015-separate-product-runtimes.md) and [ADR-0020](ADR-0020-product-integration-contract.md).
- A release that cannot verify its required product/contract combination must disable only the affected integration and preserve unrelated IDIOS workflows.

## Alternatives considered

- **Pin latest product versions dynamically:** rejected because upgrades could silently break offline operation or data compatibility.
- **Treat private repository code as a shared library:** rejected because it couples source layouts and bypasses ownership.
- **Version every internal package independently:** rejected as unnecessary overhead for IDIOS's in-process modular monolith; only public compatibility boundaries need independent versions.

## Related documents

- [ADR-0020: Product integration contract](ADR-0020-product-integration-contract.md)
- [ADR-0023: Product release and rollback](ADR-0023-product-release-and-rollback.md)
- [Product Integration Contract](../contracts/product-integration.md)

- [ADR-0012: Three first-party products](ADR-0012-three-product-composition.md)
- [Contract catalog](../contracts/catalog.md)
- [Product data lifecycle](../architecture/data-lifecycle.md)
- [Quality attributes](../architecture/quality-attributes.md)
- [Architecture review Issue #2](https://github.com/Idios-hub/spec/issues/2)

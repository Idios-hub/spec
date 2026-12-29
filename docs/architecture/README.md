# System Architecture

Defines the logical and runtime architecture of IDIOS, distinguishing accepted system-level direction from proposed component details and verified implementation facts.

Topics may include system context, domain decomposition, component responsibilities, dependency direction, runtime topology, execution/lifecycle models, data ownership, security boundaries, failure handling, and evolution strategy.

Architecture documents must distinguish the accepted target from verified current implementation.

## Baseline documents

- [System Context and Architecture Baseline](system-context.md) — modular-monolith style, local host, clients, dependency direction, data authority direction, security, and external runtime boundaries.
- [Initial Domain Map](domain-map.md) — proposed logical domain clusters inside the IDIOS application; not a repository split.
- [ADR-0012: Three first-party products](../decisions/ADR-0012-three-product-composition.md) — accepted ownership and integration model for IDIOS, Viraz, and Shelf.
- [Product Data Ownership and Lifecycle](data-lifecycle.md) — canonical data ownership, references, storage categories, backup/export, and deletion.
- [System Quality Attributes](quality-attributes.md) — offline, privacy, reliability, resource, usability, and compatibility gates.
- [ADR-0013: Cross-product contract versioning](../decisions/ADR-0013-cross-product-contract-versioning.md) — semantic versions, tested compatibility ranges, and release manifests.
- [ADR-0014: Same-owner LAN device access](../decisions/ADR-0014-explicit-lan-device-access.md) — opt-in pairing, per-device credentials, and protected transport.

The system-level architecture is **PARTIALLY ESTABLISHED**. Detailed domain decomposition, persistence contracts, LAN device security, product runtime composition, desktop packaging, and runtime compatibility remain open in [spec Issue #2](https://github.com/Idios-hub/spec/issues/2).

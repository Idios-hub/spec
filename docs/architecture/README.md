# System Architecture

Defines the logical and runtime architecture of IDIOS, including its composition with the independently distributable Viraz and Shelf products.

Topics may include system context, domain decomposition, component responsibilities, dependency direction, runtime topology, execution/lifecycle models, data ownership, security boundaries, failure handling, and evolution strategy.

Architecture documents must distinguish the accepted target from verified current implementation.

## Baseline documents

- [System Context and Architecture Baseline](system-context.md) — modular-monolith style, local host, clients, dependency direction, data authority direction, security, and external runtime boundaries.
- [Initial Domain Map](domain-map.md) — proposed logical domain clusters inside the IDIOS application; not a repository split.
- [ADR-0012: Three first-party products](../decisions/ADR-0012-three-product-composition.md) — accepted ownership and integration model for IDIOS, Viraz, and Shelf.
- [Product Data Ownership and Lifecycle](data-lifecycle.md) — canonical data ownership, references, storage categories, backup/export, and deletion.
- [System Quality Attributes](quality-attributes.md) — offline, privacy, reliability, resource, usability, and compatibility gates.
- [ADR-0013: Cross-product contract versioning](../decisions/ADR-0013-cross-product-contract-versioning.md) — semantic versions, tested compatibility ranges, and release manifests.
- [ADR-0014: Same-owner LAN device access](../decisions/ADR-0014-explicit-lan-device-access.md) — opt-in QR pairing, local TLS trust, per-device credentials, and protected transport.
- [ADR-0015: Supervised local product runtimes](../decisions/ADR-0015-separate-product-runtimes.md) — lazy Viraz/Shelf processes, private OS IPC, host proxy, and failure isolation.
- [ADR-0016: Shared Shelf library ownership](../decisions/ADR-0016-shelf-library-ownership-and-sharing.md) — one Shelf-owned library/profile for standalone and IDIOS entry points.
- [ADR-0017: Coordinated workspace backups](../decisions/ADR-0017-coordinated-workspace-backups.md) — versioned full-workspace archive and staged restore.
- [ADR-0018: Initial resource budgets](../decisions/ADR-0018-initial-resource-budgets.md) — reference hardware, initial RAM/startup/CPU targets, and benchmark evidence.
- [ADR-0019: Retire the unused Engine repository](../decisions/ADR-0019-retire-engine-repository.md) — no shared Engine product; repository archival required.

The system-level architecture baseline is **ESTABLISHED**. Exact contract schemas, process/IPC implementations, certificate bootstrap UX, backup/restore code, measured benchmark results, and remaining compatibility/security evidence are tracked in [spec Issue #2](https://github.com/Idios-hub/spec/issues/2).

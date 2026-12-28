# System Architecture

Defines the logical and runtime architecture of IDIOS, distinguishing accepted system-level direction from proposed component details and verified implementation facts.

Topics may include system context, domain decomposition, component responsibilities, dependency direction, runtime topology, execution/lifecycle models, data ownership, security boundaries, failure handling, and evolution strategy.

Architecture documents must distinguish the accepted target from verified current implementation.

## Baseline documents

- [System Context and Architecture Baseline](system-context.md) — modular-monolith style, local host, clients, dependency direction, data authority direction, security, and external runtime boundaries.
- [Initial Domain Map](domain-map.md) — proposed logical domain clusters inside the IDIOS application; not a repository split.

The system-level architecture is **PARTIALLY ESTABLISHED**. Detailed domain decomposition, persistence contracts, LAN device security, Shelf integration, desktop packaging, and runtime compatibility remain open in [spec Issue #2](https://github.com/Idios-hub/spec/issues/2).

# ADR-0011: Local Persistence Ownership and Domain Writes

**Status:** ACCEPTED BASELINE, with storage-format and cross-product details OPEN  
**Date:** 2026-12-29  
**Scope:** Structured data and persistence access inside IDIOS

## Context

The accepted product vision requires local-first operation, one user-owned workspace, offline access to essential functionality, and full user data portability. The current `idios` implementation uses one SQLite workspace database shared by the CLI and local HTTP/Web client. Application services validate and orchestrate writes; the SQLite adapter owns SQL and migrations. The current architecture explicitly prohibits handlers and clients from issuing SQL directly.

The modular-monolith decision requires domain ownership to remain clear even when modules share one database file.

## Decision

1. **IDIOS owns one canonical local structured-data authority per workspace.** For the initial implementation this remains the existing SQLite database. The product does not introduce a mandatory remote database or require a network service for core persistence.
2. All supported clients (CLI, Web, desktop shell, and same-owner LAN browser sessions) operate on the same host-owned workspace and its canonical data authority. LAN clients connect to the host; this does not imply peer-to-peer database replication or independent multi-master copies.
3. Each domain owns its business invariants, application operations, and write lifecycle. It also owns the schema/migrations for its records, even when those tables reside in the shared SQLite database.
4. A domain must not write another domain's private tables or bypass that domain's application contract. Cross-domain operations are coordinated through explicit application-level operations.
5. SQL and database-specific details remain inside persistence adapters. Web/CLI/desktop clients and HTTP handlers do not issue SQL.
6. Database migrations are ordered, additive where practical, and must preserve supported existing user data. Shipped migrations are immutable; schema changes are introduced as new migrations.
7. Large binary files, external documents, credentials, indexes, caches, and derived data have explicit lifecycle/ownership separate from ordinary structured records. This ADR does not prescribe one universal storage format for all such data.
8. User backup/export must not be described as complete unless it accounts for both structured records and the associated user-owned content. Externally referenced files must be identified as external references when they are not included. Secret values require a separate explicit protection/transfer policy.

## Rationale

- One local authority matches the single-owner product and avoids synchronization conflicts between separate core databases.
- SQLite is already the verified persistence implementation and fits the local-first single-host baseline.
- Domain-owned writes prevent a shared database from turning into uncontrolled cross-module coupling.
- One host accessed by multiple devices is materially simpler and safer than multi-master synchronization, while still satisfying LAN access.
- Data ownership cannot be fulfilled by backing up only a database when user-owned documents or required keys live elsewhere.

## Consequences

- The `idios` host owns workspace database lifecycle, migrations, backup snapshot coordination, and application-level persistence boundaries.
- Logical domains can share a SQLite file while remaining separate owners of their own tables and application operations.
- Separate repositories cannot open or mutate the IDIOS database directly.
- A same-owner LAN client is a client of the existing host, not a second database authority.
- The Shelf integration must define how its Reader domain uses this boundary without exposing private schema or duplicating canonical records.
- Backup/export and secret recovery need to be treated as first-class product workflows, not incidental file copies.

## Open decisions

See [spec Issue #2](https://github.com/Idios-hub/spec/issues/2) for:
- Shelf storage and document/annotation data authority;
- managed binary file layout and reference lifecycle;
- complete workspace backup/export/restore bundle and handling of external source files;
- secret/key export, recovery and transfer;
- LAN device pairing and authorization scope;
- additional persistence needs that cannot fit the local SQLite authority.

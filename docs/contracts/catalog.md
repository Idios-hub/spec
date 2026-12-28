# Initial Cross-Component Contract Catalog

**Status:** PROPOSED — contract inventory only; no wire schema is accepted here  
**Scope:** IDIOS internal module and cross-repository interfaces  
**Last updated:** 2026-12-29

This catalog identifies the contracts required by the accepted modular-monolith and repository-boundary baseline. It is not a set of implemented APIs. Exact operations, message schemas, authentication, error models, version policy, and conformance tests must be specified before a contract is considered ACCEPTED.

## Contract principles

1. A contract has an explicit provider/owner and one or more consumers.
2. Consumers use only documented public operations and data types.
3. Private source paths, database tables, SQL schemas, UI components, and build outputs are not contracts.
4. Every operation defines validation, errors, lifecycle, authorization, and observable success/failure.
5. Side-effecting operations define idempotency, cancellation, and uncertain-outcome handling where relevant.
6. Cross-repository contracts are versioned independently from private implementation details.
7. Contract changes include compatibility tests and migration notes.
8. The provider owns its data and remains authoritative for mutations.

## Contract inventory

| ID | Contract | Provider / owner | Consumers | Purpose | Status |
|---|---|---|---|---|---|
| C-001 | Application Client API | `idios` Application | Web, CLI, desktop shell, same-owner LAN browser | Queries, commands, events, task status, and errors over shared use cases | Existing internal API; target contract needs formalization |
| C-002 | In-process Domain Module API | Owning IDIOS domain in `idios` | Other IDIOS domains and orchestrators | Cross-domain coordination without private table access | Required boundary; detailed APIs open |
| C-003 | Persistence Port Contract | Owning domain/application service | SQLite and future storage adapters | Domain-owned reads/writes, transactions, migrations, and repository behavior | Existing architectural pattern; formal constraints open |
| C-004 | File and Document Reference | Workspace/file owner; Shelf for Shelf-owned documents | Reading, notes, attachments, agents, export, and other domains | Stable identity independent of path/URI; managed versus external source; access and revocation | Proposed; schema open |
| C-005 | Shelf Integration | Shelf Reader domain | IDIOS Knowledge/Reading domain | Open document, read progress/metadata, annotations, quotes, deep links, and approved cross-domain events | Open; product/data authority decision required |
| C-006 | Mimi Host/Runtime Contract | First-party Mimi harness (source/release ownership open); Nodecode runtime behind Mimi adapter | IDIOS host adapter | Start/resume turns, stream events, cancel, health, runtime version, context handoff, and capability proposals | Existing prototype/upstream RPC evaluated; target contract and sandbox gate open |
| C-007 | Capability Broker | IDIOS host policy/broker | Mimi/Nodecode runtime and trusted adapters | Narrow, scoped, authorized host operations; approvals, revocation, audit | Existing partial implementation; tool schemas and security acceptance open |
| C-008 | Provider Adapter | IDIOS integration/AI platform | Local/remote AI and external providers | Provider discovery, execution, data-flow declaration, secret references, errors, limits | Existing internal patterns; normalized cross-provider contract open |
| C-009 | Workspace Backup/Export | IDIOS workspace host; contributing domains | User, restore/import tools, optional transfer targets | Consistent, versioned export of structured records, associated content and explicit external references | Required by product vision; current backup incomplete |
| C-010 | Shared Identity and Device Access | IDIOS workspace host | Desktop, CLI, LAN browser, optional local clients | Same-owner identity, pairing, credentials, scopes, revocation | Open; needed before LAN exposure |

## Ownership and boundary notes

### C-001 Application Client API

The provider is the IDIOS Application layer, not an individual UI feature. Web, CLI, and desktop are clients/adapters. The API should expose domain operations and typed result/error states. A Web handler must not become the owner of the business rule it exposes.

Current HTTP endpoints and CLI commands are implementation surfaces; their existence does not automatically make every route a stable public or cross-repository API.

### C-002 Domain Module API

Each domain publishes operations needed by other domains. For example, a plan may link to an Issue, and a Note may refer to a Shelf document. The consumer must not reproduce or bypass the target domain's validation and lifecycle.

### C-003 Persistence Port Contract

Persistence ports are owned by application/domain use cases. Storage adapters implement them. SQL, schema layout and migration implementation are private to the storage adapter. When multiple domains share the SQLite file, schema ownership remains partitioned by domain.

### C-004 File and Document Reference

A path, URI, browser handle, or filesystem locator is not a stable entity identity. A contract must distinguish:
- IDIOS-managed/imported content;
- user-owned external references;
- Shelf-owned document content and metadata;
- derived/extracted content and caches.

The contract must define access grants, missing/moved sources, revocation, checksums/fingerprints, export inclusion, and deletion ownership.

### C-005 Shelf Integration

Shelf's own specification defines a standalone reader with stable document identity, annotations, quotes, reading progress, local storage adapters, and deep links. IDIOS has a reading feature but currently stores some records itself. The target must avoid two authoritative copies of the same annotation/progress record.

Do not pick direct database sharing or a separate Shelf service solely from repository layout. Choose after validating in-process module reuse versus local IPC and documenting who owns each record.

### C-006 and C-007 Agent Runtime and Broker

Mimi owns harness concerns: agent identity/UX, sessions, task presentation, and user-owned agent memory. The IDIOS host owns IDIOS domain integration, workspace permissions, host policy, brokered capabilities, persistence adapters, and OS integration. The exact API and source/release ownership split remains open. Nodecode owns its agent runtime behavior. The adapter translates runtime protocol; it does not grant authority.

Nodecode's process must not receive the raw workspace or ambient host-user privileges. It may access only the capabilities exposed through a separately enforced sandbox and narrow broker. If the required OS boundary cannot be demonstrated, model-driven Nodecode execution remains disabled.

### C-009 Backup/Export

A database-only snapshot is not a complete user-data backup when documents, attachments, external references, indexes, or keys live elsewhere. A complete contract must identify what is included, excluded, user-selectable, externally referenced, encrypted, and required for restore.

## Contract acceptance checklist

Before marking a contract ACCEPTED, its document must specify:
- provider and consumers;
- ownership of records and identifiers;
- operations/messages and versioned data shapes;
- validation and error semantics;
- authentication/authorization and data classification;
- lifecycle, cancellation, retries, and idempotency;
- compatibility and deprecation policy;
- conformance tests and compatibility evidence;
- migration and backup implications.

## Open review

See [spec Issue #2](https://github.com/Idios-hub/spec/issues/2) for the architecture-level decisions needed before these contracts are finalized.

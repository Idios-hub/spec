# Initial Cross-Component Contract Catalog

**Status:** ACCEPTED contract inventory; v1 operation baseline and machine-readable schemas published  
**Scope:** IDIOS internal module and cross-repository interfaces  
**Last updated:** 2026-12-29

This catalog identifies the contracts required by the accepted modular-monolith and repository-boundary baseline. It is not a set of implemented APIs. Exact operations, message schemas, authentication, error models, version policy, and conformance tests must be specified before a contract is considered ACCEPTED.

## Contract principles

1. A contract has an explicit provider/owner and one or more consumers.
2. Consumers use only documented public operations and data types.
3. Private source paths, database tables, SQL schemas, UI components, and build outputs are not contracts.
4. Every operation defines validation, errors, lifecycle, authorization, and observable success/failure.
5. Side-effecting operations define idempotency, cancellation, and uncertain-outcome handling where relevant.
6. Cross-product contracts use the semantic-versioning and compatibility policy in [ADR-0013](../decisions/ADR-0013-cross-product-contract-versioning.md).
7. Contract changes include provider and consumer conformance tests and migration notes.
8. The provider owns its data and remains authoritative for mutations.

## Contract inventory

| ID | Contract | Provider / owner | Consumers | Purpose | Status |
|---|---|---|---|---|---|
| C-001 | Application Client API | `idios` Application | Web, CLI, desktop shell, same-owner LAN browser | Queries, commands, events, task status, and errors over shared use cases | Existing internal API; target contract needs formalization |
| C-002 | In-process Domain Module API | Owning IDIOS domain in `idios` | Other IDIOS domains and orchestrators | Cross-domain coordination without private table access | Required boundary; detailed APIs open |
| C-003 | Persistence Port Contract | Owning domain/application service | SQLite and future storage adapters | Domain-owned reads/writes, transactions, migrations, and repository behavior | Existing architectural pattern; formal constraints open |
| C-004 | File and Document Reference | Workspace/file owner; Shelf for Shelf-owned documents | Reading, notes, attachments, agents, export, and other domains | Stable identity independent of path/URI; managed versus external source; access and revocation | Proposed; schema open |
| C-005 | Shelf Integration | Shelf Reader domain | IDIOS product host and Knowledge/Reading domain | Library discovery, document import/open/content stream, progress, annotation/bookmark/quote CRUD, search, events and deep links | v1 endpoint baseline in product-integration.md; implementation/conformance pending |
| C-006 | Viraz ↔ IDIOS Integration Contract | Viraz product host and IDIOS application host | Each other | Assistant profile/session/turn/task API, bounded context, cancellation, task events, health, and compatibility | v1 endpoint baseline in product-integration.md; implementation/conformance pending |
| C-007 | IDIOS Workspace Capability Contract | IDIOS host policy and domain application services | Viraz and trusted IDIOS adapters | Exact-resource, session-bound, time-limited operations with separate read/write grants, approval and audit correlation | v1 request schema published; operation registry and enforcement tests pending |
| C-008 | Provider Adapter | IDIOS integration/AI platform | Local/remote AI and external providers | Provider discovery, execution, data-flow declaration, secret references, errors, limits | Existing internal patterns; normalized cross-provider contract open |
| C-009 | Workspace Backup/Export | IDIOS workspace host; contributing products | User, restore/import tools, optional transfer targets | Coordinated versioned ZIP64 .idiosbackup archive using product-owned snapshots/import APIs, checksums, external references, and partial-failure reporting | v1 format and JSON schema published; implementation/drills pending |
| C-010 | Shared Identity and Device Access | IDIOS workspace host | Desktop, CLI, LAN browser, optional local clients | Same-owner identity, QR pairing, device credentials, scopes, revocation, TLS trust | Pairing/rate-limit/session defaults accepted in ADR-0014; platform implementation/testing pending |
| C-011 | Product Runtime Lifecycle and IPC | IDIOS runtime supervisor; each product owns its runtime API | IDIOS host, Shelf, Viraz | Lazy launch/discovery, per-profile process lease, health, shutdown, restart, private OS IPC, event streaming | Protocol and lifecycle baseline published in product-integration.md; platform implementation pending |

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

Shelf's own specification defines a standalone reader with stable document identity, annotations, quotes, reading progress, local storage adapters, and deep links. Shelf is the canonical owner of all Reader-domain records in both standalone and IDIOS-integrated use. IDIOS owns cross-domain records such as Notes, Projects, Plans, and relationships that may reference Shelf IDs.

The same library must be usable from both products without duplicate authoritative annotations or progress and without direct database sharing. Runtime composition is a separately supervised local process over per-user OS IPC. Shelf and IDIOS attach to the same Shelf-owned library profile; exact operations, identity hand-off, deep links, and events remain to be specified.

### C-006 and C-007 Agent Runtime and Broker

Viraz owns assistant identity/UX, sessions, task lifecycle, orchestration, durable assistant memory, Nodecode supervision, Viraz policy/approvals/audit, and Viraz data lifecycle. IDIOS owns workspace identity, IDIOS domain records, and authorization for operations on those records. The integration contract must make these authorities explicit and must not create two competing sources of truth.

Viraz requests IDIOS data/actions through typed, scoped operations. IDIOS validates each request and executes it through the owning domain Application API; no direct database access is allowed. Viraz policy decides whether the assistant may propose/request an action, while IDIOS decides whether that request is authorized against its workspace and resource scope.

Nodecode remains an external runtime managed by Viraz. Nodecode output is untrusted and must never receive ambient host authority or direct access to IDIOS storage. Viraz and IDIOS communicate through a separately supervised local runtime over per-user OS IPC. The v1 host-operation request shape is in schemas/host-capability-request.schema.json. Nodecode is a further restricted worker; Viraz's platform-specific isolation and broker gates remain mandatory.

### C-009 Backup/Export

A database-only snapshot is not a complete user-data backup when documents, attachments, external references, indexes, or keys live elsewhere. An integrated backup is a coordinated collection of product-owned exports, not direct reads of private databases. v1 is defined in backup-format.md and schemas/workspace-backup-manifest.schema.json. The accepted v1 format is a ZIP64 .idiosbackup archive with manifest.json, product-owned export artifacts, export-format versions, checksums, snapshot metadata, cross-product references, external-file status, and partial-failure reporting. Secrets/device credentials are excluded from v1. Each product must also support standalone export/import.

## Versioning and compatibility

Public cross-product APIs, event schemas, and import/export formats have explicit contract identifiers and semantic versions. Consumers declare supported major versions and tested minor ranges. IDIOS releases pin exact compatible Viraz/Shelf product versions and contract versions in a release manifest. Unknown incompatible versions fail closed for the affected integration. See [ADR-0013](../decisions/ADR-0013-cross-product-contract-versioning.md), [ADR-0015](../decisions/ADR-0015-separate-product-runtimes.md), [ADR-0017](../decisions/ADR-0017-coordinated-workspace-backups.md), and [ADR-0014](../decisions/ADR-0014-explicit-lan-device-access.md).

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

## Implementation status

The v1 architecture and contract baseline is accepted. Remaining work is implementation and conformance, tracked in [IDIOS #170](https://github.com/Idios-hub/idios/issues/170), [Shelf #76](https://github.com/Idios-hub/shelf/issues/76), [Viraz #37](https://github.com/Idios-hub/viraz/issues/37), and [Viraz Nodecode #21/#22](https://github.com/Idios-hub/viraz/issues/21).

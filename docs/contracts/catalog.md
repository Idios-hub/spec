# Initial Cross-Component Contract Catalog

**Status:** ACCEPTED high-level inventory; selected v1 operation details remain proposed/open  
**Scope:** IDIOS internal module and cross-repository interfaces  
**Last updated:** 2026-12-30

This catalog identifies the accepted internal and cross-product contract boundaries required by the modular-monolith and repository baseline. Some contract documents contain normative architecture rules, while selected wire-level details remain proposed or open as identified in each row and in contract-detail-register.md. Implementation/conformance status is tracked separately from specification completeness.

## Contract principles

1. A contract has an explicit provider/owner and one or more consumers.
2. Consumers use only documented public operations and data types.
3. Private source paths, database tables, SQL schemas, UI components, and build outputs are not contracts.
4. Before an operation is frozen for implementation, its contract must define validation, errors, lifecycle, authorization, and observable success/failure.
5. Side-effecting operations define idempotency, cancellation, and uncertain-outcome handling where relevant.
6. Cross-product contracts use the semantic-versioning and compatibility policy in [ADR-0013](../decisions/ADR-0013-cross-product-contract-versioning.md).
7. Contract changes include provider and consumer conformance tests and migration notes.
8. The provider owns its data and remains authoritative for mutations.

## Contract inventory

| ID | Contract | Provider / owner | Consumers | Purpose | Status |
|---|---|---|---|---|---|
| C-001 | Application Client API | `idios` Application | Web, CLI, desktop launcher and same-owner LAN browser | Thin client adapter over domain Application services; common validation, errors, idempotency, concurrency and task state | Accepted internal contract in idios-client-api.md; not a third-party SemVer API |
| C-002 | In-process Domain Module API | Owning IDIOS domain in `idios` | Other IDIOS domains and orchestrators | Typed commands/queries/events through owning Application service; no private imports or cross-domain SQL | Accepted internal contract in internal-boundaries.md; versioned with the IDIOS build |
| C-003 | Persistence Port Contract | Owning domain/application service | SQLite and filesystem adapters | Domain-owned repository ports, short write transactions, atomic content lifecycle, ordered migrations and recoverability | Accepted in internal-boundaries.md; implementation tests pending |
| C-004 | File and Document Reference | Workspace/file owner; Shelf for Shelf-owned documents | Reading, notes, attachments, agents, export, and other domains | Stable owner/profile/object identity; managed/external/remote source; content metadata, access and deletion semantics | Accepted in file-reference.md; schema published |
| C-005 | Shelf Integration | Shelf Reader domain | IDIOS product host and Knowledge/Reading domain | Library discovery, resumable document import, immutable PDF range reads, canonical deep-link resolution, open/content stream, progress, annotation/bookmark/quote CRUD, search and events | Transfer semantics accepted by ADR-0031 and deep-link semantics by ADR-0032; implementation/browser/OS-handler conformance pending |
| C-006 | Viraz Assistant API | Viraz product host | IDIOS host/UI | Assistant profile/session/turn/task API, task events, health, and compatibility; no implicit workspace authority | v1 endpoint baseline in product-integration.md; implementation/conformance pending |
| C-007 | IDIOS Host-Capability API | IDIOS host policy and owning domain application services | Viraz runtime | IDIOS-hosted typed operations over private IPC; explicit session-bound grants, owner-side authorization, approval and audit correlation | API direction clarified; grant/approval hand-off and operation registry/schema remain open under CPD-003/004 |
| C-008 | Provider Adapter | Each owning product's provider platform | Local/remote AI, voice and external providers | Provider descriptor, typed execution, streaming/cancellation, data classification, secret references, error/limit semantics and explicit remote disclosure | Accepted common requirements in provider-adapter.md; implementations remain product-owned |
| C-009 | Workspace Backup/Export | IDIOS workspace host; contributing products | User, restore/import tools, optional transfer targets | Versioned ZIP64 .idiosbackup archive using product-owned snapshots/import APIs, bounded per-product capture window, snapshot-bound reference/tombstone reconciliation, checksums, external dependencies and partial-failure reporting | Format 1.1.0 consistency/reconciliation accepted by ADR-0034; implementation, crash-recovery and restore drills pending |
| C-010 | Shared Identity and Device Access | IDIOS workspace host | Desktop, CLI, LAN browser, optional local clients | Same-owner identity, QR pairing, device credentials, scopes, revocation, TLS trust | Pairing/rate-limit/session defaults accepted in ADR-0014; platform implementation/testing pending |
| C-011 | Product Runtime Lifecycle and IPC | IDIOS runtime supervisor; each product owns its runtime API | IDIOS host, Shelf, Viraz | Lazy launch/discovery, per-profile process lease, health, shutdown, restart, private OS IPC, event streaming | High-level baseline and CPD-001/002/003/004 accepted by ADR-0025–0028; exact runtime build identity and process verification accepted by ADR-0038; implementation/conformance pending |
| C-012 | Operation and Event Semantics | Each product that owns an API/resource | All integrated API consumers | Shared idempotency, task/operation lifecycle, cancellation, concurrency, RFC 9457 error envelope, endpoint retry directives, event replay and backpressure semantics | Operation/Task lifecycle accepted by ADR-0029; event replay by ADR-0030; HTTP status/error/retry map accepted by ADR-0036; stream quotas/backpressure accepted by ADR-0037 |
| C-014 | Integrated UI Asset Delivery | Each UI-enabled product supplies a signed-release-bound UI manifest; IDIOS is the integrated asset host | IDIOS browser host and product feature routes | Verified mountable UI entrypoints, content-addressed asset serving, same-origin route/API proxying, CSP, cache and runtime/UI rollback | Accepted by ADR-0033; packaging and browser/update conformance pending |
| C-015 | Product Profile Catalog and Workspace Binding (`idios.product-profiles` 1.0.0) | Each product owns its profile catalog/lifecycle; IDIOS owns workspace-to-Shelf/Viraz bindings | Product launchers, IDIOS workspace selector, restore coordinator | Multi-profile identity, create/rename/default/archive/Trash/restore/purge, explicit exclusive bindings, selection and restore remapping | Accepted by ADR-0035 and [profile-management.md](profile-management.md); descriptor advertisement, owner APIs, UI, lifecycle recovery and multi-profile conformance pending |
| C-016 | Product Runtime Identity (`idios.product-runtime-identity` 1.0.0) | IDIOS release verifier and each product runtime supervisor | IDIOS runtime supervisor/integration host | Signed release-lock verification, exact launch-image pins, live OS peer-process verification and challenge-bound runtime identity | Accepted by ADR-0038; signing, peer-image verification, standalone attach and platform conformance pending |

## Ownership and boundary notes

### C-001 Application Client API

The provider is the IDIOS Application layer, not an individual UI feature. Web, CLI, and desktop are clients/adapters. The API should expose domain operations and typed result/error states. A Web handler must not become the owner of the business rule it exposes.

Current HTTP endpoints and CLI commands are implementation surfaces; their existence does not automatically make every route a stable public or cross-repository API.

### C-002 Domain Module API

Each domain publishes typed Application service operations needed by other domains. For example, a plan may link to an Issue, and a Note may refer to a Shelf document. The consumer must not reproduce or bypass the target domain's validation and lifecycle. These are in-process Go interfaces released with the IDIOS build, not independently versioned public packages. See [Internal Domain and Persistence Boundaries](internal-boundaries.md).

### C-003 Persistence Port Contract

Persistence ports are owned by Application/domain use cases. Storage adapters implement them. SQL, schema layout and migration implementation are private to the storage adapter. When multiple domains share the SQLite file, schema ownership remains partitioned by domain. The IDIOS database uses foreign-key enforcement, WAL, full durability for user-authored writes, short transactions, bounded busy waits and deterministic domain migrations. See internal-boundaries.md.

### C-004 File and Document Reference

A path, URI, browser handle, or filesystem locator is not a stable entity identity. The contract distinguishes managed content, external references, and remote references. The owner exposes stable UUIDv7 identity and safe metadata; private locators are opaque and owner-held. Managed content is checksum-verified and exported by its owner. External references remain external and are never deleted merely because a reference is removed. See [File and Document Reference Contract](file-reference.md) and [file-reference.schema.json](../../schemas/file-reference.schema.json).

### C-005 Shelf Integration

Shelf's own specification defines a standalone reader with stable document identity, annotations, quotes, reading progress, local storage adapters, and deep links. Shelf is the canonical owner of all Reader-domain records in both standalone and IDIOS-integrated use. IDIOS owns cross-domain records such as Notes, Projects, Plans, and relationships that may reference Shelf IDs.

The same library must be usable from both products without duplicate authoritative annotations or progress and without direct database sharing. Runtime composition is a separately supervised local process over per-user OS IPC. Shelf and IDIOS attach to the same Shelf-owned library profile. The v1 endpoint/event/deep-link baseline is specified in product-integration.md and Shelf spec/09-idios-integration.md.

### C-006 and C-007 Agent Runtime and Broker

Viraz owns assistant identity/UX, sessions, task lifecycle, orchestration, durable assistant memory, Nodecode supervision, Viraz policy/approvals/audit, and Viraz data lifecycle. IDIOS owns workspace identity, IDIOS domain records, and authorization for operations on those records. The integration contract must make these authorities explicit and must not create two competing sources of truth.

Viraz is the provider of the assistant/session API; IDIOS is its consumer. Separately, IDIOS is the provider of the host-capability API and Viraz is its consumer. The host-capability routes are served by the IDIOS host over private IPC, not by Viraz. IDIOS creates and revokes explicit session-bound grants and validates each operation through its registry and owning domain Application API; no direct database access is allowed. Viraz policy decides whether the assistant may propose/request an action, while IDIOS independently decides whether the request is authorized against its workspace and resource scope. See the corrected API ownership/direction in product-integration.md.

Nodecode remains an external runtime managed by Viraz. Nodecode output is untrusted and must never receive ambient host authority or direct access to IDIOS storage. Viraz and IDIOS communicate through a separately supervised local runtime over per-user OS IPC. The v1 host-operation request shape is in schemas/host-capability-request.schema.json. Nodecode is a further restricted worker; Viraz's platform-specific isolation and broker gates remain mandatory.

## C-008 Provider Adapter

Each product owns its own provider implementations, settings and credential references. The common adapter requirements standardize provider identity/capabilities, typed requests, data classification/disclosure, streaming, cancellation, limits, typed errors and redacted diagnostics. Provider secrets are resolved only by trusted native adapters from OS secure storage. There is no silent cloud fallback and Nodecode has no direct provider credential or unrestricted network egress. See [Provider Adapter Contract](provider-adapter.md).

### C-009 Backup/Export

A database-only snapshot is not a complete user-data backup when documents, attachments, external references, indexes, or keys live elsewhere. An integrated backup is a coordinated collection of product-owned exports, not direct reads of private databases. v1 is defined in backup-format.md and schemas/workspace-backup-manifest.schema.json. The accepted v1 format is a ZIP64 .idiosbackup archive with manifest.json, product-owned export artifacts, export-format versions, checksums, snapshot metadata, cross-product references, external-file status, and partial-failure reporting. Secrets/device credentials are excluded from v1. Each product must also support standalone export/import.

## Versioning and compatibility

Public cross-product APIs, event schemas, and import/export formats have explicit contract identifiers and semantic versions. Consumers declare supported major versions and tested minor ranges. IDIOS releases pin exact compatible Viraz/Shelf product versions and contract versions in a release manifest. Unknown incompatible versions fail closed for the affected integration. See [ADR-0013](../decisions/ADR-0013-cross-product-contract-versioning.md), [ADR-0015](../decisions/ADR-0015-separate-product-runtimes.md), [ADR-0017](../decisions/ADR-0017-coordinated-workspace-backups.md), [ADR-0014](../decisions/ADR-0014-explicit-lan-device-access.md), and [ADR-0020](../decisions/ADR-0020-product-integration-contract.md).

## Contract conformance checklist

Before marking an implementation conformant with an accepted contract, tests must prove:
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

The v1 architecture and contract baseline is accepted. All catalog entries have a normative boundary document; remaining work is implementation and conformance, tracked in [IDIOS #170](https://github.com/Idios-hub/idios/issues/170), [Shelf #76](https://github.com/Idios-hub/shelf/issues/76), [Viraz #37](https://github.com/Idios-hub/viraz/issues/37), and [Viraz Nodecode #21/#22](https://github.com/Idios-hub/viraz/issues/21).


## Contract detail tracking

The accepted product/repository boundaries and transport direction are distinct from implementation/conformance work and remaining wire details. CPD-001 through CPD-014 are resolved by ADR-0025 through ADR-0038. See the [Cross-Product Contract Detail Register](contract-detail-register.md) and [spec Issue #5](https://github.com/Idios-hub/spec/issues/5) for remaining P0/P1 gaps. Operation, cancellation, durable event and snapshot resynchronization semantics are accepted in [Operation and Event Semantics](operation-semantics.md); implementation/conformance remains pending.


### C-013 Host Operation Registry

The IDIOS host owns a closed, versioned registry of operations callable by Viraz. Each operation is a typed contract routed through the owning IDIOS Application service and governed by ADR-0027's independent authorization gates. IDIOS derives risk, classification and confirmation policy; callers cannot declare these values authoritatively. The v1 allowlist and exclusions are in [host-operation-registry.md](host-operation-registry.md), with descriptor and request schemas under `schemas/`. CPD-004 is resolved by ADR-0028; implementation/conformance remain pending.


### C-015 Product Profile Catalog and Workspace Binding

Each product owns its local profile catalog, immutable UUIDv7 profile identities, lifecycle and per-profile runtime lock. An IDIOS workspace is its IDIOS product profile; IDIOS alone stores explicit bindings to at most one Shelf profile and one Viraz profile. A profile identity is always namespaced by its owner product. Defaults never silently select an integrated profile, and deleting an IDIOS workspace never cascades into Shelf/Viraz data. See [ADR-0035](../decisions/ADR-0035-product-profile-lifecycle-and-workspace-bindings.md), [Product Integration Contract §§2.1–2.3](product-integration.md), and the profile catalog/binding/restore mapping schemas.


### C-016 Product Runtime Identity — signed release and live process binding

The IDIOS release verifier owns the trust root for a signed product runtime lock. New integrated installs use manifest schema 1.2.0 with a detached Ed25519/JCS signature, monotonic lock_generation anti-rollback and exact package/executable/managed-entrypoint pins. Each Shelf/Viraz descriptor advertises `idios.product-runtime-identity` 1.0.0 and exposes a private-IPC-only runtime identity response. IDIOS independently derives the peer process from the active OS socket/pipe, verifies the live image against the lock and compares runtime identity on the same connection. The product descriptor remains self-reported metadata and cannot override the signed lock or OS-derived process evidence. See [ADR-0038](../decisions/ADR-0038-product-runtime-identity-and-discovery-integrity.md), [Runtime Identity Contract](runtime-identity.md), [product-runtime-lock-state.schema.json](../../schemas/product-runtime-lock-state.schema.json) for the private active-lock anti-rollback state, and the other lock/runtime-identity schemas. This is build-consistency verification under ADR-0025's OS-user trust boundary, not a stronger same-user security guarantee.

### C-012 Operation and Event Semantics — HTTP errors and retry guarantees

The endpoint-level error/retry map is accepted by [ADR-0036](../decisions/ADR-0036-http-error-taxonomy-and-endpoint-retry-guarantees.md). RFC 9457 Problem Details, stable code/status pairs, idempotency-key fingerprint and retention, conditional headers, retry directives, Retry-After and control-plane deadlines are normative in [Operation and Event Semantics](operation-semantics.md) and [Endpoint Error and Retry Matrix](endpoint-error-retry-matrix.md). Stream concurrency, queue and backpressure limits are accepted by ADR-0037 and defined in [stream-resource-limits.md](stream-resource-limits.md) with [stream-resource-limits.schema.json](../../schemas/stream-resource-limits.schema.json).

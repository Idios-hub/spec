# IDIOS Internal Domain and Persistence Boundaries

**Status:** ACCEPTED internal architecture contract  
**Owner:** IDIOS repository  
**Applies to:** IDIOS modular-monolith modules and the IDIOS SQLite/filesystem adapters

## 1. Module boundary

A domain module owns its domain types, invariants, validation, application use-cases, authorization decisions for its records, persistence ports, schema/migrations and emitted domain events.

Other IDIOS domains may use only the owning module's public Application API. They must not import its private implementation packages, query its SQL tables, or write its files directly.

The initial logical domain clusters are:
- Workspace Foundation
- Work and Execution Management
- Knowledge and Learning
- Personal Life Management
- Viraz Integration and Automation
- External Integration Adapters

These are logical boundaries within the IDIOS Go modular monolith, not additional repositories or processes. Shelf and Viraz themselves are independent products, not IDIOS internal domain modules.

## 2. In-process module API

- Use typed Go interfaces/structs and explicit application service methods.
- Expose commands, queries, typed results, domain errors and event subscriptions only where another module needs them.
- No reflection-based service discovery, shared mutable global state, generic "execute SQL", or untyped arbitrary command API.
- Internal module APIs compile and release with the matching IDIOS build; they do not have an independent SemVer lifecycle.
- Cross-repository product APIs use the separate versioned Product Integration Contract.

A cross-domain workflow is orchestrated by an Application service. Each write is performed by its owning domain. If a workflow crosses multiple domains and cannot be one local transaction, use an explicit orchestrator/state machine with idempotent steps and compensating/retry behavior; do not make a transaction reach into another domain's tables.

## 3. Persistence ownership

- IDIOS has one local SQLite database for IDIOS-owned structured records in the initial implementation.
- Each domain owns its table namespace/schema, repository port, migration files, migration identifiers, and write paths even though the records share one SQLite file.
- A product or domain cannot read/write another owner's tables through direct SQL. Read access is provided by an owner query/service.
- Storage driver models are private; domain/Application types do not expose SQLite-specific rows, statements or connection handles.
- File/binary content is stored separately from SQLite, with a stable content ID and metadata row owned by the relevant domain. A path is a locator, not object identity.
- Credentials and keys are stored in OS secure storage; only opaque secret references are stored in SQLite.

## 4. SQLite transaction rules

- Enable foreign-key enforcement on every connection.
- Use WAL mode for the local host database to allow concurrent readers while serializing the writer.
- Use a bounded busy timeout; retry only operations that are known to be safe and idempotent.
- A domain command uses one explicit transaction. Keep transactions short; never perform model inference, file hashing, remote network calls or user interaction while a write transaction is open.
- Use immediate write transactions for multi-step read/modify/write flows that require serialization. Do not rely on an application-level read followed by a later unconditional write.
- Commit structured metadata and content lifecycle changes with an atomic staging/rename or a recoverable outbox protocol. A DB reference must never be published before the managed file is durable.
- A transaction cannot cross a product boundary. Shelf and Viraz own their own database transactions.

## 5. Migrations

- Each domain owns ordered, immutable migration identifiers and the migration code for its tables.
- A single IDIOS migration coordinator applies all IDIOS domain migrations in a deterministic order while holding an exclusive workspace migration lock.
- Each migration is transactional where SQLite permits. A non-transactional/file migration must be staged, checksummed and recoverable.
- A destructive/non-reversible migration requires a verified pre-migration snapshot. Failure stops startup with a clear recovery action; it must not continue with a partially migrated database.
- Shelf and Viraz migrations are run only by Shelf and Viraz respectively; IDIOS never runs their migrations.

## 6. Domain events and activity

- A domain event is emitted only after the owning write commits.
- Event payloads contain stable object IDs, versions, timestamps and event type; they do not include secret values or unnecessary sensitive record content.
- If an event must be delivered reliably after a commit, persist an outbox record in the same transaction and publish from the outbox; consumers must be idempotent.
- Event consumers update projections or notifications but do not become alternate owners of source records.

## 7. Testing and enforcement

CI must verify:
- package dependency rules and no prohibited private imports;
- domain repository ports are used instead of cross-domain SQL;
- migrations are ordered, repeatable and recoverable;
- each command's authorization and transactional boundaries;
- events are published only after committed writes;
- cross-product operations use the public product integration contract.

## 8. Related decisions

- [ADR-0009: Modular monolith](../decisions/ADR-0009-modular-monolith-and-local-host.md)
- [ADR-0011: Local persistence ownership](../decisions/ADR-0011-local-persistence-ownership.md)
- [ADR-0015: Supervised external product runtimes](../decisions/ADR-0015-separate-product-runtimes.md)

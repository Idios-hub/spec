# Contracts

Contains normative contracts between IDIOS components and independently owned first-party products (Viraz and Shelf).

A contract defines its parties and ownership, purpose, operations/messages, data shapes, validation, errors, lifecycle, security/authorization expectations, compatibility/versioning policy, and conformance requirements.

## Canonical contracts

- [IDIOS Application Client API](idios-client-api.md) — Web, CLI, desktop launcher and same-owner LAN browser adapter boundary.
- [Internal Domain and Persistence Boundaries](internal-boundaries.md) — typed module APIs, ownership of tables/migrations, SQLite transaction rules, files and domain events.
- [File and Document Reference Contract](file-reference.md) — managed/external/remote identities, safe locators, content integrity, export and deletion semantics.
- [Provider Adapter Contract](provider-adapter.md) — provider discovery, execution, streaming, cancellation, limits, disclosures and secret handling.
- [Product Integration Contract](product-integration.md) — local process composition, HTTP semantics over OS IPC, peer authentication, discovery, runtime leases, Shelf API, Viraz API, events, integrated UI asset delivery, error behavior, and conformance.
- [Data Classification and Retention](data-classification.md) — PUBLIC/PRIVATE/SENSITIVE/SECRET policy, AI disclosure, encryption, permissions, retention, and cross-product deletion.
- [Integrated Backup Format v1.1](backup-format.md) — ZIP64 .idiosbackup, bounded per-product snapshot window, reference/tombstone reconciliation, age encryption, and staged restore.
- [ADR-0034: Bounded backup consistency and reference reconciliation](../decisions/ADR-0034-bounded-backup-consistency-and-reference-reconciliation.md).
- [Product backup snapshot request schema](../../schemas/product-backup-snapshot-request.schema.json), [reference-index schema](../../schemas/product-backup-reference-index.schema.json), and [reference-reconciliation report schema](../../schemas/backup-reference-reconciliation.schema.json).
- [Operation and Event Semantics](operation-semantics.md) — accepted common rules for idempotency, task/operation lifecycle, cancellation, optimistic concurrency, Problem Details, event replay, and backpressure.
- [Stream Resource Limits and Backpressure Policy](stream-resource-limits.md) — accepted per-profile quotas, queue/buffer ceilings, stream deadlines, slow-consumer behavior and resumable disconnect semantics (ADR-0037).
- [Product Runtime Identity and Discovery Integrity](runtime-identity.md) — signed product lock, exact launch-image pins, OS-derived live peer verification, and same-connection runtime identity (ADR-0038).
- [Product runtime lock state schema](../../schemas/product-runtime-lock-state.schema.json) — private installation metadata used for monotonic anti-rollback and active-lock digest binding.
- [Cross-Product Contract Detail Register](contract-detail-register.md) — open P0/P1/P2 specification gaps across IPC identity, leases, grants, operation schemas, event recovery, Shelf transfer, UI delivery, and backups.
- [Contract Catalog](catalog.md) — provider/consumer inventory and current contract maturity.
- [Shelf document transfer decision](../decisions/ADR-0031-shelf-document-transfer.md) — immutable PDF range reads and resumable verified imports.
- [Shelf deep-link resolution decision](../decisions/ADR-0032-shelf-deep-link-resolution.md) — canonical profile-bound URIs, OS scheme registration, same-origin integration route, browser/PWA fallback, and stale target handling.
- [Integrated UI asset delivery decision](../decisions/ADR-0033-integrated-ui-asset-contract.md) — manifest integrity chain, content-addressed assets, route/API ownership, cache policy, CSP and coupled update/rollback.
- [Integrated UI asset manifest schema](../../schemas/integrated-ui-asset-manifest.schema.json) — product/build identity, entrypoints, route/API prefixes and complete hashed asset inventory.
- [Integrated UI runtime descriptor schema](../../schemas/integrated-ui-runtime-descriptor.schema.json) — product/build identity, optional UI contract discovery and exact manifest hash.
- [Shelf deep-link resolver schemas](../../schemas/shelf-deep-link-resolve-request.schema.json) and [resolved navigation target schema](../../schemas/shelf-deep-link-resolution.schema.json).
- [Shelf import request schema](../../schemas/shelf-document-import-request.schema.json) and [session schema](../../schemas/shelf-document-import-session.schema.json).
- [File reference schema](../../schemas/file-reference.schema.json) — product-owned file/document object and source-kind metadata.
- [Machine-readable schemas](../../schemas/README.md) — Draft 2020-12 schemas for product discovery, compatibility manifests, cross-product references, host capability requests, and backups.

## Normative relationship

ADR-0012 through ADR-0033 establish the accepted product, runtime, privacy, compatibility, Nodecode, release, transfer, routing and UI asset decisions. Exact operations and schemas in the Product Integration Contract are the implementation baseline; changes require a SemVer contract update and provider/consumer tests.

Implementation status is tracked in IDIOS #170, Shelf #76, Viraz #37, and the Viraz Nodecode issues #21/#22. A contract being specified does not mean its runtime implementation is already complete.

- [Product Profile Catalog and Workspace Binding](product-integration.md) — owner-managed profile catalogs, lifecycle APIs, explicit IDIOS workspace bindings, and restore identity remapping (ADR-0035).

- [Product Profile Management Contract](profile-management.md) — `idios.product-profiles` 1.0.0, owner-managed multi-profile catalogs, explicit IDIOS workspace bindings and restore identity remapping (ADR-0035).

- [Endpoint Error and Retry Matrix](endpoint-error-retry-matrix.md) — route-by-route mutation/read classification, required headers, Problem Details codes, idempotency and recovery (ADR-0036).
- [Problem Details schema](../../schemas/problem-details.schema.json) — common RFC 9457 response envelope, effect certainty, and retry directive.
- [ADR-0036: HTTP error taxonomy and endpoint retry guarantees](../decisions/ADR-0036-http-error-taxonomy-and-endpoint-retry-guarantees.md).
- [ADR-0037: Stream backpressure and resource quotas](../decisions/ADR-0037-stream-backpressure-and-resource-quotas.md).
- [ADR-0038: Product runtime identity and discovery integrity](../decisions/ADR-0038-product-runtime-identity-and-discovery-integrity.md).
- [Stream resource limits schema](../../schemas/stream-resource-limits.schema.json) — effective per-profile runtime limits exposed by streaming products.

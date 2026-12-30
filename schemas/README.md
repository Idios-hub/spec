# Machine-readable Schemas

These schemas are normative machine-readable companions to the contracts and decisions in docs/.

| Schema | Purpose | Contract |
|---|---|---|
| [product-descriptor.schema.json](product-descriptor.schema.json) | Product runtime identity, build, protocol, profile, capabilities, readiness and optional integrated UI manifest identity | idios.product-integration 1.0.0 / ADR-0033 |
| [runtime-identity.schema.json](runtime-identity.schema.json) | Challenge-bound product/profile/build/runtime-generation/process-instance identity response | idios.product-runtime-identity 1.0.0 / ADR-0038 |
| [product-runtime-lock-signature.schema.json](product-runtime-lock-signature.schema.json) | Detached Ed25519 signature envelope binding a product lock's RFC 8785 canonical bytes to a trusted key ID and SHA-256 | ADR-0038 |
| [product-runtime-lock-state.schema.json](product-runtime-lock-state.schema.json) | Private installation control state binding the active lock ID/generation/canonical digest/key ID to one installation lineage | ADR-0038 |
| [product-runtime-manifest.schema.json](product-runtime-manifest.schema.json) | Exact integrated product artifacts, IDIOS host contract pins, primary runtime contract pin, external-product additional contract pins, optional UI manifest pin, signed-lock identity, monotonic lock_generation and exact launch executable/entrypoint pins; schema 1.2 required for runtime identity | ADR-0013 / ADR-0023 / ADR-0033 / ADR-0035 |
| [integrated-ui-asset-manifest.schema.json](integrated-ui-asset-manifest.schema.json) | Product UI build identity, fixed route/API prefixes, entrypoints and complete hashed asset inventory | ADR-0033 |
| [integrated-ui-runtime-descriptor.schema.json](integrated-ui-runtime-descriptor.schema.json) | Optional product-side discovery descriptor binding UI contract version and exact manifest digest to product/build identity | ADR-0033 |
| [cross-product-reference.schema.json](cross-product-reference.schema.json) | Stable reference to an object owned by another product; not an access grant | C-004 |
| [host-capability-request.schema.json](host-capability-request.schema.json) | Viraz request envelope for one registered IDIOS operation and typed target; caller risk/classification hints are excluded | ADR-0028 |
| [host-operation-descriptor.schema.json](host-operation-descriptor.schema.json) | Versioned IDIOS registry entry with policy, target, idempotency, cancellation and audit metadata | ADR-0028 |
| [host-operation-payloads.schema.json](host-operation-payloads.schema.json) | Typed v1 request variants and result envelopes for the initial host-operation allowlist | ADR-0028 |
| [operation-task-state.schema.json](operation-task-state.schema.json) | Durable Operation/Task states, effect certainty, and reconciliation metadata | ADR-0029 |
| [durable-event-envelope.schema.json](durable-event-envelope.schema.json) | Common durable event identity, epoch/sequence, correlation and safe metadata | ADR-0030 |
| [resync-snapshot.schema.json](resync-snapshot.schema.json) | Snapshot creation and immutable page response envelope for event resynchronization | ADR-0030 |
| [workspace-capability-grant.schema.json](workspace-capability-grant.schema.json) | IDIOS-issued session-bound grant for exact resources and explicitly selected named collection scopes; exact operations only | ADR-0027 |
| [viraz-policy-decision-challenge.schema.json](viraz-policy-decision-challenge.schema.json) | One-time IDIOS challenge with a 256-bit nonce bound to a single operation request | ADR-0027 |
| [viraz-policy-decision.schema.json](viraz-policy-decision.schema.json) | Viraz allow/deny assertion bound to the exact challenge and canonical operation request | ADR-0027 |
| [workspace-backup-manifest.schema.json](workspace-backup-manifest.schema.json) | .idiosbackup v1.1 product snapshots, bounded capture metadata, reference reconciliation, artifacts, dependencies and omissions (also accepts legacy 1.0.0) | C-009 / ADR-0017 / ADR-0034 |
| [file-reference.schema.json](file-reference.schema.json) | Managed, external, and remote file/document references with owner and classification | C-004 / file-reference.md |
| [shelf-document-import-request.schema.json](shelf-document-import-request.schema.json) | Shelf PDF import intent with safe display name, exact size, media type and optional expected SHA-256 | ADR-0031 |
| [shelf-document-import-session.schema.json](shelf-document-import-session.schema.json) | Durable Shelf import session state, verified chunk ranges, Operation ID and committed document identity | ADR-0031 |
| [shelf-deep-link-resolve-request.schema.json](shelf-deep-link-resolve-request.schema.json) | Strictly parsed canonical or supported legacy Shelf URI for owner-side resolution | ADR-0032 |
| [shelf-deep-link-resolution.schema.json](shelf-deep-link-resolution.schema.json) | Authorized typed navigation target with profile/object identity, anchor state, and source availability | ADR-0032 |

All schemas use JSON Schema Draft 2020-12. Implementations MUST validate schemas in CI and publish representative valid/invalid fixtures. JSON Schema validation does not replace authorization, file safety, signature, checksum, or semantic validation.

| [product-backup-snapshot-request.schema.json](product-backup-snapshot-request.schema.json) | Product-owned snapshot creation request bound to backup, barrier and exact profile IDs | ADR-0034 |
| [product-backup-reference-index.schema.json](product-backup-reference-index.schema.json) | Snapshot-bound owned-object, outgoing-reference and tombstone inventory | ADR-0034 |
| [backup-reference-reconciliation.schema.json](backup-reference-reconciliation.schema.json) | Coordinator report for present, changed, deleted, unresolved and out-of-scope references | ADR-0034 |

| [product-profile-catalog.schema.json](product-profile-catalog.schema.json) | Owner-managed product profile catalog, catalog revision, optional default and profile lifecycle states | C-015 / ADR-0035 |
| [product-profile-create-request.schema.json](product-profile-create-request.schema.json) | Normal or restore-staging product profile creation request | C-015 / ADR-0035 |
| [workspace-product-profile-binding.schema.json](workspace-product-profile-binding.schema.json) | IDIOS-owned explicit binding from a workspace to an external product profile | C-015 / ADR-0035 |
| [profile-restore-mapping.schema.json](profile-restore-mapping.schema.json) | Source-to-target profile identity mapping for staged workspace restore | C-015 / ADR-0035 |

| [problem-details.schema.json](problem-details.schema.json) | Common RFC 9457 API error response with stable code, request ID, effect certainty and retry directive | ADR-0036 / C-012 |
| [stream-resource-limits.schema.json](stream-resource-limits.schema.json) | Effective per-profile streaming concurrency, buffer, queue, timeout, snapshot and upload limits | ADR-0037 / C-012 |

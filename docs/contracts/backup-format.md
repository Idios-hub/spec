# Integrated Workspace Backup Format v1.1

**Status:** ACCEPTED  
**Format ID:** org.idios.workspace-backup  
**Version:** 1.1.0 (readers also accept legacy 1.0.0 with reduced guarantees)  
**Container:** ZIP64  
**Extensions:** .idiosbackup (plain archive), .idiosbackup.age (age-encrypted archive)  
**Date:** 2026-12-30

## 1. Ownership

The IDIOS host coordinates backup creation and restoration. Each product exports/imports its own canonical records and managed files. The coordinator MUST NOT open Shelf or Viraz private databases or copy their live database files.

Every product supports standalone export/import. The integrated archive is an additional convenience.

## 2. Container layout

~~~text
workspace.idiosbackup
├── manifest.json
├── products/
│   ├── idios/
│   │   ├── export.zip
│   │   └── reference-index.json
│   ├── shelf/
│   │   ├── export.zip
│   │   └── reference-index.json
│   └── viraz/
│       ├── export.zip
│       └── reference-index.json
├── coordinator/
│   └── reference-reconciliation.json
└── blobs/
    └── optional coordinator-owned shared artifacts only
~~~

A product export is self-contained for that product's canonical records and product-managed content. Product exports and reference indexes are independently verifiable. Shelf PDFs are included only in Shelf's export artifact; IDIOS does not include a second copy. Reference-index and reconciliation files contain IDs, types, versions and tombstone metadata only, never private content.

## 3. manifest.json

The top-level manifest validates against [workspace-backup-manifest.schema.json](../../schemas/workspace-backup-manifest.schema.json). New writers MUST produce format version 1.1.0. It records:
- format ID and semantic version;
- backup UUID and creation time;
- source workspace ID;
- status: complete or partial;
- portability: self-contained or external-dependencies;
- exact product version, export version, snapshot ID/time, profile ID, event stream epoch/watermark, product reference-index path, and artifact checksum for each successfully captured product;
- a bounded capture-window consistency model, barrier ID, monotonic window duration, and explicit `global_atomic_snapshot: false` declaration;
- total archive artifact inventory, including product reference indexes and the coordinator reconciliation report;
- cross-product references with target states (present, version_changed, known_deleted, unresolved, out_of_scope) and any missing/unavailable external sources;
- omitted content and a machine-readable reason.

The archive is COMPLETE only when all three product snapshots/artifacts and managed content are complete and checksum-verified, capture skew is proven to be at most 30 seconds, all three reference indexes and the reconciliation report validate, `unavailable_index_count` is zero, and every cross-product reference resolves to a captured target or an included owner tombstone. A known-deleted target is faithfully represented and does not by itself make the archive PARTIAL. An unresolved or out-of-scope target does. A missing/invalid product reference index is recorded in `unavailable_indexes` and also forces PARTIAL. The coordinator must still produce a valid reconciliation report for a PARTIAL archive; if the report itself cannot be produced and checksummed, no format 1.1.0 archive is published. A complete archive can still have external dependencies; in that case portability is `external-dependencies` and each omitted external source is listed. Missing required product exports or managed content makes the backup PARTIAL.

## 4. Bounded per-product snapshot capture

The integrated archive does not represent one global atomic instant. IDIOS, Shelf, and Viraz use separate owner-controlled data stores and event logs; no distributed database transaction exists. Format 1.1.0 therefore guarantees **bounded per-product point-in-time snapshots**, not global atomicity. A legacy 1.0.0 archive remains readable where supported, but has no proof of the 1.1 capture-window or snapshot-reference guarantees.

1. IDIOS creates a backup UUID and a separate barrier UUID, selects the participating product profiles, and dispatches `POST /v1/exports/snapshots` to all three products concurrently.
2. Each owner captures a transactionally consistent view of its own records, the durable event high-watermark/epoch, its reference index/tombstones, and the managed-content inventory at one local consistency boundary. It pins the exact immutable content generations or creates a stable copy.
3. Each product returns a ready immutable snapshot only after its content inventory and reference index are stable. Its `snapshot_at` is diagnostic UTC time; `snapshot_id`, `stream_epoch`, and `watermark_sequence` identify the exact owner-side capture.
4. The capture window starts at the coordinator's monotonic instant before the first prepare dispatch and closes when all required products are ready or at the 30-second deadline. All requests are dispatched concurrently. Its duration MUST be at most 30,000 ms; that measured duration is the conservative upper bound on skew between included product capture points. A PARTIAL candidate includes only snapshots ready before closure.
5. Normal writes continue after each product has established and pinned its own snapshot. No global write lock or multi-product write pause is held while the coordinator streams large artifacts. Snapshot data and pinned bytes remain immutable while later writes/deletes proceed.
6. IDIOS verifies the product artifact and reference-index checksums, then reconciles references using only indexes from the same barrier. The coordinator records the capture window, each product's snapshot metadata, and the reconciliation report in `manifest.json`.
7. If a required product is not ready within 30 seconds, or any required snapshot, export artifact, reference index or checksum is missing/invalid, the attempt cannot be COMPLETE. IDIOS may retry once using a new barrier ID. Before retry starts, all snapshots from the previous attempt are released; late responses are rejected and released.
8. If retry also fails, IDIOS may retain only snapshots that became ready within that retry's 30-second window and create a PARTIAL archive only after explicit user choice. It records every missing product, content item, unresolved reference and unavailable/invalid reference index. If the user declines, retained snapshots are released and no integrated archive is published. Snapshots from separate attempts are never mixed. The coordinator must produce and checksum a valid PARTIAL reconciliation report; if it cannot, no 1.1.0 archive is published.
9. After archive verification, IDIOS releases each owner snapshot. If the coordinator crashes, owner snapshots expire under their declared TTL and a recovery janitor releases orphaned snapshots.

The capture window is a bound on the time between independent owner snapshots, not a distributed transaction. The archive MUST NOT call itself globally atomic or imply that every cross-product relationship existed at one identical instant.

## 5. External references

External files and services are never copied implicitly. Each external reference is recorded with owning product, stable reference ID, source type, last-known display name, size/fingerprint when available, and availability at the product snapshot. A user may opt to include specifically selected accessible external files; the archive then includes them with content checksums and a clear mapping back to the original reference. An omitted or unavailable external file changes portability to `external-dependencies` but does not, by itself, make an otherwise complete product backup PARTIAL.

## 6. Encryption

The optional encrypted form uses the interoperable **age v1** file format. Use a standard age implementation and a user-supplied passphrase or age recipient key. Do not invent a custom encryption layer or KDF. The encrypted wrapper is .idiosbackup.age; decryption produces the standard ZIP64 .idiosbackup archive. Key recovery is the user's responsibility.

OS secrets, provider credentials, device pairing credentials, session cookies, and OS-wrapped data-encryption keys are excluded. After restore, providers are re-authenticated and devices are paired again.

## 7. Restore

Restore is always staged into new product profiles. For format 1.1.0, the coordinator validates the capture-window and reference-reconciliation metadata before importing any product:

1. Verify archive format, path safety, duplicate paths, entry count/size limits and checksums.
2. Validate every product export schema and compatibility range before modifying data.
3. Allocate a new IDIOS workspace profile and ask each included product owner to allocate a new owner-generated `staging` profile. Collect every target profile ID before importing any product records.
4. Build and persist the complete source-to-target mapping keyed by `(product_id, source_profile_id)`, including the IDIOS source workspace/profile ID to the new IDIOS workspace/profile ID mapping. The mapping validates against [profile-restore-mapping.schema.json](../../schemas/profile-restore-mapping.schema.json).
5. Pass the same complete mapping with each product's restore request. Each owner imports only its own artifact into its own staging profile and rewrites only the cross-product profile references inside records it owns that are covered by the mapping. References to profiles outside the restore set retain their original identities and remain explicitly external/unresolved.
6. Verify product-owned reference-index and reconciliation-report artifacts. Keep known-deleted targets as deleted/stale references; do not recreate or cascade-delete them. Resolve present targets through their owner products, and report any unresolved/out-of-scope references and missing external files.
7. Activate the new workspace only when every required product restore succeeds and the reference check passes. A PARTIAL archive may be staged for inspection/extraction after explicit user action but MUST NOT activate as a complete integrated workspace in v1. Otherwise retain the staged profile for diagnosis or discard it after explicit user action; never partially overwrite the current workspace.

In-place schema migrations preserve existing profile IDs. Backup restore never reuses or overwrites the source/active profile IDs.

## 8. Resource and safety limits

- Reject absolute paths, .. path traversal, symlinks, device files, duplicate normalized paths, decompression bombs and unbounded archive entries.
- Enforce per-file and total uncompressed-size limits configurable by the user; show a preflight estimate before restore.
- Verify archive checksum and product export integrity before invoking migrations.
- Never execute content from an archive during restore.
- Restore failure does not delete or overwrite the source backup.

## 9. Retention and deletion

Backups are user-owned files outside the product's automatic cleanup. Each product's standalone exports follow its own retention policy. The integrated coordinator does not silently delete older backups; users configure retention explicitly.

## 10. Product API requirements

Each product MUST implement the common snapshot and restore endpoints in the [Product Integration Contract](product-integration.md): prepare immutable snapshot, read snapshot state, stream the product export artifact and reference index, abort/release snapshot, validate product archive, restore into a new profile, inspect restore task, activate, and discard an unactivated staging profile. Snapshot state and reference index MUST be captured from the same database/event consistency boundary. Only the owner product reads or writes its own database/content store. IDIOS orchestrates the product APIs and assembles the top-level ZIP64 container.

## 11. Reference schemas

- Backup manifest schema: ../../schemas/workspace-backup-manifest.schema.json
- Product snapshot request: ../../schemas/product-backup-snapshot-request.schema.json
- Profile restore mapping: ../../schemas/profile-restore-mapping.schema.json
- Product snapshot reference index: ../../schemas/product-backup-reference-index.schema.json
- Cross-product reconciliation report: ../../schemas/backup-reference-reconciliation.schema.json
- Cross-product reference schema: ../../schemas/cross-product-reference.schema.json
- Product lock/runtime manifest schema: ../../schemas/product-runtime-manifest.schema.json

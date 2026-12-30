# ADR-0017: Coordinated, product-owned workspace backups

**Status:** ACCEPTED  
**Date:** 2026-12-29

## Context

A database-only IDIOS snapshot omits Shelf PDFs stored outside that database and may omit provider-encryption keys. It is not a complete backup of an integrated IDIOS workspace. At the same time, IDIOS must not read or copy another product's private database directly.

## Decision

1. **Each product owns its own export/import implementation.** IDIOS is the integrated backup coordinator; it calls the public export API of IDIOS, Shelf, and Viraz. Each product remains independently exportable/restorable.
2. **The integrated format is a versioned ZIP64 archive** with the extension `.idiosbackup`. It contains a top-level `manifest.json` and one independently verifiable product export artifact for each included product.
3. **The manifest records:** format identifier/version, workspace identifier, creation time, product IDs and versions, each product's export-format version, artifact path/size/SHA-256, snapshot metadata, external-file references, and any omitted or unavailable content.
4. **Product exports include canonical records and product-managed binary content.** Rebuildable indexes, thumbnails, and caches may be omitted and regenerated. A managed PDF is included once by its owning product, never duplicated by IDIOS.
5. **Use a coordinated bounded snapshot window.** IDIOS dispatches all product prepare requests concurrently. Each owner captures a transactionally consistent database view, managed-file inventory, event watermark, reference index and retained tombstones at one local consistency boundary, then pins immutable content generations. Normal writes continue after that local snapshot is established; there is no global write lock. All required ready responses must arrive within 30 seconds, and the monotonic capture-window duration is the conservative upper bound on cross-product snapshot skew. This is not a distributed atomic instant; the manifest records each product cut and `global_atomic_snapshot=false`.
6. **A backup is COMPLETE only when all three product exports and managed content are verified, the capture window is within 30 seconds, and snapshot-bound reference reconciliation has no unresolved/out-of-scope targets.** Product reference indexes are reconciled against target owner object/tombstone indexes from the same barrier. Known-deleted references are preserved and do not alone make a backup partial; missing targets without retained tombstones do. If a product is stopped, incompatible, or fails to export, the output is explicitly marked PARTIAL and lists the missing product/data.
7. **Restore is staged, not in-place.** The coordinator validates the manifest, archive paths, sizes, checksums, product compatibility, and export schemas; asks each owner product to restore into a new staging profile; validates cross-product references; and activates the restored workspace only after all required restores succeed.
8. **External linked files are listed, not silently copied.** A user may explicitly choose to include accessible external files in a backup. Otherwise the manifest records their external status and last-known path/metadata; missing files are reported at restore.
9. **Credentials, device-pairing tokens, and OS encryption keys are excluded from the normal backup.** On restore, provider accounts are re-authenticated and devices are paired again. A future separate encrypted credential-transfer package requires its own security review and is not part of backup format v1.
10. **Encrypted backups use the interoperable age v1 file format.** The plain ZIP64 archive uses .idiosbackup; the encrypted wrapper uses .idiosbackup.age. Use a standard age implementation with a user-supplied passphrase or age recipient key. Do not implement custom encryption or KDF logic.
11. **Incremental/differential backup is deferred.** Version 1 is a full portable backup with verifiable product artifacts.

## Clarification — bounded capture window and reference reconciliation (ADR-0034)

ADR-0034 refines Decision 5 and Decision 6 above. The coordinated barrier is a **maximum 30-second capture window**, not a distributed atomic transaction or a global write lock. IDIOS dispatches product snapshot requests concurrently. Each owner captures one consistent database view, the event epoch/watermark, its managed-content inventory and reference/tombstone index at the same local boundary, pins immutable bytes, and then resumes normal writes. The coordinator records each product's snapshot ID/time/profile/event watermark and the monotonic capture-window duration. That duration is a conservative upper bound on cross-product snapshot skew; the archive explicitly records that `global_atomic_snapshot=false`.

Before the archive can be COMPLETE, IDIOS verifies each product's snapshot-bound reference index and reconciles every outgoing cross-product reference against the target profile's object/tombstone inventory from the same barrier. Present, version-changed and known-deleted targets are represented. Missing targets without a retained tombstone and references outside the selected profile set are unresolved and force PARTIAL status. Live API lookups after capture are not used to repair the report.

New writers produce `org.idios.workspace-backup` format 1.1.0 with the consistency object, per-product profile/event watermarks, product reference-index artifacts and coordinator reconciliation report. Readers continue to recognize 1.0.0 but must say that it does not prove bounded capture or snapshot reference reconciliation. See [ADR-0034](ADR-0034-bounded-backup-consistency-and-reference-reconciliation.md).

## Consequences

- The existing database-only snapshot must be renamed/described as an IDIOS database snapshot, not a complete workspace backup, until the coordinated format is implemented.
- Shelf and Viraz need prepare/export/validate/import contracts with immutable snapshots and clear failure status.
- Restore requires free staging space and must not overwrite the active profile before validation.
- Backup and restore must be tested with interruption, corruption, missing products, missing external files, and product-version incompatibility.

## Alternatives considered

- **Copy all product database files from IDIOS:** rejected; violates data ownership and can produce inconsistent SQLite copies.
- **Call a database-only snapshot complete:** rejected; it omits user-owned content.
- **Export only IDIOS records and keep Shelf/Viraz optional:** rejected for a complete integrated-workspace backup.
- **Implement incremental backup first:** rejected; full correctness and portability come first.

## Related documents

- [ADR-0021: Data classification and retention](ADR-0021-data-classification-and-retention.md)
- [Backup Format v1](../contracts/backup-format.md)

- [ADR-0011: Local persistence ownership](ADR-0011-local-persistence-ownership.md)
- [ADR-0012: Three first-party products](ADR-0012-three-product-composition.md)
- [ADR-0015: Supervised local runtimes](ADR-0015-separate-product-runtimes.md)
- [Product data lifecycle](../architecture/data-lifecycle.md)
- [Contract catalog](../contracts/catalog.md)
- [Architecture review Issue #2](https://github.com/Idios-hub/spec/issues/2)

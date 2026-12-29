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
5. **Use a coordinated snapshot window.** IDIOS requests each product to prepare an immutable export snapshot. Each product captures a transactionally consistent database view and a stable inventory of associated managed files. The coordinator records the snapshot times and releases normal writes once immutable snapshots exist; the potentially long archive assembly can then proceed without holding all products paused.
6. **A backup is COMPLETE only when all required product exports and their managed content have succeeded and all recorded checksums validate.** If a product is stopped, incompatible, or fails to export, the output is explicitly marked PARTIAL and lists the missing product/data. It must never be labelled a complete workspace backup.
7. **Restore is staged, not in-place.** The coordinator validates the manifest, archive paths, sizes, checksums, product compatibility, and export schemas; asks each owner product to restore into a new staging profile; validates cross-product references; and activates the restored workspace only after all required restores succeed.
8. **External linked files are listed, not silently copied.** A user may explicitly choose to include accessible external files in a backup. Otherwise the manifest records their external status and last-known path/metadata; missing files are reported at restore.
9. **Credentials, device-pairing tokens, and OS encryption keys are excluded from the normal backup.** On restore, provider accounts are re-authenticated and devices are paired again. A future separate encrypted credential-transfer package requires its own security review and is not part of backup format v1.
10. **Encrypting the backup is supported as an archive-level option using a reviewed, standard encryption format.** Do not invent a custom encryption scheme. The archive's encryption profile and key-derivation parameters must be recorded in the outer metadata; the exact library/format choice is an implementation security review item.
11. **Incremental/differential backup is deferred.** Version 1 is a full portable backup with verifiable product artifacts.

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

- [ADR-0011: Local persistence ownership](ADR-0011-local-persistence-ownership.md)
- [ADR-0012: Three first-party products](ADR-0012-three-product-composition.md)
- [ADR-0015: Supervised local runtimes](ADR-0015-separate-product-runtimes.md)
- [Product data lifecycle](../architecture/data-lifecycle.md)
- [Contract catalog](../contracts/catalog.md)
- [Architecture review Issue #2](https://github.com/Idios-hub/spec/issues/2)

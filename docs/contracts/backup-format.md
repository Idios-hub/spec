# Integrated Workspace Backup Format v1

**Status:** ACCEPTED  
**Format ID:** org.idios.workspace-backup  
**Version:** 1.0.0  
**Container:** ZIP64  
**Extensions:** .idiosbackup (plain archive), .idiosbackup.age (age-encrypted archive)  
**Date:** 2026-12-29

## 1. Ownership

The IDIOS host coordinates backup creation and restoration. Each product exports/imports its own canonical records and managed files. The coordinator MUST NOT open Shelf or Viraz private databases or copy their live database files.

Every product supports standalone export/import. The integrated archive is an additional convenience.

## 2. Container layout

~~~text
workspace.idiosbackup
├── manifest.json
├── products/
│   ├── idios/export.zip
│   ├── shelf/export.zip
│   └── viraz/export.zip
└── blobs/
    └── optional coordinator-owned shared artifacts only
~~~

A product export is self-contained for that product's canonical records and product-managed content. Product exports are independently verifiable. Shelf PDFs are included only in Shelf's artifact; IDIOS does not include a second copy.

## 3. manifest.json

The top-level manifest validates against schemas/workspace-backup-manifest.schema.json. Required fields include:
- format ID and semantic version;
- backup UUID and creation time;
- source workspace ID;
- status: complete or partial;
- portability: self-contained or external-dependencies;
- exact product version, export version, snapshot ID and artifact checksum for each product;
- total archive artifact inventory;
- cross-product references and any missing/unavailable external sources;
- omitted content and a machine-readable reason.

The archive is COMPLETE only when IDIOS, Shelf, and Viraz exports succeed and each product-managed file is represented and checksum-verified. A complete archive can still have external dependencies; in that case portability is external-dependencies and each omitted external source is listed. Missing required product exports or managed content makes the backup PARTIAL.

## 4. Snapshot barrier

The coordinator uses a two-phase product snapshot barrier:

1. Create a unique backup ID and ask IDIOS, Shelf and Viraz to prepare immutable snapshots.
2. Each owner product flushes current writes, takes a transactionally consistent database snapshot, freezes the associated managed-file inventory, and returns a snapshot ID/token.
3. The coordinator commits the barrier only when all required products report ready. Each product then releases normal writes while retaining its immutable snapshot for export.
4. If any product fails to prepare before the 30-second deadline, the coordinator aborts all prepared snapshots. A PARTIAL archive may be produced only with an explicit user choice and a clear omissions list; it is never labelled COMPLETE.
5. The coordinator streams each product-owned export artifact, verifies SHA-256 and byte count, writes the manifest, then releases snapshot artifacts.

Cross-product database transactions do not exist. Cross-product consistency is defined by this short coordinated barrier plus stable IDs/tombstones, not by opening all product databases in one transaction.

## 5. External references

External files and services are never copied implicitly. Each external reference is recorded with owning product, stable reference ID, source type, last-known display name, size/fingerprint when available, and availability at backup time. A user may opt to include accessible external files; the archive then includes them with content checksums and a clear mapping back to the original reference.

## 6. Encryption

The optional encrypted form uses the interoperable **age v1** file format. Use a standard age implementation and a user-supplied passphrase or age recipient key. Do not invent a custom encryption layer or KDF. The encrypted wrapper is .idiosbackup.age; decryption produces the standard ZIP64 .idiosbackup archive. Key recovery is the user's responsibility.

OS secrets, provider credentials, device pairing credentials, session cookies, and OS-wrapped data-encryption keys are excluded. After restore, providers are re-authenticated and devices are paired again.

## 7. Restore

Restore is always staged into a new profile:

1. Verify archive format, path safety, duplicate paths, entry count/size limits and checksums.
2. Validate every product export schema and compatibility range before modifying data.
3. Ask each product to import its own artifact into a new staging profile.
4. Verify required product records and managed files; resolve cross-product references by stable IDs.
5. Report missing external files and unresolved references.
6. Activate the new workspace only when every required product restore succeeds. Otherwise retain the staged profile for diagnosis or discard it after explicit user action; never partially overwrite the current workspace.

## 8. Resource and safety limits

- Reject absolute paths, .. path traversal, symlinks, device files, duplicate normalized paths, decompression bombs and unbounded archive entries.
- Enforce per-file and total uncompressed-size limits configurable by the user; show a preflight estimate before restore.
- Verify archive checksum and product export integrity before invoking migrations.
- Never execute content from an archive during restore.
- Restore failure does not delete or overwrite the source backup.

## 9. Retention and deletion

Backups are user-owned files outside the product's automatic cleanup. Each product's standalone exports follow its own retention policy. The integrated coordinator does not silently delete older backups; users configure retention explicitly.

## 10. Product API requirements

Each product MUST implement the common snapshot and restore endpoints in the [Product Integration Contract](product-integration.md): prepare immutable snapshot, read snapshot state, stream export artifact, abort/release snapshot, validate product archive, restore into a new profile, inspect restore task, activate, and discard an unactivated staging profile. Only the owner product reads or writes its own database/content store. IDIOS orchestrates the product APIs and assembles the top-level ZIP64 container.

## 11. Reference schemas

- Backup manifest schema: ../../schemas/workspace-backup-manifest.schema.json
- Cross-product reference schema: ../../schemas/cross-product-reference.schema.json
- Product lock/runtime manifest schema: ../../schemas/product-runtime-manifest.schema.json

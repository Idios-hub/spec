# Product Data Ownership and Lifecycle

**Status:** ACCEPTED product ownership rules; export/restore implementation remains in progress  
**Last updated:** 2026-12-29

This document defines how IDIOS, Viraz, and Shelf own, reference, export, and delete user data while remaining independently usable products.

## 1. Non-negotiable ownership rules

1. Each product is the authoritative owner of the records in its own domain.
2. Product integration does not mean shared database ownership or direct cross-product SQL access.
3. A consumer stores stable references to another product's records, not a second editable copy of those records.
4. The owner product validates and performs all mutations to its records.
5. Every product must remain capable of exporting and restoring its own data without requiring the other products.
6. IDIOS may coordinate an integrated workspace backup, but it does so by calling each product's public export contract.

## 2. Data categories

| Category | Examples | Owner and lifecycle |
|---|---|---|
| Canonical structured records | IDIOS Projects/Notes/Plans; Shelf document metadata/annotations/progress; Viraz sessions/memory/tasks | Stored and migrated by the product that owns the domain |
| Managed binary content | Imported PDFs, attachments, audio, generated assets | Owned by the product that imported/created the content; stable IDs and checksums, not path-only identity |
| External references | A PDF in a user folder, a linked Git repository, an external calendar item | Owning product stores stable ID and safe display metadata; raw absolute paths are not exported by default; missing/moved sources are represented explicitly |
| Credentials and cryptographic keys | Provider tokens, encryption keys, device credentials | Separate protected credential/OS secure storage; never ordinary export by default |
| Derived data | Search indexes, embeddings, thumbnails, extracted text, caches | Rebuildable; source record and derivation version must be identifiable |
| Runtime and audit state | Agent events, approvals, task execution metadata, access decisions | Owned by the product/runtime that generated it; retention and export are explicit |
| Temporary processing data | Upload staging, transient model context, intermediate files | Short-lived; cleanup and crash-recovery rules required |

## 3. Product ownership map

### IDIOS
Owns its workspace identity, personal/work/knowledge records, projects, plans, notes, relationships, and IDIOS-specific settings and history. It stores stable references to Shelf and Viraz objects when required for cross-product workflows.

### Shelf
Owns the Reader domain in standalone and IDIOS-integrated use: library/document identity, reading sessions and progress, bookmarks, annotations, quotes, and Reader-specific metadata. Shelf owns the lifecycle of imported PDF content and its export/restore format. IDIOS must not maintain a second authoritative annotation or reading-progress record.

### Viraz
Owns assistant identity, conversations/sessions, task lifecycle, durable assistant memory, provider configuration metadata, skills/cells registry metadata, approvals, audit, and Nodecode runtime state references. Viraz may retain provenance references to IDIOS or Shelf sources, but not silently duplicate their full contents as an alternate source of truth.

## 4. Storage topology

**Accepted direction:** IDIOS uses one canonical local SQLite workspace store per IDIOS profile. The existing database is retained as the initial/default workspace store; each additional workspace receives an independent database store. The IDIOS user-level profile catalog and workspace-to-product binding registry live in a separate control store. This does not make the IDIOS database the universal database for all three products.

**Accepted by ADR-0015:** Shelf and Viraz run as separately supervised local product runtimes. They retain product-owned persistence boundaries and migrations. IDIOS must not load their private packages into its process or merge their schemas into IDIOS tables.

Large files should be stored in product-managed content areas with stable opaque IDs, content checksums, atomic writes, and explicit lifecycle metadata. File paths are locators, not durable identity. External files remain external unless the user explicitly imports/copies them.

Indexes, thumbnails, extracted text, embeddings, and caches are derived data. They may be regenerated and must not be the only copy of user-authored information.

## 4.1 Profile catalogs and workspace bindings

Profiles are owner-managed isolation boundaries, not labels or filesystem folders. Each product keeps its own local profile catalog in a user-level control plane separate from the per-profile data stores, and may own multiple profiles. IDIOS has one canonical SQLite workspace store per IDIOS profile; the existing database is retained as the initial/default workspace store and the control store separately holds the catalog and cross-product bindings. An IDIOS workspace is the IDIOS product profile itself (`workspace_id = idios.profile_id)); Shelf and Viraz profile IDs are independent owner-generated UUIDv7s. The identity key is always `(product_id, profile_id)`.

IDIOS stores explicit bindings from one workspace to zero or one Shelf profile and zero or one Viraz profile. In v1, a Shelf/Viraz profile may be actively bound to only one IDIOS workspace. Standalone Shelf/Viraz clients may still attach to that exact same owner runtime. A default profile is only a standalone launch convenience, not an implicit binding. Additional workspaces require an explicit choice to create, attach an eligible unbound profile, or leave the integration unconfigured.

Each owner handles its own create, rename, default selection, archive, Trash/recovery and permanent purge. Deleting an IDIOS workspace detaches its external bindings but never deletes Shelf/Viraz data. Product profile IDs remain stable through rename, archive/recovery and in-place migration. Backup restore allocates new target profile IDs and records an explicit source-to-target mapping; owner products rewrite only references inside their own records.

The canonical rules are in [ADR-0035](../decisions/ADR-0035-product-profile-lifecycle-and-workspace-bindings.md) and [Product Integration Contract §§2.1–2.3](../contracts/product-integration.md). The product catalog, workspace binding and restore mapping are machine-readable under `schemas/`.

## 5. Cross-product references

A cross-product reference should contain only the minimum needed to resolve and display the target, such as:
- owning product identifier;
- stable object identifier;
- object type;
- optional human-readable snapshot/title;
- last-known version or update marker;
- optional deep link.

A reference does not grant access. Resolution must go through the owner product's public API and current authorization. If the owner product is unavailable, IDIOS may display a clearly marked last-known snapshot, but must not present it as live or allow mutation.

Deleting a target in its owner product must not silently delete unrelated records in another product. Consumers should receive a deletion/unavailable signal or detect a failed resolution and offer reference cleanup.

## 6. Backup, export, and restore

A complete integrated-workspace backup is a coordinated collection of product-owned exports, not a copy of the IDIOS database alone. The format and restore sequence are accepted in [ADR-0017](../decisions/ADR-0017-coordinated-workspace-backups.md), with the bounded capture and reference-reconciliation guarantee in [ADR-0034](../decisions/ADR-0034-bounded-backup-consistency-and-reference-reconciliation.md).

**Accepted v1 bundle shape:** a ZIP64 archive with the .idiosbackup extension and a versioned manifest.json. The manifest contains product versions, export-format versions, file inventory, SHA-256 checksums, snapshot metadata, external-reference status, and partial-failure details.

The v1.1 bundle records a bounded per-product snapshot window (maximum 30 seconds, not a global atomic instant), an owner-produced reference index for each product snapshot, and an IDIOS-produced reference-reconciliation report. Each index binds the product/profile/snapshot ID and event watermark to owned object IDs, outgoing references and retained tombstones. The bundle contains one independently verifiable export artifact from each participating product:
- versioned top-level manifest;
- product identity and compatible export-format versions;
- one independently verifiable export artifact per included product;
- content checksums and file inventory;
- cross-product reference inventory;
- explicit external-file references and missing-source state;
- creation time and consistency/snapshot metadata;
- optional separately encrypted credential/key package, only after explicit user action.

The coordinator must report whether each product export succeeded and reconcile references using only indexes from the same capture barrier. Present, version-changed and tombstoned targets are represented; unresolved/out-of-scope targets make the backup partial. If Shelf or Viraz is unavailable or fails to export, the bundle must be labelled partial; it must never be reported as a complete backup.

Restore is staged into a new profile. Validate the manifest, archive paths, sizes, checksums, export schemas, and product compatibility before activating it. Each product restores its own payload; cross-product references are checked by stable IDs. Missing external files are reported. Credentials, device grants, and OS keys are excluded from v1; providers must be re-authenticated and devices paired again. Optional whole-archive encryption must use a reviewed standard, never custom cryptography.

Each product must also support standalone export/import. Integrated backup is an additional convenience, not a dependency that makes the products non-portable.

## 7. Deletion and retention

- The owning product is responsible for deleting its canonical records and associated managed content.
- Cross-product references are cleaned up or marked unresolved; they do not authorize cascading deletion in another product.
- Derived data and caches may be removed and rebuilt.
- Credentials and keys have their own revocation/deletion path.
- Audit records may have a separate retention requirement, but must not preserve deleted user content or secrets accidentally.
- Deletion must explain whether it removes a record, managed file, external reference, or credential.

Classification, encryption, retention, Trash, tombstone and deletion defaults are accepted in ADR-0021. Integrated backup uses ZIP64 plus age v1 per ADR-0017. User-controlled backup scheduling and retention UI are implementation choices; the application does not silently delete user-owned backup files.

## 8. Required contracts

This lifecycle requires:
- a product export/import contract for IDIOS, Shelf, and Viraz;
- a stable cross-product reference contract;
- managed-content metadata and streaming/read contracts;
- secret-store references without exposing secret values;
- versioned migrations and compatibility declarations;
- restore validation and partial-backup reporting.

See [Contract Catalog](../contracts/catalog.md) and [Issue #2](https://github.com/Idios-hub/spec/issues/2).


## 9. Selected storage and library rules

- IDIOS owns one canonical SQLite workspace for IDIOS-owned structured records.
- Shelf owns a single canonical Shelf profile per local library, including its database, migrations, managed PDF/document store, and Reader records. Standalone Shelf and IDIOS attach to the same Shelf runtime/profile; IDIOS never opens Shelf files directly. See [ADR-0016](../decisions/ADR-0016-shelf-library-ownership-and-sharing.md).
- Viraz owns its assistant database, session/task state, memory, and audit lifecycle.
- Managed Shelf imports are copied once into Shelf-owned storage by default. External-link mode remains explicitly external and is not included in complete backups unless the user opts in.
- IDIOS stores only stable opaque Shelf references (for example document, annotation, and quote IDs), never path-based identity or a second editable Reader record.
- A browser-only IndexedDB Shelf profile is not automatically synchronized with the desktop Shelf profile. Explicit connection or import/export is required.


## 9. Classification, protection, and retention

All product-owned data is classified PUBLIC, PRIVATE, SENSITIVE, or SECRET. PRIVATE is the default. SENSITIVE includes financial records, relationship/contact details, personal identity documents, private correspondence and similarly high-impact records. SECRET includes credentials, API tokens, private keys, data-encryption keys and device-pairing credentials.

- IDIOS, Shelf, and Viraz enforce classification within their own application/persistence boundaries. Consumers cannot downgrade classification.
- SENSITIVE payloads and managed files are encrypted before persistence with AES-256-GCM; data keys are wrapped by each product's OS secure-store integration. SECRET values remain in OS secure storage only.
- Viraz receives no workspace records by default. SENSITIVE information is unavailable to model/agent context unless separately granted for the exact resource and operation; remote transmission requires additional per-request approval.
- Normal workspace backup excludes provider credentials, pairing tokens, session cookies, and OS-wrapped data-encryption keys. SENSITIVE ciphertext may be included in the product-owned export.
- Canonical records have no automatic age-based deletion. Ordinary deleted records enter Trash for 30 days by default; immediate permanent deletion is available. SENSITIVE items can be cryptographically deleted immediately. SECRET removal is immediate.
- Activity feed retention is 90 days; security access/approval audit metadata is 365 days by default and excludes secret values and full sensitive content.
- Owners emit content-free tombstones for deleted objects. Consumers mark references deleted/unavailable; no silent cross-product cascading delete occurs.
- External file paths are locators, not identity. Backups include safe display metadata and availability; absolute paths are not exported by default. External files are never deleted merely because a reference is removed.

See [Data Classification and Retention](../contracts/data-classification.md) and [ADR-0021](../decisions/ADR-0021-data-classification-and-retention.md).

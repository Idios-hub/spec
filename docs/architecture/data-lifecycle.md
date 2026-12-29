# Product Data Ownership and Lifecycle

**Status:** PROPOSED architecture baseline; product ownership rules are accepted where explicitly marked  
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
| External references | A PDF in a user folder, a linked Git repository, an external calendar item | Owning product stores a reference and last-known metadata; missing/moved sources are represented explicitly |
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

**Accepted direction:** IDIOS uses its existing local SQLite database as the initial authoritative store for IDIOS-owned structured records. That does not make the IDIOS database the universal database for all three products.

**Recommended default:** Shelf and Viraz retain product-owned persistence boundaries and migrations. An integrated IDIOS installation may supervise or embed their local runtimes, but it must not merge their private schemas into IDIOS tables merely for convenience.

Large files should be stored in product-managed content areas with stable opaque IDs, content checksums, atomic writes, and explicit lifecycle metadata. File paths are locators, not durable identity. External files remain external unless the user explicitly imports/copies them.

Indexes, thumbnails, extracted text, embeddings, and caches are derived data. They may be regenerated and must not be the only copy of user-authored information.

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

A complete integrated-workspace backup is a coordinated collection of product-owned exports, not a copy of the IDIOS database alone.

**Recommended bundle shape:**
- versioned top-level manifest;
- product identity and compatible export-format versions;
- one independently verifiable export artifact per included product;
- content checksums and file inventory;
- cross-product reference inventory;
- explicit external-file references and missing-source state;
- creation time and consistency/snapshot metadata;
- optional separately encrypted credential/key package, only after explicit user action.

The coordinator must report whether each product export succeeded. If Shelf or Viraz is unavailable or fails to export, the bundle must be labelled partial; it must never be reported as a complete backup.

Restore should validate the manifest and checksums before importing, preserve product ownership, and relink cross-product references by stable IDs. Missing external files must be reported rather than silently replaced. Secrets remain excluded unless the user explicitly chooses a protected credential-transfer flow.

Each product must also support standalone export/import. Integrated backup is an additional convenience, not a dependency that makes the products non-portable.

## 7. Deletion and retention

- The owning product is responsible for deleting its canonical records and associated managed content.
- Cross-product references are cleaned up or marked unresolved; they do not authorize cascading deletion in another product.
- Derived data and caches may be removed and rebuilt.
- Credentials and keys have their own revocation/deletion path.
- Audit records may have a separate retention requirement, but must not preserve deleted user content or secrets accidentally.
- Deletion must explain whether it removes a record, managed file, external reference, or credential.

Exact retention periods, secure-erasure guarantees, export encryption format, and backup scheduling remain OPEN.

## 8. Required contracts

This lifecycle requires:
- a product export/import contract for IDIOS, Shelf, and Viraz;
- a stable cross-product reference contract;
- managed-content metadata and streaming/read contracts;
- secret-store references without exposing secret values;
- versioned migrations and compatibility declarations;
- restore validation and partial-backup reporting.

See [Contract Catalog](../contracts/catalog.md) and [Issue #2](https://github.com/Idios-hub/spec/issues/2).

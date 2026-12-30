# ADR-0034: Bounded cross-product backup snapshots and reference reconciliation

- **Status:** Accepted
- **Date:** 2026-12-30
- **Decision owner:** IDIOS system specification; IDIOS coordinates, each product owns its own snapshot/index/export
- **Related:** ADR-0011, ADR-0017, ADR-0021, ADR-0026, ADR-0030, ADR-0033; CPD-010
- **Contracts:** `org.idios.workspace-backup` 1.1.0 and `idios.product-integration` 1.0.0

## Context

ADR-0017 defines a coordinated product-owned snapshot flow, but a short preparation barrier does not create a distributed transaction. IDIOS, Shelf, and Viraz own separate databases, stores, and event logs. Their independent snapshot capture points cannot honestly be described as one globally atomic instant.

The backup contract also needs to distinguish an intentionally deleted target (whose tombstone is present) from an object missing because the target snapshot predates its creation, an excluded profile, an expired tombstone, or an incomplete export. The coordinator must reconcile those cases using immutable snapshot state, not a later live query that can change while the archive is being assembled.

## Decision

Adopt **bounded per-product point-in-time consistency** for integrated backups. Each participating product creates its own transactionally consistent immutable snapshot. The coordinator dispatches all prepare requests concurrently and accepts a complete snapshot set only when all three product snapshots are ready within a 30-second capture window. The maximum possible skew between product capture points is conservatively bounded by that measured window duration.

There is **no claim of a globally atomic cross-product instant** and no distributed database transaction. Each manifest reports the individual product snapshot IDs/times/profile IDs/event watermarks and the shared bounded capture window. The coordinator reconciles all cross-product references against the owned-object and tombstone indexes from those exact snapshots before it can label an archive COMPLETE.

## 1. Consistency guarantee

### 1.1 Capture model

- The coordinator creates one UUIDv7 `backup_id` and a separate UUIDv7 `barrier_id`, then dispatches `POST /v1/exports/snapshots` to IDIOS, Shelf, and Viraz concurrently.
- The capture window starts at the coordinator's monotonic-clock instant immediately before the first prepare dispatch. All three requests MUST be dispatched without waiting for a previous product to finish.
- Each product captures its own state at a local point in time using one consistent database/read transaction. At that exact consistency boundary it captures its durable event `stream_epoch` and `watermark_sequence`, the product-owned reference index, the retained tombstones relevant to that profile, and the managed-content inventory.
- The product pins the exact immutable content-object generations represented by that snapshot. If its storage model cannot pin an immutable generation, it must create a stable snapshot copy before reporting ready. A later write, rename, Trash operation, or garbage-collection pass cannot change bytes inside an already prepared snapshot.
- A product returns ready only after the database view, reference/tombstone index and managed-content inventory are immutable and recoverable. Its `snapshot_at` is the UTC capture time for diagnostics; the snapshot ID and event watermark are the authoritative owner-side cut identity.
- The capture window closes when all required products are ready or when the 30-second deadline expires. The coordinator measures `capture_window_duration_ms` using its monotonic clock, not by subtracting wall-clock timestamps. It MUST be no greater than **30,000 ms**. For a PARTIAL candidate, the recorded window ends at closure/deadline and includes only snapshots that became ready before that closure.
- Since each capture occurs after its prepare request is dispatched and before its ready response is received, the capture-window duration is a conservative upper bound on cross-product snapshot skew. The UTC timestamps are descriptive; they are not used to calculate the bound.

### 1.2 Writes and user-visible availability

- Each product may briefly finish its current local transaction and establish its own read/content snapshot. Once that immutable snapshot is established, normal product writes continue; backup export does not impose a cross-product write lock or hold all three products in a global pause.
- The owner must use MVCC/read-snapshot semantics and pin/copy managed bytes so concurrent later writes cannot mutate the snapshot. If it cannot establish that guarantee, it fails snapshot preparation rather than blocking all user activity indefinitely or exporting a moving target.
- Long-running Operations/Tasks are represented exactly as they stood at that product's snapshot boundary. Work may continue afterward; its later transitions are outside that snapshot. The captured event watermark identifies the change boundary.
- The snapshot itself remains immutable and retained until coordinator release/expiry. A product's normal writes and later deletes cannot mutate or reclaim content pinned by a live snapshot.
- This is a local per-product consistency guarantee plus a bounded cross-product capture window, not a guarantee that every cross-product relationship existed simultaneously.

### 1.3 Timeout and retries

- The capture deadline is 30 seconds from the first prepare dispatch.
- If any required product is not ready by the deadline, or any required snapshot, export artifact, reference index, or checksum is missing/invalid, the attempt cannot be COMPLETE. The coordinator closes the window at 30 seconds and may retry once with a new `barrier_id`. Before that retry starts, it releases all snapshots from the previous attempt. It MUST NOT combine snapshots from separate attempts into one candidate. Any product response received after the deadline is rejected and its snapshot is released.
- A late response from an expired/aborted attempt is released and cannot be attached to a later backup attempt.
- If retry also fails, the coordinator may retain only snapshots that became ready within the retry's 30-second window for an explicitly requested PARTIAL archive. Missing products and unavailable/invalid reference indexes are included in the omissions and reconciliation report. If the user declines, all retained snapshots are released. Otherwise no integrated archive is published.
- Product snapshot preparation and release are idempotent for a given backup/barrier/snapshot identity and follow ADR-0029 durable Operation semantics. A timeout does not imply the snapshot was not created; the coordinator queries owner status or safely releases the known snapshot before retrying.

## 2. Product snapshot metadata

Every product snapshot in a 1.1.0 archive MUST report and include:

- product ID, product version, export-format version and exact profile ID;
- backup ID, barrier ID, snapshot ID and UTC `snapshot_at`;
- `stream_epoch` and `watermark_sequence` captured atomically with the database view under ADR-0030;
- path and digest for the product-owned `reference-index.json`;
- exact export artifact path, byte count and SHA-256;
- product snapshot status and any product-owned omission information.

The reference index and export archive are both owner-produced snapshot artifacts. The coordinator may stream and checksum them but MUST NOT open another product's database, parse its private database schema, or infer objects by scanning private content files.

The reference index contains only stable object IDs, object types, profile IDs, versions, tombstone metadata and reference edges. It MUST NOT contain object bodies, document text, PDF bytes, raw paths, credentials, or secret values.

## 3. Reference and tombstone reconciliation

### 3.1 Snapshot index

Each owner exposes a streamed `reference-index.json` generated from the same immutable snapshot boundary as its product export. It contains:

- `owned_objects`: every owner-managed object identity included in the export, with object type, UUIDv7 ID and snapshot version;
- `outgoing_references`: each distinct cross-product reference found in the captured source records, including source object identity/version and exact target product/profile/type/ID plus the source's expected target version when available;
- `tombstones`: retained content-free deletion tombstones for objects owned by this profile, with deletion time and final object version where available;
- the product/profile/snapshot ID and event epoch/watermark that bind the index to the same snapshot as the export.

Each index is streamed and included in the archive as `products/{product_id}/reference-index.json`; its size and SHA-256 appear in the top-level artifact inventory.

### 3.2 Deterministic reconciliation

After all available product indexes have been verified, IDIOS reconciles every outgoing reference against the target product/profile index from the same `barrier_id`:

| Target snapshot result | Reconciliation state | Backup meaning |
|---|---|---|
| Exact target object exists | `present` | Reference is resolvable in the captured product set |
| Target exists but its version differs from the source's optional expected version | `version_changed` | Target is present; report observed version and preserve source reference as captured |
| Exact target has an owner tombstone | `known_deleted` | The deletion is proven and is represented; preserve the reference/tombstone state, do not resurrect or cascade-delete |
| Target is absent and no tombstone exists | `unresolved` | It may have been created after the target snapshot, permanently deleted after tombstone expiry, or omitted; completeness cannot be proven |
| Target profile is outside the selected backup profile set | `out_of_scope` | Do not search another profile; reference remains unresolved for this archive |

- Reconciliation uses only the captured product indexes; it MUST NOT resolve against live product APIs after snapshots were taken.
- A known-deleted target is not an omission: its content-free tombstone and stale reference are part of the backup state. It does not by itself make the archive PARTIAL.
- A version mismatch is reported but does not make an otherwise complete archive PARTIAL because the target object exists in the captured owner snapshot.
- Any `unresolved` or `out_of_scope` reference makes the archive PARTIAL. The coordinator may abort and retry the whole capture once after an unresolved/out-of-scope reconciliation; it must not repair the report by silently dropping the source reference.
- Product profiles not included in the selected workspace snapshot set are never searched or automatically added. CPD-011 owns the wider profile lifecycle and mapping rules.

### 3.3 Reconciliation report

IDIOS writes `coordinator/reference-reconciliation.json` and includes it as a coordinator-owned artifact with exact size/SHA-256. It lists the source and target identity, target state, expected/observed target version, and tombstone time where applicable, plus totals for present, version-changed, known-deleted, unresolved and out-of-scope references.

The top-level manifest records the report path/digest and counts, including `unavailable_index_count`. Missing or invalid source indexes are explicit report entries, not silently omitted. If the report itself is missing, malformed, truncated or checksum-invalid, the coordinator cannot publish a format 1.1.0 archive.

## 4. COMPLETE, PARTIAL and portability

An archive may be labelled **COMPLETE** only when all conditions hold:

1. IDIOS, Shelf and Viraz each supplied a complete product-owned snapshot and export artifact for the selected profile set.
2. Every product-managed content object represented by each snapshot is present in its owner export and checksum-verified.
3. Every product reference index is present, matches the product snapshot ID/profile/event watermark, and has a verified digest.
4. The measured capture window is at most 30,000 ms and all three snapshots belong to the same barrier ID.
5. The reconciliation report is valid and has zero unresolved and zero out-of-scope references. Present, version-changed and known-deleted references are fully accounted for.
6. All archive artifact lengths and SHA-256 digests validate and no required product-owned data is omitted.

An archive is **PARTIAL** if any required product is absent/failed, a product export or managed-content item is partial, the capture window is not proven within the deadline, a reference index/reconciliation report is unavailable or invalid, any cross-product reference is unresolved/out of scope, or any required artifact is corrupt/missing. The manifest MUST include a machine-readable omission code and affected product/object identity when known. A partial archive is never relabelled COMPLETE after restore or import.

A user may still explicitly request a PARTIAL archive after a failed attempt. The UI must explain the affected products/references/content before the user chooses. No partial result is silently presented as a complete workspace backup.

Portability remains a separate dimension:
- `self-contained`: all required cross-product references resolve to present objects or known tombstones and all user-managed content is included;
- `external-dependencies`: the archive has explicitly listed external files/services not included, regardless of whether the backup status is COMPLETE or PARTIAL.

A COMPLETE backup may be `external-dependencies` when external files were not selected for inclusion or are unavailable. Those dependencies are explicitly listed with availability at capture. An external file is never silently copied or treated as product-managed. A missing external file does not, by itself, make a complete backup PARTIAL. Failure to include product-managed bytes does.

## 5. Manifest version 1.1.0

The existing `org.idios.workspace-backup` format is extended additively to version **1.1.0**. New writers MUST produce 1.1.0 and include bounded consistency metadata, per-product profile/event watermarks, the product reference indexes, and the reconciliation report. Readers continue to accept 1.0.0 archives according to their declared compatibility, but MUST identify that legacy archives do not prove a bounded cross-product capture window or snapshot-based reference reconciliation. A 1.0.0 archive MUST NOT be upgraded in-place or retroactively described as having those guarantees.

The ZIP64 layout remains compatible; v1.1 adds:
- `products/{product_id}/reference-index.json` for every successfully snapshotted product;
- `coordinator/reference-reconciliation.json` for the cross-product report;
- `consistency` and `reference_reconciliation` objects in `manifest.json`;
- per-product `profile_id`, `stream_epoch`, `watermark_sequence`, and `reference_index_path`.

The format remains a full backup; incremental/differential backup remains deferred. age v1 encryption, secret exclusions, standalone product exports and staged restore remain unchanged.

## 6. Restore and event continuity

- Restore validates the manifest, consistency metadata, every product export, reference index and reconciliation report before importing any product data.
- Each product restores only its own records and managed content into a new staging profile. IDIOS never writes another product's profile directly.
- After all products are staged, IDIOS resolves references using restored owner APIs. A reference marked `known_deleted` remains a deleted/stale reference with its tombstone; it is not recreated. A reference marked `unresolved` or `out_of_scope` remains explicitly unresolved and is reported to the user; no cross-product cascade deletion occurs.
- The archive's `stream_epoch`/watermark values describe the source snapshot only. A restore may reuse an event epoch/cursor lineage only when the owner proves that the matching event log and sequence continuity were restored consistently. Otherwise the owner rotates its stream epoch under ADR-0030 and all consumers resynchronize.
- Activate the integrated workspace only after every required product restore and the final cross-product reference check pass. A PARTIAL archive requires explicit user choice for creation; in v1 it may be staged for inspection or extraction but MUST NOT be activated as a complete integrated workspace or overwrite the active workspace.

## 7. Consequences and conformance

- Users get a bounded, truthful cross-product capture guarantee without a distributed transaction or a long global write pause.
- Later writes do not mutate a prepared backup; product owners must pin immutable content generations until release/expiry.
- Every integrated product needs a snapshot-bound reference index and tombstone export path. IDIOS owns reconciliation/report generation but not product data.
- The 30-second capture window is a release contract, not a promise that every product can satisfy it on every workload; failed preparation must be reported rather than weakening the guarantee.
- CPD-010 is resolved as a specification decision only. Snapshot concurrency, blob pinning, reference-index correctness, tombstone handling, fault injection, restore, and cross-product conformance remain pending.

## Alternatives considered

| Alternative | Decision | Reason |
|---|---|---|
| Claim one global atomic instant | Rejected | There is no distributed transaction across three owner databases; timestamps do not create one. |
| Independent snapshots with no shared capture bound | Rejected for COMPLETE | A long unbounded skew makes cross-product relationship claims unreliable. |
| Hold all product writes until every export finishes | Rejected | Would create a long global outage and unnecessarily couple independent products. |
| Capture snapshots in a short bounded window and keep immutable views | **Selected** | Gives a useful and honest consistency bound while normal writes continue. |
| Resolve references from live APIs after capture | Rejected | Results can drift after the snapshot and cannot prove what the archive contains. |
| Silently omit missing references | Rejected | Produces a misleadingly complete archive and breaks cross-product integrity. |

## Related documents

- [ADR-0017: Coordinated product-owned workspace backups](ADR-0017-coordinated-workspace-backups.md)
- [ADR-0030: Durable event cursors and snapshot-consistent resynchronization](ADR-0030-durable-event-cursors-and-resynchronization.md)
- [Backup Format v1.1](../contracts/backup-format.md)
- [Product Integration Contract](../contracts/product-integration.md)
- [Product Data Lifecycle](../architecture/data-lifecycle.md)
- [Workspace backup manifest schema](../../schemas/workspace-backup-manifest.schema.json)
- [Product backup reference index schema](../../schemas/product-backup-reference-index.schema.json)
- [Backup reference reconciliation schema](../../schemas/backup-reference-reconciliation.schema.json)

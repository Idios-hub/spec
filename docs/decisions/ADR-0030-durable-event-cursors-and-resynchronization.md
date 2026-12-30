# ADR-0030: Durable event cursors and snapshot-consistent resynchronization

- **Status:** Accepted
- **Date:** 2026-12-30
- **Decision owner:** IDIOS system owner (delegated architecture decision)
- **Scope:** Durable event delivery, replay, cursor validity, consumer recovery, and consistent snapshots across IDIOS, Shelf, and Viraz
- **Related:** ADR-0013, ADR-0017, ADR-0026, ADR-0029; CPD-006

## Context

The existing event baseline uses at-least-once SSE delivery, opaque cursors, and seven-day retention. It does not define a race-free way to rebuild a consumer projection after its cursor expires. A consumer that fetches a snapshot and then subscribes can miss changes committed between those two actions. A consumer that subscribes first and then replaces its projection can also apply events out of order or erase newer state.

Events are notifications, not the authoritative data store. Recovery must therefore combine a consistent owner-produced snapshot with a durable event boundary.

## Decision

### 1. Durable event log and ordering

- Each product maintains an append-only durable event log per product profile. The log is part of the owning product's persistence boundary.
- Every durable event receives a monotonically increasing 64-bit sequence within its (product_id, profile_id, stream_epoch). Sequence allocation and the associated domain state change are committed atomically in the same local transaction or through a transactional outbox.
- stream_epoch is a random UUID created for a new logical event-log lineage. It changes only when continuity cannot be proven, including destructive restore/rebuild or unrecoverable event-log loss. A routine process restart, compaction that preserves sequence continuity, or ordinary backup does not change it.
- A consumer MUST NOT compare sequence numbers across products or profiles. There is no cross-product total order.
- Event ID is a globally unique UUIDv7 for deduplication and diagnostics. The ordered position is (stream_epoch, sequence), not event timestamp or UUID order.
- The provider MUST commit the event/outbox record before publishing it. A committed domain mutation must not be acknowledged as complete until its durable event has been recorded, or the product must prove that its transactional outbox will publish it after recovery.
- Delivery is at least once. Duplicate events are expected and consumers deduplicate by event ID and/or ordered position.
- A sequence gap within one epoch is a recovery signal. The consumer must stop advancing its durable cursor and request replay/resynchronization; it must not silently skip the gap.

### 2. Event classes

Two classes are defined:

**Durable events** describe committed changes to owner-authoritative state, including resource changes, operation/task transitions, grant/revocation changes, and runtime lifecycle changes where consumers need durable awareness. They have event IDs, epoch/sequence, schema version, and replay semantics.

**Ephemeral messages** include token/text deltas, progress samples, transient diagnostics, typing indicators, and other high-volume presentation output. They have no durable cursor, are not retained or replayed, and may be dropped on disconnect. They MUST NOT imply a committed state transition. A durable Operation/Task event or authoritative query is required for completion evidence.

A product MUST NOT silently downgrade a durable event type to ephemeral without a major contract change.

### 3. Event envelope and payload discipline

Every durable event contains event_id, event_type, event_schema_version, product_id, profile_id, stream_epoch, sequence, occurred_at, and resource or operation/task correlation references where applicable.

Payloads contain stable identifiers and minimal metadata. They do not contain full private resource bodies, PDF bytes, credentials, secret values, unrestricted filesystem paths, or data the subscriber is not independently authorized to read. Event subscription authorization does not grant resource read access.

The consumer treats events as invalidations/notifications and reads authoritative state through the owner's normal authorized API. Event payloads alone are not sufficient to rebuild private resource records.

### 4. Cursor semantics

- A cursor is an opaque provider-issued token representing product, profile, stream epoch, sequence, subscription scope fingerprint, and cursor format version.
- Consumers MUST store and return the exact cursor string. They MUST NOT parse, construct, edit, compare, or infer sequence from it.
- A cursor is valid only for the product/profile, stream epoch, and exact subscription scope/filter for which it was issued.
- A cursor may be used for reconnect/replay while its position remains inside the retained log. The baseline retention window is seven days, measured from event commit time; providers may retain longer but must not promise more than their declared retention.
- If the cursor's epoch is no longer current, its position has been pruned, its scope differs, or its format is unsupported, the provider returns HTTP 410 with a stable code: event_cursor_expired, event_epoch_changed, event_scope_changed, or event_cursor_unsupported. The response includes a safe recovery hint but no private event data.
- Invalid/malformed cursors return 400; unauthorized subscriptions return 403. Cursor errors never mutate domain state.
- A cursor returned with an event represents the position after that event. A heartbeat/comment frame does not advance the cursor.
- The provider may issue a cursor at the current high-watermark even when no events are available. This is a valid resume position.

### 5. Snapshot-consistent resynchronization

Each product exposes a snapshot-resynchronization API for the resource collections it owns and the caller is authorized to project.

The protocol is:

1. **Create snapshot:** consumer requests a snapshot for a named, bounded set of collections and scope. The provider creates a snapshot session using one consistent database read snapshot and captures the current durable event high-watermark H and stream_epoch from the same consistency boundary.
2. **Read pages:** provider returns an opaque snapshot_id, expiry, epoch, watermark H, and first page. Subsequent pages are read using the snapshot ID and opaque page cursor. All pages belong to the same immutable snapshot view. Pagination order is stable and deterministic within that snapshot.
3. **Stage locally:** consumer builds a new projection in staging storage. It MUST NOT expose a partially loaded snapshot as complete or overwrite its last known good projection until all pages and integrity/completion metadata validate.
4. **Commit snapshot:** after the final page and snapshot completion proof are received, consumer atomically swaps the staged projection into active use and stores the snapshot watermark cursor C(H) for the exact subscription scope.
5. **Replay after watermark:** consumer opens the event stream using C(H) and processes every durable event after H, at least once. Events that committed while pages were being read are therefore replayed. Events delivered more than once are deduplicated.
6. **Continue live:** once replay reaches the provider's current high-watermark, the same stream continues with live delivery. The consumer must not create a gap between replay and live delivery.

The provider MUST retain events after H for the lifetime of the snapshot session plus the normal replay guarantee, or return an explicit resync-expired response. If the event log is pruned before replay can complete, the consumer discards the incomplete staged snapshot and restarts from a new snapshot; it must not pretend the old snapshot is current.

Snapshot pages MUST be authorized independently under the current peer/session and resource scope. A snapshot ID is not a bearer grant. Revoked access terminates the snapshot and returns 403/410 as appropriate.

### 6. Snapshot lifecycle and bounds

- Snapshot sessions are read-only, immutable and profile-bound.
- Default snapshot session lifetime is 30 minutes from creation; products may declare a shorter limit. Extension requires an explicit renewal before expiry and does not change the captured watermark or data view.
- Providers enforce bounded page sizes, concurrent snapshot counts, total staged/exported bytes, and per-client/profile quotas. Exact numerical quotas are CPD-013/product policy, not part of this decision.
- Expired, completed, cancelled, or revoked snapshot sessions are eligible for cleanup. Cleanup never mutates source resources.
- A consumer may abandon a snapshot at any time. It keeps its previous projection and may retry with a new snapshot.
- Snapshot consistency is per product/profile. No distributed atomic snapshot is implied across IDIOS, Shelf, and Viraz. A cross-product consumer performs independent snapshots and records each product's epoch/watermark/time.

### 7. Consumer processing and cursor advancement

- Consumers process events idempotently. The durable cursor advances only after the event's invalidation handling and any required authoritative fetch/projection update has completed successfully.
- If a consumer cannot process an event, it retains the previous cursor and retries with bounded backoff; it must not advance past the failed event.
- A consumer may coalesce multiple invalidations for the same resource only if it preserves the highest contiguous processed sequence and ultimately fetches the latest authoritative version.
- Consumers persist cursor and projection changes atomically where possible. If that is not possible, restart logic must safely replay duplicates.
- Consumers detect a sequence gap, epoch change, scope mismatch, or expired cursor and enter resynchronization; they never guess a missing event.
- Event delivery is not an authorization cache. Every resource read and every mutation rechecks current authorization.

### 8. Retention, compaction and restore

- The baseline durable event retention is seven days. The provider publishes its actual minimum guaranteed retention in its product descriptor/capability metadata.
- Compaction may remove payloads only after the retention guarantee and only while preserving a verifiable sequence floor and epoch continuity. A cursor before the retained floor returns 410.
- Event payload retention is independent of resource retention and deletion policy. A deleted resource may remain represented by a minimal tombstone/invalidation event; it must not retain deleted private content in the event log.
- Restore/rebuild that cannot preserve a continuous event sequence creates a new stream epoch. Old cursors return 410 and consumers take a fresh snapshot.
- A backup/restore process must either restore event log and epoch consistently with owner data or deliberately rotate the epoch and require resynchronization. It must never restore data while silently reusing a cursor lineage whose continuity cannot be proven.

### 9. HTTP/SSE behavior

The common logical endpoints are:
- POST /v1/sync/snapshots — create a scoped consistent snapshot and return snapshot_id, epoch, watermark cursor, expiry, and first page.
- GET /v1/sync/snapshots/{snapshot_id}?page_cursor=... — fetch the next immutable page.
- DELETE /v1/sync/snapshots/{snapshot_id} — abandon a snapshot.
- GET /v1/events?cursor=... — replay after the cursor and continue with live durable events; the server may use SSE id: for each durable event.
- GET /v1/events without a cursor is not a recovery shortcut; the server must require an explicit start policy (new subscription from now or snapshot-required) and must never silently replay an unbounded history.

These are logical contract routes; product adapters may map them to product-specific route prefixes without changing semantics. The exact snapshot collection names and page schemas are product-specific and must be declared by each owner.

For SSE, each durable event's id: is its opaque cursor. The consumer reconnects using the exact last successfully processed cursor (for example via Last-Event-ID or the explicit cursor query parameter). Ephemeral messages have no id: and do not advance durable cursor state. Heartbeats have no event ID.

### 10. Failure and recovery cases

| Condition | Required behavior |
|---|---|
| Connection drops during replay | Reconnect from last successfully processed cursor; duplicates are allowed |
| Duplicate event | Deduplicate; do not repeat non-idempotent consumer effects |
| Sequence gap | Stop cursor advancement; request replay or fresh snapshot |
| Cursor older than retention | 410; run snapshot protocol |
| Epoch changes after restore | 410; discard stale projection and take fresh snapshot |
| Snapshot expires mid-pagination | Discard staged snapshot; retain last good projection; restart |
| Authorization revoked mid-snapshot | Stop page access and discard incomplete snapshot |
| Event log pruned before snapshot replay completes | Abandon snapshot and restart from a new watermark |
| Consumer crashes after projection update but before cursor save | Replay duplicate safely; projection update must be idempotent |
| Consumer crashes after cursor save but before projection update | Forbidden by atomic commit requirement; otherwise cursor must be saved after projection |
| Provider crashes after domain commit | Transactional event/outbox ensures event is later published |
| Event payload is insufficient for a private update | Fetch resource through authorized owner API; do not widen event payload |

### 11. Explicit non-goals

- No cross-product global event order or distributed atomic snapshot.
- No permanent event history or event sourcing as the domain data model.
- No event payload as a substitute for resource authorization.
- No guaranteed replay of ephemeral output.
- No exact per-platform stream quota values here; CPD-013 owns those.
- No promise of exactly-once event delivery; consumers must handle at-least-once delivery.

## Alternatives considered

- **Subscribe first, then fetch snapshot:** rejected unless the provider implements a precise handoff boundary; otherwise projection replacement can erase newer event effects.
- **Fetch snapshot then subscribe from now:** rejected because events committed during snapshot paging can be lost.
- **Replay all events forever:** rejected; unbounded retention is expensive and unnecessary when consistent snapshots exist.
- **Treat event payloads as a second authoritative database:** rejected; creates duplicated ownership and privacy leakage.
- **Global ordering across products:** rejected; requires distributed coordination and is not needed for independent owner projections.

## Consequences

- CPD-006 is resolved as a specification decision only.
- Each product must implement its own durable event log, snapshot API, event retention and resynchronization behavior.
- Consumers must stage snapshots, atomically swap completed projections, and replay after the snapshot watermark.
- Event epoch rotation is an explicit invalidation of prior cursors, not a silent reset.
- Stream quotas and backpressure remain CPD-013; product-specific collection schemas and UI freshness remain separate work.

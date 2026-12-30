# ADR-0037: Stream backpressure and bounded resource quotas

- **Status:** Accepted
- **Date:** 2026-12-30
- **Decision owner:** IDIOS system owner (delegated architecture decision)
- **Scope:** HTTP/SSE streaming, binary content and artifact transfer, import body streams, snapshot pages, proxy backpressure, connection lifetime and resource quotas across IDIOS, Shelf and Viraz
- **Resolves:** CPD-013
- **Related:** ADR-0025, ADR-0026, ADR-0029, ADR-0030, ADR-0031, ADR-0033, ADR-0034, ADR-0036

## Context

The accepted contracts already require SSE event delivery, replayable durable cursors, immutable PDF byte-range reads, resumable import chunks, product-owned backup snapshots/artifacts, and assistant token/progress output. They prohibit whole-PDF buffering and distinguish durable Operations/Tasks from transport connections. However, the contracts did not set a common ceiling for concurrent streams, queue memory, slow consumers, stream lifetime, or disconnect recovery.

An unbounded queue can exhaust a local profile runtime even when every individual endpoint is correct. Conversely, silently dropping durable events or treating a dropped connection as a cancelled Task would violate accepted recovery and outcome semantics.

## Decision

Accept the common **Stream Resource Limits and Backpressure Policy** in [stream-resource-limits.md](../contracts/stream-resource-limits.md) and its machine-readable [stream-resource-limits.schema.json](../../schemas/stream-resource-limits.schema.json).

The v1 rules are:

1. **Quota scope:** each owner enforces limits per authenticated OS principal, exact product/profile and runtime generation. Each product owns its own counter; there is no cross-product global counter. IDIOS enforces the same per-workspace/product limits at each same-origin proxy hop. No per-PID client quota is claimed because ADR-0025 does not authenticate a product binary or distinguish same-user processes.
2. **Concurrency ceilings:** at most 8 egress streams in aggregate per profile, including up to 4 SSE streams, 4 Shelf document-content streams, 2 export-artifact/reference-index streams and 2 snapshot-page responses, subject to the aggregate cap. At most 2 active import sessions, 8 in-flight upload chunk bodies total and 4 chunks per import. At most 2 active snapshot sessions and 2 snapshot page reads, with each page response at most 1 MiB.
3. **Bounded buffers:** a stream egress buffer is at most 256 KiB; the aggregate application/proxy buffer budget for inbound and outbound streams (including upload receive buffers) is at most 2 MiB per process/profile. Durable-event queues are bounded by both 128 messages and 192 KiB per stream; one event envelope is at most 64 KiB. Ephemeral output has a separate 64 KiB queue. Both queues share the 256 KiB per-stream egress budget, with byte accounting inclusive of serialized event envelopes and framing. Upload body receive buffers are at most 64 KiB per chunk request and 512 KiB aggregate per profile.
4. **Backpressure:** producers pause at 75% queue occupancy and resume below 50%. A blocked SSE consumer that makes no downstream progress for 30 seconds is disconnected. Durable events remain in the owner log and resume from the consumer's last successfully processed opaque cursor; ephemeral tokens/progress may be coalesced or dropped.
5. **Time bounds:** SSE heartbeats are sent at least every 15 seconds, individual event connections last at most 30 minutes, binary responses close after 60 seconds without downstream progress and have a two-hour absolute cap, and an upload chunk request has a 60-second body-idle and 10-minute absolute cap. Resync/backup snapshots keep ADR-0030's 30-minute default TTL and may be explicitly renewed up to a two-hour absolute lifetime.
6. **Disconnect semantics:** a stream disconnect ends the transport read/subscription, not the durable work. Accepted import chunks, import Operations, snapshot sessions, backup snapshots, Viraz Tasks and Nodecode turns remain governed by their durable owner state. An unaccepted partial chunk is discarded and retried with the same Idempotency-Key; explicit cancellation remains a separate API command.
7. **Resume:** event clients reconnect using the last successfully processed cursor, not merely the last event delivered by a transport library. PDF reads resume with the same strong ETag and byte Range/If-Range. Export artifacts and reference indexes use immutable SHA-256 ETags and single-range resume. Snapshot page reads repeat with the same immutable snapshot/page cursor.
8. **Quota errors:** before response admission, exhaustion returns HTTP 429 quota_exceeded, Retry-After and common RFC 9457 Problem Details; read-only subscriptions use retry_read, and side-effecting upload/session commands use wait_then_retry_same_key with the exact same key. Once response headers/body have started, a provider closes the stream rather than attempting to emit a different HTTP status or an error document inside a binary response.
9. **Discovery:** a streaming product advertises stream-limits-v1 and exposes authenticated read-only GET /.well-known/stream-limits.json, whose response is validated by the new schema and bound to the exact product/build/profile and monotonic runtime_generation. Runtime-effective limits may be lower than the hard ceilings, never higher.
10. **Proxying:** each intermediary applies its own bounded buffer and propagates downstream backpressure/abort to the upstream product. A proxy or browser client must not buffer a complete PDF, export archive, or unbounded event/token history.

The policy does not reopen event ordering/retention, PDF immutability, backup capture consistency, operation idempotency, task cancellation, or product ownership. Those remain governed by their existing ADRs.

## Alternatives considered

| Alternative | Decision | Reason |
|---|---|---|
| Unbounded queues and let the OS reclaim memory | Rejected | A slow local browser or disconnected peer could exhaust a product runtime or host process. |
| Drop any event when a consumer falls behind | Rejected | Durable events are required for replay and gap detection under ADR-0030. |
| Cancel the associated Operation/Task whenever a stream disconnects | Rejected | Transport liveness is not business cancellation; it would corrupt durable outcomes and retry semantics. |
| Keep every stream open indefinitely | Rejected | Stale clients and stalled sockets can hold buffers, runtime leases and content pins without bound. |
| Use a shared cross-product quota service | Rejected for v1 | It would couple independently owned runtimes and require a new global authority; per-owner profile accounting is sufficient. |
| Trust PID as a client quota identity | Rejected | ADR-0025 defines an OS-user trust principal, not a signed product-process identity. |
| Make all transfer APIs one-shot | Rejected | Large content and backup downloads need bounded streaming and resumption; uploads already use durable chunk sessions. |
| **Per-profile hard ceilings, bounded queues, backpressure and class-specific resume** | **Selected** | Limits resource use while preserving durable state, product ownership and independent runtimes. |

## Consequences

- All three products and IDIOS proxy hops must publish/obey the same hard ceilings; products may tighten effective limits.
- A slow consumer may observe a closed stream and must resume from durable state. This is expected behavior, not evidence that the underlying Task or Operation failed.
- Product descriptors use the existing capabilities array to advertise stream-limits-v1; the limits document is profile/build-bound and contains no private user data.
- Export artifact/reference-index downloads gain immutable Range/If-Range resume semantics. Shelf PDF transfer remains unchanged.
- The policy adds a bounded two-hour absolute lifetime for renewed snapshots while preserving the existing 30-minute default; renewal cannot change the captured view or watermark.
- CPD-013 is resolved as a specification decision only. Runtime implementation, benchmark, browser and slow-consumer conformance remain pending.

## Required follow-up

Update the canonical Operation and Event Semantics, Product Integration Contract, contract catalog/register, schemas index, status and changelog. Align Shelf and IDIOS main-branch integration specs. Keep Viraz documentation on a reviewable docs-only branch/PR if main is protected. No runtime implementation, source code, or implementation test is authorized by this ADR.

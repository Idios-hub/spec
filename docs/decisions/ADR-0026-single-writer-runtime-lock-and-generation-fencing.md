# ADR-0026: Single-writer runtime ownership and generation fencing

- **Status:** Accepted
- **Date:** 2026-12-29
- **Decision owners:** IDIOS system owner
- **Scope:** Writable local profiles for IDIOS, Shelf, and Viraz runtimes
- **Related:** ADR-0011, ADR-0015, ADR-0020, ADR-0025; CPD-002 in the [Contract Detail Register](../contracts/contract-detail-register.md)

## Context

A product profile may be opened by its standalone application and by IDIOS integration. Both must attach to one authoritative runtime; they must never independently write the same product profile. Client heartbeats describe attachment liveness, not ownership. A paused process can miss heartbeats while still holding resources and may later resume, so timeout-based lock stealing creates a split-brain risk.

The system also needs to reject stale sessions and requests after a legitimate runtime replacement, recover safely after process crashes, and prevent backup restoration from rolling runtime ownership state backward.

## Decision

**A kernel-managed exclusive OS lock held for the entire writable runtime lifetime is the sole authority for writable profile ownership. A monotonic runtime generation is the logical fencing epoch. Client leases are attachment-liveness metadata only.**

### 1. Supported storage boundary

1. Writable product profiles are supported only on tested local filesystems with validated locking and durability semantics.
2. Network shares, cloud-synchronized roots, removable media, and filesystems with unverified locking semantics are unsupported for writable runtime profiles in v1.
3. The profile runtime directory and lock/control files are private to the profile owner. The implementation must reject symlink/reparse-point substitution and verify the opened lock-file identity.
4. If the platform cannot establish or retain the required lock, writable startup fails closed. There is no PID-file, heartbeat-only, or TCP-based fallback.

### 2. Platform lock primitives

| Platform | Required primitive | Required behavior |
|---|---|---|
| Linux | `flock(LOCK_EX | LOCK_NB)` | Stable lock file; advisory lock; all cooperating profile writers must acquire it. |
| macOS | `flock(LOCK_EX | LOCK_NB)` | Stable lock file on a supported local filesystem; keep descriptor open for the full writable lifetime. |
| Windows | `LockFileEx(LOCKFILE_EXCLUSIVE_LOCK | LOCKFILE_FAIL_IMMEDIATELY)` | Exclusive one-byte range on a stable lock file; keep handle open for the full writable lifetime. |

The platform adapter exposes acquire, held, release, and contention/error outcomes. It must not expose lease-based takeover. The lock file is never deleted or recreated during normal release; replacing the file can cause processes to lock different file objects under the same pathname.

### 3. Acquisition and readiness

1. Resolve the canonical product profile and runtime-control directory; reject unsupported path types and symlink/reparse substitution.
2. Open or create the stable lock file with owner-only permissions and acquire the platform lock non-blockingly.
3. If acquisition fails, attach to the authenticated existing runtime where supported or report the profile as already owned/unavailable. Never start a second writer.
4. While holding the lock, validate the product store and runtime-control metadata.
5. Atomically and durably increment the profile's unsigned 64-bit runtime generation before publishing readiness.
6. Reconcile nonterminal durable operations/tasks and complete required migrations/integrity checks.
7. Publish the runtime as ready only after all checks succeed. Keep the same OS lock handle open until all writes have stopped, active work has drained or been reconciled, stores are closed, and the endpoint is withdrawn.

### 4. Generation and fencing

1. Store the generation as a monotonic unsigned 64-bit integer in a product-owned local runtime-control record, separate from user-data databases and excluded from product backup/restore payloads.
2. Persist it using an atomic, durable replacement procedure appropriate to the OS/filesystem (including file and containing-directory durability where supported). Never wrap or silently reset it.
3. Corrupt, missing-after-initialization, or untrustworthy generation metadata fails closed and requires an explicit recovery procedure; do not silently initialize a lower generation.
4. Bind every authenticated runtime session, grant, admitted operation, and mutating request to `product_id`, `profile_id`, and the active `runtime_generation`.
5. Every mutation checks that its session/operation generation equals the active generation at the point of admission and commit. A stale generation is rejected.
6. Durable asynchronous work records its admission generation. A replacement runtime reconciles nonterminal work before reporting readiness; it must not blindly repeat uncertain non-idempotent side effects.
7. Sessions and grants from a previous generation are invalid after replacement. Clients reconnect and obtain fresh sessions and owner grants.
8. The runtime that loses or no longer holds the OS lock must stop accepting requests and must not write. The generation is a logical fence; it complements rather than replaces the OS lock.

### 5. Client leases and idle shutdown

- Clients renew attachment leases every 10 seconds; a lease expires after 30 seconds without renewal.
- Lease expiry removes or expires that client attachment and its session-bound grants as defined by the grant contract. It does **not** release the OS lock or authorize another writer.
- After the last client releases its lease, the existing five-minute idle shutdown timer may begin. Active tasks, streams, or pending durable writes prevent shutdown.
- A paused or unresponsive process that still holds the OS lock remains the sole owner. The UI reports degraded/unresponsive state and offers explicit stop/restart or OS-level termination; it never starts a replacement writer based on a timeout.
- In-process lease deadlines use monotonic time. After host sleep/resume, clients revalidate runtime health and generation.

### 6. Recovery

| Scenario | Required behavior |
|---|---|
| Runtime crashes | OS releases the lock when the owning handle/process is gone. The next process acquires it, validates store/control metadata, increments generation, reconciles durable work, then becomes ready. |
| Runtime is paused but still holds lock | No takeover, regardless of heartbeat expiry. |
| Stale PID/heartbeat metadata remains | Ignore it for ownership; kernel lock state is authoritative. |
| Migration or restore is running | It holds the same exclusive profile lock; concurrent writable runtime/migration is rejected. |
| Lock or generation state is corrupt/unsupported | Fail closed and expose an explicit recovery path; never downgrade to a weaker ownership mechanism. |

## Alternatives considered

- **Heartbeat/lease as ownership:** rejected; a paused process can miss heartbeats while retaining its lock and later resume.
- **PID file or lock-file contents as ownership:** rejected; PIDs can be reused and metadata can outlive a process.
- **Timeout-based lock stealing:** rejected; risks two writers after pause, scheduler stalls, or host sleep.
- **One cross-platform lock syscall abstraction with hidden semantics:** rejected; platform differences must remain explicit and tested.
- **OS lock plus generation fencing:** selected; the kernel lock prevents cooperative duplicate owners, while the generation invalidates stale sessions and work after a legitimate replacement.

## Consequences and follow-up

- CPD-002 is resolved for the v1 architecture and protocol baseline.
- Product implementations must provide per-platform lock adapters and prove crash, pause/resume, contention, generation corruption, migration, restore, and stale-session behavior before claiming conformance.
- The lock is advisory on Linux/macOS; all cooperating first-party writers must use the protocol. ADR-0025 explicitly excludes malicious same-user processes with full account privileges from the IPC guarantee.
- The exact supported OS/filesystem/version matrix remains a conformance artifact; unsupported combinations fail closed.
- This decision does not authorize implementation work. The current authorized stage remains specification and architecture only.

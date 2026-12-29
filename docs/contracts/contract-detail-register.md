# Cross-Product Contract Detail Register

**Status:** OPEN — specification work  
**Scope:** Fine-grained contract details for IDIOS, Shelf, and Viraz  
**Owner:** IDIOS system specification; each product owns its own implementation contract  
**Last reviewed:** 2026-12-29  
**Tracking issue:** [spec #5 — Close P0 cross-product contract details before v1 wire freeze](https://github.com/Idios-hub/spec/issues/5)

## Purpose

The system-level product boundaries and transport direction are accepted. This register records details that are not yet sufficiently specified to freeze every wire contract or claim integration readiness.

This register does not authorize implementation. Rows may be resolved by an accepted ADR or explicit owner-approved contract; unresolved recommendations remain proposals, not accepted requirements.

## Priority meaning

- **P0 — contract blocker:** must be resolved before the affected protocol is frozen or the relevant integration is enabled.
- **P1 — release blocker:** may be designed after the first contract slice, but must be resolved before a production release relies on it.
- **P2 — follow-up:** can remain outside the first integration baseline if a safe limitation is documented.

## Open details

| ID | Priority | Area | Current gap | Owner(s) | Required resolution |
|---|---|---|---|---|---|
| CPD-001 | P0 | Local IPC peer identity | **RESOLVED — ADR-0025 accepted.** The interactive OS user is the local owner/trust principal; malicious same-user processes with full account privileges are outside the IPC guarantee. Other OS users, network peers and Nodecode/Cells remain in scope for independent controls. | IDIOS, Shelf, Viraz, spec | Enforce per-user endpoint/profile ACLs and authenticate the OS principal on every connection; document that this does not authenticate a signed product binary. Keep Nodecode/Cells behind their separate OS isolation boundary. |
| CPD-002 | P0 | Runtime single-writer / lease fencing | Heartbeat=10s, expiry=30s, idle shutdown=5m are specified, but the authority between the heartbeat lease and the OS process lock is not. Stale process, pause/resume, PID reuse, crash recovery, concurrent migration, and split-brain behavior need exact semantics. | IDIOS runtime supervisor, Shelf, Viraz | Define OS lock ownership, fencing/generation semantics, when a lease is valid, how stale owners are rejected, and how recovery works after process/host crash. |
| CPD-003 | P0 | Viraz workspace grant lifecycle | The host-capability API direction is clarified as IDIOS-host-owned, but the scope-creation request/response, grant revocation propagation, expiry, generation changes, and session teardown semantics do not yet have a dedicated schema. | IDIOS, Viraz, spec | Define grant schema and lifecycle; bind grants to authenticated peer, product/profile, Viraz session, exact resource/operation set, data-classification ceiling, expiry and policy generation. A grant is an access ceiling, not blanket approval for every operation. Define how owner selection is evidenced and how Viraz's independent policy/approval result is bound to the exact operation, canonical arguments and expiry (or explicitly define the trusted-peer assertion model). |
| CPD-004 | P0 | Host operation registry | A single generic host-capability envelope exists, but no canonical operation catalogue or per-operation request/result schemas are defined. The current envelope contains caller-supplied risk/classification/summary hints that must never be treated as authoritative. | IDIOS domains, Viraz, spec | Define operation ID namespace, schema version, resource selector, typed args/results, allowed caller, grant scope, classification, risk and approval policy, idempotency, cancellation, audit category, and deprecation lifecycle. IDIOS must compute effective risk/classification itself. |
| CPD-005 | P0 | Operation/task outcome model | Common API says queued/running/succeeded/failed/cancelled, but uncertain external effects and the distinction between an operation and a longer-running task are not fully represented. | All product API owners | Accept or revise the proposed model in operation-semantics.md, including cancel_requested and outcome_unknown, terminal semantics, partial effects, and reconciliation. |
| CPD-006 | P0 | Event replay and resynchronization | SSE retention is seven days and expired cursors return 410, but there is no snapshot-consistent resync API or resume boundary. Product event streams also need a clear distinction between durable events and transient output deltas. | IDIOS, Shelf, Viraz | Define event sequence/cursor generation, at-least-once duplicate handling, durable versus ephemeral event classes, snapshot watermark, resync endpoint, and race-free recovery from an expired cursor. |
| CPD-007 | P0 | Shelf document transfer | The contract says content is streamed but does not define HTTP Range behavior, PDF.js partial reads, resumable import/upload, content integrity on interrupted transfers, or import idempotency. | Shelf, IDIOS | Define range responses (206/416), ETag/content length/content range behavior, import streaming protocol, chunk/whole-object checksums, cancellation, resume/retry, and cleanup of incomplete imports. |
| CPD-008 | P1 | Deep-link resolution | shelf:// deep-link forms are named, but OS URI registration, IDIOS integrated URL fallback, unknown/deleted IDs, profile targeting, and browser behavior are not defined. | Shelf, IDIOS | Define one canonical object reference and deterministic resolution rules for standalone, integrated browser, installed desktop, and unsupported external browsers. |
| CPD-009 | P1 | Integrated UI asset contract | The IDIOS same-origin asset prefixes and version pinning are described, but product UI manifest shape, content hash/integrity, cache invalidation, route ownership, CSP, and asset rollback semantics are incomplete. | IDIOS, Shelf, Viraz | Define signed/hashed UI asset manifest and compatibility fields, immutable asset URL strategy, cache policy, CSP/origin rules, deep-link route handoff, and rollback behavior. |
| CPD-010 | P1 | Cross-product backup consistency | Product-owned immutable snapshots and a short barrier are specified, but snapshots are taken by independent owners. The contract does not state whether the backup represents one global instant or a bounded set of per-product instants, nor how references changing during the barrier are reported. | IDIOS, Shelf, Viraz | Define the consistency guarantee honestly (likely coordinated per-product point-in-time snapshots, not a distributed atomic transaction), record per-product snapshot times/IDs, and specify reference/tombstone reconciliation and partial status. |
| CPD-011 | P1 | Product profile lifecycle | Initial single default profile per OS user is specified, but profile creation, selection, deletion, rename, migration, multiple profiles, and how IDIOS maps them to standalone launches remain incomplete. | IDIOS, Shelf, Viraz | Define the supported profile cardinality for the first release and stable mapping/creation/deletion rules. Do not silently use one product's profile ID as another product's ID. |
| CPD-012 | P1 | Common HTTP/error and retry map | The baseline lists Problem Details, idempotency, and ETags, but endpoint-specific status codes, header requirements, key reuse behavior, and whether retries are safe are not fully enumerated. | All product API owners | Review and accept/revise operation-semantics.md; publish per-operation retryability and side-effect guarantees. |
| CPD-013 | P1 | Stream backpressure and quotas | Streaming is required, but per-profile stream limits, queue bounds, slow-consumer policy, maximum duration, and disconnection behavior are unspecified. | IDIOS, Shelf, Viraz | Set product-specific bounded limits and define whether slow readers pause, disconnect, or receive a retryable error. |
| CPD-014 | P1 | Product discovery integrity | Descriptor fields and compatibility checks exist, but how IDIOS knows the discovered executable/artifact is the installed approved product build is not fully described; same-user impersonation intersects this gap. | IDIOS supervisor, Shelf, Viraz | Define the trust source for product build identity, update-lock verification, descriptor binding to the launched process, and behavior on mismatch. |
| CPD-015 | P2 | Event-to-UI projection freshness | The contracts say IDIOS refreshes display snapshots but do not define allowed staleness, coalescing, offline UX, or reconciliation cadence. | IDIOS, Shelf | Define user-visible freshness states and when a display snapshot must be revalidated before action. |

## Existing decisions that must not be reopened accidentally

The gaps above do not reopen these accepted architecture choices:
- IDIOS remains a Go modular monolith and the integrated host/composition root.
- Shelf and Viraz remain independent products with separate persistence and lifecycles.
- Nodecode remains the upstream agent runtime consumed by Viraz, not by IDIOS.
- Product-to-product IPC uses HTTP/1.1 semantics over private OS IPC; no TCP fallback.
- Browser traffic reaches product integrations through the IDIOS same-origin host/proxy; browser code never receives private IPC handles.
- Shelf owns canonical Reader data and IDIOS uses stable public references.
- Viraz owns assistant data/policy; IDIOS independently authorizes access to IDIOS-owned workspace resources.
- Nodecode model-driven host automation remains blocked until per-OS isolation proof.
- Product-owned export/import is coordinated by IDIOS without cross-product database access.

## Review workflow

For each item:
1. Inspect the affected product's current specification and verified repository state.
2. Write the concrete alternatives and their trade-offs.
3. Identify which product owns the source of truth and enforcement.
4. Obtain owner approval for any new binding choice.
5. Update the canonical contract and relevant schemas.
6. Update the product-specific specification and contract catalog.
7. Record conformance evidence as future implementation work; do not claim it exists while only specified.

The current working mode is specification and architecture only.

## Technical references for CPD-001

These sources establish what the platform primitives expose and inform the accepted OS-user trust boundary:

- Linux [unix(7)](https://www.man7.org/linux/man-pages/man7/unix.7.html): SO_PEERCRED returns the connected peer process credentials in a ucred structure, including process/user/group identity at connection time.
- Windows [GetNamedPipeClientProcessId](https://learn.microsoft.com/en-us/windows/win32/api/winbase/nf-winbase-getnamedpipeclientprocessid): retrieves the client PID for a named-pipe instance. Microsoft's [Named Pipes overview](https://learn.microsoft.com/en-us/windows/win32/ipc/named-pipes) explains that any process may act as a named-pipe client/server subject to the pipe's security checks; PID alone is not proof of executable identity.
- macOS [getpeereid(3)](https://developer.apple.com/library/archive/documentation/System/Conceptual/ManPages_iPhoneOS/man3/getpeereid.3.html): returns effective UID/GID of a Unix-domain peer. Apple's [XPC peer PID API](https://developer.apple.com/documentation/xpc/xpc_connection_get_pid%28_%3A%29) exposes a PID for XPC connections and explicitly warns that PIDs can become stale/recycled; XPC is an alternative to evaluate, not a change to the currently selected Unix-domain-socket transport.

**Decision recorded in ADR-0025:** the required first-release IPC principal is the interactive OS user, not an independently verified product process or signed binary. Do not equate any single PID with a stable product identity. Stronger same-user process/build isolation remains a possible future hardening decision, not a v1 guarantee.


## Contract design analysis

The following notes narrow the decision space. They are recommendations for owner review, not accepted architecture decisions.

### CPD-001 — Accepted local IPC trust boundary

The selected socket/pipe ACLs establish a local OS-user boundary. The platform primitives differ:

| Platform | Selected IPC primitive | Peer information available from the referenced primitive | Limitation relevant to this decision |
|---|---|---|---|
| Linux | Unix domain socket | SO_PEERCRED returns a connected peer's PID, UID and GID credentials | PID identifies a process instance, not a durable signed product identity. UID alone groups all processes of the same user. |
| Windows | Named pipe | Pipe ACL and client-token impersonation support OS access checks; GetNamedPipeClientProcessId returns the client PID | A user-SID ACL allows processes running as that user. PID alone does not establish the executable's trusted identity. |
| macOS | Unix domain socket | getpeereid returns the peer's effective UID and GID | This primitive does not provide a product-binary identity. XPC has richer peer information/entitlement APIs, but replacing the selected UDS transport would be a separate decision. |

Alternatives considered:

- **A — OS-user trust boundary:** Processes running as the same interactive OS user are part of the owner's trust domain. The product IPC boundary protects against other OS users and accidental remote access, not malicious code already running as the owner. Under this model, UID/SID ACLs are the primary peer boundary; the system must state this limitation plainly.
- **B — product-process identity boundary:** Same-user processes that are not an approved IDIOS/Shelf/Viraz build must be rejected. This requires platform-specific process/build verification and race-resistant binding to the live IPC connection. PID checks alone are insufficient.
- **C — separate service identities:** Each product runtime or privileged broker runs under a distinct restricted OS identity/AppContainer/service entitlement. This creates a stronger OS boundary but increases installation, profile permissions, file ownership, update and support complexity.

**Accepted choice (ADR-0025):** select option A, the OS-user trust boundary. Processes running with the same interactive OS user's full privileges are within the owner's trust domain and are not distinguished as product binaries by the IPC layer. Other OS users and remote peers are rejected. Nodecode/Cells remain outside this trust boundary and must be denied product IPC, profile paths, credentials and host-control handles by their independent OS sandbox; the per-OS isolation gate remains mandatory.

### CPD-002 — Runtime lease and single-writer authority

The current 10-second heartbeat and 30-second lease expiry describe liveness, not sufficient split-brain prevention by themselves.

**Proposed recommendation:**
1. Hold an OS-enforced exclusive per-profile lock for the entire lifetime of the writable product runtime. The lock, not a heartbeat record or PID file, is the single-writer authority.
2. Keep the heartbeat lease as client attachment/liveness metadata and as the basis for the five-minute idle shutdown timer.
3. If heartbeats stop but the OS lock is still held, report the runtime as unresponsive/degraded; do not launch a second writer. Recovery requires verified termination/release of the lock or explicit owner action.
4. After acquiring the lock, increment a persisted profile-generation/fencing value. Bind new client sessions and write requests to that generation. Reject stale generations after a runtime replacement.
5. The same profile lock serializes schema migrations, restore activation, and any exclusive maintenance operation.
6. On process crash, the OS releases its held lock; the next runtime verifies the store, acquires the lock, increments generation, and only then advertises readiness.

The remaining decision is the exact platform mechanism and failure recovery UX. A lock file containing a PID is discovery metadata only; it is not the lock itself and must not be trusted as proof that a process is alive or dead.


### CPD-003 — Scope grant versus per-operation approval

Keep three concepts separate:

1. **Context/access grant:** created by IDIOS after owner selection. It limits which resources, data classifications and operation IDs Viraz may request in one session and until what expiry.
2. **Viraz policy decision:** Viraz evaluates the proposal against its own policy and its own user-approval requirements before it calls IDIOS.
3. **IDIOS authorization/approval:** IDIOS revalidates the scope and current workspace policy, recomputes risk/classification, and applies its own confirmation requirements before committing an IDIOS-owned effect.

The grant must never be treated as blanket approval for all operations in its scope.

Potential ways to represent the Viraz-side decision at the IDIOS boundary:

- **Trusted-peer assertion:** IDIOS treats an authenticated local peer as the Viraz host and accepts the fact that it called the API as evidence that Viraz policy passed. Under accepted CPD-001, IPC authenticates only the OS user, not the Viraz executable; therefore this is an explicit same-user trust assumption, not a machine-verifiable proof of Viraz policy. It must not be presented as cryptographic authorization or as protection from same-user compromise.
- **Signed per-operation decision assertion:** Viraz attaches a short-lived signed statement bound to the exact operation ID, canonical-arguments digest, target resource/version, session, task, grant, policy version and expiry. IDIOS verifies the assertion against a pinned Viraz trust key and still performs its own authorization. The key must be held by the trusted Viraz host, never by Nodecode/Cells; key provisioning, rotation, revocation and release pinning become additional requirements.
- **Two-phase preview/commit:** IDIOS canonicalizes the operation and returns an immutable preview/hash. Viraz evaluates/approves that exact preview; IDIOS then obtains any required owner confirmation and commits only if the hash, grant and resource version remain unchanged. This improves binding and user transparency but adds round trips and a durable preview lifecycle.

**Proposed recommendation:** Use a typed, short-lived decision assertion bound to the exact operation, canonical-arguments digest, target resource/version, session, task, grant, policy version and expiry; IDIOS independently authorizes and applies its own confirmation requirements. A two-phase preview/commit is an alternative where owner-visible confirmation of a canonicalized effect is required. Do not treat OS-user IPC authentication alone as proof that Viraz policy passed. The exact model remains open and requires owner approval.

### CPD-006 — Race-free event resynchronization

A practical proposal is a product-owned snapshot with a durable event watermark:

1. The consumer requests a snapshot for a declared set of resource collections/filters.
2. The owner creates a consistent snapshot and returns snapshot_id, profile_id, snapshot schema/version, generated_at, and event_cursor_watermark.
3. The consumer pages through that immutable snapshot using an opaque snapshot cursor. Pages do not drift as live writes occur.
4. After the snapshot is complete, the consumer opens the event stream with Last-Event-ID set to the returned watermark. The owner replays all retained durable events after that watermark.
5. The consumer refreshes each affected canonical resource through owner query APIs and deduplicates events by cursor.
6. If the watermark has expired before replay completes, the owner returns event_cursor_expired and the consumer restarts from a new snapshot.

Durable state-change events and transient stream deltas remain separate. Transient deltas are not in the snapshot or replay log and cannot determine final task/operation state.

This proposal avoids a race between “read all records” and “start listening for events.” The exact snapshot endpoint shape and collection inventory remain product-specific.

### CPD-007 — PDF content transfer

Proposed content-read behavior:
- Document metadata exposes strong ETag, content length, media type and a stable content version.
- Content reads support HTTP Range requests for byte ranges, including 206 Partial Content and 416 Range Not Satisfiable.
- Responses include Content-Range, Accept-Ranges, ETag and Content-Length as appropriate.
- A range read is authorized against the current Shelf document/profile grant; it never exposes a storage path.
- Interrupted reads can be resumed from the last verified byte range while the ETag/version remains unchanged. If the document version changes, the client restarts against the new version rather than combining bytes from different versions.
- The server applies bounded concurrent range streams and cancellation/backpressure rules.

Proposed import behavior:
- Import is streamed, not placed as a multi-megabyte base64 field in JSON.
- The owner creates an import/upload session with a durable ID, declared size/media type and optional expected checksum.
- The client streams bytes or bounded chunks; the server computes the authoritative checksum and rejects size/type/integrity mismatch.
- An import becomes a canonical Shelf document only after all bytes are verified and the content plus metadata commit succeeds.
- An interrupted/uncommitted upload is not visible as a complete document and is cleaned up by an explicit abort or bounded expiry policy.
- Retrying the same import intent reuses its idempotency key and upload identity; it must not create duplicate canonical documents.

The exact single-stream versus resumable-chunk protocol, limits, and cleanup TTL remain open for Shelf to propose and the owner to approve.


## CPD-001 decision and CPD-002 detailed runtime ownership proposal

**Status:** CPD-001 ACCEPTED by ADR-0025; CPD-002 remains PROPOSED FOR OWNER REVIEW.  
**Scope:** Local product-to-product IPC and one writable runtime per product profile.  
**Non-goal:** The accepted IPC model does not claim that a same-user process can be cryptographically identified as an approved product binary.

### A. Accepted threat model and trust boundary (CPD-001)

#### A.1 Protected assets

- Each product's private database, content store, encryption keys and profile configuration.
- IDIOS host-capability operations and the owner grants that authorize access to IDIOS-owned workspace resources.
- Shelf document bytes and Reader annotations/progress.
- Viraz assistant conversations, provider credentials, policy state and approval records.
- Runtime control endpoints, profile locks, event streams and update/restore operations.

#### A.2 Adversaries and guarantees

| Actor | In scope? | Required guarantee |
|---|---|---|
| Remote network client, including LAN peer | Yes | Cannot reach product IPC. Only the IDIOS LAN-facing host may accept explicitly enabled device access. |
| Different local OS user | Yes | Cannot connect to, inspect, replace or lock another user's product runtime/profile. |
| Accidental duplicate launcher, stale client, crashed runtime | Yes | Cannot create a second writer or bypass generation fencing. |
| Malformed or compromised Nodecode/Cells worker | Yes | Cannot access product IPC, product stores, credentials, owner profile or unrestricted host resources; remains behind the separate Viraz OS-isolation gate. |
| Arbitrary malicious process already running as the same interactive OS user | **Out of scope for the IPC guarantee** | Same-user arbitrary code is within the owner's OS trust domain. The product IPC layer does not claim to defend the owner against malware that already has the owner's OS privileges. |
| Modified/unsigned product binary launched by the owner | Partially | Managed launch and update paths verify pinned product artifacts; a same-user process able to bypass those paths is not cryptographically excluded by the baseline IPC transport alone. |

This boundary must be stated in security documentation and user-facing deployment assumptions. Do not describe a UID, SID, PID, socket pathname, pipe name, or descriptor JSON as proof of product-binary identity.

#### A.3 Accepted decision

**Accepted decision — OS-user trust boundary for first release (ADR-0025).**

1. Treat the interactive OS user as the local owner/trust principal for IDIOS, Shelf and Viraz host processes.
2. Enforce per-user profile directories and IPC endpoint ACLs. Linux/macOS socket directories and profile directories are private to the user; Windows pipe DACLs are restricted to the intended user SID and required system principals.
3. Authenticate the connecting OS principal on every accepted IPC connection and compare it with the profile owner. Reject a different user, unavailable/ambiguous peer identity, or a connection whose endpoint does not belong to the expected local profile.
4. Do not claim that same-user peer processes are distinguished as IDIOS/Shelf/Viraz binaries by this check.
5. Keep product identity and compatibility as a separate launch/discovery check: the supervisor launches a known installed artifact, retains the OS process handle/child relationship, validates the product descriptor and build identity, and enables integration only after compatibility checks. A descriptor supplied by an arbitrary peer is not self-authenticating.
6. Keep Nodecode/Cells outside this trust boundary: the worker's sandbox must explicitly deny access to product IPC endpoints, product profile paths, credentials and host-control handles. This requirement remains subject to per-OS isolation proof; no real interactive Nodecode session is allowed before that proof.
7. Do not introduce a reusable bearer token as a substitute for OS peer authentication. Any future bootstrap secret must be one-time, short-lived, bound to a specific launch/connection and unavailable to Nodecode/Cells; its threat model must be separately reviewed.

**Alternative B — product-process identity boundary.** Require the IPC server to verify the connecting executable/build, not merely its OS user. This is stronger against same-user process impersonation but requires platform-specific, race-resistant process inspection and a robust answer for independently launched standalone clients, upgrades, code signing, helper processes and PID reuse. PID alone is insufficient. Keep this as a possible future hardening option; it is not part of the v1 security guarantee.

**Alternative C — distinct OS service identities.** Run each product under a dedicated restricted OS identity/service account. This offers a clearer OS-enforced separation but materially increases installation, profile ownership, file ACL, upgrade, backup and support complexity. It is not selected by this proposal.

#### A.4 Platform enforcement notes

- **Linux:** Unix-domain socket in a per-user private runtime directory; verify peer credentials using SO_PEERCRED on the accepted socket. Do not infer executable identity from PID/UID/GID. Avoid placing the socket in a shared temporary directory.
- **macOS:** Unix-domain socket in a per-user private runtime directory; verify peer effective UID/GID with getpeereid where available. Do not infer executable identity from UID/GID alone. XPC is a possible future alternative requiring a separate transport decision, not an implicit change to the selected UDS contract.
- **Windows:** named pipe with a restrictive DACL for the profile owner and required system principals; obtain and validate the client token/SID, and use client PID only for correlation/diagnostics or a separately specified executable-verification design. Do not treat the pipe name or PID as binary identity.
- All platforms: no TCP fallback; no IPC endpoint on LAN; reject remote/network filesystem profile roots unless a future contract explicitly supports their locking and security semantics.

#### A.5 Consequences and limitations

This accepted baseline protects against other OS users, remote peers and accidental cross-profile access. It does **not** claim to isolate IDIOS/Shelf/Viraz from malicious code already running with the same user's full OS privileges. The Nodecode/Cells isolation boundary is stricter and independent: those workers must not inherit the owner's general access merely because the product host runs as that user.

### B. Proposed single-writer authority and fencing (CPD-002)

#### B.1 Separate ownership from liveness

The existing values have distinct meanings and must not be conflated:

- **OS-held profile lock:** the sole authority that permits a process to open a product profile for writable service, run a migration, or activate a restore.
- **Runtime generation:** a monotonically increasing fencing value identifying one successful ownership epoch for that profile.
- **Client lease:** a renewable attachment/liveness record for one client connection. Existing baseline: heartbeat every 10 seconds, expires after 30 seconds.
- **Idle timer:** starts only when no clients and no protected in-flight work remain. Existing baseline: five minutes before optional graceful exit.

A missing heartbeat never grants another process ownership. Lease expiry is not a lock-stealing mechanism.

#### B.2 Proposed acquisition protocol

1. Resolve the canonical local profile directory and reject symlinks/reparse-point substitutions or paths outside the approved profile root.
2. Open/create a stable lock file inside the profile's private runtime metadata directory using restrictive permissions. Never delete or replace this file as a way to release ownership.
3. Acquire a non-blocking exclusive OS lock on a fixed byte range/lock object. If unavailable, do not open the database for writes; report the existing runtime as starting, ready, degraded or unresponsive based on authenticated discovery/health.
4. After acquiring the lock, open the product store and perform required integrity/recovery checks.
5. In a durable transaction, increment the profile generation and persist the new owner epoch before accepting write traffic. Generation overflow is a fatal integrity condition, not a wraparound.
6. Bind all runtime client sessions, grants, operation admissions and write transactions to that generation.
7. Publish the ready descriptor only after lock acquisition, generation commit, migration checks and IPC endpoint ownership are complete.
8. Keep the OS lock handle open for the entire writable runtime lifetime. Release it only after stopping admission, draining/settling operations, closing the store and removing the owned endpoint.

A PID file, heartbeat timestamp or lock-file contents are diagnostic metadata only. They are never ownership authority.

#### B.3 Fencing rules

- Every authenticated client session is bound to product_id, profile_id and runtime_generation.
- Every mutation admitted through the runtime checks that its session generation equals the active generation.
- Every asynchronous task/operation stores its admission generation. A task may continue only inside the same owning runtime epoch or through a product-defined durable recovery procedure; a replacement runtime must reconcile it before claiming completion.
- A grant/session from an earlier generation is invalid after runtime replacement. The client must establish a new session and re-obtain owner grants; grants are not silently carried across a restart.
- A stale process that loses or no longer holds the OS lock must stop accepting requests and must not write. The system must never rely on a heartbeat timeout to revoke a still-held OS lock.
- The generation is a logical fence inside the product store. The OS lock prevents cooperative duplicate owners; the generation prevents stale sessions/requests from being accepted after a legitimate ownership transition. Neither mechanism alone replaces the other.

#### B.4 Crash, pause and recovery behavior

| Scenario | Required behavior |
|---|---|
| Launcher starts while lock is held | Attach to the authenticated existing runtime or report unavailable; never start a second writer. |
| Runtime crashes | OS releases its lock when the owning handle/process is gone. The next process acquires the lock, checks store integrity, increments generation, reconciles nonterminal operations and only then becomes ready. |
| Runtime is paused/suspended but still holds lock | Report degraded/unresponsive. Do not start a replacement writer, even after the 30-second client lease expires. |
| Heartbeat expires but runtime lock remains held | Expire that client attachment/grant as specified; do not infer runtime death or release ownership. |
| Host sleeps and resumes | Use monotonic time for in-process lease deadlines. On resume, clients revalidate health/generation and reconnect as needed. Do not compare persisted wall-clock timestamps to decide whether an OS lock is stale. |
| Process exits but lock metadata remains | Metadata is stale and ignored. The OS lock state determines whether ownership can be acquired. |
| Migration or restore is running | It holds the same exclusive profile lock; no second runtime or concurrent migration may proceed. |
| Lock cannot be acquired or lock semantics are unsupported | Fail closed for writable startup; explain the conflict. Do not silently downgrade to a PID file or heartbeat-only lock. |

#### B.5 Platform lock candidates

The contract should require an OS-enforced exclusive lock held by an open kernel-managed handle, not prescribe a single cross-platform syscall abstraction that hides semantic differences.

- **Linux:** use local-filesystem `flock(LOCK_EX | LOCK_NB)` on a stable lock file. It is advisory, so every product component that can open the profile for writes must cooperate. Do not rely on it for NFS/network filesystems; those are outside the proposed supported profile-store topology.
- **macOS:** use `flock(LOCK_EX | LOCK_NB)` on a stable lock file on a supported local profile filesystem. Apple documents `flock` as an advisory lock on an open file; keep the descriptor alive for the runtime lifetime, mark it close-on-exec, and do not rely on PID/heartbeat metadata. Confirm the supported filesystem matrix in platform conformance work.
- **Windows:** use `LockFileEx(LOCKFILE_EXCLUSIVE_LOCK | LOCKFILE_FAIL_IMMEDIATELY)` on a fixed one-byte range of a stable lock file. Keep the handle alive for the runtime lifetime and explicitly unlock/close it during graceful shutdown; treat process-termination lock release as OS recovery, not an instantaneous timing guarantee.
- The platform adapter must expose only acquire, held, release and contention outcomes; it must not expose PID-file takeover or lease-based lock stealing.

#### B.6 Lock-file and storage constraints

- The lock file is stable and is not deleted during normal release; deleting/recreating it can allow different processes to lock different file objects under the same pathname.
- The profile runtime directory is private to the profile owner. Validate file identity after opening and avoid following symlinks/reparse points.
- The profile database and lock file must reside on a supported local filesystem with tested locking and durability semantics. Cloud-sync folders, network shares, removable media and filesystems with unverified locking semantics are not supported for writable multi-process runtime in the first release.
- The lock file is only the kernel lock target; do not rely on mutable lock-file contents for generation authority. Store the monotonic 64-bit runtime generation in a separate product-owned local runtime-control metadata record, protected by the same OS lock. Atomically and durably increment it before readiness; never wrap or silently reset it. Keep this control record outside product backup/restore payloads so restoring user data cannot roll the fencing value backward. PID, process start identity, build ID and timestamps remain diagnostic only.
- If the lock holder becomes unresponsive, recovery is an explicit user-visible stop/restart or OS process termination path. Never forcibly delete a lock file or start a second writer based on a timeout.

#### B.7 Open owner choices before freezing

1. Confirm that writable product profiles are supported only on tested local filesystems, not network/cloud-sync/removable locations.
2. Confirm the platform primitives: `flock(LOCK_EX | LOCK_NB)` on Linux and macOS; `LockFileEx` exclusive non-blocking byte-range lock on Windows.
3. Confirm the runtime generation is a monotonic 64-bit value in product-owned local runtime-control metadata outside backup/restore payloads, atomically and durably incremented under the same OS lock.
4. Confirm fail-closed behavior on unsupported filesystems, corrupt generation metadata, lock contention, and unresponsive lock holders.

### C. References

- Linux flock(2): https://man7.org/linux/man-pages/man2/flock.2.html — exclusive locks are advisory; lock lifetime is tied to open file descriptions/descriptor closure. This is why every profile writer must cooperate and the lock handle must remain open.
- Windows LockFileEx: https://learn.microsoft.com/en-us/windows/win32/api/FileAPI/nf-fileapi-lockfileex — supports exclusive byte-range locks; the OS releases locks on process termination/handle closure, but release timing after process termination can depend on system resources.
- Linux SO_PEERCRED: https://man7.org/linux/man-pages/man7/unix.7.html — peer credentials identify the connected process credentials, not a signed product build.
- Windows GetNamedPipeClientProcessId: https://learn.microsoft.com/en-us/windows/win32/api/winbase/nf-winbase-getnamedpipeclientprocessid — returns a client PID, which is not a durable executable identity.
- macOS getpeereid(3): https://developer.apple.com/library/archive/documentation/System/Conceptual/ManPages_iPhoneOS/man3/getpeereid.3.html — returns effective UID/GID for a local peer, not product-binary identity.
- macOS flock(2): https://developer.apple.com/library/archive/documentation/System/Conceptual/ManPages_iPhoneOS/man2/flock.2.html — documents advisory locks associated with an open file.
- Windows LockFileEx: https://learn.microsoft.com/en-us/windows/win32/api/fileapi/nf-fileapi-lockfileex — exclusive byte-range lock and immediate-failure option.

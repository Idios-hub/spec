# Cross-Product Contract Detail Register

**Status:** OPEN — specification work  
**Scope:** Fine-grained contract details for IDIOS, Shelf, and Viraz  
**Owner:** IDIOS system specification; each product owns its own implementation contract  
**Last reviewed:** 2026-12-29  
**Tracking issue:** [spec #5 — Close P0 cross-product contract details before v1 wire freeze](https://github.com/Idios-hub/spec/issues/5)

## Purpose

The system-level product boundaries and transport direction are accepted. This register records details that are not yet sufficiently specified to freeze every wire contract or claim integration readiness.

This is not a new architecture decision and does not authorize implementation. Each row remains open until its scope, owner, decision, and verification criteria are explicit. Recommendations are proposals, not accepted requirements.

## Priority meaning

- **P0 — contract blocker:** must be resolved before the affected protocol is frozen or the relevant integration is enabled.
- **P1 — release blocker:** may be designed after the first contract slice, but must be resolved before a production release relies on it.
- **P2 — follow-up:** can remain outside the first integration baseline if a safe limitation is documented.

## Open details

| ID | Priority | Area | Current gap | Owner(s) | Required resolution |
|---|---|---|---|---|---|
| CPD-001 | P0 | Local IPC peer identity | Unix UID/socket permissions and Windows user-SID ACLs prove OS-user identity, not necessarily that the connecting process is the intended product binary. The threat model does not yet say whether an arbitrary process running as the same OS user is in scope. | IDIOS, Shelf, Viraz, spec | Explicitly define the local attacker model and whether same-user processes must be distinguished. If they must, select and prove a process/bootstrap identity mechanism per OS; do not pretend UID/SID alone authenticates a product binary. |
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

These sources establish what the platform primitives expose; they do not select a final authentication design:

- Linux [unix(7)](https://www.man7.org/linux/man-pages/man7/unix.7.html): SO_PEERCRED returns the connected peer process credentials in a ucred structure, including process/user/group identity at connection time.
- Windows [GetNamedPipeClientProcessId](https://learn.microsoft.com/en-us/windows/win32/api/winbase/nf-winbase-getnamedpipeclientprocessid): retrieves the client PID for a named-pipe instance. Microsoft's [Named Pipes overview](https://learn.microsoft.com/en-us/windows/win32/ipc/named-pipes) explains that any process may act as a named-pipe client/server subject to the pipe's security checks; PID alone is not proof of executable identity.
- macOS [getpeereid(3)](https://developer.apple.com/library/archive/documentation/System/Conceptual/ManPages_iPhoneOS/man3/getpeereid.3.html): returns effective UID/GID of a Unix-domain peer. Apple's [XPC peer PID API](https://developer.apple.com/documentation/xpc/xpc_connection_get_pid%28_%3A%29) exposes a PID for XPC connections and explicitly warns that PIDs can become stale/recycled; XPC is an alternative to evaluate, not a change to the currently selected Unix-domain-socket transport.

The open design question is therefore not whether the OS can authenticate a same-user peer; it is what level of identity the system needs: OS user, process instance, installed/signed product build, or an isolated service identity. Do not equate any single PID with a stable product identity.


## Initial design analysis (non-binding)

The following notes narrow the decision space. They are recommendations for owner review, not accepted architecture decisions.

### CPD-001 — What does “authenticated local product peer” mean?

The selected socket/pipe ACLs establish a local OS-user boundary. The platform primitives differ:

| Platform | Selected IPC primitive | Peer information available from the referenced primitive | Limitation relevant to this decision |
|---|---|---|---|
| Linux | Unix domain socket | SO_PEERCRED returns a connected peer's PID, UID and GID credentials | PID identifies a process instance, not a durable signed product identity. UID alone groups all processes of the same user. |
| Windows | Named pipe | Pipe ACL and client-token impersonation support OS access checks; GetNamedPipeClientProcessId returns the client PID | A user-SID ACL allows processes running as that user. PID alone does not establish the executable's trusted identity. |
| macOS | Unix domain socket | getpeereid returns the peer's effective UID and GID | This primitive does not provide a product-binary identity. XPC has richer peer information/entitlement APIs, but replacing the selected UDS transport would be a separate decision. |

Possible threat-model choices:

- **A — OS-user trust boundary:** Processes running as the same interactive OS user are part of the owner's trust domain. The product IPC boundary protects against other OS users and accidental remote access, not malicious code already running as the owner. Under this model, UID/SID ACLs are the primary peer boundary; the system must state this limitation plainly.
- **B — product-process identity boundary:** Same-user processes that are not an approved IDIOS/Shelf/Viraz build must be rejected. This requires platform-specific process/build verification and race-resistant binding to the live IPC connection. PID checks alone are insufficient.
- **C — separate service identities:** Each product runtime or privileged broker runs under a distinct restricted OS identity/AppContainer/service entitlement. This creates a stronger OS boundary but increases installation, profile permissions, file ownership, update and support complexity.

**Proposed recommendation:** First define whether same-user arbitrary processes are in scope. Do not promise protection from same-user malware merely by checking UID/SID or PID. Regardless of the selected choice, Nodecode/Cells must run with a restricted OS identity/token/profile that cannot access the product IPC endpoints or owner data; their isolation gate is separate from authentication among trusted first-party product hosts.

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

- **Trusted-process assertion:** IDIOS accepts that only the trusted Viraz host process can call the API and treats a received request as proof that Viraz policy passed. This is low-friction but depends on CPD-001's process identity/trust model and may be insufficient if the authenticated peer is only identified as the current OS user.
- **Signed per-operation decision assertion:** Viraz attaches a short-lived signed statement bound to the exact operation ID, canonical-arguments digest, target resource/version, session, task, grant, policy version and expiry. IDIOS verifies the assertion against a pinned Viraz trust key and still performs its own authorization. The key must be held by the trusted Viraz host, never by Nodecode/Cells; key provisioning, rotation, revocation and release pinning become additional requirements.
- **Two-phase preview/commit:** IDIOS canonicalizes the operation and returns an immutable preview/hash. Viraz evaluates/approves that exact preview; IDIOS then obtains any required owner confirmation and commits only if the hash, grant and resource version remain unchanged. This improves binding and user transparency but adds round trips and a durable preview lifecycle.

**Proposed recommendation:** Prefer a typed, short-lived decision assertion or a two-phase preview for operations with side effects. Keep low-risk read-only operations eligible for a simpler trusted-host path only if CPD-001 explicitly accepts that trust model. The exact model is open and requires owner approval.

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

# ADR-0031: Shelf document transfer, resumable import, and byte-range reads

- **Status:** Accepted
- **Date:** 2026-12-30
- **Decision owners:** IDIOS system specification; Shelf owns provider behavior
- **Related:** ADR-0016, ADR-0020, ADR-0025, ADR-0026, ADR-0029, ADR-0030; CPD-007
- **Contract:** `idios.product-integration` 1.0.0

## Context

Shelf owns canonical Reader documents and managed PDF bytes. IDIOS may display and open those documents but must not read Shelf's private database or content directory, create a competing copy, or treat a path, URL, checksum, or browser file handle as document identity.

The integration baseline already requires binary streaming. It did not define partial PDF reads, interrupted imports, per-chunk integrity, completion semantics, duplicate prevention, or the cleanup/recovery behavior of incomplete uploads. These omissions make a cross-product transfer contract unsafe to freeze.

## Decision

Adopt two separate owner-controlled transfer protocols:

1. **Read:** immutable Shelf document bytes are served as a byte-addressable HTTP representation. Shelf supports single byte ranges, strong ETags, conditional requests, and bounded streaming. The integrated IDIOS UI reaches this through the IDIOS same-origin proxy; the browser never receives a product IPC endpoint.
2. **Import:** Shelf creates a durable import session, receives fixed-size independently verified chunks, and publishes a canonical document only after complete-file verification and an atomic/recoverable owner-side commit.

The protocol is normative for Shelf v1 and applies to standalone and IDIOS-integrated use.

## 1. Ownership and object identity

- Shelf is the sole owner of the import session, staging area, canonical document record, managed PDF bytes, checksum, size, media type, availability, migrations, export, and deletion lifecycle.
- IDIOS and other consumers never write Shelf's database or content store. They use the Shelf API and store only a stable Shelf cross-product reference and explicitly non-authoritative display metadata.
- Every committed import receives a new immutable UUIDv7 `document_id`. Paths and upload session IDs are not document IDs.
- The bytes of a committed document are immutable. A content replacement is a new document with a new ID; metadata-only edits do not change the PDF ETag. This prevents a reader from accidentally combining byte ranges from different contents and avoids silently retargeting existing bookmarks/annotations.
- Each import intent creates its own document record by default. Equal SHA-256 values do not automatically merge records. Shelf may deduplicate physical blob storage internally, but distinct records retain distinct identities and lifecycle.
- External locators remain external references. The import protocol is used only when the owner explicitly imports/copies bytes into Shelf-managed content.

## 2. Read protocol — HTTP Range and PDF.js

### 2.1 Resource routes

| Method | Path | Semantics |
|---|---|---|
| GET | `/v1/documents/{document_id}/content` | Stream the full PDF or one requested byte range |
| HEAD | `/v1/documents/{document_id}/content` | Return the full-representation metadata without a body |

The route resolves an immutable managed representation owned by Shelf. Authorization is checked on every request against the current peer/session and the target Shelf profile/document. Possession of a document reference, ETag, or URL is not authorization.

### 2.2 Representation headers

A successful full response (200) and a successful partial response (206) MUST include:

- `Content-Type: application/pdf`
- a strong `ETag` whose opaque value is derived from the exact committed bytes; v1 format: `"sha256-<64-lowercase-hex-digits>"`
- `Accept-Ranges: bytes`
- `Content-Length` for the actual response body
- `Cache-Control: private, no-store`

The ETag is identical for every range of the same document. For a full response, Content-Length is the full object size. For a 206 response, it is the selected range length. When provided, `Content-Disposition` is `inline` with a safely encoded display filename; the filename is display metadata only and never a path.

### 2.3 Range behavior

- v1 supports one `bytes` range per request. Byte positions are zero-based and inclusive.
- A satisfiable single range returns **206 Partial Content**, with `Content-Range: bytes <start>-<end>/<total>`, the exact selected Content-Length, and the same strong ETag as the full representation.
- A syntactically valid but unsatisfiable single range returns **416 Range Not Satisfiable** and `Content-Range: bytes */<total>`. It must not return bytes from a different range or document.
- Malformed Range headers and multi-range requests are ignored and served as a normal 200 full response. The server does not concatenate multipart ranges in v1.
- An absent Range header returns 200 with the full representation.
- Range arithmetic and object lengths use 64-bit-safe values; overflow, negative offsets, and integer truncation are rejected rather than wrapped.
- A range response is always tied to one immutable ETag. A consumer that loses its partial-read state may resume only with that same ETag. If the ETag differs, it discards all previously received bytes and starts from the new representation; it MUST NOT combine ranges across ETags.

### 2.4 Conditional requests and HEAD

- `If-Match` is honored; a non-matching precondition returns 412 before any content is sent.
- `If-None-Match` is honored for cache validation; a match returns 304 with no body.
- `If-Range` is honored for range continuity. A matching strong ETag permits 206; a mismatch (including an unsupported date validator) causes the Range header to be ignored and the full representation to be returned as 200.
- HEAD returns the same full-representation metadata as GET without Range and no body. Range on HEAD is ignored.
- No Last-Modified guarantee is required for v1; the strong ETag is the authoritative representation validator.

These semantics are compatible with PDF.js-style partial loading: clients can request metadata and byte windows without transferring the full PDF first.

### 2.5 Streaming, proxying, and cancellation

- Shelf streams from its content store with bounded buffers and backpressure. It MUST NOT read the complete PDF into RAM to satisfy GET, HEAD, or a Range request.
- The integrated UI uses an IDIOS same-origin proxy route. The proxy forwards the authorized request and streams the exact bytes/status/range/validator headers without buffering the complete document, recompressing, or transforming the PDF representation.
- Browser code never receives the private Shelf IPC endpoint, socket, pipe, handle, or a raw content-store path.
- Standalone Shelf uses its own local UI/API boundary; product-to-product communication remains private OS IPC.
- A read stream is connection-scoped. Client disconnect, explicit cancellation, session expiry, or revocation terminates the in-flight stream; the provider stops producing further bytes after its bounded output buffer is drained. A new range request requires fresh authorization.
- Concurrency and queue limits follow CPD-013 and the common backpressure contract. CPD-007 does not silently define system-wide stream quotas.

## 3. Import protocol — durable resumable upload sessions

### 3.1 Capability and limits

Shelf's `GET /v1/library` response MUST include a `document_transfer` capability object with:
- `chunk_size_bytes`: exactly 4,194,304 bytes in v1;
- `max_import_bytes`: the effective positive per-profile maximum accepted document size;
- `max_parallel_chunks_per_import`: 4;
- `session_idle_ttl_seconds`: 86,400 (24 hours);
- `session_max_ttl_seconds`: 259,200 (72 hours);
- `range_supported`: true and `single_range_only`: true.

The provider's maximum size is policy/configuration, not a universal constant. Clients MUST check it before offering an import and still handle 413 because policy can change. One import session fixes its negotiated chunk size and limits at creation.

### 3.2 Create a session

`POST /v1/documents/imports` creates a durable, profile-bound import session. It requires the common `Idempotency-Key` header and a JSON request conforming to `shelf-document-import-request.schema.json`.

The request declares:
- a safe `display_name` (not a path);
- `expected_size_bytes`;
- `media_type = application/pdf`;
- optional `expected_sha256` supplied by the source/client.

Shelf rejects zero-length files, files above `max_import_bytes`, unsupported media types, invalid metadata, and requests outside the authorized import scope before allocating staging storage. The returned session uses `shelf-document-import-session.schema.json` and includes its UUIDv7 `import_id`, computed chunk count, fixed chunk size, received ranges, state and expiry.

Same Idempotency-Key plus the same canonical request fingerprint returns the same session, its existing durable Operation ID, and current state. Reuse with different parameters returns 409. The import session is one owner-scoped durable Operation (`shelf.document.import`) from creation through terminal state; its initial state is running with effect_status=none. A key remains reserved while its session is active and for at least 24 hours after the session becomes terminal. The import ID is not a bearer token; every request must authenticate the current OS peer/session and pass current Shelf authorization.

### 3.3 Upload chunks

`PUT /v1/documents/imports/{import_id}/chunks/{index}` sends one binary chunk:

- `Content-Type: application/octet-stream`
- `Content-Length`: exact expected chunk length
- `Content-Range: bytes <start>-<end>/<expected_size_bytes>`
- `X-Chunk-SHA256`: exactly 64 lowercase hexadecimal characters
- no content encoding other than identity.

Chunk indexes are zero-based. The first byte is `index × chunk_size_bytes`; each non-final chunk is exactly 4,194,304 bytes and the final chunk contains the remaining bytes. The index, Content-Range, Content-Length, declared total, and actual received byte count must agree exactly. Up to four chunks for one import may be in flight concurrently.

Shelf streams each request to a private per-import staging object, computes SHA-256 while receiving, and marks the chunk received only after length and checksum verification plus durable staging. A failed/interrupted chunk is not acknowledged as received. The server MUST NOT buffer the full import or require multipart/base64 JSON. The tuple (import_id, chunk index, byte length, digest) is the chunk's idempotency identity; chunk writes update the one import Operation's durable progress and do not create one Operation per chunk.

- A new valid chunk returns 204.
- Repeating a previously accepted chunk with the same index, length and digest is idempotent and returns 204.
- Reusing an accepted index with different bytes returns 409 `import_chunk_conflict`; an accepted chunk is never silently overwritten.
- A chunk digest mismatch returns 422 `chunk_checksum_mismatch`; the chunk remains missing and may be retried.
- Invalid index/range/length returns 416 `import_chunk_range_invalid`.
- Exceeding the negotiated parallel limit returns 429 or the provider's documented retryable resource-limit Problem Details response.
- A disconnect before the complete body and durable receipt discards that in-progress chunk. The client queries session status and retries only missing chunks.

### 3.4 Resume and status

`GET /v1/documents/imports/{import_id}` returns authoritative state, expiry, chunk count and compressed `received_ranges` (inclusive first/last chunk indexes). The client may resume by uploading only missing chunks. It must not infer receipt from a client-side completed request or byte count.

Session metadata and verified chunks are durable Shelf-owned state. A Shelf runtime restart does not discard an unexpired session. After restart the client reconnects, establishes a fresh authenticated session/generation, rechecks permission, queries status, and resumes. No upload/session bearer token is used.

If a crash occurs between writing a staged chunk and recording its receipt, recovery verifies the staged chunk against the expected index, length and checksum before reconstructing the receipt. Unverifiable staging is treated as missing and safely cleaned; it is never trusted solely because a file exists.

### 3.5 Complete and publish the document

`POST /v1/documents/imports/{import_id}/complete` advances the existing import Operation into verification and canonical document commit. The import_id/Operation identity is the stable retry identity for this transition.

1. Shelf verifies every expected chunk exists and the total byte count equals `expected_size_bytes`. Missing chunks return 409 `import_incomplete` with the missing ranges; no document is created.
2. Shelf assembles/streams the chunks into a private final staging object while computing the authoritative full-object SHA-256. It compares `expected_sha256` when supplied.
3. Shelf validates that the content is a structurally valid PDF using its PDF validation path; client filename and declared media type are not trusted as proof of format. Invalid content is not made available as a Reader document.
4. Shelf durably records commit intent, places the verified immutable bytes in its managed content store, and commits the document metadata/identity through a recoverable transaction/journal boundary. Recovery must either finish the same commit or remove an unreferenced staging/blob artifact; it must never expose a document record whose bytes are unavailable or unverified.
5. Only after the owner confirms the document commit does the session become `committed` and expose its new `document_id`, authoritative SHA-256, size and media type.

The session's durable Operation ID is created and returned at import-session creation, and remains the receipt for every chunk, completion, cancellation and terminal result. Completion returns 202 while verification/commit is pending, or a confirmed terminal result when the commit has already completed. Repeated completion for the same import returns the same Operation and never creates a second Document. A repeated completion after commit returns the original document identity.

A failed checksum or PDF validation leaves no canonical document. The session becomes failed, its Operation becomes failed with effect_status=none, exposes a stable failure code without private paths/content, and its staging data is removed according to the cleanup policy. A corrected file requires a new import session; accepted chunks are not overwritten in place.

### 3.6 Cancel, disconnect, expiry and cleanup

- `DELETE /v1/documents/imports/{import_id}` cancels a receiving session idempotently and schedules deletion of its partial staging data. Repeating cancellation is safe.
- During verification/commit, cancellation follows ADR-0029 on the same import Operation: it is a request, not proof of rollback. If cancellation wins before the atomic document-commit point, the Operation becomes cancelled with no document. If commit already won, cancellation returns 409 `import_already_committed` and the committed document reference.
- Cancelling or disconnecting an individual chunk request does not cancel the whole import session. A client disconnect after completion dispatches must query/retry the same completion intent and must never create a new import blindly.
- A session expires 24 hours after its last newly accepted and durably verified chunk; status polling and duplicate-chunk retries do not extend the idle deadline. Every session expires no later than 72 hours after creation. Expiry is terminal, maps the import Operation to failed with effect_status=none, rejects further chunks/completion with 410, and schedules private staging cleanup.
- Cleanup is idempotent, crash-recoverable and bounded. It removes only Shelf-owned temporary data for the exact import ID; it never deletes a committed document or external source file. Cleanup failures are reported as maintenance state and retried; they do not make a partial import visible.
- On profile shutdown/restart, unexpired sessions remain resumable. Expired/cancelled/failed staging is eligible for cleanup. The single-writer profile lock serializes recovery and cleanup with writes.

### 3.7 Import events and privacy

Shelf may emit durable events for committed `document.created` and terminal transfer state. Durable events follow ADR-0030: they contain IDs, versions, state and safe metadata, never PDF bytes, raw paths, chunk bodies, content secrets, or full private extracted text. Chunk progress may be ephemeral; it has no durable event cursor and does not imply document commit.

## 4. Authorization, error semantics and privacy

- Every create, status, chunk, complete, cancel, metadata and content request is authenticated on the private IPC channel and authorized by Shelf against the current profile and exact operation/resource scope.
- IDIOS independently authorizes its integrated UI/proxy route and forwards only permitted requests. Shelf remains the final authority for Shelf documents. A cross-product reference and an ETag do not grant read or write access.
- Import permission is distinct from document metadata read and content read permission.
- Import filenames are normalized display values only. Raw user filesystem paths, bookmarks, browser object handles and credentials never enter the cross-product API, URL, audit, event, or log.
- The client-provided size, media type, filename and optional expected SHA are claims; Shelf computes actual byte count, SHA-256 and format validation.
- All failures use RFC 9457 Problem Details with a stable machine code and request ID. In addition to common statuses, v1 codes include `import_incomplete`, `import_chunk_conflict`, `chunk_checksum_mismatch`, `import_chunk_range_invalid`, `import_already_committed`, `import_expired`, `expected_checksum_mismatch`, and `invalid_pdf`.
- Errors and diagnostics never expose private staging paths, raw bytes, SQL, stack traces or credentials.

## 5. Alternatives considered

| Alternative | Decision | Reason |
|---|---|---|
| Single non-resumable streaming POST | Rejected for v1 | A dropped large transfer would require restarting from byte zero and makes duplicate/uncertain completion harder to recover. |
| Resumable fixed chunks with owner-side session | **Selected** | Bounded memory, independent checksum/receipt, retry of only missing chunks, crash recovery and deterministic idempotency. |
| Browser direct access to Shelf IPC or content directory | Rejected | Violates the accepted host/proxy and ownership boundaries; exposes private endpoints/storage. |
| Base64/multipart JSON content payload | Rejected | Expands payload, invites whole-file buffering, and blurs JSON control with large binary transfer. |
| Mutable document content in place | Rejected | Can mix byte ranges across versions and silently invalidate reader state. New content is a new document identity. |
| Automatic merge of same-hash imports | Rejected | A checksum is content identity, not user intent or record identity. Physical deduplication may remain an internal optimization. |

## Consequences

- Shelf owns more explicit transfer-session state and must recover/clean it safely.
- PDF.js and other clients can load large PDFs through partial byte reads without whole-file buffering.
- Interrupted imports resume from verified chunks and cannot surface as complete documents.
- IDIOS remains a proxy/consumer, not a second document store.
- CPD-007 is resolved as a specification decision. Streaming quota/backpressure policy remains separately governed by CPD-013; per-endpoint retry/error conformance remains in CPD-012.
- Product implementation, compatibility fixtures, fault-injection tests, browser validation and cross-platform conformance remain pending. This ADR does not claim that Shelf currently implements these behaviors.

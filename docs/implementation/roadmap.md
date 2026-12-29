# IDIOS Integrated Product Delivery Roadmap

**Status:** ACCEPTED execution sequence  
**Baseline checked:** 2026-12-29  
**Scope:** IDIOS + Shelf + Viraz + shared specifications  
**Planning method:** dependency and exit-criteria driven; no calendar estimates

This is the single cross-repository delivery sequence after closing the architecture decision phase. It does not replace each product's roadmap. It orders the work required to make the three products work together as one local-first environment without collapsing their ownership boundaries.

## 1. Executive direction

Build the integrated system in three delivery increments:

1. **Local Core Alpha** — IDIOS supervises independent Shelf and Viraz runtimes; each can run standalone or attach to the same user profile; private IPC, health, readiness, lifecycle, and failure isolation work. No data migration or privileged automation is implied.
2. **Integrated Workspace Beta** — Reader data and assistant data have been migrated through owner APIs; the same Shelf library and Viraz assistant are available standalone and inside IDIOS; selected context and capability operations work with independent authorization; full workspace backup/restore works.
3. **Cross-platform 1.0** — installers, signed/version-pinned runtime artifacts, update/rollback, offline and recovery behavior, performance, security, accessibility, and end-to-end evidence pass for each declared supported OS.

Do not attempt the full product suite in one release. Get one reliable vertical slice through all three repositories before expanding voice, broad automation, advanced AI features, or secondary platforms.

## 2. Verified starting point

The following baseline was checked against the public repository roots, documents and open Issues on 2026-12-29.

| Repository | Actual baseline | Immediate consequence |
|---|---|---|
| `spec` | ADR-0009–0024 and the architecture/contract baseline are published; architecture Issue #2 is closed. | Treat architecture and ownership decisions as settled. Change them only through a new ADR. |
| `idios` | Existing Go modular monolith, SQLite store, CLI, local HTTP API, embedded Web build, tests and packaging. Former Mimi/Workbench and Reader implementation still exists. | IDIOS is the integration host; first work is the runtime supervisor/proxy and safe migration, not a rewrite. |
| `shelf` | Non-empty TypeScript/Go-oriented product workspace. Reader foundation child Issues #6–15 are recorded complete; the 0.1 epic still has a manual/browser/restart release gate. | Finish the Reader 0.1 evidence before treating the library as migration-ready. Implement the selected local runtime without reopening the architecture decision. |
| `viraz` | Current `main` root contains specifications and repository tooling, but no `Cargo.toml`, Rust source tree, or runnable Host. | Viraz is the largest implementation gap. Start with a minimal Rust workspace and prove the pinned upstream Nodecode process before adding product surface area. |
| `engine` | Empty repository, marked retired by its README but GitHub's archived flag remains false. | No implementation dependency. Archive administratively when an organization admin is available. |
| `nodecode` | Organization fork is now documented as mirror/temporary patch staging. | Production uses the immutable upstream Nodecode pin owned by Viraz. |

The initial Nodecode compatibility pin is upstream `v0.1.23`, commit `4512b74b29585f9d1260edfc60c444ddaa99037e`. It is a tested-against candidate, not proof of compatibility or security.

## 3. Critical execution rules

1. **One vertical slice first.** Do not create large UI surfaces or broad capability catalogs before the real runtimes and IPC lifecycle work.
2. **Prove isolation before authority.** Nodecode RPC work and OS isolation work run in parallel. No host tool, filesystem, process, or network capability is enabled until that OS has passed its own hostile-process tests.
3. **Owner migrates owner data.** IDIOS never opens Shelf/Viraz databases. Legacy data is exported from IDIOS and imported through Shelf/Viraz owner APIs.
4. **No destructive cutover without a verified rollback.** Keep original DB/files and capture an independently restorable snapshot until import counts, IDs, checksums and relationships reconcile.
5. **No parallel agent runtime.** The old Go Mimi loop remains legacy/migration input. Viraz owns the assistant runtime. IDIOS owns host workspace authorization and integration.
6. **Same profile, not copied state.** Standalone Shelf and IDIOS use the same Shelf profile/runtime; standalone Viraz and IDIOS use the same Viraz profile/runtime.
7. **Local first, LAN later.** Finish same-device IPC and recovery first. LAN pairing is a separate opt-in gate on the IDIOS host; product IPC never becomes LAN-facing.
8. **A document is not implementation.** Close a phase only with code, automated/manual tests, and recorded evidence. Writing a spec or merging a PR is not enough.
9. **No fake dates.** Use phase exits and dependency blockers; add calendar dates only after the actual team capacity and platform availability are known.

## 4. Phase plan

### Phase 0 — Architecture and ownership baseline

<badge>COMPLETE</badge>

**Completed outputs**
- IDIOS modular-monolith and composition-root decisions.
- Independent Shelf and Viraz ownership, separate runtime topology and public integration boundary.
- Product Integration Contract v1, internal API and domain/persistence contracts.
- File-reference, provider, privacy/retention, backup/restore, LAN, update/rollback and Nodecode isolation decisions.
- Machine-readable schemas and repository ownership inventory.
- Architecture decision queue closed in [spec Issue #2](https://github.com/Idios-hub/spec/issues/2).

**Exit evidence:** ADR-0009–0024 and the linked contracts are published. No further architecture choice is required before implementation.

### Phase 1 — Prove the two critical runtimes and create executable foundations

**Priority:** P0 — start immediately. Workstreams run in parallel.

**Viraz workstream**
- Create the smallest Rust/Cargo workspace and CI needed for a real executable Host. Do not generate empty crates for future features.
- Launch the pinned upstream Nodecode runtime through one long-lived process/RPC connection.
- Validate framing, stdout/stderr separation, multiple turns, streaming, cancellation/interruption, timeout, malformed frames, crash/restart and shutdown.
- Implement the selected per-OS isolation prototypes: Windows AppContainer + Job Object; Linux Landlock + seccomp + restricted namespaces; macOS signed App Sandbox helper.
- Verify that Nodecode and every Cell have no direct user-file, credential, process or network authority; remote provider traffic is mediated by the Viraz host.
- Keep host automation disabled until each OS passes its own denial-path suite.

**Shelf workstream**
- Complete the remaining 0.1 actual-browser/restart/offline Reader release checks.
- Turn the selected local-runtime and profile model into a runnable desktop-host prototype.
- Prove secure profile discovery, single-writer locking and same-library use by standalone Shelf.
- Define executable contract conformance fixtures for the v1 Shelf endpoints/events.

**IDIOS workstream**
- Implement a thin product-runtime supervisor interface and fake-runtime tests first.
- Add product descriptors, readiness/health states, one-profile leases, restart/timeout behavior and failure isolation.
- Implement private IPC adapters for Unix-domain sockets and Windows named pipes; prohibit TCP fallback.
- Build the same-origin proxy boundary, without loading product-private packages into the IDIOS process.

**Shared work**
- Add valid/invalid fixtures for product descriptors, runtime manifests, capability requests, cross-product references and backup manifests.
- Test the same protocol fixtures from Go, Rust and TypeScript.
- Record platform availability and exact toolchain/OS versions; do not infer support from a successful compile.

**Exit gate**
- A small real Rust Host supervises the pinned Nodecode release and passes multi-turn RPC tests.
- Each OS isolation prototype has either passed real denial tests or is explicitly marked unavailable; no host automation on an unproven OS.
- Shelf 0.1 core passes its remaining browser/offline/restart checks.
- IDIOS can discover, health-check, attach and detach a fake local product runtime without blocking its own startup.

**Tracking:** [IDIOS #170](https://github.com/Idios-hub/idios/issues/170), [Shelf #2](https://github.com/Idios-hub/shelf/issues/2), [Shelf #30](https://github.com/Idios-hub/shelf/issues/30), [Shelf #31](https://github.com/Idios-hub/shelf/issues/31), [Viraz #21](https://github.com/Idios-hub/viraz/issues/21), [Viraz #22](https://github.com/Idios-hub/viraz/issues/22), [Viraz #29](https://github.com/Idios-hub/viraz/issues/29), [Viraz #30](https://github.com/Idios-hub/viraz/issues/30).

### Phase 2 — Build standalone local runtimes and the shared IPC vertical slice

**Priority:** P0 — depends on Phase 1 interface/prototype evidence; may overlap after the initial protocol proof.

**Shelf**
- Implement the Shelf local service/runtime, profile manager, lease/lock and health/readiness endpoints.
- Implement Shelf's v1 product descriptor and public Reader API over private OS IPC.
- Ensure its standalone UI and the IDIOS integration attach to the same profile.
- Implement streamed document bytes, stable object IDs, deep links, progress, annotations, bookmarks, quotes and resumable events.

**Viraz**
- Implement the Rust Host application/session/task/event contracts and text-first CLI.
- Add the Nodecode supervisor/RPC adapter using the proven upstream protocol.
- Implement profile ownership, readiness, lease/restart and redacted diagnostics.
- Keep host tools disabled until the applicable isolation gate passes.

**IDIOS**
- Implement the real supervisor adapters and same-origin UI/API proxy.
- Add product discovery, capability/version negotiation and precise unavailable/incompatible states.
- Ensure product startup is lazy: an unused or unavailable product does not delay IDIOS core startup.
- Ensure an IDIOS shutdown never kills a Shelf/Viraz runtime still leased by a standalone client.

**Exit gate**
- Shelf and Viraz are independently runnable and independently attachable.
- Standalone and IDIOS clients resolve the same profile/runtime; no duplicate writable process or migration runner.
- Product process crashes, incompatible versions and IPC loss are recoverable and do not break other products.
- Conformance tests cover discovery, leases, event resume, cancellation, idempotency and uncertain outcomes.

**Tracking:** IDIOS #170, Shelf #76, Viraz #37, Viraz #30 and #21.

### Phase 3 — Data ownership cutover and controlled authorization

**Priority:** P0 — do this before declaring the integrated workspace data-safe.

**Shelf data migration**
- Inventory IDIOS Reader tables, managed/external PDFs, metadata, notes, questions, annotations, quotes and reading progress.
- Produce a versioned legacy Reader export and an immutable pre-migration IDIOS backup.
- Import through Shelf's owner API; preserve stable IDs where safe and emit a deterministic old-ID → Shelf-ID mapping.
- Copy each managed PDF once into Shelf-owned storage; preserve external files as external references unless the user chooses import.
- Reconcile object counts, document checksums, page indexes, annotation anchors, quotes, progress and cross-domain references.
- Switch new Reader writes to Shelf. Keep old IDIOS Reader tables read-only until rollback and acceptance gates pass.

**Viraz data migration**
- Inventory legacy Mimi profiles, conversations, session IDs, user-authored memory, learned project notes, skills and provenance.
- Export portable user-owned data from IDIOS; exclude credentials, provider tokens, raw session secrets and old broad folder/capability grants.
- Import through Viraz's owner API and map legacy IDs to Viraz IDs.
- Re-create workspace access as explicit, narrow, session-bound Viraz context handles and IDIOS host capabilities. Do not silently promote old folder grants.
- Disable the old Go-native Mimi execution/write path after parity, export and rollback evidence exists.

**Authorization**
- Implement IDIOS host-side resource authorization independently of Viraz policy/approval.
- Bind every host capability request to exact operation, resource/version, session/task, typed arguments, classification, risk and expiry.
- Require Viraz policy/approval and IDIOS resource authorization before a workspace write or other side effect.
- Emit correlated, redacted audit events; deny unknown, expired, replayed or widened scopes.

**Exit gate**
- Both migrations have dry-run reports, backups, deterministic ID maps and reconciled checksums/counts.
- No Reader or assistant data has two authoritative writable owners.
- Failed migration leaves the old source usable and the new profile discardable.
- Legacy code becomes read-only/deprecated only after successful import and recovery tests.

**Tracking:** IDIOS #170, [IDIOS project intelligence #130](https://github.com/Idios-hub/idios/issues/130), [IDIOS host authorization #107](https://github.com/Idios-hub/idios/issues/107), Shelf #76, Viraz #32/#37.

### Phase 4 — Integrated user workflows and first-party context

**Priority:** P1 — begins after each product has a working owner API and the required authorization boundaries.

**Reader experience**
- Surface Shelf navigation and Reader entry points inside IDIOS through the same-origin proxy.
- Open the exact Shelf object through its stable ID/deep link.
- Show a clear owner/product state for missing, stale, unavailable or deleted references.
- Keep cross-domain IDIOS notes/projects/relationships as references, never copied Reader content.

**Assistant experience**
- Surface Viraz conversations, sessions, task progress, cancellation, approvals and errors in IDIOS.
- Keep standalone Viraz UX available; both entry points use the same Viraz profile.
- Pass only user-selected, explicitly granted context. Default context remains empty.
- Display actual task/operation results; never present a model assertion as a successful write.

**IDIOS Project Intelligence**
- Deliver source-grounded workspace inventory, project map, provenance, freshness and bounded read APIs as IDIOS-owned services.
- Viraz consumes these through selected IDIOS context/capability APIs; it does not own the indexed workspace or become a duplicate project database.
- Start with bounded read-only project metadata and selected files. Incremental indexing and broader file support come later.

**Exit gate**
- A user can move between IDIOS, Shelf and Viraz without duplicate accounts or duplicate canonical stores.
- One end-to-end Reader workflow and one text assistant workflow pass from IDIOS and from standalone product entry points.
- Context selection is visible and revocable; no workspace context is attached silently.
- Product failure, stale reference and task interruption are correctly represented.

**Tracking:** IDIOS #170 and #130, Shelf #76, Viraz #37; later Viraz desktop #35.

### Phase 5 — Full data portability, backup, updates and recovery

**Priority:** P1 — after all product-owned export/import APIs exist.

- Implement product-owned immutable snapshot/export APIs for IDIOS, Shelf and Viraz.
- Assemble ZIP64 `.idiosbackup` with manifest, snapshot IDs, product/export versions, artifact checksums, cross-product references and explicit omissions.
- Produce a truthful complete/partial state. Never call a DB-only snapshot a complete workspace backup.
- Implement preflight validation and staged restore into new product profiles; activate only after all required product restores and reference checks pass.
- Support optional age v1 encrypted archives. Exclude credentials, device tokens and OS-wrapped keys; re-authenticate providers and re-pair devices after restore.
- Generate and validate the exact IDIOS product lock manifest with product versions, build IDs, artifact digests and contract versions.
- Install product artifacts side-by-side; perform owner-run migrations; health-check before promotion; preserve the prior binary for rollback.
- Test interrupted archive, corrupted data, partial product failure, failed migration, disk full, failed update and restore from a previous supported release.

**Exit gate**
- Each product can export/import independently.
- Integrated backup includes all product-managed data exactly once and identifies external dependencies.
- Restore produces a usable new workspace without overwriting the source.
- Update failure rolls back the runtime without silently reversing destructive data migrations.

**Tracking:** IDIOS #108/#170, Shelf #76, Viraz #20/#32/#36.

### Phase 6 — Reliability, platform conformance and integrated beta

**Priority:** P1 — run continuously; release gate for beta.

- Run cross-product contract conformance in all three repositories.
- Add E2E flows: fresh install, standalone launch, IDIOS attach, product stop/crash, IDIOS shutdown while standalone product remains open, offline use, migration, full/partial backup and restore, update/rollback.
- Complete real OS IPC peer-authentication tests and ensure no product IPC listener is reachable over TCP/LAN.
- Run Nodecode hostile-process isolation tests for filesystem, process, network, credentials, Cells, IPC spoofing, scope expiry/revocation and resource exhaustion on each OS.
- Keep host tools disabled on each OS until its own tests pass.
- Benchmark on the accepted 8 GB/four-core/SSD reference profile: idle/peak RSS per process, cold start, first useful interaction, search p95, PDF first page, CPU, cancel/shutdown and backup/restore throughput.
- Test Persian RTL, English LTR, mixed-direction paths/code, keyboard navigation, screen readers and 200% zoom.
- Verify offline startup and that optional runtimes/providers never block IDIOS core.

**Exit gate**
- All required beta E2E, recovery and migration scenarios pass.
- Security and benchmark reports are attached to the exact build/OS.
- All unsupported behaviors are explicitly disabled and documented; no hidden cloud fallback or unverified automation.

### Phase 7 — Cross-platform 1.0 and optional LAN access

**Priority:** P1 for supported desktop release; LAN remains a separate optional feature gate.

- Package and sign IDIOS, Shelf and Viraz independently, then produce an integrated tested product set.
- Verify install, first run, update, rollback, uninstall and data preservation on Windows, Linux and macOS.
- Publish a support matrix backed by CI, packaging, IPC, security and E2E evidence.
- Implement LAN access only after local integration is stable: host opt-in, pairing, local TLS trust, per-device rotating credentials, revocation, Host/Origin/CSRF checks and rate limits.
- A device can access only its paired same-owner IDIOS host. Shelf/Viraz IPC remains local-only.
- Keep voice, wake-word, remote provider access and broader side-effecting capabilities independently disableable.

**Exit gate**
- Every claimed platform has reproducible packaging, integration, recovery, security and usability evidence.
- LAN is disabled on any platform where secure TLS trust and device authentication cannot be established.
- No platform's automation is enabled without its own Nodecode isolation proof.

## 5. Dependency graph

```mermaid
flowchart TD
  A["Phase 0: Architecture baseline complete"] --> B["Phase 1: Nodecode RPC + OS isolation proofs"]
  A --> C["Phase 1: Shelf 0.1 + IDIOS runtime supervisor"]
  B --> D["Phase 2: Viraz local runtime"]
  C --> E["Phase 2: Shelf local runtime"]
  D --> F["Phase 3: Mimi data migration + scoped authorization"]
  E --> G["Phase 3: Reader data migration"]
  F --> H["Phase 4: Integrated assistant + project context"]
  G --> I["Phase 4: Integrated Reader"]
  H --> J["Phase 5: Backup, restore, lock manifest, update/rollback"]
  I --> J
  J --> K["Phase 6: Integrated beta and platform evidence"]
  K --> L["Phase 7: 1.0 release and optional LAN"]
```

Phase 1 workstreams may run in parallel. Phase 2 can progress on any platform that has passed the relevant proof; a platform that has not passed remains capability-disabled. Data migrations must not begin before Phase 2 owner APIs/export paths are testable. Phase 4 UX can progress with mocked provider fixtures, but cannot claim a real integrated workflow until the real runtime contract passes.

## 6. First execution wave — exact order

Start with these in parallel:

1. **Viraz RPC proof:** #21 — create minimal Rust Host and prove pinned Nodecode lifecycle/streaming.
2. **Viraz isolation:** Windows #4/#22, Linux/macOS #29 — implement the selected ADR-0024 mechanisms and hostile-process denial tests.
3. **Shelf 0.1 exit:** #2 — finish real-browser offline/restart and target-device evidence.
4. **Shelf runtime:** #30/#31 — implement the already-selected local runtime/profile/desktop adapters; no further architecture study.
5. **IDIOS supervisor:** #170 — build fake-runtime tests, descriptor/health/lease manager and private IPC adapters.
6. **Contract fixtures:** publish valid/invalid fixtures from the canonical spec schemas and run them in Go/Rust/TypeScript CI.

Then start Phase 2 product runtimes. Do not begin Reader/Mimi destructive migration, full backup integration, LAN exposure or privileged Viraz tools before the corresponding owner API/security gates pass.

## 7. Issue ownership map

| Work package | Owner | Canonical tracking |
|---|---|---|
| Cross-repository sequencing and release gates | Spec | [spec #3](https://github.com/Idios-hub/spec/issues/3) |
| IDIOS supervisor, proxy, migration, integration, backup | IDIOS | [idios #170](https://github.com/Idios-hub/idios/issues/170) |
| IDIOS project intelligence / source context | IDIOS | [idios #130](https://github.com/Idios-hub/idios/issues/130) |
| IDIOS host-side authorization | IDIOS | [idios #107](https://github.com/Idios-hub/idios/issues/107) |
| IDIOS local/integrated backup and recovery | IDIOS | [idios #108](https://github.com/Idios-hub/idios/issues/108) |
| Shelf Reader baseline and runtime | Shelf | [shelf #2](https://github.com/Idios-hub/shelf/issues/2), [#30](https://github.com/Idios-hub/shelf/issues/30), [#31](https://github.com/Idios-hub/shelf/issues/31) |
| Shelf ↔ IDIOS API, profile and migration | Shelf | [shelf #76](https://github.com/Idios-hub/shelf/issues/76) |
| Viraz Rust Host, Nodecode and isolation | Viraz | [viraz #21](https://github.com/Idios-hub/viraz/issues/21), [#22](https://github.com/Idios-hub/viraz/issues/22), [#29](https://github.com/Idios-hub/viraz/issues/29), [#30](https://github.com/Idios-hub/viraz/issues/30) |
| Viraz ↔ IDIOS contract implementation | Viraz | [viraz #37](https://github.com/Idios-hub/viraz/issues/37) |
| Viraz data and backup | Viraz | [viraz #20](https://github.com/Idios-hub/viraz/issues/20), [#32](https://github.com/Idios-hub/viraz/issues/32) |
| Viraz policy, broker and first tools | Viraz | [viraz #31](https://github.com/Idios-hub/viraz/issues/31), [#33](https://github.com/Idios-hub/viraz/issues/33) |
| Integrated packaging/release | All three | [idios #170](https://github.com/Idios-hub/idios/issues/170), [shelf #76](https://github.com/Idios-hub/shelf/issues/76), [viraz #36](https://github.com/Idios-hub/viraz/issues/36) |

## 8. Explicitly deferred until after Local Core

These are valuable, but they must not delay the first trustworthy integrated vertical slice:
- Broad voice capture, wake-word and voice automation.
- General shell, arbitrary code execution, write/delete tools and high-impact OS actions.
- Silent/automatic cloud fallback, multi-master device synchronization or shared cross-product databases.
- Native IDIOS WebView shell (the selected v1 desktop experience is launcher + local host + system browser).
- Custom model training, self-evolution or automatic capability expansion.
- Shelf OCR and advanced cross-document retrieval unless they are needed for a proven core Reader workflow.
- Multi-user collaboration and shared hosted services.

Shelf may continue its separate AI Companion and Knowledge & Portability roadmap; those features are not prerequisites for a basic IDIOS/Shelf integrated Reader path. Viraz may continue voice and desktop exploration after the text-first runtime and safety gates are sound.

## 9. Definition of done for every phase

A phase is done only when all of the following exist:
- implementation merged to the default branch;
- unit, integration and failure-path tests relevant to the phase;
- cross-platform evidence or an explicit platform-disabled state;
- migration/backup implications documented;
- user-visible failure and recovery behavior;
- exact test commands and CI run linked from the tracking Issue;
- docs and status updated to distinguish implemented, validated, and released.

No phase is closed solely because its Issue body was rewritten, its architecture was accepted, or a prototype compiles.

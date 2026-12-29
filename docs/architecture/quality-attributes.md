# System Quality Attributes and Architecture Gates

**Status:** ACCEPTED quality gates; initial numeric budgets are provisional targets pending benchmarks  
**Last updated:** 2026-12-29

This document turns the accepted IDIOS product principles into system-wide quality attributes. It applies to the integrated IDIOS experience and, where relevant, the independently distributable Viraz and Shelf products.

## 1. Local-first and offline operation

- Core workflows must work without a hosted IDIOS service or internet connection.
- Local AI providers and remote AI providers are optional; remote use must disclose what data leaves the device.
- Shelf reading and annotation must not depend on AI availability.
- IDIOS must remain useful if Viraz is stopped or unavailable; assistant failure must not block core workspace operations.
- IDIOS must remain useful if Shelf is stopped or unavailable; non-reading domains must continue working.
- LAN access is an optional same-owner access mode, not a prerequisite for local operation.

**Acceptance evidence:** disconnect-network tests, offline startup tests, and failure-injection tests for optional product runtimes.

## 2. Privacy and security

- Bind local network listeners to loopback by default.
- LAN exposure requires explicit opt-in, authenticated device access, revocation, and protected transport.
- Product boundaries are trust boundaries: no direct access to another product's private database or credentials.
- Viraz/Nodecode output is untrusted. Host actions require product policy plus resource-owner authorization.
- Deny by default; exact-resource scopes; explicit approval for sensitive/high-impact or irreversible actions.
- Remote model/provider requests disclose the destination, context scope, and data category before transmission.
- Secrets are not included in ordinary logs, prompts, exports, or crash reports.

**Acceptance evidence:** authorization denial tests, cross-product database isolation tests, network exposure tests, secret-leak tests, and adversarial runtime isolation tests.

## 3. Data ownership and portability

- Every canonical record has one owning product.
- Cross-product references do not duplicate authoritative records or transfer ownership.
- Every product can export and restore its own data independently.
- Integrated backup coordinates product exports and reports partial failure honestly.
- Managed files, external references, credentials, indexes, and runtime state have distinct lifecycle rules.

**Acceptance evidence:** standalone export/restore tests, integrated full/partial backup tests, checksum validation, and cross-product reference restoration.

## 4. Reliability and recoverability

- A failure in an optional product runtime must not corrupt or prevent access to another product's data.
- Startup, shutdown, cancellation, restart, and upgrade must leave persistent data in a valid state.
- Writes must be atomic or recoverable; uncertain outcomes must be observable.
- Database migrations must preserve supported user data and be tested against representative prior versions.
- Backup restoration must be tested, not inferred from successful archive creation.

**Acceptance evidence:** crash injection, interrupted-write tests, migration tests, restore drills, and runtime restart/cancellation tests.

## 5. Performance and resource use

- Keep the base IDIOS experience lightweight; do not make Viraz or Shelf runtimes mandatory merely to start IDIOS.
- Avoid launching heavyweight runtimes per prompt or per UI action.
- Prefer lazy startup and explicit lifecycle management for optional products.
- Bound background work, indexing, extraction, concurrency, memory, and CPU.
- Do not trade responsiveness for hidden background automation.

**Acceptance evidence:** cold-start, idle-memory, peak-memory, CPU, document-open, search, and multi-device latency benchmarks on declared reference hardware.

Initial numeric budgets and reference hardware are accepted as provisional targets in [ADR-0018](../decisions/ADR-0018-initial-resource-budgets.md). Actual measured conformance is pending release-candidate benchmarks; this is validation work, not an unresolved architecture choice.

## 6. Usability and accessibility

- Integrated features should feel coherent without hiding which product owns the action or data.
- Users should be able to open an integrated Shelf or Viraz capability in its standalone product where appropriate.
- Product unavailability, permission denial, stale references, and partial backup must be explained clearly.
- Keyboard navigation, screen-reader semantics, scalable text, and accessible contrast are release requirements for primary workflows.
- Long-running work must expose progress, cancellation, and a final state based on actual execution.

## 7. Compatibility and maintainability

- Cross-product contracts are versioned and tested by provider and consumer.
- IDIOS releases pin a known compatible set of integrated Viraz and Shelf versions.
- Product releases remain independently possible; a consumer may declare supported version ranges.
- Private implementation details are not public contracts.
- Architecture changes require migration notes, compatibility tests, and data-recovery implications.

## 8. Quality-gate ownership

- IDIOS owns integration-level tests and product assembly tests.
- Viraz owns assistant runtime, policy, Nodecode, and per-OS isolation tests.
- Shelf owns Reader correctness, PDF/document handling, annotations, and Reader portability tests.
- Each provider owns contract conformance tests; IDIOS runs consumer-side compatibility tests before shipping a bundled combination.

## 9. Benchmark reporting and conformance evidence

The following should be measured and then assigned explicit budgets:
- cold start and first useful interaction;
- idle and peak RAM/CPU per product and combined installation;
- PDF open/render/search latency;
- workspace search latency and index rebuild time;
- task cancellation and shutdown latency;
- backup/restore throughput and maximum recoverable data loss;
- supported database/export compatibility window.

Do not invent numeric targets without representative hardware and workloads. Track their selection and benchmark plan in [Issue #2](https://github.com/Idios-hub/spec/issues/2).


## 10. Initial measurable budgets

Use the ADR-0018 reference profile: 8 GB RAM, four-core x86-64/ARM64, SSD; test Windows, macOS, and Linux. Measure idle after five minutes with no document, indexing, model, or user workload.

| Component | Idle RSS target | Cold start p95 |
|---|---:|---:|
| IDIOS local host | ≤ 150 MB | ≤ 2.0 s |
| Shelf local runtime | ≤ 200 MB | ≤ 3.0 s |
| Viraz control-plane host | ≤ 180 MB | ≤ 3.0 s |
| IDIOS WebView/renderer | ≤ 250 MB | ≤ 2.0 s after host ready |
| Three local service processes combined | ≤ 530 MB | Lazy-started |

Additional targets: IDIOS first useful interaction ≤ 4 s; Shelf first useful Reader interaction ≤ 4 s and first visible page of the representative PDF ≤ 2 s; Viraz control UI ready ≤ 4 s. Combined idle CPU ≤ 2% of one logical CPU over five minutes. Shared background indexing/extraction/thumbnail generation is capped at one logical CPU and must yield to foreground work. See ADR-0018 for exclusions, fixtures, reference hardware, and benchmark evidence requirements.


## 10. Additional response-time targets

On the 8 GB/four-core/SSD reference profile and representative fixtures:

- IDIOS search over 10,000 indexed records: p95 ≤ 250 ms.
- A normal local create/update operation on an already-open IDIOS record: p95 ≤ 250 ms, excluding remote providers and explicit bulk imports.
- A 100-page, ≤50 MiB, locally managed PDF: first visible page p95 ≤ 2 seconds after selection. Each report records fixture identity and cold/warm cache state.
- Cancellation acknowledgement p95 ≤ 500 ms; graceful runtime exit ≤ 3 seconds after the last committed write.
- Report IDIOS host, Shelf runtime, Viraz control-plane host, Nodecode worker, WebView renderer and model process separately. The combined 530 MB idle budget excludes WebView, Nodecode and model processes.

## 11. Data protection and lifecycle gates

- Every persisted field, event payload, export item and provider request carries PUBLIC, PRIVATE, SENSITIVE or SECRET classification.
- SENSITIVE persistence uses product-owned encryption keys wrapped by OS secure storage; SECRET values never enter prompts, ordinary databases, logs or exports.
- Sensitive context is denied by default for agents and remote providers.
- Deletion, Trash, tombstones, external references and audit retention follow [ADR-0021](../decisions/ADR-0021-data-classification-and-retention.md).

# ADR-0018: Initial resource and responsiveness budgets

**Status:** ACCEPTED TARGETS — PROVISIONAL UNTIL BENCHMARKED  
**Date:** 2026-12-29

## Context

IDIOS is intended to feel responsive and lightweight on ordinary desktop hardware. Shelf and Viraz are optional product runtimes and must not make IDIOS startup or core workflows depend on them. There is not yet a stable benchmark suite or measured baseline across Windows, macOS, and Linux.

The owner delegated selection of practical starting budgets. These values are engineering targets to measure and tune, not claims about current implementation performance.

## Reference profile

Use an 8 GB RAM, four-core x86-64 or ARM64 desktop/laptop with SSD storage as the baseline performance test machine. Also run a 16 GB profile and a higher-end profile to identify scaling behavior. Test current supported Windows, macOS, and Linux releases.

Idle measurements are taken after startup and five minutes of inactivity, with no document open, no indexing, no model loaded, and no active user workload. Report both per-process RSS and total integrated-process RSS.

## Initial targets

| Component | Idle RSS target | Cold start to ready (p95) | Notes |
|---|---:|---:|---|
| IDIOS local host | ≤ 150 MB | ≤ 2.0 s | Excludes desktop browser/WebView renderer |
| Shelf local runtime | ≤ 200 MB | ≤ 3.0 s | No PDF open; indexing stopped |
| Viraz control-plane host | ≤ 180 MB | ≤ 3.0 s | No Nodecode worker or model loaded |
| IDIOS desktop WebView/renderer | ≤ 250 MB | ≤ 2.0 s after host ready | Report separately from host |
| All three local service processes together | ≤ 530 MB | Lazy-started | IDIOS + Shelf + Viraz; excludes renderer and task workloads |

Additional experience targets:

- IDIOS desktop/browser first useful interaction: p95 ≤ 4 seconds from launcher activation on the reference profile.
- Shelf first useful Reader interaction: p95 ≤ 4 seconds after opening Shelf; a representative local PDF's first visible page should be p95 ≤ 2 seconds after document selection.
- Viraz control UI ready: p95 ≤ 4 seconds. Assistant first-token latency is workload/provider dependent and is not included.
- Each idle service should average less than 1% of one logical CPU over a five-minute idle window; the combined idle services should average less than 2% of one logical CPU.
- Background indexing, extraction, and thumbnail generation share a default budget of at most one logical CPU across the installation. They must yield promptly to foreground interaction and be pausable.
- Cancellation control acknowledgement should be p95 ≤ 500 ms; graceful process exit target is ≤ 3 seconds after the last committed write. The host may terminate a non-responsive child only after ensuring no committed user data is at risk.
- IDIOS local search over a 10,000-record reference workspace should return p95 ≤ 250 ms on the reference profile.
- A typical 100-page, ≤50 MiB, locally managed PDF should render its first visible page in p95 ≤ 2 seconds after selection; the fixture and warm/cold cache state must be recorded.
- A normal local create/update operation on an already-open IDIOS record should complete in p95 ≤ 250 ms, excluding remote providers and explicit bulk imports.

## Exclusions and workload limits

- User-selected model weights, model inference, GPU memory, Nodecode task execution, and open-document rendering are workload costs, not idle application overhead. They must be reported separately and governed by explicit user-configurable limits and OS isolation.
- Memory used by an open PDF scales with page size, rendering resolution, and document complexity; the PDF benchmark must report document fixtures and cache state.
- The numeric targets are starting budgets. A target may be changed only with benchmark evidence and an explicit ADR update, not by quietly weakening the test.

## Required benchmark evidence

Every product release candidate must report startup p50/p95, idle RSS, peak RSS for representative tasks, idle/active CPU, cancellation latency, and shutdown time. Report IDIOS host, Shelf runtime, Viraz control-plane host, Nodecode worker, WebView renderer, and model process separately; do not hide one component inside a combined number. IDIOS integration tests must also measure all three local services running together.

A first baseline dataset should include a normal multi-page PDF, a large/complex PDF, and an IDIOS workspace containing at least 10,000 searchable records. Record cold and warm cache results separately.

## Consequences

- Optional runtimes must start on demand; neither Shelf nor Viraz is part of the mandatory IDIOS cold-start path.
- Idle background jobs must be visible, bounded, and interruptible.
- Benchmarks become release evidence; performance is not inferred from the language or framework.

## Related documents

- [System Quality Attributes](../architecture/quality-attributes.md)
- [Product Integration Contract](../contracts/product-integration.md)

- [System quality attributes](../architecture/quality-attributes.md)
- [ADR-0015: Supervised local runtimes](ADR-0015-separate-product-runtimes.md)
- [Architecture review Issue #2](https://github.com/Idios-hub/spec/issues/2)

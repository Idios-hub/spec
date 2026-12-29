# ADR-0022: Upstream Nodecode pin and organizational fork policy

**Status:** ACCEPTED  
**Date:** 2026-12-29

## Context

Viraz uses Nodecode Core as its external agent runtime. Idios-hub/nodecode is an organizational fork, but a moving fork branch is not a safe production dependency. The upstream project publishes immutable release tags and platform assets.

## Decision

1. Viraz consumes official upstream nodecode-ai/nodecode releases, never a floating branch or moving latest artifact.
2. Initial integration pin: release v0.1.23, commit 4512b74b29585f9d1260edfc60c444ddaa99037e. This is a compatibility baseline, not security/isolation validation.
3. Idios-hub/nodecode is mirror and temporary patch-staging only. It is not a production dependency and does not publish replacement Nodecode releases.
4. A patch must identify its upstream base, be minimal, have an owner and an upstream PR or documented exception, and be removed after upstream acceptance/supersession. A security hotfix is temporary and requires review, reproducible build, SBOM/license/NOTICE review, digest pinning, and an explicit Viraz lockfile update.
5. The release artifact must be pinned by tag, commit, asset name, platform, SHA-256 digest, provenance and license/NOTICE inventory.
6. Review monthly and on security advisories. Upgrade only after RPC, Cell, state migration, launch, platform and regression tests pass.
7. Nodecode has no built-in sandbox. Separate process execution alone does not establish isolation. Host automation remains disabled per OS until direct filesystem/process/network/credential/resource and broker-bypass denial tests pass.

## Consequences

- The exact v0.1.23 tag/commit is recorded in [Nodecode Upstream and Fork Policy](../architecture/nodecode-supply-chain.md).
- Current official release assets include macOS arm64/x86_64, Linux x86_64 and Windows x86_64. Linux ARM64 has no official v0.1.23 artifact and requires a reproducible build from the pinned source.
- Viraz owns the Nodecode pin and upgrade decisions. IDIOS records the compatible Viraz build but does not override Viraz's Nodecode policy.
- Fork-only changes cannot silently drift from upstream.

## Related documents

- [Viraz Integration Issue #21](https://github.com/Idios-hub/viraz/issues/21)
- [Viraz Isolation Issue #22](https://github.com/Idios-hub/viraz/issues/22)
- [Nodecode policy](../architecture/nodecode-supply-chain.md)
- [ADR-0015: Supervised local runtimes](ADR-0015-separate-product-runtimes.md)

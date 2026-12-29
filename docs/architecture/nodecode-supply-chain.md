# Nodecode Upstream and Fork Policy

**Status:** ACCEPTED  
**Owner:** Viraz  
**Date:** 2026-12-29

## 1. Source of truth

Viraz consumes the upstream project nodecode-ai/nodecode and its official release artifacts. The organizational fork Idios-hub/nodecode is **mirror/patch staging only**. It is not a production dependency and must not publish replacement Nodecode releases.

- Normal development and release candidates use an immutable upstream tag/commit.
- The organization fork tracks upstream for comparison, integration tests, and short-lived patch staging.
- A patch branch identifies its upstream base commit, includes only the minimum patch, has a corresponding upstream PR or a documented reason it cannot be submitted, and has an owner.
- A patch is removed when upstream accepts or supersedes it.
- A security hotfix may be consumed temporarily only after review, reproducible build, license/NOTICE audit, integrity pinning, and explicit Viraz decision/lockfile update. It must be upstreamed promptly and must not silently become the default source.
- No product may depend on the fork's moving main branch.

## 2. Initial upstream pin

As of 2026-12-29, the latest published stable upstream release is **Nodecode v0.1.23**, published 2026-12-09, at commit:

4512b74b29585f9d1260edfc60c444ddaa99037e

This is the initial integration pin for compatibility work. It is not a claim that the release is secure or that Viraz RPC/isolation is already validated. Later upstream commits must not be used merely because they are newer; a new tag/revision must pass the Viraz compatibility and platform tests.

Official release: https://github.com/nodecode-ai/nodecode/releases/tag/v0.1.23  
Pinned commit: https://github.com/nodecode-ai/nodecode/commit/4512b74b29585f9d1260edfc60c444ddaa99037e

The release repository declares MIT licensing. Viraz must retain the upstream license and any applicable notices in every packaged distribution.

## 3. Verified release asset digests

The following SHA-256 digests are the GitHub release asset digests observed for v0.1.23 on 2026-12-29. The build pipeline must independently hash the downloaded bytes and compare them before extraction.

| Platform asset | SHA-256 |
|---|---|
| macOS arm64 tar.gz | f0ab43f3cb5d821a351eaa214004a1161208832fbb8def9a28ee73c91ff081d4 |
| macOS x86_64 tar.gz | f121895f6c6d75a4dda633043ceec917a549e38198508ae019c21f01c2a6c0b6 |
| Linux x86_64 tar.gz | 68777dc33e811353afdc667fd7c0fe95d3678704437db77636db594037720ea0 |
| Windows x86_64 tar.zst | 6d2ee8fa55978f955cce02fce6dd4ddd6221d54f96c99f9e11e30d5736dd0ab6 |
| Windows x86_64 zip | 725e86bbd2e29c8d2f3ff62bac2d1596905d40d0dc1cb24f4e29118607651a3e |

No official Linux ARM64 asset was present in that release. Do not silently substitute another architecture; build from the pinned source commit only after a reproducible platform build and test are established.

## 4. Update policy

- Review upstream releases monthly and for security advisories.
- A new Nodecode pin requires RPC protocol compatibility tests, migration/state compatibility review, platform launch tests, license/NOTICE review, asset digest update, SBOM update, and Viraz regression tests.
- Keep the currently supported pin until the new pin passes. Do not use floating tags, branch heads, or latest downloads.
- Preserve the exact upstream tag, commit, asset URL, digest, build provenance, and Cell compatibility version in Viraz's runtime lock manifest.

## 5. Security boundary

Nodecode has no built-in sandbox. A separate process is not sufficient. Viraz MUST keep model-driven host automation disabled until OS-enforced isolation passes direct filesystem, process, network, child-process, credential, resource-exhaustion and broker-bypass denial tests on each supported OS. Nodecode Cells inherit the Nodecode process authority and are not security sandboxes.

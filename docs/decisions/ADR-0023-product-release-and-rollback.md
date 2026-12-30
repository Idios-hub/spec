# ADR-0023: Product packaging, compatibility, update, and rollback

**Status:** ACCEPTED  
**Date:** 2026-12-29

## Context

Three independently releasable products must also ship as a coherent offline IDIOS experience. Independent updates must not silently break the integrated product or corrupt owner-managed data.

## Decision

1. The default IDIOS integrated installer includes IDIOS, a compatible Shelf runtime, a compatible Viraz host, and the Nodecode artifact selected and pinned by Viraz. A minimal/custom install may omit optional products.
2. Install product runtimes side-by-side under versioned application directories. Keep user data in separate per-product user-data directories outside the install path.
3. The desktop launcher starts the IDIOS host and opens the system browser. The Web UI is served by IDIOS. A separate native WebView shell is deferred.
4. Shelf and Viraz start lazily and independently. CLI is an adapter over IDIOS application services.
5. IDIOS generates a signed product lock manifest with exact product versions, build IDs, contract IDs/versions, artifact paths, sizes and digests. Viraz owns its Nodecode pin and supplies that identity in its own runtime descriptor/metadata.
6. Providers support the current and previous contract major for 12 months. Deprecation requires one full minor release with warnings and at least 90 days notice. Removal waits for the support window except urgent documented security fixes.
7. Updates are staged side-by-side, signature/digest/manifest checked, and health-tested before promotion. Keep the prior binary and manifest until the new product completes a successful start and data-integrity check.
8. Product-owned migrations run only in the owning product. Migrations are additive/forward-only within the supported upgrade path. A non-reversible migration requires a product-owned snapshot first.
9. If a staged runtime fails readiness, restore the previous runtime binary/manifest. Do not automatically reverse a destructive database migration; restore its pre-update snapshot or apply an owner-issued forward fix.
10. A mismatched or unavailable optional runtime disables only its integration and does not block IDIOS startup or unrelated features.

## Clarification — integrated UI asset generation (ADR-0033)

When a product release contains an integrated browser UI, its UI manifest path/size/SHA-256 and `idios.integrated-ui` contract version are pinned by the signed product lock. The running product descriptor must report the same manifest digest. IDIOS verifies every asset before mounting the UI. The runtime binary, descriptor, manifest and asset set are promoted or rolled back together as one product integration generation. A product without a UI manifest remains API-only in the integrated browser. See [ADR-0033](ADR-0033-integrated-ui-asset-contract.md).

## Clarification — additional product contract pins (ADR-0035)

The IDIOS host's independently versioned public contracts are pinned in `host.supported_contracts`. The primary `contract_id`/`contract_version` pair in each external product lock entry continues to pin `idios.product-integration` 1.0.0. A Shelf/Viraz product may advertise additional independently versioned public contracts in its descriptor `supported_contracts`; the signed lock records those in `additional_contracts` as exact `contract_id`/`contract_version` pairs. When IDIOS advertises `idios.product-profiles` 1.0.0, the lock pins it in `host.supported_contracts`; when Shelf or Viraz advertises that contract, the lock pins it in that product's `additional_contracts`. IDIOS enables profile catalog/binding/multi-profile restore operations only when the descriptor and signed lock agree and the version falls within the tested compatibility range. A mismatch disables profile-management operations without silently changing the selected profile or disabling unrelated core/runtime features where they remain compatible.

The optional `additional_contracts` field is defined in [product-runtime-manifest.schema.json](../../schemas/product-runtime-manifest.schema.json). The profile contract and its lifecycle are normative in [ADR-0035](ADR-0035-product-profile-lifecycle-and-workspace-bindings.md) and [Product Profile Management](../contracts/profile-management.md).

## Clarification — signed launch identity and live runtime discovery (ADR-0038)

New integrated product lock manifests use schema 1.2.0 and are detached-signed over RFC 8785 canonical JSON with Ed25519. IDIOS verifies signatures only against the public keys embedded in its trusted release verifier. Each Shelf/Viraz lock entry pins the actual process executable and, for managed runtimes, the application entrypoint by exact package-relative path, size and SHA-256. The product descriptor shape remains unchanged; providers advertise `idios.product-runtime-identity` 1.0.0 and expose `GET /.well-known/runtime-identity.json` over private IPC. IDIOS obtains the live peer process ID from the OS, verifies its process image against the lock, and compares product/runtime identity responses on the same connection. Schema 1.0.0/1.1.0 locks remain parseable for migration but do not authorize a new integrated runtime attachment. See [ADR-0038](ADR-0038-product-runtime-identity-and-discovery-integrity.md) and [Runtime Identity Contract](../contracts/runtime-identity.md).

## Clarification — lock generation and anti-rollback (ADR-0038)

Schema 1.2.0 includes a monotonic unsigned-64-bit `lock_generation`, persisted in IDIOS installation control metadata together with the active lock digest. Replaying a lower lock generation or presenting a different lock digest with the same generation is rejected. A deliberate rollback does not replay the old signed manifest: it creates a fresh product lock, signed by the active trusted key, with a higher lock_generation that pins the previously known-good product artifacts and launch identities. Runtime release rollback remains side-by-side and product-local.

## Consequences

- The integrated release is an explicit tested version set, not a collection of floating latest dependencies.
- Each product must expose health/readiness, product identity, contract compatibility and build identity.
- Update and rollback tests become release gates.

## Related documents

- [ADR-0013: Cross-product contract versioning](ADR-0013-cross-product-contract-versioning.md)
- [ADR-0015: Supervised local runtimes](ADR-0015-separate-product-runtimes.md)
- [Release and Update Policy](../architecture/release-and-update.md)
- [Product runtime manifest schema](../../schemas/product-runtime-manifest.schema.json)

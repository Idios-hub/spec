# Product Release, Compatibility, Update, and Rollback Policy

**Status:** ACCEPTED  
**Date:** 2026-12-29

## 1. Product release unit

IDIOS, Shelf, and Viraz remain independently versioned and releasable products. The IDIOS integrated distribution is a tested composition of exact product artifacts, not a source-code merge.

The default IDIOS integrated installation contains:
- the IDIOS host and Web assets;
- a compatible Shelf local-runtime package and its Reader UI assets plus build-bound UI manifest;
- a compatible Viraz Rust host package; an integrated Viraz Web UI is optional per release and is included only with its own verified UI manifest;
- the Viraz-selected Nodecode runtime artifact(s), pinned and verified by Viraz;
- a machine-readable product lock manifest.

Optional products can be disabled. Their binaries may be omitted only in a custom/minimal installation; the default integrated installer includes them so the integrated experience works offline after installation.

The desktop launcher starts only the IDIOS host. Shelf and Viraz start lazily. The system browser opens the IDIOS Web UI. A separate native WebView shell is deferred and is not required for the initial desktop architecture.

## 2. Product lock manifest

The manifest records:
- IDIOS product version, build ID, and supported platform;
- exact Shelf and Viraz product versions and build IDs; exact profile-management contract compatibility is checked independently from the base runtime/IPC contract;
- exact integration contract IDs/versions and tested compatibility ranges; `host.supported_contracts` pins the public contracts provided by the IDIOS host, the primary product `contract_id`/`contract_version` pair pins `idios.product-integration`, and product `additional_contracts` pins any additional advertised APIs such as `idios.product-profiles` 1.0.0;
- runtime package artifact path, size and SHA-256;
- for each Shelf/Viraz runtime, a launch identity that pins the exact package-relative executable path/size/SHA-256 and, for managed-host products, the separate application-entrypoint path/size/SHA-256; optional OS signer identities are additional constraints, never a substitute for digests;
- for each product exposing an integrated UI, UI manifest path, size, SHA-256, `idios.integrated-ui` contract ID/version and exact asset inventory digest binding;
- Nodecode upstream tag, commit, asset identity/digest and Cell compatibility version (owned by Viraz);
- minimum OS versions and runtime prerequisites;
- schema/data migration ranges and required backup version.

The manifest is generated during release. Schema 1.2.0 is required for new integrated Shelf/Viraz runtime admission and carries UUIDv7 lock_id, monotonically increasing unsigned-64-bit lock_generation, issued_at, exact launch identities and runtime-identity contract pins. It is detached-signed using Ed25519 over RFC 8785 canonical JSON plus the fixed IDIOS-PRODUCT-LOCK/v1 domain prefix. The signature key_id is resolved only from the public-key trust store embedded in the installed IDIOS release verifier; a key delivered only by the lock is never trusted. The installation control plane persists the active lock digest/highest lock_generation and rejects old-lock replay or a changed lock under the same generation. Every promotion or rollback must issue a newly signed lock with a higher generation; binary rollback points to an earlier product artifact through the new lock. The private signing key remains with the trusted release/updater authority and is never shipped in the IDIOS runtime; the rollback package carries the pre-signed new lock. The installation control-plane generation state is stored in private installation metadata conforming to [product-runtime-lock-state.schema.json](../../schemas/product-runtime-lock-state.schema.json), outside product-profile backups; it is committed only after runtime identity/readiness succeeds, never wraps/resets silently, and fails closed if missing or corrupt. Schema 1.0.0/1.1.0 remains readable for inspection/migration but cannot authorize integrated product runtime attachment. The signature, lock, package digest, launch executable and managed application entrypoint are validated before runtime launch and after update. If IDIOS advertises `idios.product-profiles` in its host descriptor, the signed lock MUST pin that exact contract ID/version in `host.supported_contracts`. If Shelf/Viraz advertises it in a product descriptor, that product's signed lock entry MUST pin the same exact pair in `additional_contracts`. The descriptor and lock versions must match before IDIOS enables profile-management operations. The IDIOS host verifies the bound UI manifest and complete asset inventory before exposing any integrated browser UI; its routes, cache, CSP, and runtime/UI atomic rollback follow [ADR-0033](../decisions/ADR-0033-integrated-ui-asset-contract.md). A product without a UI manifest is API-only in the integrated browser. An unknown or mismatched required artifact disables only the affected integration.

## 3. Compatibility rules

- Public contracts use SemVer.
- Providers support the current and previous major version for 12 months after a major release.
- Consumers publish supported major versions and tested minor ranges.
- IDIOS release pins exact provider builds even when the contracts are compatible.
- Additive optional fields and new capabilities are MINOR; removing/renaming/changing semantics of an existing operation or required field is MAJOR.
- A consumer MUST ignore unknown optional fields and MUST reject unknown security-sensitive enum values.
- Contract deprecation requires one full minor release with warnings and at least 90 days notice. Removal waits until the previous-major support window ends, except documented urgent security fixes.
- No product silently updates another product outside its declared compatibility range.

## 4. Installation and update

1. Download into a staging directory; never overwrite the running binary in place.
2. Verify the IDIOS host's trusted release root; verify the detached product-lock signature and schema; verify package SHA-256, product ID/platform, launch executable and managed entrypoint digests, optional pinned platform signer, UI manifest and every declared UI asset digest.
3. Verify the product/contract compatibility set before activation.
4. Acquire the product profile lock and stop only the product being updated after it has flushed writes and completed its own snapshot check.
5. Run the owner product's migrations. IDIOS never executes Shelf or Viraz private migrations.
6. Start the staged runtime only from its absolute locked executable path (no shell/PATH lookup), verify the actual connected IPC peer process image and OS-observed managed-host application entrypoint against the signed lock, compare same-connection product/runtime-identity descriptors, then perform health/readiness, UI route/entrypoint and data-integrity checks; atomically promote the runtime plus descriptor/UI manifest/assets only after every required check succeeds.
7. Keep the previous binary and manifest until the updated runtime has completed a successful launch and integrity check.
8. If launch/health, UI integrity or route validation fails, restore the previous complete product generation (runtime, descriptor, UI manifest and assets) through a newly signed higher-lock_generation manifest that pins those previous artifacts; do not replay the older signed manifest. Do not automatically reverse a destructive data migration; restore the pre-update snapshot or run a forward-fix migration owned by that product.
9. Report update progress, failure, and rollback accurately. Never claim success on download completion alone.

## 5. Data and rollback

Migrations are additive/forward-only within a supported upgrade path. A migration that cannot be safely reversed MUST take a product-owned snapshot first. Each product owns its schema version and migration runner. Backups and exports remain readable according to the product's declared compatibility window.

## 6. Desktop and runtime lifecycle

IDIOS is installed as the primary desktop application plus a launcher. The launcher ensures the local host is running and opens the system browser. CLI is a client of the same IDIOS application services. The default IDIOS listener is loopback-only.

Shelf and Viraz packages are installed side-by-side under a versioned application runtime directory, not mixed into IDIOS Go packages. User data is stored in each product's separate user-data directory, outside the installation directory. Updates never overwrite user data.

## 7. Release evidence

Before an IDIOS integrated release:
- all bundled product signatures/digests and the product manifest validate;
- each product's required contract conformance suite passes, including `idios.product-profiles` 1.0.0 before multi-profile integration is enabled;
- standalone launch and IDIOS-attached launch use the same local product profile;
- offline launch works without fetching packages;
- a failed optional runtime does not prevent IDIOS startup;
- update rollback is exercised with old user data;
- benchmark reports match the supported platform matrix.

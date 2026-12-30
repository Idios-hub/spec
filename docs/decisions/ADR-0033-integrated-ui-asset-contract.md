# ADR-0033: Verified integrated UI assets, routing, cache, CSP, and rollback

- **Status:** Accepted
- **Date:** 2026-12-30
- **Decision owners:** IDIOS system specification; Shelf and Viraz own their UI build outputs
- **Related:** ADR-0013, ADR-0015, ADR-0020, ADR-0023, ADR-0032; CPD-009
- **Contracts:** `idios.product-integration` 1.0.0 and `idios.integrated-ui` 1.0.0

## Context

The Product Integration Contract already gives IDIOS ownership of the global shell and same-origin routing, while Shelf and Viraz own their respective UI source and feature behavior. The contract pins product versions but does not yet define the integrated UI manifest, per-asset integrity, content-addressed URLs, browser caching, Content Security Policy (CSP), route conflict rules, or UI/runtime rollback coupling.

Viraz's current product specification defines Voice, Desktop, and CLI as peer interfaces but does not require a Web UI in every release. Shelf has an integrated Reader surface. The UI contract therefore needs to support a product with no integrated Web surface without weakening the rules for a product that does expose one.

## Decision

Adopt a versioned `idios.integrated-ui` contract and a product-owned, machine-readable UI asset manifest. Integrated UI remains optional per product release. Whenever a product exposes an integrated UI surface, the signed IDIOS product lock, the product runtime descriptor, and the UI asset manifest MUST identify the exact same product build and UI-manifest digest.

IDIOS hosts the HTML document, global navigation, same-origin route dispatch, session hand-off, CSP, and asset-serving boundary. A product supplies only a mountable UI entrypoint and its enumerated static assets. It does not supply or control a top-level HTML document, origin, CSP, global route table, or browser credential.

## 1. Product and route ownership

The v1 route ownership is fixed:

| Product | UI route prefix | API proxy prefix | Static asset prefix |
|---|---|---|---|
| Shelf | `/shelf` | `/api/integrations/shelf/` | `/integrations/shelf/{build_id}/sha256/{digest}/` |
| Viraz | `/viraz` | `/api/integrations/viraz/` | `/integrations/viraz/{build_id}/sha256/{digest}/` |

- IDIOS owns `/`, global navigation, authentication, workspace/profile selection, cross-product navigation, error pages, and all host/API/security-reserved prefixes such as `/api`, `/auth`, `/integrations`, and static host assets.
- Shelf owns the feature route subtree under `/shelf`. Viraz owns the feature route subtree under `/viraz` only when its release supplies a valid integrated UI manifest.
- Product route prefixes are reserved by the host and cannot be changed or widened by a runtime response. Routes must match a path-segment boundary; `/shelfish` is not inside `/shelf`.
- A product UI may not claim another product's route, the root route, an IDIOS host route, or an API prefix. Route collisions fail closed.
- The HTML shell and integration mount element are always served by IDIOS. A product UI is loaded as a module/stylesheet entrypoint into the host-owned mount; it cannot replace the top-level document, global navigation, or browser origin.
- Direct navigation and reload under a product route return the IDIOS host shell, which performs the same build and authorization checks as an in-app navigation.

## 2. UI asset manifest

The product package contains one `ui-manifest.json` conforming to [integrated-ui-asset-manifest.schema.json](../../schemas/integrated-ui-asset-manifest.schema.json). It identifies:

- `manifest_version`;
- `product_id`, `product_version`, and immutable `build_id`;
- `idios.product-integration` contract ID/version;
- `idios.integrated-ui` contract ID/version;
- the one fixed route prefix and API proxy prefix for that product;
- one or more module/stylesheet entrypoints;
- the complete transitive static asset inventory: every JavaScript module/chunk, stylesheet, worker, font, image, WASM and local data asset reachable from those entrypoints;
- a fixed host security profile identifier.

Each asset entry declares its safe package-relative path, exact byte size, SHA-256 digest, content type, and role. The manifest MUST enumerate the complete reachable asset closure, including dynamically imported chunks, CSS `url()` resources, PDF.js worker files, WASM, fonts, and images. A product may not load unlisted local files or external-origin scripts, styles, workers, fonts, images, frames, or application data endpoints from its integrated UI.

The manifest contains no arbitrary URL, file path outside its package root, HTML document, service-worker entrypoint, shell command, CSP directive, origin allowlist, or authorization grant. Asset paths are relative package paths; traversal, absolute paths, backslashes, encoded separators, duplicate paths, and case-colliding paths are rejected.

The manifest is generated from the final release build, not authored as an independent estimate. An entrypoint reference must resolve to an asset of the matching role. Every referenced asset must exist and match both declared size and SHA-256 before the UI is activated.

## 3. Integrity and trust chain

Four records must agree before the host exposes an integrated UI:

1. **Signed product lock manifest:** schema version 1.1.0 pins the UI manifest's package-relative path, byte size, SHA-256, UI contract ID and UI contract version for that exact product build. Schema version 1.0.0 remains valid for API-only product bundles and MUST NOT contain the new UI-manifest field.
2. **Product runtime descriptor:** the existing `supported_contracts` array advertises `idios.integrated-ui` at the exact supported version. This is an additive use of an existing descriptor field; the `idios.product-integration` 1.0.0 descriptor schema is not changed.
3. **Integrated UI runtime descriptor:** when `idios.integrated-ui` is advertised, the product serves `GET /.well-known/integrated-ui.json` over private IPC. The response follows [integrated-ui-runtime-descriptor.schema.json](../../schemas/integrated-ui-runtime-descriptor.schema.json) and reports the exact product ID/version/build ID, UI contract ID/version and manifest SHA-256.
4. **Product UI asset manifest:** its product ID, product version, build ID, product-integration contract version, UI contract version, route/API prefixes and asset inventory match the signed lock and both runtime descriptors.

The signed release lock and product artifact provenance establish the trust root. The UI manifest digest is bound by the lock; each asset digest is then verified against bytes extracted from that exact product artifact. The two runtime descriptors are authenticated-peer metadata, not signatures; neither can override the signed lock.

Before activation, the IDIOS host verifies the release signature/provenance where provided, artifact digest, manifest digest, every declared asset's size/digest, MIME allowlist, safe paths, entrypoint references, contract compatibility, and exact build identity. The host may compute browser Subresource Integrity values from verified asset bytes for script/style entrypoints. Dynamic module/chunk URLs are content-addressed and served only from the verified package inventory.

If the product lock contains no UI manifest, the product has no integrated UI surface in that release. If any required record is missing or disagrees, the affected product UI is not mounted. IDIOS reports `integration_ui_unavailable` or `integration_ui_integrity_failed` with a safe diagnostic; it does not fetch an unpinned latest bundle or fall back to another build. The product's non-UI API/runtime may remain available if its separate health and compatibility checks pass.

### Current product lock schema

The original UI pinning decision introduced product lock schema 1.1.0. New integrated Shelf/Viraz runtime admissions now use schema 1.2.0 under [ADR-0038](ADR-0038-product-runtime-identity-and-discovery-integrity.md). Schema 1.2.0 is a strict additive superset for these release fields: it preserves the schema 1.1.0 UI manifest and `additional_contracts` pins and adds signed lock identity, monotonic `lock_generation`, exact launch-image pins and the `idios.product-runtime-identity` contract. The UI manifest/asset integrity rules in this ADR are unchanged. Schema 1.1.0 remains readable for compatibility/migration but cannot authorize a new integrated runtime attachment under CPD-014.

## 4. Asset URL and HTTP response contract

Every asset is exposed only through the IDIOS host using a build- and digest-addressed URL:

`/integrations/{product_id}/{build_id}/sha256/{asset_sha256}/{asset_path}`

The URL is constructed by IDIOS from a verified manifest entry, never supplied as an arbitrary URL by the product. It is stable for exactly those bytes; changed bytes must have a new digest URL. The route resolves only to the matching file inside the selected verified package.

Successful asset responses MUST include:
- the manifest-declared `Content-Type`;
- exact `Content-Length`;
- strong `ETag: "sha256-{asset_sha256}"`;
- `X-Content-Type-Options: nosniff`;
- `Cross-Origin-Resource-Policy: same-origin`;
- `Cache-Control: private, max-age=31536000, immutable, no-transform`.

The host does not dynamically compress, minify, rewrite, transcode, or otherwise transform an asset after its digest has been verified. Pre-compressed variants, if ever shipped, are separate manifest assets with their own size/digest and explicit content-coding selection. Unknown MIME types, executable HTML, or content-type mismatch are rejected. The asset endpoint does not expose directory listings or filesystem paths and does not add CORS headers.

The URL includes both product build and content digest, so updated assets do not overwrite bytes addressed by an older cached URL. The host may garbage-collect a prior asset only after no active release, rollback-eligible release, or live UI session can reference it.

## 5. Cache policy and session hand-off

| Resource | Required cache policy |
|---|---|
| Hashed UI assets | `private, max-age=31536000, immutable, no-transform` |
| IDIOS HTML shell / product mount bootstrap | `no-store` |
| UI asset manifest / product descriptor | `no-store` |
| Integration-session descriptor | `no-store`, `Vary: Cookie` |
| Product API responses | `no-store` by default; a product endpoint may define a stricter, explicit cache contract |

- Long-lived caching applies only to content-addressed, integrity-verified static bytes. The browser never uses a mutable "latest" asset URL.
- User/profile/session-dependent bootstrap data is not cached by browser, service worker, or shared cache.
- Session hand-off is server-mediated through the authenticated IDIOS origin. The descriptor contains only non-secret presentation context such as product/build identity, selected profile ID, locale, enabled UI capabilities and route state. It contains no bearer grant handle, IPC credential, provider secret, raw path, or cross-product authorization token.
- The descriptor is held in page memory only. It is not placed in URLs, query strings, fragments, localStorage, sessionStorage, IndexedDB, service-worker caches, or logs. API authorization is enforced by the IDIOS host on each request; UI bootstrapping does not create workspace authority.
- Integrated product bundles MUST NOT register or ship a service worker. The IDIOS host does not emit `Service-Worker-Allowed` for integrated assets. Standalone product PWAs remain separate origins and may use their own service-worker scope under their own standalone architecture.
- Logout, profile switch, host-session revocation, product shutdown, or integration-build promotion invalidates the page integration session and requires a fresh host-mediated hand-off.

## 6. CSP and browser security

The IDIOS host is the sole authority that emits the final enforced CSP for an integrated route. A product manifest cannot request arbitrary CSP directives or add remote origins. The v1 integrated UI is local-only and same-origin.

The baseline policy is:

`default-src 'self'; script-src 'self'; style-src 'self'; img-src 'self'; font-src 'self'; connect-src 'self'; worker-src 'self' blob:; frame-src 'none'; object-src 'none'; base-uri 'self'; form-action 'self'; frame-ancestors 'none'`

- No `unsafe-inline`, `unsafe-eval`, remote origin, wildcard origin, data-script, plugin object, or third-party iframe is permitted.
- Any provider/network interaction is made by the owning local product/backend through its separately authorized provider adapter; browser UI code does not contact remote AI/provider endpoints directly.
- PDF.js and other local workers must be declared in the manifest and loaded from verified same-origin assets or host-approved blob workers. Worker response bytes receive their own content type, digest and CSP treatment.
- CSP changes are host security decisions. A future requirement for another source, scheme, frame or inline mechanism needs a separate ADR/security review; it is not negotiated from an untrusted product manifest.
- The host also applies same-origin/Host/Origin checks, CSRF protections for mutations, and the browser policy headers required by the existing local host contract.

## 7. Build, route and API compatibility

- The UI manifest's product ID/version/build ID must exactly match the product runtime artifact selected by the signed product lock.
- The UI contract version must be within the IDIOS host's declared supported range. The product-integration contract version remains checked independently; UI compatibility does not replace API compatibility.
- The host serves only assets whose `build_id` and SHA-256 are in the currently selected lock generation. It does not mix UI assets across product builds.
- A UI can call only the product's same-origin API prefix declared by this contract. The IDIOS host validates the authenticated browser session, anti-CSRF and origin rules, then proxies the request over private OS IPC. Browser JavaScript never receives IPC endpoints, socket/pipe handles or OS peer credentials.
- Host navigation and product route ownership are separate. A product may own feature pages beneath its fixed prefix but may not claim IDIOS shell navigation, workspace selection, global dialogs, sign-in or another product's routes.
- A product that has no UI manifest remains API-only; the host does not infer a UI bundle from files that happen to exist in its installation directory.

## 8. Update and rollback

A product runtime and its integrated UI manifest/assets form one release unit for that product. Each product can be updated independently of the other products, but its runtime, descriptor, UI manifest and all assets are promoted as one atomic integration generation.

1. Install the new version into a side-by-side staging directory; never overwrite active assets in place.
2. Verify the signed lock, artifact, UI manifest, asset inventory and descriptor equality before exposure.
3. Start/check the new runtime and contract health separately. Confirm UI route/entrypoint/asset readiness without mixing it with the old generation.
4. Atomically switch the active product generation (runtime + descriptor + UI manifest + asset inventory) only after required checks pass.
5. Existing pages bound to the old generation receive a safe `409 integration_build_changed` on the next proxied interaction, discard their in-memory session descriptor, and reload through the IDIOS shell. They must not continue sending old UI requests to a new runtime.
6. If staging, verification, startup, or UI integrity checks fail, keep or restore the prior runtime+UI generation together. Do not retain a new runtime with old assets or a new asset tree with an old runtime.
7. Keep the prior complete generation and its assets until the existing release/rollback policy declares them no longer rollback-eligible. Do not roll back one product because another independent product failed.

If the product runtime itself is healthy but its UI manifest is absent/incompatible, IDIOS may keep the API/CLI integration active while disabling only the browser UI surface. If the runtime and UI build are mismatched, the UI is always disabled.

## 9. Alternatives considered

| Alternative | Decision | Reason |
|---|---|---|
| Load floating `latest` product assets | Rejected | Runtime and UI may silently diverge; impossible to reproduce or rollback reliably. |
| Let product runtime serve arbitrary static files directly to browser | Rejected | Bypasses the host's integrity, route, cache and origin controls. |
| Import product UI source/components into IDIOS build | Rejected | Couples source languages/releases and recreates private package dependencies. |
| Share one mutable asset directory and overwrite files on update | Rejected | Existing pages/cache can mix bytes across versions; rollback becomes unreliable. |
| Let each UI declare its own CSP or external origins | Rejected | Product bundle must not weaken the host's security boundary or create hidden network egress. |
| Cache HTML/session bootstrap for speed | Rejected | Couples cached UI to stale session/profile/build state and risks leaking user-specific state. |

## Consequences

- Product UI remains independently built and versioned while IDIOS retains a single origin and global shell.
- Each UI-enabled product release must publish a complete manifest and asset inventory. Products with no Web surface need not fabricate one.
- Integrity validation happens before assets are exposed; the host never trusts a runtime's self-reported digest without the signed release-lock binding.
- Same-origin routing and local-only CSP constrain browser egress and preserve the accepted private IPC boundary.
- Immutable cache URLs permit long-lived private caching without stale-build mixing; app shells and session state remain uncached.
- Rollback keeps a product's runtime and UI generation together.
- CPD-009 is resolved as a specification decision. Bundle build integration, asset verification, actual CSP/browser tests, update/rollback conformance and SRI validation remain pending.
- This ADR does not claim that Shelf or Viraz currently produce an integrated UI asset manifest or that any platform has passed these checks.

## References

- [MDN — Subresource Integrity](https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Subresource_Integrity)
- [MDN — Content Security Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP)
- [MDN — CSP worker-src](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/worker-src)
- [MDN — CSP object-src](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/object-src)
- [MDN — Service-Worker-Allowed](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Service-Worker-Allowed)
- [RFC 8246 — HTTP Immutable Responses](https://www.rfc-editor.org/rfc/rfc8246.html)
- [RFC 9111 — HTTP Caching](https://www.rfc-editor.org/rfc/rfc9111.html)


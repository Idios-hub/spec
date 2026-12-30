# ADR-0032: Canonical Shelf deep links and deterministic resolution

- **Status:** Accepted
- **Date:** 2026-12-30
- **Decision owners:** IDIOS system specification; Shelf owns link identity and resolution
- **Related:** ADR-0012, ADR-0015, ADR-0016, ADR-0020, ADR-0025, ADR-0031; CPD-008
- **Contract:** `idios.product-integration` 1.0.0

## Context

Shelf already names deep-link forms for documents, annotations, and quotes. The contract does not define the canonical profile binding, OS scheme ownership, standalone versus integrated navigation, browser/PWA fallback, stale/deleted targets, or the resolver's authorization and failure behavior.

The same Shelf-owned object may be reached from standalone Shelf, the IDIOS integrated UI, a desktop URI activation, or a Shelf web/PWA route. These entry points must converge on one owner-side resolver without turning a URI into an access credential or introducing competing object identities.

## Decision

Adopt one canonical `shelf://` URI namespace owned and resolved by Shelf. IDIOS stores canonical Shelf URIs as references but renders integrated links through its own same-origin route. Standalone Shelf desktop registers the OS protocol handler. Standalone Shelf web/PWA resolves only within its currently attached Shelf profile; browser-only IndexedDB profiles are not implicitly connected to desktop profiles.

The v1 resolver supports `document`, `annotation`, and `quote`. Bookmark navigation is represented by a document link with a page; a separate bookmark URI is deferred. `ai-job` is not a cross-product v1 deep-link type; future Shelf-local job links require a separately defined contract and must not be interpreted as Viraz task IDs.

## 1. Canonical identity and URI grammar

A Shelf object reference is the tuple:

`(product_id="shelf", profile_id, object_type, object_id)`

Both profile and object IDs are UUIDv7. A path, display name, checksum, deep link, URL, or browser handle is not an object identity and does not grant access.

Canonical v1 forms:

| Target | Canonical URI |
|---|---|
| Document | `shelf://document/{document_id}?profile_id={profile_id}&page={zero_based_page}` |
| Document at saved position | `shelf://document/{document_id}?profile_id={profile_id}` |
| Annotation | `shelf://annotation/{annotation_id}?profile_id={profile_id}` |
| Quote | `shelf://quote/{quote_id}?profile_id={profile_id}` |

Rules:

- Every newly emitted or stored canonical URI MUST include `profile_id`. The profile ID binds the object reference to the correct Shelf library; it is not secret and it is not authorization.
- A document's optional `page` is a non-negative decimal, zero-based page index. If omitted, Shelf opens at the saved reading position, or page zero when no progress exists.
- Annotation and quote links derive their parent document and position from the owner record. They do not accept caller-supplied document IDs, page indexes, text excerpts, or arbitrary anchors.
- Query parameter ordering is not significant on input. Canonical serialization uses `profile_id` first and `page` second. Duplicate parameters, unknown parameters, empty values, fragments, credentials, ports, extra path segments, percent-encoded path separators, path traversal, noncanonical UUIDs, and unsupported resource types are rejected.
- The scheme and resource type are lowercase. The URI is navigation-only; it cannot encode a write, delete, export, provider call, command, or arbitrary action.
- A URI containing no `profile_id` is accepted only as a legacy form. It resolves automatically only when exactly one accessible Shelf profile exists for the current OS owner. With multiple profiles the resolver returns `409 profile_selection_required`; it never guesses from the currently selected profile. New links never omit the profile.
- The resolver MUST NOT search every profile for a matching object ID, infer a profile from a path, or silently substitute another profile.
- A page index outside the current document page count returns `422 deep_link_location_invalid`; the UI may offer an explicit open-at-saved-position action, but it does not silently clamp or reinterpret the target.

## 2. Owner-side resolution API

Shelf exposes:

| Method | Path | Purpose |
|---|---|---|
| POST | `/v1/deep-links/resolve` | Parse and resolve one canonical or supported legacy Shelf URI into a typed navigation target |

The request body follows [shelf-deep-link-resolve-request.schema.json](../../schemas/shelf-deep-link-resolve-request.schema.json). A successful response follows [shelf-deep-link-resolution.schema.json](../../schemas/shelf-deep-link-resolution.schema.json).

Resolution is a read operation: it creates no durable Operation and does not open a document, alter progress, create a reading session, or mutate the target. The caller performs the normal open/navigation action after resolution. The API:

1. Authenticates the current OS peer/session and validates the requested Shelf profile.
2. Parses the URI strictly and validates resource type, UUIDv7 IDs, allowed query parameters, and page bounds.
3. Re-reads the owner-authoritative object and verifies that it belongs to the exact profile and supported resource type.
4. Resolves annotation/quote parent-document and anchor metadata only from Shelf records.
5. Returns a typed internal navigation target, not an absolute URL, filesystem path, arbitrary redirect, executable command, or bearer token.

The successful response includes the normalized canonical URI, profile/object identity, parent document identity, optional zero-based page, optional focus object, anchor-resolution state, and safe source-availability state. It contains no private source locator or full annotation/quote body. The caller fetches any displayed content through the normal owner API under current authorization.

## 3. Deterministic target behavior

| URI type | Resolved behavior |
|---|---|
| `document` | Open the document. Use the explicit page when present; otherwise saved reading progress, then page zero. |
| `annotation` | Open the owning document and navigate to the annotation's stored anchor/page. Focus the annotation in the Reader UI. |
| `quote` | Open the owning document at the quote's stored source anchor/page and focus the quote/source panel. |

Anchor behavior:
- `exact`: the stored anchor resolves against the current document representation.
- `recovered`: Shelf's documented anchor-recovery logic identifies an approximate location; the UI MUST show that the location was recovered rather than exact.
- `unavailable`: the object still exists but its position cannot be safely located. Open the parent document at saved progress (or page zero) and show the target item as location-unavailable; never invent a page from text similarity alone.

Document bytes are immutable after commit under ADR-0031. A link therefore cannot silently resolve against a different content version under the same document ID.

## 4. OS URI registration and desktop activation

- Shelf is the **only first-party product** that registers the `shelf` OS URI scheme. IDIOS must not register a competing handler for the same scheme.
- The Shelf desktop package registers `shelf://` through the platform's supported per-user or app-package URI activation mechanism on supported desktop platforms. The packaged launcher receives the URI as one untrusted argument, validates it, and forwards a parsed intent to the Shelf application/runtime. It must not interpolate the URI into a shell command.
- A URI activation starts Shelf or attaches to the existing Shelf profile runtime under the accepted single-writer rules. It then invokes the owner-side resolver and navigates to the typed target.
- The handler performs no privileged action beyond opening/navigation. URI activation never bypasses OS peer authentication, profile ownership, Shelf authorization, or current document availability.
- If another application has become the OS default handler, or the handler is not installed, the OS may route the URI elsewhere or fail to launch Shelf. The URI does not contain content or credentials; the user can reinstall/select Shelf as the handler or use an IDIOS integrated route.
- The OS scheme association is a dispatch mechanism, not a proof of sender identity or an exclusive reservation. Shelf validates all received values as untrusted input.

Platform registration references:
- Windows packaged and unpackaged applications use the applicable URI activation/registration mechanism documented by Microsoft.
- macOS declares supported custom URL schemes in the application URL Types registration.
- Linux desktop packages declare `x-scheme-handler/shelf` in the desktop entry and use the desktop environment's URI dispatch mechanism.

## 5. IDIOS integrated same-origin route

IDIOS does not send its own browser UI through an external `shelf://` activation. It renders same-origin internal routes:

| Route | Purpose |
|---|---|
| `/shelf/open/document/{document_id}?profile_id={profile_id}&page={page}` | Open a Shelf document in the integrated Reader |
| `/shelf/open/annotation/{annotation_id}?profile_id={profile_id}` | Open and focus an annotation |
| `/shelf/open/quote/{quote_id}?profile_id={profile_id}` | Open and focus a quote |

- These are IDIOS host-owned browser routes, not Shelf IPC URLs and not Shelf API routes.
- IDIOS verifies its own authenticated browser/session and applies its same-origin, Host/Origin, CSRF, and route rules. The host resolves the target through Shelf's private OS IPC API; browser JavaScript never receives the IPC endpoint or private runtime credentials.
- The route's tuple is converted to the canonical Shelf URI semantics and resolved by Shelf. IDIOS does not duplicate target-resolution logic or inspect Shelf storage.
- IDIOS creates internal links from its stable cross-product reference fields. It does not derive profile identity from the browser's current selection when the reference already supplies a profile ID.
- If Shelf is unavailable or incompatible, IDIOS renders a retryable Shelf-unavailable state; it must not report the object as deleted or create an IDIOS-owned substitute.
- Refreshing or directly navigating to an integrated route must return the IDIOS application shell and repeat authorization/resolution; a client-side-only route is insufficient.

## 6. Standalone Shelf browser and PWA behavior

- A standalone Shelf web/PWA shell uses same-origin relative routes: `/open/document/{document_id}?profile_id={profile_id}&page={page}`, `/open/annotation/{annotation_id}?profile_id={profile_id}`, and `/open/quote/{quote_id}?profile_id={profile_id}`.
- The browser shell calls its authorized Shelf application adapter and uses the same canonical resolver semantics. Direct navigation/reload must resolve the route from durable profile data.
- The route resolves only against a profile explicitly attached to that Shelf application origin/session. A browser-only IndexedDB profile is a separate profile; it does not implicitly open, merge, or synchronize a desktop/native Shelf profile.
- If the required native profile is not connected to the browser shell, show a clear profile-unavailable state and offer an explicit supported connect/import workflow. Do not silently use a browser profile with a matching document ID.
- A browser with no `shelf` protocol handler cannot be guaranteed to open a `shelf://` URI. Link-producing UI must provide a copy-link action and, when running in IDIOS, an integrated same-origin route. There is no public/hosted HTTP fallback service in v1.

## 7. Missing, deleted, unavailable, and unauthorized targets

The resolver uses RFC 9457 Problem Details and these stable codes:

| HTTP | Code | Required behavior |
|---|---|---|
| 400 | `deep_link_invalid` | Malformed URI, duplicate/unknown parameters, invalid UUID or prohibited syntax; do not navigate. |
| 403 | `deep_link_access_denied` | Authenticated peer lacks current access; disclose no target content or private metadata. |
| 404 | `profile_not_found` / `object_not_found` | Profile is not in the caller's accessible namespace or object is unknown; do not search other profiles. |
| 409 | `profile_selection_required` | Legacy URI omitted profile ID and multiple accessible profiles exist; ask the user to select one explicitly. |
| 410 | `object_deleted` | A known deletion tombstone exists; show a deleted/stale reference state and do not resurrect content. |
| 410 | `parent_document_deleted` | An annotation/quote target's parent document has been deleted; show the stale target without content. |
| 422 | `unsupported_deep_link_type` / `deep_link_location_invalid` | URI type or requested page/location is unsupported or invalid. |
| 503 | `shelf_unavailable` / `profile_unavailable` | Shelf runtime/profile is temporarily unavailable; offer retry and do not mark the object deleted. |

A managed object whose record still exists but whose external source is missing, offline, or awaiting renewed OS permission is a successful metadata resolution with `source_availability` set to the corresponding safe enum. The UI opens Shelf's missing-source/permission-recovery state. It never exposes the raw path or silently imports/relinks the file.

The resolver returns 404 for unknown or inaccessible object identities so callers cannot use it to enumerate another profile. A deleted result is returned only when Shelf has an owner-authoritative tombstone for the exact profile/object pair. If deletion happens after resolution and before open, the subsequent open operation rechecks authorization and object state and returns the same defined 404/410 behavior.

## 8. Security and privacy requirements

- Deep links are references, never capabilities. Possession of a URI, UUID, profile ID, page, or returned resolution object grants no read/write permission.
- No access token, grant handle, capability, session credential, secret, absolute path, external URL credential, raw bookmark, or sensitive document text may appear in a URI, browser history, or resolution error.
- No `return_to`, `redirect`, arbitrary URL, file path, shell command, or command payload is accepted. The app builds its own allowlisted relative route from the typed resolution result.
- Parsing and routing MUST be allowlist-based. Encoded separators, traversal, control characters, duplicate keys, unsupported hosts/types, noncanonical IDs, and oversized URIs are rejected.
- The OS activation argument is untrusted. Do not shell-expand it; do not auto-open remote URLs or execute embedded actions.
- IDIOS's route remains same-origin and passes the normal browser authentication/CSRF/origin checks. Shelf's API independently authorizes the target.
- Links may be logged only in redacted form (resource type and correlation IDs); analytics and logs must not include full URIs when they can reveal user activity.

## 9. Alternatives considered

| Alternative | Decision | Reason |
|---|---|---|
| IDIOS and Shelf both register `shelf://` | Rejected | Creates handler conflicts and ambiguous ownership. Shelf owns the Reader namespace; IDIOS uses its own same-origin route. |
| Put profile selection in the active app state only | Rejected | A link can silently open the wrong library when profiles expand beyond the initial one-profile default. |
| Search every local profile for an object ID | Rejected | Breaks profile ownership boundaries and creates a cross-profile enumeration channel. |
| Use raw filesystem paths or content URLs as links | Rejected | Paths are unstable locators and URLs can expose private access; the owner resolves opaque IDs. |
| Require a public HTTPS resolver service | Rejected for v1 | IDIOS/Shelf remain local-first and have no public resolver origin or required cloud service. |
| Let the browser connect directly to Shelf IPC | Rejected | Violates the accepted IDIOS same-origin proxy boundary. |

## Platform references

These references identify the supported OS registration model; they do not imply that packaged Shelf builds have been tested or registered yet.

- **Windows:** [Microsoft — Handle URI activation](https://learn.microsoft.com/en-us/windows/apps/develop/launch/handle-uri-activation) describes packaged URI-scheme activation and distinguishes packaged from unpackaged registration. The exact mechanism depends on Shelf's selected package model.
- **macOS:** [Apple — Defining a custom URL scheme for your app](https://developer.apple.com/documentation/xcode/defining-a-custom-url-scheme-for-your-app) documents custom scheme registration and warns that URI parameters must be validated and that custom schemes are not exclusive to one application.
- **Linux:** [GNOME — Integrating with GNOME](https://developer.gnome.org/documentation/guidelines/maintainer/integrating.html) describes declaring URI handlers using `x-scheme-handler/*` in the desktop file; [Debian Policy — URI scheme handlers](https://www.debian.org/doc/debian-policy/ch-opersys.html) specifies the corresponding desktop-entry MIME type convention.

## Consequences

- All first-party clients share one canonical owner-side identity and resolution path.
- Shelf owns the OS scheme and object resolution; IDIOS owns only its integrated route and session/proxy checks.
- Links survive UI redesigns and content-store path changes as long as Shelf object identity remains valid.
- Multi-profile support has a deterministic link contract without deciding the full profile lifecycle in CPD-011.
- Unsupported browsers have an honest copy/install fallback rather than a false promise of universal HTTP resolution.
- CPD-008 is resolved as a specification decision. Desktop registration, browser route, multi-profile, malformed-input and failure-state conformance remain pending.
- Product implementation and platform/browser tests are not implied by this ADR.

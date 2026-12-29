# ADR-0016: One Shelf-owned library shared by Shelf and IDIOS

**Status:** ACCEPTED  
**Date:** 2026-12-29

## Context

Shelf is an independent Reader product and is also IDIOS's integrated reading experience. The user must be able to open the same library in either product without copying PDFs, creating duplicate annotations/progress, or allowing IDIOS to access Shelf's private database.

## Decision

1. **Shelf is the sole authority for the Reader domain.** Shelf owns library/document identity, PDF import and managed content, reading sessions/progress, bookmarks, annotations, quotes, and Reader metadata.
2. **A local Shelf library has one canonical Shelf profile and one product-owned store.** Shelf owns its database, migrations, managed content directory, and library configuration. IDIOS never opens those files directly.
3. **Both product experiences attach to the same Shelf runtime/profile.** The standalone Shelf application and IDIOS integration discover or start the same per-profile runtime. A per-library lock/lease prevents competing runtime writers and concurrent migrations.
4. **IDIOS references Shelf records by stable opaque identifiers.** Use public identifiers such as `shelf:document:<uuid>`, `shelf:annotation:<uuid>`, and `shelf:quote:<uuid>`. These identifiers are not filesystem paths and do not grant access. Resolution and mutation go through Shelf's versioned API.
5. **Importing a document into Shelf creates one Shelf-managed copy by default.** Shelf may also support an explicit external-file link mode. External links remain external, can become unavailable if moved, and are not claimed as backed up unless the user includes them.
6. **IDIOS does not copy Shelf PDFs or Reader records into its own storage.** IDIOS may keep a small display snapshot (for example title and last-known update marker) alongside the opaque reference, but it is never an authoritative or editable duplicate.
7. **Shelf owns search and derived Reader data.** IDIOS can request search results through Shelf APIs or link to a Shelf result; it must not independently index private Shelf files as a competing Reader source.
8. **Integrated Shelf UI is served through the IDIOS same-origin integration route.** IDIOS supplies global navigation and cross-domain context; Shelf supplies Reader UI and operations. No private UI source import is allowed.
9. **If Shelf is unavailable, IDIOS shows linked records as unavailable or clearly stale.** It may display last-known reference metadata read-only, but it must not pretend that stale data is current or accept a write on Shelf's behalf.
10. **A browser-only PWA library is not silently the same as the desktop library.** A Shelf PWA backed only by IndexedDB is a distinct local profile until the user explicitly connects it to a Shelf host or performs a documented import/export. Automatic cross-device synchronization is not implied.

## Consequences

- Shelf's local runtime is the single writer for a given local library profile, regardless of whether the user entered from Shelf or IDIOS.
- IDIOS-to-Shelf links survive moves of managed files because they use stable IDs, not paths.
- Shelf must expose library discovery, document/annotation/quote resolution, import, search, events, and deep links in its public integration contract.
- The Shelf product must document managed import versus external link semantics and make the active library/profile visible.
- Cross-device access to a Shelf library is provided by connecting to the canonical host through the authenticated IDIOS/Shelf host path; this ADR does not create peer-to-peer or multi-master sync.

## Alternatives considered

- **Store a second copy of PDFs in IDIOS:** rejected; it creates duplication, backup ambiguity, and divergent document identity.
- **Let IDIOS query Shelf SQLite directly:** rejected; it bypasses Shelf's ownership and migration boundary.
- **Treat the IDIOS copy as canonical and Shelf as a UI:** rejected; it reverses the agreed product ownership.
- **Automatically merge separate PWA and desktop libraries:** rejected until a real sync/conflict model exists.

## Related documents

- [ADR-0012: Three first-party products](ADR-0012-three-product-composition.md)
- [ADR-0015: Supervised local runtimes](ADR-0015-separate-product-runtimes.md)
- [Product data lifecycle](../architecture/data-lifecycle.md)
- [Shelf repository](https://github.com/Idios-hub/shelf)
- [Shelf integration issue #76](https://github.com/Idios-hub/shelf/issues/76)

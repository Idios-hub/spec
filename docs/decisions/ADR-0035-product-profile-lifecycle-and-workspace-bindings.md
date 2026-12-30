# ADR-0035: Product profile lifecycle and IDIOS workspace bindings

- **Status:** Accepted
- **Date:** 2026-12-30
- **Decision owner:** IDIOS system specification; each product owns its own profile catalog and data
- **Related:** ADR-0012, ADR-0015, ADR-0016, ADR-0017, ADR-0021, ADR-0026, ADR-0027, ADR-0030, ADR-0032, ADR-0034; CPD-011
- **Contracts:** `idios.product-integration` 1.0.0; `idios.product-profiles` 1.0.0

## Context

The integration contract already carries a `profile_id` for the product runtime and stable cross-product references include the owning profile ID. It does not yet define profile cardinality, ownership, creation/rename/archive/delete semantics, the mapping between one IDIOS workspace and independent Shelf/Viraz profiles, or how these identities change during restore.

A profile ID from one product is not an alias for, or substitute for, a profile ID owned by another product. A single OS user may have multiple independent workspaces and product profiles. Selecting the wrong "current" profile, silently falling back to a product's last-opened profile, or deleting a product profile when its IDIOS workspace is removed could expose or destroy unrelated user data.

## Decision

Adopt **multiple owner-managed profiles per product in v1**, with an explicit one-to-one integrated binding between each IDIOS workspace and each optional external product profile.

The IDIOS workspace is the IDIOS product profile itself: its `workspace_id` is exactly its IDIOS `profile_id`. Shelf and Viraz profiles are separately minted owner identities. IDIOS persists the mapping, but it does not own, rename, migrate, archive or delete Shelf/Viraz profiles.

## 1. Identity and ownership

1. An OS user/account is the local security principal, not a workspace and not a shared product profile.
2. Every product profile has an immutable UUIDv7 `profile_id`, namespaced by `product_id`. The identity tuple is (`product_id`, `profile_id`); IDs MUST NOT be copied from one product namespace to another.
3. An IDIOS profile is one IDIOS workspace. `workspace_id` is an alias for that same IDIOS profile ID; IDIOS MUST NOT create a second independent workspace identifier for the same workspace.
4. Shelf is authoritative for Shelf profile IDs and library data. Each Shelf library is owned by one Shelf profile. Standalone Shelf and IDIOS integration attach to that exact same Shelf profile/runtime as defined by ADR-0016.
5. Viraz is authoritative for Viraz profile IDs and all assistant data/session/memory/policy state. Standalone Viraz and IDIOS integration attach to that exact same Viraz profile/runtime.
6. Profile catalogs and lifecycle state are product-owned. IDIOS stores only its own workspace profiles and cross-product binding records. It never opens or edits another product's profile catalog/database/files directly.
7. Display names are labels, not identifiers or paths. Renaming a profile never changes its ID or invalidates references. Within one product's local catalog, active/archived names MUST be unique after Unicode NFC normalization and case folding; names are 1–80 Unicode code points and cannot be empty or contain control characters.

## 2. Cardinality and binding

- Each product may have zero or more profiles. A product catalog may designate zero or one active profile as its default. A default is a standalone picker convenience only (the initial highlighted choice requiring confirmation when multiple profiles exist); it is not an active global profile and never authorizes implicit integration binding.
- Each IDIOS workspace has at most one active Shelf binding and at most one active Viraz binding. A binding is optional: an IDIOS workspace may exist without Shelf, without Viraz, or without either.
- In v1, a Shelf or Viraz product profile may be actively bound to at most one IDIOS workspace. Reusing the same product profile across multiple IDIOS workspaces is not supported because it would defeat workspace isolation. An explicit detach releases the binding; the product profile itself remains intact and can then be attached elsewhere.
- Standalone product clients are not additional IDIOS workspace bindings. They may attach to a profile already bound to IDIOS, but all clients attach to the same owner runtime and per-profile single-writer boundary.
- The binding record is IDIOS-owned and contains only `binding_id`, IDIOS `workspace_id`, external `product_id`, owner `product_profile_id`, binding state and timestamps. It contains no credentials, access grants, filesystem paths or authority to mutate the target profile. The IDIOS user-level profile catalog and binding registry are persisted in a control store separate from every workspace's user-data store so uniqueness and profile discovery work even when no workspace runtime is open. Each IDIOS workspace retains its own canonical structured-data authority per ADR-0011; the existing SQLite database becomes the initial/default workspace store, and each additional workspace receives an independent owner-controlled SQLite workspace store. Shelf/Viraz similarly keep their profile catalogs separate from each profile's owned data.
- Binding state is `bound`, `detached`, or `unavailable`. An unconfigured workspace has no binding record. A missing/archived/deleted owner profile marks an existing binding unavailable; IDIOS does not silently replace it with a default or last-used profile.

## 3. Initial provisioning and workspace creation

1. First-run creates one default IDIOS workspace profile. Each product may create its own first/default profile when that product is enabled or first launched. Creating an IDIOS workspace does not require either optional product.
2. During initial setup/migration only, the current IDIOS SQLite database is registered as the initial/default IDIOS workspace store without copying or splitting its records. Existing stable profile/workspace IDs are preserved; if the legacy install has no stable ID, IDIOS mints one UUIDv7 and records it as the workspace/profile ID. Existing Shelf/Viraz data stores are similarly registered in their owner catalogs and retain established IDs; an owner mints a profile ID only when none exists. IDIOS may bind the workspace to an existing product profile when that owner has exactly one explicitly designated default profile and the user accepts the integration setup. Shelf's existing default library/profile identity is preserved; it is not copied or re-created.
3. When creating an additional IDIOS workspace, the user must explicitly choose for each integrated product: create a new product profile, attach an eligible unbound existing profile, or leave that integration unbound. The default recommendation is a new isolated profile. No "currently open", "last used", same-name, path-based or guessed mapping is allowed.
4. An existing product profile already bound to another IDIOS workspace is not an eligible choice. It must first be explicitly detached from its current workspace. A duplicate display name is a conflict, not a reason to attach a different profile.
5. Product profile creation is performed by that product's owner API and returns an owner-generated profile ID. IDIOS stores the exact returned ID. There is no shared profile directory and no cross-product profile ID generation.
6. A product that has zero profiles enters a first-run/setup state. The system does not silently recreate a profile after the user deliberately deleted the last one.

## 4. Selection, switching and runtime behavior

- IDIOS selects an active workspace by its IDIOS profile ID. It resolves every external integration through the persisted binding for that exact workspace and passes the exact owner `profile_id` on IPC/runtime attachment.
- No product may infer its profile from another product's profile ID, the OS username, a default, the last-used profile, or the currently selected item in a different product.
- If the binding is absent, unavailable, archived or incompatible, that integration is unconfigured/unavailable. IDIOS keeps core features usable and offers explicit profile setup/recovery; it does not attach to a different profile as fallback.
- Switching IDIOS workspaces revokes workspace/session-bound Viraz grants and ends the old workspace's client attachments. Already-admitted durable Operations continue or reconcile under ADR-0029; a profile switch does not silently replay a non-idempotent operation. New work uses the new workspace's exact bindings.
- A standalone product opens the profile explicitly selected in its own profile picker/launch context. If no profile ID is supplied and more than one eligible profile exists, it must show a picker (the default may be highlighted but requires confirmation). If exactly one eligible profile exists, it may open that one. A product must never silently change profiles because another product was launched.
- ADR-0026 remains the runtime ownership rule: one writable runtime per product/profile, enforced by the OS lock and generation fence. Different profiles may have separate runtime instances subject to resource limits; the lock is not global to all profiles of a product.

## 5. Profile lifecycle

Each product owns the following lifecycle operations for its profiles:

| Operation | Normative behavior |
|---|---|
| Create | Create a new empty owner-managed profile with a new UUIDv7. Never copy another profile implicitly. The first active profile becomes the default unless an explicit default selection is made. |
| Rename | Owner-only metadata update; immutable ID and references remain unchanged. Require `If-Match` on the profile metadata version. |
| Set default | Owner-only catalog operation. Exactly zero or one active profile may be default. Default affects standalone launch convenience only. |
| Archive | Reversible, owner-controlled read-only state. It is not deletion and is not included as an active workspace binding. |
| Restore/unarchive | Reactivate an archived profile or recover a trashed profile within the retention period, after owner integrity/migration checks. |
| Delete | Move the profile to product-owned Trash for 30 days by default, consistent with ADR-0021. The profile is not attachable while trashed. |
| Purge | Immediate permanent deletion requires an explicit, separate owner confirmation. Expired Trash is purged by the owner under its deletion policy. |

- A product may have zero profiles after deletion of the last profile. It reports a first-run state; it does not silently create a replacement.
- Deletion/archive of a profile with active runtime attachments, nonterminal work or pending writes is rejected with a stable conflict state or waits for an explicit safe drain. It never steals the runtime lock. A profile must be detached from active IDIOS work before it can be archived/deleted through that workspace's lifecycle UI.
- The owner stops new mutations, revokes profile-bound sessions/grants, reconciles or drains nonterminal work under ADR-0029, closes stores under its per-profile lock, and only then archives/deletes the profile.
- Owner profile lifecycle mutations increment the catalog revision and may emit a redacted invalidation notification containing only the profile ID/state/revision. Consumers re-query the owner catalog before use and mark references/bindings unavailable as appropriate; no cross-product cascade deletion occurs.
- Archiving an IDIOS workspace preserves its Shelf/Viraz bindings as reserved but disables integrated use while the workspace is archived. Moving an IDIOS workspace to Trash/deleting it detaches its Shelf/Viraz bindings and releases those product profiles for an explicit new binding; it does not delete the external profiles or their data. Recovering a trashed IDIOS workspace does not silently reattach the former bindings; the user must explicitly bind eligible profiles again. Removing linked Shelf/Viraz data requires a separate explicit owner-side deletion action for each selected product profile.
- Renaming an IDIOS workspace changes only the IDIOS profile label. Shelf/Viraz profile names remain under their owners.

## 6. Restore and profile identity remapping

- In-place schema migration preserves a profile ID. A restore from backup always targets newly allocated staging profiles with new owner-generated profile IDs; it never overwrites or reuses the active profile identity.
- Before importing records, the restore coordinator allocates one staging profile per included product, collects all owner-generated target profile IDs, and builds an explicit source-to-target mapping keyed by (`product_id`, `source_profile_id`).
- Each product receives the complete mapping when importing its own artifact. It rewrites only the cross-product profile references inside records it owns and only for source profiles included in the mapping. It may preserve object IDs within the new profile when valid; profile IDs are remapped independently.
- References whose source profile is not in the restore set remain external/unresolved with their original owner/profile identity. The coordinator never guesses a target by display name or object ID.
- The mapping includes the IDIOS source workspace/profile ID to the new IDIOS workspace/profile ID as the `product_id=idios` entry. IDIOS records the resulting new workspace ID and binding map. The original source IDs are retained as restore provenance, not reused as active identities. A source `(product_id, source_profile_id)` key may appear only once in the mapping.
- A restored product profile becomes attachable only after its owner import and validation completes. The integrated workspace activates only after every required profile is ready and the reference checks from ADR-0034 pass.

## 7. Owner API and persistence contract

Each product advertises `idios.product-profiles` 1.0.0 in its descriptor `supported_contracts` and exposes the following owner-side profile catalog operations through its local launcher/supervisor control plane over authenticated private IPC. The catalog control surface is independent of any currently attached profile runtime, holds no user-content authority for another profile, and does not expose database paths or credentials. Profile-specific data mutations remain in the selected owner's Application services:

| Method | Path | Purpose |
|---|---|---|
| GET | /v1/profiles | List profiles and the optional product default profile ID |
| POST | /v1/profiles | Create an empty profile or a restore-staging profile |
| GET | /v1/profiles/{profile_id} | Read safe profile metadata and lifecycle state |
| PATCH | /v1/profiles/{profile_id} | Rename/update owner-managed profile metadata with If-Match |
| PUT | /v1/profiles/{profile_id}/default | Set the product default profile |
| POST | /v1/profiles/{profile_id}/archive | Archive the profile |
| POST | /v1/profiles/{profile_id}/restore | Unarchive/recover a profile |
| DELETE | /v1/profiles/{profile_id} | Move the profile to Trash |
| DELETE | /v1/profiles/{profile_id}/permanent | Permanently purge after explicit confirmation |

Mutating requests use durable owner-scoped Operations and idempotency keys under ADR-0029. A profile response exposes only safe metadata; it never exposes storage paths, credential handles or private record contents. Product catalogs are local to the authenticated OS principal and are not shared across OS user accounts. Listing/creating/selecting profiles is available before a data profile runtime is attached; once a profile is selected, all profile data access goes through that exact profile's owner runtime and lock.

IDIOS additionally owns the workspace-binding operations:

- `GET /v1/workspaces/{workspace_id}/profile-bindings`
- `PUT /v1/workspaces/{workspace_id}/profile-bindings/{product_id}` — create/replace a binding only after explicit profile selection and owner API validation.
- `DELETE /v1/workspaces/{workspace_id}/profile-bindings/{product_id}` — detach the binding; preserve the product profile and its data.

IDIOS enforces uniqueness of active binding per workspace/product and per external product-profile. Product APIs remain the final authority for profile existence, state and access.

## 8. Consequences and conformance

- Users can maintain separate IDIOS workspaces and separate Shelf/Viraz profiles without confusing their IDs or data.
- The default profile does not become an ambient selection or a cross-product fallback.
- Shelf's existing one-default-library behavior is preserved; explicitly created additional Shelf profiles are independent libraries, not automatic sync/replicas.
- Viraz's profile lifecycle becomes an explicit product responsibility alongside task/session/memory ownership; Nodecode remains its own upstream runtime and does not become a profile authority.
- Removing an IDIOS workspace is safe for independent Shelf/Viraz data. Product profile deletion stays owner-controlled.
- Profile rename/selection/binding is not a data migration. Restore creates new profile identities and remaps only references represented in the restore set.
- CPD-011 is resolved as a specification decision only. Product catalogs, lifecycle APIs, binding persistence, UI pickers, profile deletion recovery, restore ID remapping and multi-profile conformance remain pending.

## Alternatives considered

| Alternative | Decision | Reason |
|---|---|---|
| One profile per product per OS user forever | Rejected | Prevents independent personal/work/testing profiles and does not define future workspace isolation. |
| Use one UUID across IDIOS, Shelf and Viraz | Rejected | Conflates separate ownership namespaces and hides product-specific lifecycle. |
| Automatically attach the last-used/default product profile to every new workspace | Rejected | Can silently expose unrelated private data. |
| Let IDIOS create/delete Shelf/Viraz profiles by filesystem operations | Rejected | Violates owner persistence and migration boundaries. |
| Allow one product profile to be actively bound to multiple IDIOS workspaces in v1 | Rejected | Makes workspace isolation ambiguous and can leak references/data across contexts. |
| Cascade-delete Shelf/Viraz profiles when an IDIOS workspace is deleted | Rejected | IDIOS does not own that data and may erase independently used product libraries/sessions. |
| Keep one profile only but add labels/workspace aliases | Rejected | Names/aliases do not create data isolation and leave selection ambiguous. |
| Multiple owner-managed profiles with explicit exclusive bindings | **Selected** | Supports independent workspaces while preserving product ownership and exact profile routing. |

## Related documents

- [ADR-0016: One Shelf-owned library shared by Shelf and IDIOS](ADR-0016-shelf-library-ownership-and-sharing.md)
- [ADR-0026: Single-writer runtime ownership and generation fencing](ADR-0026-single-writer-runtime-lock-and-generation-fencing.md)
- [ADR-0029: Durable Operation and Task outcome semantics](ADR-0029-durable-operation-and-task-outcome-semantics.md)
- [ADR-0030: Durable event cursors and snapshot-consistent resynchronization](ADR-0030-durable-event-cursors-and-resynchronization.md)
- [ADR-0034: Bounded backup snapshots and reference reconciliation](ADR-0034-bounded-backup-consistency-and-reference-reconciliation.md)
- [Product Integration Contract](../contracts/product-integration.md)
- [Workspace Profile Binding schema](../../schemas/workspace-product-profile-binding.schema.json)
- [Product Profile Catalog schema](../../schemas/product-profile-catalog.schema.json)
- [Profile Restore Mapping schema](../../schemas/profile-restore-mapping.schema.json)

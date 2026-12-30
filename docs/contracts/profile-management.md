# Product Profile Catalog and Workspace Binding Contract

**Status:** ACCEPTED specification baseline; implementation and conformance pending  
**Contract ID:** `idios.product-profiles`  
**Version:** `1.0.0`  
**Applies to:** IDIOS, Shelf, and Viraz  
**Decision:** [ADR-0035](../decisions/ADR-0035-product-profile-lifecycle-and-workspace-bindings.md)  
**Related runtime contract:** [Product Integration Contract](product-integration.md), `idios.product-integration` 1.0.0

## 1. Purpose and compatibility

This contract defines product-owned profile catalogs/lifecycle and the explicit mapping between an IDIOS workspace and independent Shelf/Viraz profile identities. It is separate from the local IPC/runtime protocol. A product descriptor that implements this contract MUST advertise `{contract_id: "idios.product-profiles", version: "1.0.0"}` in `supported_contracts`. The signed IDIOS product lock MUST pin the exact same pair: in `host.supported_contracts` for the IDIOS host, and in the product entry's `additional_contracts` for Shelf or Viraz. A descriptor claim without a matching lock pin is not accepted.

IDIOS requires this contract for integrated profile discovery, creation, binding management and multi-profile restore. A product that does not advertise a compatible contract may remain independently usable and may continue an already configured core runtime integration where policy allows, but IDIOS MUST NOT offer unsupported profile management or silently substitute another profile. Unknown required major versions fail closed for profile-management operations only. A host or product additional-contract pin requires product-runtime-manifest schema 1.1.0; schema 1.0.0 remains valid only when no UI or additional-contract pins are present.

The descriptor's `profile_id` remains the exact profile attached to a particular runtime. The profile catalog/control plane is product-user scoped and is available without opening any data profile.

## 2. Identity and ownership

- The identity of any profile is `(product_id, profile_id)`; the owner creates an immutable UUIDv7.
- An IDIOS workspace is the IDIOS product profile itself: `workspace_id = idios.profile_id`. Shelf and Viraz profile IDs are separate and owner-generated.
- Each product owns its own catalog, profile metadata, lifecycle and profile data. IDIOS owns only its own workspace catalog and its bindings to Shelf/Viraz profiles.
- The catalog is scoped to the authenticated local OS principal, separate from every profile's data store, and reports a monotonically increasing `catalog_revision`.
- Catalog mutations increment `catalog_revision` atomically. Notifications are invalidation hints only; IDIOS re-queries the owner catalog before attaching to a profile.
- Profile display names are labels, not identifiers or paths: 1–80 Unicode code points, nonempty, free of control characters, NFC-normalized and unique per product catalog after case folding.

## 3. Product profile catalog API

These endpoints are served by the product launcher/supervisor control plane over authenticated private IPC, not by an arbitrary active profile runtime. The control plane checks the authenticated OS principal and invokes owner Application services for lifecycle mutations.

| Method | Path | Purpose |
|---|---|---|
| GET | /v1/profiles | Return the product profile catalog and revision |
| POST | /v1/profiles | Create a new empty profile or a restore-staging profile |
| GET | /v1/profiles/{profile_id} | Read safe metadata for the exact owner profile |
| PATCH | /v1/profiles/{profile_id} | Rename/update owner-managed metadata; requires If-Match |
| PUT | /v1/profiles/{profile_id}/default | Set the sole optional default |
| POST | /v1/profiles/{profile_id}/archive | Make the profile read-only and unavailable for normal attachment |
| POST | /v1/profiles/{profile_id}/restore | Unarchive/recover a trashed profile within retention |
| DELETE | /v1/profiles/{profile_id} | Move the profile to owner-managed Trash (30-day default) |
| DELETE | /v1/profiles/{profile_id}/permanent | Permanently purge after separate explicit confirmation |

The catalog conforms to [product-profile-catalog.schema.json](../../schemas/product-profile-catalog.schema.json). Creation requests conform to [product-profile-create-request.schema.json](../../schemas/product-profile-create-request.schema.json).

### 3.1 Lifecycle semantics

- Supported lifecycle states are `active`, `archived`, `trashed`, and `staging`.
- Create makes an empty profile with a new UUIDv7. It does not duplicate another profile. The first active profile becomes the optional default unless the owner explicitly chooses otherwise.
- Rename never changes the profile ID and requires If-Match. Duplicate normalized names return a conflict.
- A catalog contains zero or one default profile; the default must be active. It is a standalone picker convenience only. If multiple profiles are eligible, the default may be highlighted but the user must confirm the selection. It never creates an IDIOS binding.
- Archive is reversible and read-only. Trash is reversible for 30 days by default under ADR-0021. Restore returns an archived or unexpired trashed profile to active. Permanent purge requires a separate explicit confirmation.
- Deleting/archiving a default profile clears the default; the owner does not silently promote another profile. A product may have zero profiles and must show first-run setup instead of silently recreating a deliberately deleted profile.
- A profile with active runtime attachments, pending writes or nonterminal Operations/Tasks cannot be silently stopped or removed. The owner returns a stable conflict or performs an explicitly requested safe drain under ADR-0029 while retaining the per-profile OS lock under ADR-0026.
- Catalog/profile APIs return safe metadata only; never raw paths, credentials, private records, access grants or secret references.
- Mutations require an Idempotency-Key and produce durable owner-scoped Operations under ADR-0029. Rename also requires If-Match.

## 4. IDIOS workspace binding API

IDIOS owns the binding registry in its user-level control store, transactionally enforcing these v1 constraints:

1. Each IDIOS workspace has at most one non-detached Shelf binding and one non-detached Viraz binding.
2. A Shelf/Viraz profile has at most one non-detached binding across all IDIOS workspaces.
3. An unconfigured integration has no binding record. A product profile can still be used by its standalone app.
4. A binding is a reference, not a permission grant. Product IPC authentication, profile ACL, runtime generation, Viraz session grants and IDIOS authorization remain separate controls.

| Method | Path | Purpose |
|---|---|---|
| GET | /v1/workspaces/{workspace_id}/profile-bindings | List exact owner profile bindings for one IDIOS workspace |
| PUT | /v1/workspaces/{workspace_id}/profile-bindings/{product_id} | Bind an explicitly selected owner profile after owner-side catalog/state validation |
| DELETE | /v1/workspaces/{workspace_id}/profile-bindings/{product_id} | Detach the mapping without deleting or changing the product profile |

A binding conforms to [workspace-product-profile-binding.schema.json](../../schemas/workspace-product-profile-binding.schema.json). States are `bound`, `detached`, or `unavailable`. Missing, archived, trashed, deleted or incompatible owner profiles mark the binding unavailable. Temporary runtime unavailability is a separate readiness state and does not invalidate a verified binding.

Changing a binding revokes workspace/session-bound Viraz grants, detaches the old workspace client, and resolves the new owner profile by exact ID. Already-admitted durable Operations continue or reconcile under ADR-0029. No action may fall back to default/last-used, same name, storage path or another product's profile ID.

Archiving an IDIOS workspace preserves its Shelf/Viraz bindings as reserved but disables integrated use while archived. Moving an IDIOS workspace to Trash detaches and releases those bindings; recovering the workspace does not silently reattach them and requires explicit rebinding. It never cascades into Shelf/Viraz data. Archiving or moving a Shelf/Viraz profile to Trash increments its catalog revision; IDIOS revalidates the binding and marks it unavailable but retains the binding reservation to that exact ID. Restoring that same owner profile may return the binding to `bound` after revalidation. Permanent purge leaves the binding unavailable until the user explicitly detaches/rebinds. No cascade deletion into IDIOS or the other product occurs.

## 5. Selection and runtime behavior

- IDIOS and each standalone product use an explicit profile picker when more than one eligible profile exists and no profile ID was supplied. The default may be highlighted but must be confirmed. A single eligible profile may open directly; zero profiles enters first-run setup.
- An integrated IDIOS feature always passes the exact product profile ID stored in that workspace's binding.
- Workspace switching revokes old workspace-scoped grants and ends the old workspace's client attachments. Durable Operations already admitted are reconciled under ADR-0029.
- ADR-0026's OS lock and runtime generation remain per product/profile. No timeout or profile selection change can steal a lock.
- Standalone Shelf/Viraz may attach to a profile already bound to IDIOS; both clients share the same owner runtime. The one-workspace binding restriction does not prohibit multiple clients on the same bound profile.

## 6. Restore profile mapping

Backup restore allocates a new IDIOS workspace profile and new owner-generated staging profiles for each included external product before any product imports records. IDIOS creates a complete map keyed by `(product_id, source_profile_id)`, including the IDIOS workspace/profile mapping to its new identity. The mapping conforms to [profile-restore-mapping.schema.json](../../schemas/profile-restore-mapping.schema.json).

Each product receives the complete mapping with its own restore request and rewrites only the cross-product profile references inside records it owns that are covered by the map. Profile IDs are new; object IDs may be preserved inside the new profile when valid. References to profiles outside the restore set retain their original identities and remain explicitly external/unresolved. A source mapping key may appear only once. The original source IDs are provenance, not reused active identities. In-place schema migration preserves the existing profile ID.

## 7. Conformance status

This contract is accepted as specification only. Product catalogs, lifecycle APIs, IDIOS binding persistence, UI pickers, profile deletion recovery, catalog revision invalidation, runtime switch, restore profile allocation/remapping, and cross-product conformance remain pending.


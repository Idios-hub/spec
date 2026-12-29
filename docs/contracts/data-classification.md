# Data Classification, Privacy, Retention, and Deletion

**Status:** ACCEPTED baseline  
**Applies to:** IDIOS, Shelf, Viraz and integrated product flows  
**Date:** 2026-12-29

## 1. Classification levels

Every persisted field, file, event payload, export item and provider request is assigned one of four classifications. The default is PRIVATE.

| Level | Examples | Default handling |
|---|---|---|
| PUBLIC | User-designated public notes, public links and public project metadata | May be shared only through an explicitly configured provider/integration |
| PRIVATE | Ordinary notes, plans, project records, reading progress, non-sensitive preferences | Local-only by default; user-selected context may be provided to a local assistant |
| SENSITIVE | Financial records, relationship/contact details, personal identity documents, private correspondence and similarly high-impact personal records | Separate explicit permission; not included in assistant context or remote requests by default |
| SECRET | Passwords, API/provider tokens, private keys, encryption keys, pairing credentials, session secrets | OS secure storage only; never prompt context, ordinary DB field, log, event, or normal export |

A record inherits the most restrictive classification of its fields and referenced attachments. Classification cannot be downgraded by a consumer or an AI model.

## 2. Access defaults

- IDIOS domains enforce access at their application boundary. UI hiding is not authorization.
- Viraz receives no workspace records by default. The user selects exact records or a bounded context query for each task/session.
- PRIVATE data may be included in a local-model request only after user-selected context. A remote-model request shows the provider, data categories, and selected scope before transmission.
- SENSITIVE data is denied to agent/model context by default. Access requires a separate explicit, time-bounded grant for the exact resource and operation; remote transmission requires an additional per-request confirmation.
- SECRET values are never exposed to Viraz, Nodecode, Web clients, telemetry, crash reports, or exports. Providers receive a secret reference only through a trusted native adapter at the moment of use.
- Filesystem access, network access, and workspace-record access are distinct capabilities. One grant never implies another.
- A grant is exact-resource, time-bounded, revocable and recorded in the owning product's audit metadata. Wildcard grants are not permitted for sensitive actions.

## 3. Encryption and storage

- Ordinary local data relies on the operating system/user-profile protection and the device's full-disk encryption; the application must not claim encrypted-at-rest protection when it cannot verify or explain the platform state.
- SENSITIVE record payloads and managed files MUST be encrypted before persistence using AES-256-GCM with a unique random 96-bit nonce per encryption and a 128-bit authentication tag. Associated data binds ciphertext to product ID, profile ID, record ID, schema version and classification.
- Each product owns its data-encryption keys. A random workspace/product key is wrapped by the OS secure store: Windows DPAPI/Credential Manager, macOS Keychain, or Linux Secret Service/libsecret. If a secure key store is unavailable, the product must not persist SENSITIVE content unless the user explicitly configures a supported encrypted-profile recovery method.
- SECRET values are stored in the OS secure store as separate entries; only opaque references may be stored in normal product databases.
- Cross-product backups contain encrypted sensitive payloads only as opaque bytes inside product-owned exports. The export does not unwrap or export OS keys.
- Derived indexes and embeddings MUST NOT include SENSITIVE or SECRET material unless the user explicitly opts into an equivalent protected local index; remote embeddings are denied by default for these classifications.

## 4. AI and remote-provider disclosure

Before sending any data to a remote provider, the requesting product displays:
- provider and destination;
- whether the provider is local or remote;
- exact data categories and selected source count;
- whether private or sensitive fields are included;
- retention/known provider behavior where available.

No silent cloud fallback is allowed. A remote failure must not trigger a different provider unless the user has explicitly configured that fallback and its data-flow disclosure has been accepted.

## 5. Retention

- Canonical user-authored records have no automatic age-based deletion.
- User-deleted ordinary records enter Trash for 30 days by default; the owner may restore during that window or choose immediate permanent deletion.
- SENSITIVE records follow the same default recovery window, but the user may choose immediate cryptographic deletion at the time of deletion.
- SECRET entries are revoked/deleted immediately when the user requests removal; they do not enter Trash.
- Activity feed entries use the already accepted 90-day rolling retention. Security access/approval audit metadata is retained for 365 days by default, without storing secret values or full sensitive content.
- Completed Viraz task transcript/content is retained until the user deletes it; transient model context and temporary staging files are removed after the task finishes or is cancelled, subject to crash cleanup.
- Temporary staging and caches are removed on clean shutdown or by a recovery janitor after 24 hours.

## 6. Cross-product deletion

- The owning product is the only product allowed to delete its canonical records or managed bytes.
- On deletion, the owner emits a tombstone event containing product/profile/object IDs, deletion time, and version; it does not include deleted content.
- Consumers mark references as deleted/unavailable and offer the user a cleanup action. They do not silently cascade-delete their own records.
- External files are never deleted merely because a reference is removed.
- Managed binary content is deleted only after all owning-product references are gone and the Trash window expires, unless the user explicitly chooses immediate permanent deletion.
- Audit trails preserve event metadata for the retention period but not the deleted content itself.

## 7. Required user controls

Users must be able to inspect classification, grants, connected providers, paired devices, data retained by each product, export status, Trash, and deletion consequences. Product unavailability must not block export or deletion of another product's independent data.

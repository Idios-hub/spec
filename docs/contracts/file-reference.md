# File and Document Reference Contract

**Status:** ACCEPTED  
**Schema:** schemas/file-reference.schema.json  
**Owners:** IDIOS domain that created the managed content; Shelf for Shelf Reader documents

## 1. Identity and ownership

A file path, URI, bookmark, URL, browser File object, or content checksum is not a durable object identity. A reference identifies an object through its owner product/profile and immutable UUIDv7 object ID.

The owner product owns:
- canonical record and metadata;
- managed bytes or external locator;
- migrations and lifecycle;
- authorization to resolve, read, export, move or delete the object;
- checksum/fingerprint and availability state.

A cross-product reference does not grant access. Resolution and content access go through the owner product's public API and current authorization.

## 2. Source kinds

### Managed content

The owner imports/copies bytes into its product-managed content store. The product assigns a stable object ID, computes SHA-256, records size/media type, and commits content plus metadata atomically or through a recoverable staging protocol. Other products must not copy the same managed content into a competing source of truth.

### External reference

The owner stores an opaque locator in its private protected store. Raw absolute paths, security-scoped bookmarks, credentials and tokens are not passed to another product or agent. The public reference exposes an opaque object ID and safe display metadata only.

External files remain owned by the user/filesystem. Removing the reference never deletes the external file. A moved or missing source is represented as unavailable; the owner offers relink or explicit import.

### Remote reference

A remote URL or provider object ID is a locator only. Access requires an explicitly configured provider connection and current user permission. Credentials are secret references, never part of a file reference.

## 3. Content access

- Read/write/delete requests go to the owning product, which checks current authorization.
- Binary content is streamed; large files are not base64-encoded into JSON.
- File size, media type, SHA-256, and expected object version are validated on import/update.
- Cross-product consumers receive a short-lived access grant or streamed response, never a private storage path.
- Content access is independently granted from record metadata access.

### 3.1 Managed PDF transfer

For Shelf-managed PDF content, byte reads use the strong-ETag and single-range protocol in [ADR-0031](../decisions/ADR-0031-shelf-document-transfer.md). Imports use Shelf-owned resumable sessions and verified chunks; the receiving product alone computes the authoritative whole-object SHA-256 and publishes a document only after a recoverable content/metadata commit. A reference never exposes upload staging, a local content path, or a bearer URL. Content bytes are immutable after commit; replacing them creates a new object identity. See the [Shelf import request](../../schemas/shelf-document-import-request.schema.json) and [session](../../schemas/shelf-document-import-session.schema.json) schemas.

### 3.2 Shelf deep links

A Shelf `deep_link` is a canonical `shelf://` reference and MUST include the owning `profile_id`. V1 supports document, annotation, and quote resources. It is navigation metadata only and never an access grant. The link grammar, profile-selection rules, IDIOS same-origin route, standalone browser route, OS handler ownership, and deleted/unavailable behavior are normative in [ADR-0032](../decisions/ADR-0032-shelf-deep-link-resolution.md). The owner resolves the URI on every open; consumers must not infer a storage path or redirect directly from its text.

## 4. Backup and deletion

- Managed bytes are included once in the owning product's export and verified by SHA-256.
- External references appear in the backup manifest with safe display metadata and availability. Their raw absolute paths are not exported by default.
- An external file is included only after explicit user opt-in.
- The owner emits a content-free deletion tombstone when the object is deleted.
- A managed object is removed after all owner references are gone and its Trash retention expires, unless the user chooses immediate permanent deletion.
- Removing a cross-product reference cannot delete a target owned by another product.

## 5. Related contracts

- [Product Integration Contract](product-integration.md)
- [Data Lifecycle](../architecture/data-lifecycle.md)
- [Data Classification and Retention](data-classification.md)
- [Backup Format v1](backup-format.md)

# ADR-0021: Data classification, access, retention, and deletion

**Status:** ACCEPTED  
**Date:** 2026-12-29

## Context

IDIOS manages ordinary workspace records as well as potentially sensitive personal, relationship, financial, and identity information. Viraz and external providers introduce additional data-flow risks. Product integration must not create implicit or broader data access.

## Decision

1. Every field, file, event payload, export item, and provider request is classified PUBLIC, PRIVATE, SENSITIVE, or SECRET. PRIVATE is the default.
2. IDIOS enforces access at its application boundary; UI visibility is not authorization.
3. Viraz receives no workspace records by default. The user selects exact context per task/session. SENSITIVE data is denied to model/agent context unless separately granted for the exact resource and operation; remote transmission requires an additional per-request confirmation.
4. SECRET values remain in OS secure storage. They are never exposed to model context, Nodecode, browser JavaScript, ordinary logs, telemetry, crash reports, or normal backups.
5. SENSITIVE persisted payloads and managed files use AES-256-GCM with unique random 96-bit nonces and 128-bit authentication tags. Product-owned data keys are wrapped by the OS secure store. If no supported secure store is available, SENSITIVE persistence is disabled unless the user configures a supported encrypted-profile recovery method.
6. Network, filesystem, product-record and OS execution permissions are separate capabilities. Grants are exact-resource, time-bounded, revocable and audited. No wildcard SENSITIVE grant is permitted.
7. Canonical user-authored records have no automatic age deletion. Ordinary deleted records enter Trash for 30 days by default; immediate permanent deletion is available. SENSITIVE records may be cryptographically deleted immediately. SECRET removal is immediate.
8. Activity feed retention remains 90 days. Security access/approval audit metadata is retained for 365 days without secrets or full sensitive content. Temporary context/staging is removed after task completion/cancellation or by a 24-hour recovery janitor.
9. Cross-product deletion is owner-driven. Owners emit content-free tombstones; consumers mark references unavailable and offer cleanup. No silent cross-product cascade deletion occurs. External files are never deleted merely because a reference is removed.
10. Remote provider payloads require visible disclosure of destination, provider type, data classification and selected source scope. Silent cloud fallback is prohibited.

## Consequences

- Each product must implement classification propagation, key handling, audit, retention and deletion within its own data boundary.
- Search indexes and embeddings must respect source classification and must not silently copy SENSITIVE/SECRET content.
- Cross-product export preserves product ownership and omits OS credentials/keys.

## Related documents

- [Data Classification and Retention](../contracts/data-classification.md)
- [Product Data Lifecycle](../architecture/data-lifecycle.md)
- [Product Integration Contract](../contracts/product-integration.md)

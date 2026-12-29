# ADR-0014: Explicit same-owner LAN device access

**Status:** ACCEPTED  
**Date:** 2026-12-29

## Context

IDIOS is a single-owner, local-first workspace. The same owner must be able to use its Web interface from another device on the local network without internet access. This is not a multi-user collaboration feature and must not expose an unauthenticated local server.

## Decision

1. **Loopback-only remains the default.** A fresh installation does not listen on LAN interfaces.
2. **LAN access is an explicit opt-in mode.** The owner enables it from the host device and can disable it at any time.
3. **Pair devices explicitly.** QR code is the primary presentation, with a six-digit manual fallback. The challenge is generated with a cryptographically secure random source, is single-use, expires after two minutes, is stored hashed, and is approved on the host. A challenge is never itself a reusable session credential.
4. **Do not put bearer credentials in the QR code or URL.** The QR code carries the host endpoint and certificate/trust fingerprint plus a one-time pairing challenge. A pairing challenge is not a reusable session credential.
5. **Bootstrap local TLS trust explicitly.** The host creates an installation-specific local certificate authority (five-year validity) and issues leaf certificates (maximum 90-day validity) for selected private LAN endpoints. The receiving device must explicitly trust the host CA after verifying its fingerprint on the host. Rotate leaf certificates automatically; CA rotation requires a new explicit trust confirmation. Never bypass browser certificate warnings; if safe trust cannot be established on a platform, LAN mode remains unavailable there.
6. **Issue per-device credentials.** After TLS trust and host approval, the host issues a unique high-entropy per-device credential. Browser access uses Secure, HttpOnly, SameSite=Strict cookies and CSRF tokens; native clients use platform secure storage. Access sessions expire after 12 hours. Refresh credentials rotate on use and expire after 30 days of inactivity. Reuse of a rotated refresh credential revokes that device grant. Credentials never appear in URLs, ordinary logs, or analytics.
7. **Use short sessions and revocable device grants.** Access sessions are short-lived; refresh credentials are rotated. The owner can inspect paired devices, revoke one device, or revoke all LAN sessions. Revocation invalidates future requests and refresh credentials.
8. **Limit pairing attempts.** Allow at most five failed attempts per source in ten minutes and ten failed attempts host-wide in ten minutes. Apply progressive backoff and a 15-minute host pairing lockout after the global threshold. Compare challenges in constant time and consume them atomically to prevent replay.
9. **Bind only to selected private interfaces.** LAN mode must not bind to every interface by default. The active interfaces and reachable address are shown to the owner; public/WAN exposure is not supported by this feature.
10. **Protect browser-origin boundaries.** Validate Host and Origin, use CSRF protection for state-changing requests, reject unexpected cross-origin access, and apply normal request-size and rate limits.
11. **Do not create a second workspace authority.** LAN clients connect to the existing host and its workspace. They do not replicate or independently write a second database.
12. **Keep the single-owner model.** Pairing identifies an owner's device, not a new account or collaborator. Multi-user membership and sharing are out of scope.
13. **Do not grant OS-level authority to a browser.** A paired browser receives only the IDIOS Web/API capabilities explicitly exposed to it. Shell, unrestricted filesystem, process control, and privileged runtime operations are not implied by pairing.

## Host availability and offline behavior

- If the host sleeps, shuts down, or leaves the network, paired clients display the host as unavailable and retry idempotent reads with bounded backoff (1, 2, 5, 10, and 30 seconds; stop after two minutes and offer manual retry).
- Mutating operations are never queued or replayed automatically while disconnected. After reconnect, the client queries operation status using its idempotency key before offering retry.
- A network-interface or certificate identity change requires the client to revalidate the trusted endpoint; it must not silently trust a new certificate.

## Consequences

- LAN mode remains unavailable until certificate trust bootstrap, pairing, revocation, and browser-origin protections pass platform-specific security tests.
- The default loopback-only local workflow requires no account, internet connection, certificate installation, or pairing.
- A lost device can be revoked without changing the owner's local workspace or other devices.
- LAN access terminates at the IDIOS host. Product-to-product IPC remains local OS IPC and is never exposed over LAN.
- LAN access is not a substitute for OS-level isolation of Viraz/Nodecode.

## Alternatives considered

- **Unauthenticated LAN binding:** rejected; any device on the network could access personal data.
- **One shared static password/token for all devices:** rejected; it prevents per-device revocation and increases credential leakage impact.
- **HTTP-only LAN access:** rejected; credentials and personal data would be exposed to local network interception.
- **Click-through browser TLS warnings:** rejected; users cannot reliably distinguish the app's local certificate from an active interception.
- **Multi-user accounts and collaboration:** rejected for current scope; the product is single-owner with multiple devices.
- **Peer-to-peer or multi-master database sync:** rejected; devices use the canonical host rather than competing data authorities.

## Related documents

- [ADR-0009: Modular monolith and local host](ADR-0009-modular-monolith-and-local-host.md)
- [ADR-0011: Local persistence ownership](ADR-0011-local-persistence-ownership.md)
- [ADR-0015: Supervised local runtimes](ADR-0015-separate-product-runtimes.md)
- [ADR-0020: Product integration contract](ADR-0020-product-integration-contract.md)
- [System quality attributes](../architecture/quality-attributes.md)
- [Architecture review Issue #2](https://github.com/Idios-hub/spec/issues/2)

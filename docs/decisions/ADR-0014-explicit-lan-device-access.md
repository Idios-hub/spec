# ADR-0014: Explicit same-owner LAN device access

**Status:** ACCEPTED  
**Date:** 2026-12-29

## Context

IDIOS is a single-owner, local-first workspace. The same owner must be able to use its Web interface from another device on the local network without internet access. This is not a multi-user collaboration feature and must not expose an unauthenticated local server.

## Decision

1. **Loopback-only remains the default.** A fresh installation does not listen on LAN interfaces.
2. **LAN access is an explicit opt-in mode.** The owner enables it from the host device and can disable it at any time.
3. **Pair devices explicitly.** A new device must complete a short-lived, one-time pairing flow approved from the host device. Knowing the host's IP address or URL is not sufficient.
4. **Issue per-device credentials.** Each paired device receives a unique, high-entropy, revocable credential. Credentials are stored using the device's secure storage where available and are never placed in URLs or ordinary logs.
5. **Support individual and global revocation.** The owner can inspect paired devices, revoke one device, or revoke all LAN sessions. Revocation takes effect for subsequent requests and invalidates associated refresh/session credentials.
6. **Protect the transport.** LAN sessions require HTTPS or a demonstrably equivalent authenticated encrypted local channel. If the host cannot establish the required protected channel, LAN mode must remain disabled.
7. **Protect browser-origin boundaries.** Validate Host and Origin, use CSRF protection for state-changing requests, apply rate limits to pairing/authentication, and reject unexpected cross-origin access.
8. **Do not create a second workspace authority.** LAN clients connect to the existing host and its workspace. They do not replicate or independently write a second database.
9. **Keep the single-owner model.** Pairing identifies an owner's device, not a new account or collaborator. Multi-user membership and sharing are out of scope.
10. **Do not grant OS-level authority to a browser.** A paired browser receives only the IDIOS Web/API capabilities explicitly exposed to it. Shell, unrestricted filesystem, process control, and privileged runtime operations are not implied by pairing.

## Implementation details intentionally open

- Pairing presentation: QR code, short numeric code, or both.
- Local certificate/trust bootstrap and certificate renewal.
- Whether LAN binding selects one interface or multiple private interfaces.
- Credential lifetime, refresh/rotation schedule, and optional per-device read-only mode.
- Exact rate limits and lockout/backoff thresholds.

These details must preserve the accepted security properties and be validated before LAN mode is released.

## Consequences

- LAN access is unavailable until the pairing and protected-transport implementation passes security tests.
- The default loopback-only local workflow remains simple and requires no account or internet.
- A lost device can be revoked without changing the owner's local workspace or other devices.
- LAN access is not a substitute for OS-level isolation of Viraz/Nodecode.

## Alternatives considered

- **Unauthenticated LAN binding:** rejected; any device on the network could access personal data.
- **One shared static password/token for all devices:** rejected; it prevents per-device revocation and increases credential leakage impact.
- **Multi-user accounts and collaboration:** rejected for current scope; the product is single-owner with multiple devices.
- **Peer-to-peer or multi-master database sync:** rejected; devices use the canonical host rather than competing data authorities.

## Related documents

- [ADR-0009: Modular monolith and local host](ADR-0009-modular-monolith-and-local-host.md)
- [ADR-0011: Local persistence ownership](ADR-0011-local-persistence-ownership.md)
- [Quality attributes](../architecture/quality-attributes.md)
- [Architecture review Issue #2](https://github.com/Idios-hub/spec/issues/2)

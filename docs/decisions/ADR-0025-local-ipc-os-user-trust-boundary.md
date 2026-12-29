# ADR-0025: Local IPC uses the interactive OS-user trust boundary

- **Status:** Accepted
- **Date:** 2026-12-29
- **Decision owners:** IDIOS system owner
- **Scope:** Local IPC between the IDIOS host, Shelf runtime, and Viraz runtime
- **Related:** ADR-0015, ADR-0020, ADR-0024; CPD-001 and CPD-014 in the [Contract Detail Register](../contracts/contract-detail-register.md)

## Context

IDIOS, Shelf, and Viraz communicate through private operating-system IPC: Unix-domain sockets on Linux/macOS and named pipes on Windows. The platform primitives can authenticate a local OS principal and enforce per-user endpoint access, but those primitives do not, by themselves, prove that a connected process is a particular signed product binary.

A stronger same-user process-identity boundary would require additional platform-specific mechanisms, race-resistant binding to the live connection, and more complex handling for standalone launches, upgrades, signing, helpers, and process lifetime. A separate OS service identity per product would further increase installation, profile ownership, ACL, update, backup, and support complexity.

The system must state exactly which local adversaries the first-release IPC boundary is designed to resist. It must not imply that a UID, SID, PID, socket pathname, pipe name, or self-reported product descriptor authenticates a signed executable.

## Decision

**The interactive OS user is the local owner and trust principal for IDIOS, Shelf, and Viraz host processes.** The v1 IPC security boundary is the OS-user/profile boundary, not a cryptographically verified product-process boundary.

Consequently:

1. Processes running with the same interactive OS user's full privileges are within the owner's OS trust domain. Malicious same-user code is outside the IPC layer's security guarantee.
2. Every accepted IPC connection must authenticate its OS peer principal and compare it with the owner of the target local profile. A different user, unavailable/ambiguous peer identity, or mismatched profile must be rejected.
3. Per-user profile directories and IPC endpoint permissions must prevent other local users from connecting to, inspecting, replacing, or locking the profile/runtime.
4. Managed launch and discovery must still use the installed product artifact, retain the launched process relationship, validate product descriptor/build identity and protocol compatibility, and fail closed on mismatch. These checks are launch/integration controls; they do not upgrade the IPC peer credential into proof of executable identity.
5. No reusable bearer token may replace OS peer authentication on local IPC.
6. Nodecode and Cells are not trusted first-party product peers. Their OS isolation must independently deny access to product IPC endpoints, product profile paths, credentials, and host-control handles. This requirement remains subject to ADR-0024's per-OS proof gate.
7. No TCP fallback or LAN-accessible product IPC endpoint is permitted.

## Threat-model consequences

| Actor | v1 treatment |
|---|---|
| Remote network or LAN client | In scope; cannot reach private product IPC. LAN access, when explicitly enabled, terminates at the IDIOS host. |
| Different local OS user | In scope; rejected by endpoint ACLs and peer-principal validation. |
| Accidental duplicate launcher, stale client, crashed runtime | In scope; handled by the separate single-writer lock/fencing contract (CPD-002). |
| Malformed or compromised Nodecode/Cells worker | In scope; must be blocked by its independent OS sandbox. |
| Malicious process already running with the same interactive OS user's full privileges | Out of scope for the IPC guarantee; same-user compromise is treated as compromise of the owner's OS trust domain. |
| Modified or unsigned product artifact | Managed install/update/launch validation must reject unapproved artifacts; IPC credentials alone do not prove artifact identity. |

## Platform enforcement

- **Linux:** private per-user runtime directory and Unix-domain socket; verify peer credentials on the accepted socket using the platform peer-credential mechanism. UID/PID/GID are not executable identity.
- **macOS:** private per-user runtime directory and Unix-domain socket; verify peer effective UID/GID with the selected peer-credential mechanism. A future XPC transport would require a separate ADR.
- **Windows:** named pipe with a restrictive DACL for the profile owner and required system principals; validate the client token/SID. PID is correlation/diagnostic data, not executable identity.
- **All platforms:** keep profile and runtime endpoints on supported local storage; no TCP fallback; no product IPC endpoint exposed to LAN.

## Alternatives considered

- **Verified product-process identity:** stronger against same-user process impersonation, but materially more complex and not required by the accepted v1 threat model. Retain as a possible future hardening decision.
- **Distinct OS service identities:** stronger OS separation but significantly increases install, profile, update, backup, and support complexity. Not selected.
- **OS-user trust boundary:** selected because it is explicit, matches the chosen private IPC primitives, and avoids making an unsupported claim about binary identity.

## Consequences and follow-up

- Security documentation and deployment assumptions must plainly disclose the same-user limitation.
- CPD-001 is resolved for the v1 threat model. This does not resolve CPD-014's product artifact/discovery integrity details.
- CPD-002 remains open: OS-held profile-lock semantics, generation/fencing, and crash recovery still require owner review.
- ADR-0024's Nodecode/Cells isolation proof remains mandatory and is not weakened by this decision.
- A future requirement to resist malicious same-user code requires a new owner-approved ADR and platform-specific security evidence.

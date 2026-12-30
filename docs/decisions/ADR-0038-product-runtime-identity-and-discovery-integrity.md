# ADR-0038: Product runtime identity and discovery integrity

- **Status:** Accepted
- **Date:** 2026-12-30
- **Decision owner:** IDIOS system owner (delegated architecture decision)
- **Scope:** Release-lock authenticity, installed product artifact identity, live OS process identity and authenticated runtime discovery for IDIOS, Shelf and Viraz
- **Resolves:** CPD-014
- **Contracts:** `idios.product-runtime-identity` 1.0.0; `idios.product-integration` 1.0.0 remains unchanged
- **Related:** ADR-0013, ADR-0015, ADR-0023, ADR-0025, ADR-0026, ADR-0033, ADR-0037

## Context

The existing product descriptor reports product/version/build/protocol/profile and supported contracts. The signed product runtime lock already pins product versions, build IDs, artifact paths/sizes/digests and contract versions. These are necessary but not sufficient: the descriptor is self-reported data, the product lock had no normative signature envelope/canonicalization, the lock did not pin the actual process executable/managed application entrypoint, and the IDIOS supervisor had no defined method for binding a connected UDS/named-pipe peer to that installed build.

This creates ambiguity when a standalone product runtime is already running, a stale build keeps a profile endpoint, a product package is substituted, or a descriptor claims a build that is not the process actually serving IPC. CPD-014 closes this gap without changing the accepted OS-user trust boundary.

## Decision

Accept [Product Runtime Identity and Discovery Integrity](../contracts/runtime-identity.md), the `idios.product-runtime-identity` 1.0.0 contract, signed lock/identity schemas, and the persisted [product runtime lock state schema](../../schemas/product-runtime-lock-state.schema.json).

1. **Signed lock is the release trust root.** New integrated product lock manifests use schema 1.2.0 and are detached-signed with Ed25519 over RFC 8785 canonical JSON plus the fixed `IDIOS-PRODUCT-LOCK/v1\n` domain prefix. The signature envelope binds algorithm, key ID, canonical-manifest SHA-256 and signature. The verifier rejects non-I-JSON input, duplicate JSON names, numeric values outside exact IEEE-754 safe-integer representation, and non-canonical base64url signature encodings. Optional per-artifact `signature`/`signer` fields are supplemental metadata only and cannot substitute for the detached whole-manifest signature or provide a trust anchor. IDIOS verifies the signature only against release public keys embedded in its trusted release verifier; a manifest cannot supply or replace its own trust key. Key rotation occurs through a new trusted IDIOS release. The installation control plane stores the active lock state outside product-profile backups using [product-runtime-lock-state.schema.json](../../schemas/product-runtime-lock-state.schema.json). It records installation UUIDv7, active lock ID/generation, canonical manifest SHA-256, signing key ID and activation time; the state is committed atomically only after signature verification, package/launch digest checks, process-image verification, same-connection runtime identity validation and readiness succeed. It rejects rollback/replay of an older lock and a different lock digest under the same generation. An intentional binary rollback uses a newly signed lock with a higher lock_generation that pins the previously known-good product artifact; it does not reactivate an old lock file. The private signing key remains with the trusted release/updater signing authority and is never stored in the IDIOS runtime; rollback packages carry the newly signed lock.
2. **Lock pins the actual launch image.** Every external product entry in schema 1.2.0 contains a launch identity: exact package-relative executable path/size/SHA-256, native versus managed-host model, and a separately pinned application entrypoint digest for managed runtimes. For managed-host admission, the OS-observed process launch arguments must identify that exact entrypoint and the file bytes must still match the signed lock; if an OS cannot provide reliable evidence, that runtime is not attachable on that OS. Package digest and launch digests are both mandatory. A platform signer identity may additionally be pinned; it never replaces the digest.
3. **A versioned runtime-identity endpoint is required.** A product advertises `idios.product-runtime-identity` 1.0.0 in its existing descriptor `supported_contracts`, and serves `GET /.well-known/runtime-identity.json` over private IPC. IDIOS supplies a 256-bit random challenge header; the response echoes it and returns exact product/build/protocol/profile identity, runtime generation, runtime-instance UUIDv7, platform/architecture and execution model. Runtime generation is encoded as a decimal string and semantically bounded to unsigned 64-bit; challenge echo is decoded to exactly 256 bits and checked for canonical base64url encoding. The response is no-store and validated by `runtime-identity.schema.json`.
4. **The OS identifies the connected peer.** IDIOS obtains the process ID from the connected IPC object itself and independently verifies the live process image against the signed launch pin. Linux uses SO_PEERCRED plus a stable process reference and /proc executable image; macOS uses getpeereid/LOCAL_PEERPID and Security code identity validation; Windows uses the named-pipe server/client PID, a retained process handle/image path, exact digest and Authenticode validation when pinned. PID/path/command line/descriptor fields supplied by the product are not accepted as process identity.
5. **All discovery evidence is bound to one connection.** OS peer verification, product.json, runtime-identity.json, contract comparison and readiness checks are performed over the same authenticated private IPC connection. Every reconnect is re-verified. A runtime descriptor or challenge echo is not a signature and cannot override the release lock or OS-derived process evidence.
6. **Runtime generation and instance are jointly fenced.** IDIOS binds an integration session to product/profile/runtime_generation/runtime_instance_id. A restart must issue a new runtime instance ID and strictly greater persisted generation. Same generation with a different instance, a lower generation, or an unexpected image change fails closed. Existing sessions/grants are invalidated on a valid new runtime instance/generation.
7. **Existing standalone runtime attach is exact-build only.** IDIOS may attach only when the running standalone runtime is the exact build/executable pinned by the current signed lock. A mismatch is not killed or automatically replaced and does not permit a second writer; IDIOS reports the affected integration unavailable until the owner updates/restarts that runtime.
8. **Failure is integration-local and fail-closed.** Invalid signature/lock, missing launch pin, untrusted key, peer-process verification failure, build/profile/protocol/contract mismatch, challenge mismatch or generation inconsistency disables the affected product's integrated API/UI/host operations. IDIOS core and unrelated products remain usable. No TCP, PATH, floating latest, prior-lock, or alternate-build fallback is permitted.
9. **Compatibility is explicit.** Product lock schema 1.2.0 is required for new integrated Shelf/Viraz runtime admission. Legacy 1.0.0/1.1.0 manifests remain parseable for inspection/migration, but cannot authorize a runtime attachment without the new identity pins and signature contract. The existing `idios.product-integration` 1.0.0 and product descriptor JSON shape remain unchanged; the identity contract is additive.

The decision intentionally does **not** establish a security boundary against malicious code running with full privileges as the same interactive OS user. That would require a separately accepted stronger service identity/process isolation model and a change to ADR-0025, which is not selected here.

## Alternatives considered

| Alternative | Decision | Reason |
|---|---|---|
| Trust product.json build_id and protocol fields | Rejected | The descriptor is supplied by the peer being verified and can be stale or falsely self-reported. |
| Trust socket pathname, pipe name, PID file or process command line | Rejected | These are locators/metadata and are replaceable or reusable; they do not bind the connected process to the approved executable. |
| Trust package signature/digest only | Rejected | It verifies installed package bytes but not that the process currently serving IPC is the pinned executable. |
| Require product-signed descriptor JSON as the only proof | Rejected | A signature generated or stored by the product process does not by itself prove that the connected process is the approved installed build; OS peer-to-image binding is still required. |
| Replace private UDS/named-pipe IPC with a new transport | Rejected | The existing transport is accepted; platform peer-process facilities can be used without opening TCP or exposing browser IPC. |
| Create a separate OS user/service for every product now | Deferred | It would materially change installation, permissions, profile sharing and standalone attach semantics, and would reopen ADR-0025. It is a possible future stronger threat-boundary design. |
| **Signed lock + locked launch image + OS-derived live peer identity + same-connection runtime identity** | **Selected** | Binds release expectation, installed artifact, live process and runtime metadata while preserving the existing product boundaries and OS-user trust model. |

## Consequences

- Product runtime manifest schema moves to 1.2.0 for new integrated installs; schemas 1.0.0/1.1.0 remain inspectable but are not enough for integrated runtime admission.
- The release pipeline must produce a detached signature and maintain an embedded-key rotation/revocation process in IDIOS releases.
- Product packages must expose an explicit native or managed-host launch identity with exact executable and (when needed) application-entrypoint digests.
- The IDIOS runtime supervisor gains a normative OS-specific peer-image verification obligation; this is not satisfied by descriptor comparison alone.
- Product descriptors stay backward-compatible in shape; the new contract is advertised through the existing supported_contracts array and independently pinned by the signed lock.
- Existing runtime health, profile lock and host-capability decisions remain intact. Discovery failures disable only the affected integration.
- CPD-014 is resolved as a specification decision only. Release signing, process-image inspection, installer/receipt checks, standalone attach, generation fencing and platform conformance remain future implementation work.

## References

See the [Runtime Identity Contract](../contracts/runtime-identity.md) for official platform API references and the normative discovery sequence.

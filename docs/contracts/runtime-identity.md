# Product Runtime Identity and Discovery Integrity Contract

**Contract ID:** `idios.product-runtime-identity`  
**Version:** 1.0.0  
**Status:** ACCEPTED by ADR-0038  
**Provider:** IDIOS, Shelf and Viraz runtime supervisors  
**Consumer:** IDIOS runtime supervisor/integration host  
**Normative schemas:** `runtime-identity.schema.json`, `product-runtime-lock-signature.schema.json`, `product-runtime-lock-state.schema.json`, and product runtime manifest schema 1.2.0

## 1. Purpose and security boundary

This contract binds a discovered product runtime to the exact product release approved by the installed IDIOS release lock. It distinguishes:

1. **Release identity:** what the signed product lock authorizes.
2. **Installed identity:** the exact product artifact and launch files installed from that release.
3. **Live process identity:** the process actually serving the private IPC connection.
4. **Runtime identity:** product/profile/build/generation metadata returned over that same authenticated connection.

A product descriptor is self-reported metadata. It is not a signature, an authority, or proof of the executable. A PID, socket pathname, pipe name, command line, process name, or executable path alone is not product identity.

This contract does not alter ADR-0025. The selected IPC trust principal remains the interactive OS user. A malicious process with full privileges under that same user can inspect or replace same-user files/processes and is outside the v1 security guarantee. The additional checks prevent stale, accidental, mismatched, substituted or incorrectly installed product builds from being silently accepted; they do not create a sandbox or a distinct same-user adversary boundary.

## 2. Signed product lock

### 2.1 Trust root and canonical signature

New integrated product lock manifests use schema version **1.2.0**. The manifest contains:
- a UUIDv7 `lock_id`;
- `lock_generation`, a monotonically increasing unsigned 64-bit generation of the active IDIOS installation lock;
- `issued_at` as a UTC RFC 3339 timestamp;
- the exact IDIOS host version/build/platform;
- exact Shelf/Viraz product versions, build IDs, artifact paths/sizes/SHA-256 digests and contract pins;
- a per-product `launch_identity` that pins the executable image and, for managed runtimes, the application entrypoint;
- the host and product pin for `idios.product-runtime-identity` 1.0.0.

The manifest is accompanied by a detached `product-runtime-manifest.sig.json` conforming to [product-runtime-lock-signature.schema.json](../../schemas/product-runtime-lock-signature.schema.json). Any legacy per-artifact `signature` or `signer` string inside an artifact record is supplementary metadata only; it is not the detached lock signature, cannot provide a trust key, and never replaces whole-manifest signature verification.

The release signing procedure is fixed:
1. Parse the manifest as strict UTF-8 JSON, reject duplicate property names and non-I-JSON values, and validate it against schema 1.2.0. All JSON numeric values MUST be representable exactly as IEEE-754 binary64 safe integers where integer-valued (absolute value no greater than 9007199254740991); large counters such as `lock_generation` are decimal strings, not JSON numbers.
2. Produce its canonical UTF-8 byte representation using [RFC 8785 JSON Canonicalization Scheme](https://www.rfc-editor.org/rfc/rfc8785.html).
3. Calculate SHA-256 over those canonical bytes.
4. Sign `UTF8("IDIOS-PRODUCT-LOCK/v1\\n") || canonical_manifest_bytes` using Ed25519 as specified by [RFC 8032](https://www.rfc-editor.org/rfc/rfc8032.html).
5. Store algorithm, key_id, canonical-manifest SHA-256 and the unpadded base64url Ed25519 signature in the detached signature file. The verifier decodes exactly 64 signature bytes and re-encodes them to canonical unpadded base64url; non-canonical encodings are rejected.

The trust store is embedded in the installed IDIOS host/release verifier and is covered by the host installation's own trusted release/package mechanism. The verifier MUST NOT accept a public key supplied only by the manifest or its adjacent signature file. Key rotation is staged by a new trusted IDIOS release that contains both the active and next key IDs; revocation is distributed through a trusted IDIOS release. Runtime key retrieval from the network is not required and is not permitted as a fallback. The installation control plane persists the active lock state outside product-profile backups. It conforms to [product-runtime-lock-state.schema.json](../../schemas/product-runtime-lock-state.schema.json) and binds the installation UUIDv7, active lock ID/generation, canonical manifest SHA-256, signing key ID and activation time. Its active generation and manifest digest must exactly match the signed manifest/signature that was admitted. It updates that state atomically only after signature validation, package/launch digest checks, live peer-image verification, same-connection runtime identity checks and readiness succeed. It rejects a lower generation and rejects a different lock digest reusing the active generation. The generation never wraps or resets silently; exhaustion or corrupt/missing active-lock metadata fails closed and requires a trusted recovery/reinstall flow. A promotion or rollback MUST use a newly signed manifest with a strictly greater lock_generation; rollback may point to a previously installed product artifact/build, but may not replay the older signed lock itself. The lock's private signing key belongs to the trusted release/updater signing authority and is never shipped to or stored by the IDIOS runtime; a rollback bundle must carry the new higher-generation signed lock. This provides lock anti-rollback without forbidding intentional product-binary rollback.

A valid signature over a manifest does not prove that the running product process is the pinned binary. It establishes the release-lock root; process-image matching is a separate mandatory step below.

### 2.2 Legacy manifests

Manifest schemas 1.0.0 and 1.1.0 remain recognizable for inspection and controlled migration. They do not contain the mandatory launch identity pins or runtime-identity contract pin and therefore MUST NOT authorize a new or re-attached integrated Shelf/Viraz API runtime under CPD-014. The host reports an explicit identity-verification-required state and requests a supported signed 1.2.0 lock/update. It does not silently trust a legacy descriptor or downgrade to UID-only discovery.

A minimal installation with no external product runtimes may omit product entries. A product entry present in a 1.2.0 lock must include launch identity, regardless of whether the product is optional.

## 3. Locked launch identity

Every external product entry in a 1.2.0 lock contains `launch_identity`:

- `execution_model=native_executable`: the executable itself is the product runtime image.
- `execution_model=managed_host`: the OS process image is a bundled managed host (for example, an embedded language runtime) and the product application entrypoint is separately pinned.

In both modes, `executable` contains a safe package-relative path, exact byte size and SHA-256. For `managed_host`, `application_entrypoint` contains the same fields for the product's application entrypoint. At admission, the host MUST verify that this exact entrypoint path appears in the OS-inspected live process launch arguments (not a product-supplied `argv` field), resolve it beneath the locked package root, and hash the exact file bytes. The process executable must separately match the locked managed-host image. If a target OS cannot supply sufficiently reliable process launch-argument evidence for a managed runtime, that runtime is not attachable there and must be shipped as a native executable or another verifiable package form. The host MUST NOT resolve an executable from PATH, current directory, shell lookup, file association, user-controlled environment, or an arbitrary descriptor-supplied path. All paths are resolved beneath the exact verified, versioned product artifact root; traversal, symlink/reparse-point substitution and path escape are rejected.

The full product archive digest binds the package as downloaded. The executable and application-entrypoint digests bind the launch surface extracted from that archive. The installer verifies the complete package digest before extraction/promotion; runtime admission re-verifies the actual process image and the managed application entrypoint against the lock, and checks the OS-observed launch arguments for the locked entrypoint. The package root remains side-by-side and immutable for the life of that product generation.

A lock may additionally pin a platform signer identity. When present, the platform verifier MUST validate that exact signer identity as well as the SHA-256 digest. If absent, the signed release-lock digest and exact executable digest remain mandatory; absence of an OS-native signature does not permit a different executable digest.

## 4. Private runtime identity endpoint

A runtime advertising `idios.product-runtime-identity` 1.0.0 in its existing product descriptor's `supported_contracts` MUST serve:

`GET /.well-known/runtime-identity.json`

The endpoint:
- is available only over the existing authenticated private OS IPC channel;
- is never exposed through the browser, LAN, TCP loopback, or a public listener;
- uses `Cache-Control: no-store`;
- requires `X-IDIOS-Discovery-Challenge`, a fresh 256-bit cryptographically random value encoded as unpadded base64url;
- echoes that challenge in the response;
- validates against [runtime-identity.schema.json](../../schemas/runtime-identity.schema.json).

The response contains the exact product ID/version/build ID, product-integration protocol family/version, exact UUIDv7 profile ID, active `runtime_generation`, a new UUIDv7 `runtime_instance_id` for this process lifetime, platform, architecture and execution model. The runtime generation is encoded as an unsigned decimal string to preserve all 64 bits across JSON/JavaScript implementations. Semantic validation rejects zero, leading zeroes, non-decimal forms and values greater than 18446744073709551615.

The challenge echo proves freshness of the response only. The host must decode it to exactly 32 bytes and compare the exact canonical base64url string; malformed, non-canonical or mismatched challenges are rejected. It is not a signature or evidence of executable identity. IDIOS obtains process identity independently from the OS and compares all returned claims to the signed lock and the existing `/.well-known/product.json` descriptor.

The existing product descriptor schema and `GET /.well-known/product.json` shape remain unchanged. The product's `supported_contracts` MUST include `idios.product-runtime-identity` 1.0.0, and the same exact pair MUST be pinned in that product's entry in the IDIOS signed lock manifest's `additional_contracts`. The IDIOS host itself pins/provides the contract in `host.supported_contracts`.

## 5. Live IPC peer verification

The process identifier MUST come from the connected OS IPC endpoint itself, never from the runtime descriptor, registration file, PID file, command line, or a caller-supplied JSON field. The OS principal and profile ACL checks in ADR-0025 remain mandatory. The host then binds a stable process reference and verifies the actual process image. For `managed_host`, the host additionally inspects the live process launch arguments through an OS process-inspection facility, requires the locked `application_entrypoint` path to be present, resolves that path beneath the verified package root and hashes the exact entrypoint bytes. This argv inspection is not accepted as process identity by itself; it is an additional binding between an already-verified host process image and the product entrypoint. A platform that cannot reliably inspect this launch state MUST reject managed-host attachment and require a native executable/package form.

| Platform | Peer/process evidence | Required image verification |
|---|---|---|
| Linux | Obtain PID/UID/GID from `SO_PEERCRED` on the connected Unix socket. Bind the process with `pidfd_open` where supported; otherwise hold a stable `/proc/{pid}` directory reference and verify process start identity around inspection. | Open `/proc/{pid}/exe` for the connected peer and hash the executable object; compare exact SHA-256 and locked path/package identity. Reject missing/inaccessible procfs evidence, exited/reused PID, image mismatch or deleted/unverifiable image. |
| macOS | Verify effective UID/GID with `getpeereid` and obtain the connected peer PID from `LOCAL_PEERPID` on the Unix-domain socket. | Resolve the live code object by PID using Security code-signing services and validate it with `SecCodeCheckValidity`; compare the exact locked executable/build and any pinned designated requirement/team identity. Reject unavailable peer PID or unverifiable code identity. |
| Windows | Obtain the named-pipe server PID for the connected product pipe using `GetNamedPipeServerProcessId` (or the client PID when the connection direction requires it). Open and retain a process handle; bind process creation time and image path. | Resolve the process image with `QueryFullProcessImageName`, verify the exact locked image SHA-256 and package-root identity, and validate Authenticode with `WinVerifyTrust` when the lock pins a publisher identity. Reject PID reuse, inaccessible process/image, path substitution or mismatch. |

All OS process references are connection-scoped and held through verification. If the process exits, its identity cannot be read, or the host cannot establish a stable reference, the connection is rejected. A PID by itself is never persisted as a durable identity and never reused as a substitute for an OS process handle/start identity.

For `managed_host`, the peer executable must match the locked host image, the OS-inspected launch arguments must identify the locked application entrypoint, and the extracted entrypoint must match its locked size/SHA-256. The full artifact digest was verified before install/promotion. An arbitrary system interpreter, shell, or unpinned runtime host is not an allowed substitute for the locked executable.

The host MUST verify the process identity and the two discovery responses over the same authenticated IPC connection. Any reconnect requires a new peer check. It may cache the result only while it can prove the same live process identity, runtime instance ID and generation; it must not cache solely by endpoint path or PID.

## 6. Discovery and admission sequence

1. Verify the detached lock signature using the embedded trust store; validate the 1.2.0 manifest, host platform/build, lock ID, required contract pins and product artifact/launch pins. Invalid, missing, revoked or unknown-key signatures fail closed.
2. Resolve the exact versioned product artifact root from the installed product registration. Verify the artifact/install record and locked executable/entrypoint files; reject path traversal, reparse/symlink substitution and files outside the package root.
3. Locate the product's private per-profile IPC endpoint using the owner runtime registration only as a locator. The registration's PID/build/path values are untrusted hints and are never accepted as identity.
4. Connect using the selected UDS/named-pipe transport. Verify OS peer principal/profile and derive the live server process ID from the connection itself. Verify its image against `launch_identity`.
5. On that same connection, fetch `/.well-known/product.json` and `/.well-known/runtime-identity.json` (with a new challenge). Validate both schemas and compare product ID, product version, build ID, protocol family/version, profile ID, supported contract set, platform, architecture, process model, runtime generation and runtime instance.
6. Verify that every contract the host intends to use is advertised by the descriptor and pinned to the same exact version in the signed lock. Existing version-range compatibility remains necessary but cannot override an exact build mismatch.
7. Only then read `/healthz` and `/readyz` and enable the affected integration. The host binds its integration session to `(product_id, profile_id, runtime_generation, runtime_instance_id)`.

A runtime replacement MUST produce a new runtime instance ID and a strictly greater persisted runtime generation for that profile. Reuse of the same generation with a different process instance, a lower generation, or an unchanged instance ID with an unexpected process-image change fails closed. On an accepted new generation/instance, old sessions and grants are invalidated and the consumer reconnects/re-authorizes under ADR-0026/ADR-0027.

## 7. Existing standalone runtime and mismatch behavior

A standalone Shelf/Viraz runtime may be attached when it is the exact build and executable pinned by the active IDIOS lock and passes the same process verification. It is not trusted merely because it owns the expected socket or returns the expected product ID.

If a different version/build is already running for the bound profile, IDIOS MUST NOT silently attach, downgrade, kill it, or start a competing writer. It reports `product_build_mismatch` / `runtime_identity_mismatch` and leaves the product's standalone operation and user data intact. Since ADR-0026 allows only one writable runtime per profile, the user/product owner must update or stop/restart that runtime through the owner lifecycle before IDIOS can attach.

If an identity, lock, signature, digest, peer process or generation check fails:
- disable only the affected integration; keep IDIOS core and unrelated products available;
- do not expose its integrated UI/API, host-capability operations or new grants;
- do not fall back to TCP, a different binary, PATH lookup, a prior lock, a newer descriptor, or an unpinned product build;
- do not automatically terminate the process or modify its profile/data;
- return a stable safe integration state and redacted diagnostic code; never log raw IPC handles, secrets, private paths or user content.

## 8. Compatibility and implementation status

- A product runtime identity descriptor is versioned independently as `idios.product-runtime-identity` 1.0.0.
- Manifest schema 1.2.0 is required for integrated Shelf/Viraz runtime admission. Schemas 1.0.0/1.1.0 remain readable for inspection/migration but do not grant runtime admission.
- The base `idios.product-integration` 1.0.0 API and the existing product descriptor JSON shape are unchanged. The new `supported_contracts` pin and endpoint are additive.
- This contract establishes a release/build identity and stale/mismatched-process check, not a stronger same-user security boundary. A malicious same-user process with full privileges remains outside the ADR-0025 guarantee.
- ADR-0038 is an accepted specification decision only. Runtime image verification, signature verification, per-platform peer-process extraction, installation receipt integrity, PID-reuse handling, standalone attach, restart fencing and mismatch behavior remain implementation/conformance work.

## References

- [ADR-0038](../decisions/ADR-0038-product-runtime-identity-and-discovery-integrity.md)
- [ADR-0025](../decisions/ADR-0025-local-ipc-os-user-trust-boundary.md)
- [ADR-0026](../decisions/ADR-0026-single-writer-runtime-lock-and-generation-fencing.md)
- [ADR-0023](../decisions/ADR-0023-product-release-and-rollback.md)
- [RFC 8785 — JSON Canonicalization Scheme](https://www.rfc-editor.org/rfc/rfc8785.html)
- [RFC 8032 — Ed25519](https://www.rfc-editor.org/rfc/rfc8032.html)
- [Linux SO_PEERCRED](https://man7.org/linux/man-pages/man7/unix.7.html), [pidfd_open(2)](https://man7.org/linux/man-pages/man2/pidfd_open.2.html), and [proc_pid_exe(5)](https://man7.org/linux/man-pages/man5/proc_pid_exe.5.html)
- [Windows GetNamedPipeServerProcessId](https://learn.microsoft.com/en-us/windows/win32/api/winbase/nf-winbase-getnamedpipeserverprocessid), [QueryFullProcessImageName](https://learn.microsoft.com/en-us/windows/win32/api/winbase/nf-winbase-queryfullprocessimagenamew), and [WinVerifyTrust](https://learn.microsoft.com/en-us/windows/win32/api/wintrust/nf-wintrust-winverifytrust)
- [Apple getpeereid](https://developer.apple.com/library/archive/documentation/System/Conceptual/ManPages_iPhoneOS/man3/getpeereid.3.html), [LOCAL_PEERPID in XNU headers](https://github.com/apple-oss-distributions/xnu/blob/main/bsd/sys/un.h), [SecCodeCopyGuestWithAttributes](https://developer.apple.com/documentation/security/seccodecopyguestwithattributes%28_%3A_%3A_%3A_%3A%29), and [SecCodeCheckValidity](https://developer.apple.com/documentation/security/seccodecheckvalidity%28_%3A_%3A_%3A%29)

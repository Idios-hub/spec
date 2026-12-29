# ADR-0024: Platform-specific OS isolation for the Nodecode worker

**Status:** ACCEPTED target architecture; implementation and denial-path validation are release blockers  
**Owner:** Viraz  
**Date:** 2026-12-29

## Context

Nodecode v0.1.23 has an unrestricted Lisp eval model and its own process authority. A separate process, working-directory restriction, prompt instruction, Cell manifest, or Rust-side approval screen is not a security sandbox.

Viraz must support Windows, Linux, and macOS, but the enforcement mechanism is necessarily OS-specific. The integration must fail closed on a platform where the selected OS boundary is unavailable or cannot be proven.

## Decision

Use the following platform-specific isolation architecture for Nodecode and all Cells loaded into it.

### Windows — AppContainer + Job Object

- Launch Nodecode with a unique, low-privilege AppContainer identity and no broad network/device capabilities.
- Grant read-only access to the pinned Nodecode distribution and read/write access only to a private per-profile Nodecode home.
- Do not grant the IDIOS workspace, home directory, credential stores, provider tokens, or arbitrary user folders.
- Assign Nodecode to the Job Object before it can create children. Keep breakaway flags disabled, use kill-on-close, and set explicit process-count, memory, CPU/time and child-process limits. Job Objects manage a process group and its resource/lifetime limits; AppContainer provides the separate resource-access boundary.
- Pass only the required broker/IPC handles through an explicit inherited-handle allowlist. No ambient handle inheritance.
- Deny network access inside the AppContainer. Remote-provider access, if permitted for a task, is mediated by the Viraz host/provider proxy and explicit user data-flow approval.
- Verify the runtime token/AppContainer SID, granted ACLs, Job Object membership, inherited handles, and denial behavior in the actual installed package.

### Linux — Landlock + seccomp + isolated namespaces

- Require Landlock support and the minimum ABI needed for all required filesystem rules. Use Landlock rulesets to grant read-only access to the pinned Nodecode distribution and read/write access only to the private Nodecode home and explicit temporary scratch.
- Apply seccomp-BPF with no-new-privileges before executing Nodecode. Deny privilege escalation, mount/namespace manipulation, ptrace, kernel interfaces, unapproved socket families, and other syscalls not required by the runtime. Seccomp is syscall-surface reduction, not a complete sandbox by itself; Landlock and namespaces provide the complementary resource boundaries.
- Run in dedicated user, mount, PID and network namespaces. The network namespace has no external route; all outbound provider access is brokered by the Viraz host. If the required namespace isolation is unavailable, the host automation runtime is disabled.
- Keep the broker channel on explicitly passed file descriptors or a private Unix-domain socket placed inside the restricted filesystem view. Do not mount the raw workspace or host home.
- Apply cgroup v2 limits where available and mandatory per-process rlimits for memory, CPU/time, file descriptors, file size and core dumps.
- Fail closed if Landlock cannot apply the complete required policy, a required network-denial control is missing (Landlock ABI v4 for TCP and v10 for UDP, or an equivalent deny-all network namespace), required namespaces are disabled, or seccomp cannot be installed. Do not silently fall back to ordinary user permissions or silently omit an unsupported rule.

Landlock is designed for unprivileged processes and supports filesystem rules; network rules are available from ABI v4 for TCP and ABI v10 for UDP. The implementation must detect the actual ABI and never claim a rule is enforced when the running kernel does not support it.

### macOS — App Sandbox helper tool

- Package Nodecode as a signed helper executable embedded in the signed Viraz application.
- Enable the macOS App Sandbox entitlement for the host app and helper. The helper uses only the sandbox inheritance entitlement and no additional file/network/device entitlements.
- The helper receives access only to its private Nodecode home and the pinned read-only distribution through its container/support directories. Do not grant broad user-selected workspace access.
- Keep outbound and inbound network entitlements disabled for Nodecode. Any allowed external-provider request is mediated through the Viraz host and explicit data-flow policy.
- Communicate through inherited, explicitly passed pipes/handles. No TCP listener, arbitrary socket endpoint, or browser-visible broker.
- Use the hardened runtime and verify the signed entitlements and actual sandbox state at runtime. Reject unsigned or altered helper artifacts.
- If Viraz cannot be packaged with the required sandbox entitlement/inheritance model on a target distribution, Nodecode host automation stays disabled on that build.

Apple documents that a command-line helper embedded in a sandboxed macOS app inherits the containing app's sandbox when configured with the sandbox and inheritance entitlements.

## Common restrictions

All platforms MUST enforce:

1. No direct read/write access to the IDIOS workspace, Shelf library, arbitrary home directories, credential stores, SSH keys, browser profiles, or unrelated processes.
2. No ambient provider/API credentials in environment variables, command line, inherited file descriptors, prompt context or Nodecode home.
3. No direct network egress. All allowed remote requests go through a Viraz-owned provider proxy that applies provider allowlists, TLS validation, payload disclosure, size/rate limits and audit.
4. Broker requests use typed capability IDs and validated schemas. No arbitrary shell, SQL, filesystem path, or command-string execution endpoint.
5. The Nodecode process and all Cells inherit the same isolation boundary. Cells are not separately trusted or sandboxed.
6. The broker fails closed when policy, IPC authentication, runtime health, session scope, or audit cannot be verified.
7. Process memory, CPU/time, file descriptors, child count, output bytes and temporary disk are bounded.
8. Revocation cancels the active task, closes broker channels, and terminates the entire contained process tree.
9. The host records the OS, kernel/build, isolation policy version, allowed resource scope and test evidence for each launch.
10. A platform not passing its own tests must disable model-driven host automation there. Do not weaken the boundary for feature parity.

## Alternatives rejected

- A separate child process under the full user's OS identity: not a security boundary.
- A working-directory-only restriction: does not prevent absolute path, credential, process or network access.
- Prompt/tool allowlists without kernel enforcement: cannot prevent direct Nodecode eval from using process authority.
- Silent fallback to a weaker sandbox when OS features are missing: rejected; the feature remains unavailable.
- Granting direct network access to Nodecode: rejected; provider access goes through the Viraz host.

## Required proof before release

Each supported OS must pass hostile-process tests that attempt:
- Reading/writing unrelated user files, IDIOS/Shelf stores, SSH/provider credentials and browser data.
- Symlink/reparse point, hardlink, path traversal and mount/namespace escape.
- Creating unrestricted child processes, injecting into host processes, using ptrace/debug APIs, or escaping the Job/cgroup/resource limits.
- DNS, TCP, UDP, loopback/LAN, public network and data exfiltration outside the provider proxy.
- Forging/replaying broker requests, accessing another session/profile, changing arguments after approval, and bypassing revocation.
- Loading a malicious Cell that attempts the same actions from inside Nodecode.
- Continuing work after broker loss, host shutdown, policy failure, or capability revocation.

Tests must run on real supported Windows, Linux, and macOS installations, not only mocked policy functions or one CI image. Evidence includes test fixture/source, OS build/kernel, policy config, denied operation logs and a reproducible command.

## Consequences

- This ADR closes the architecture choice for the per-OS isolation mechanism, not the security proof.
- Host automation stays disabled for any OS without completed denial-path evidence.
- Nodecode RPC and provider-proxy integration must use the selected restricted IPC/egress path.
- Viraz owns these platform adapters and gates. IDIOS never bypasses them because the assistant is shown inside its UI.

## References

- [Microsoft: AppContainer isolation](https://learn.microsoft.com/en-us/windows/win32/secauthz/appcontainer-isolation)
- [Microsoft: AppContainer for legacy apps](https://learn.microsoft.com/en-us/windows/win32/secauthz/appcontainer-for-legacy-applications-)
- [Linux Kernel: Landlock LSM](https://www.kernel.org/doc/html/latest/security/landlock.html)
- [Linux Kernel: Landlock userspace API](https://www.kernel.org/doc/html/latest/userspace-api/landlock.html)
- [Linux Kernel: Seccomp BPF](https://www.kernel.org/doc/html/latest/userspace-api/seccomp_filter.html) — syscall filtering is a complementary control, not a standalone sandbox.
- [Microsoft: Job Objects](https://learn.microsoft.com/en-us/windows/win32/procthread/job-objects) — child-process grouping, resource limits and process-tree termination.
- [Apple: App Sandbox](https://developer.apple.com/documentation/security/app-sandbox)
- [Apple: Embedding a helper tool in a sandboxed app](https://developer.apple.com/documentation/xcode/embedding-a-helper-tool-in-a-sandboxed-app)
- [Viraz Security specification](https://github.com/Idios-hub/viraz/blob/main/spec/SECURITY.md)
- [Viraz Issue #22: Isolation proof](https://github.com/Idios-hub/viraz/issues/22)

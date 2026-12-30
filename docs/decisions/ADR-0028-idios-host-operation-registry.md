# ADR-0028: Bounded IDIOS host-operation registry

- **Status:** Accepted
- **Date:** 2026-12-30
- **Decision owners:** IDIOS system owner (delegated architecture decision)
- **Scope:** Operations Viraz may request from the IDIOS host
- **Related:** ADR-0021, ADR-0025, ADR-0026, ADR-0027; CPD-004; CPD-005

## Context

ADR-0027 requires IDIOS to resolve every requested operation through an IDIOS-owned registry, validate typed arguments, derive effective risk and data classification, re-read resource state, and independently authorize execution. The existing generic request envelope did not define the operation catalogue and included caller-supplied risk, classification, and summary hints. Those fields are untrusted and must not influence IDIOS policy.

A general-purpose host tool (arbitrary SQL, filesystem access, shell/command execution, arbitrary HTTP, reflection, or unrestricted CRUD) would turn the assistant integration into ambient authority and bypass IDIOS domain ownership.

## Decision

**IDIOS exposes a closed, versioned allowlist of typed domain operations.** Every operation is explicitly registered by IDIOS, implemented through the owning domain's Application service, and individually governed. Unknown, disabled, deprecated-without-compatibility, or incompatible operation IDs fail closed.

### 1. Stable identity and versioning

- Operation IDs use the stable namespace `idios.<domain>.<verb>`, for example `idios.projects.get` and `idios.issues.create`.
- Operation IDs identify semantic operations, not HTTP routes or Go method names.
- Each registry entry declares a request schema, result schema, target/resource kind, allowed caller, data classification, risk, approval rule, idempotency behavior, cancellation mode, audit category, and lifecycle state.
- Every entry has an independent operation contract version. A non-breaking optional-field addition may increment the minor version; incompatible request/result or semantic changes require a new major contract version or a new operation ID. Consumers must negotiate supported operation contract versions.
- The host publishes the effective registry through a read-only discovery endpoint. Discovery is descriptive only and never grants permission.
- Registry changes are released with the IDIOS host. No runtime registration or plugin-provided operation may expand the allowlist in v1.

### 2. v1 operation surface

The initial v1 registry is intentionally narrow:

| Operation ID | Purpose | Classification ceiling | Risk | Owner confirmation |
|---|---|---:|---:|---|
| `idios.workspace.search` | Search only the explicitly granted IDIOS collection scopes; return bounded metadata/snippets and stable refs | PRIVATE; SENSITIVE only when separately selected in grant and policy permits | Low/Medium, derived from actual collections and query | No for PRIVATE; yes for SENSITIVE |
| `idios.projects.list` | List projects within explicitly granted project scope | PRIVATE | Low | No |
| `idios.projects.get` | Read one granted project by stable ID | PRIVATE; SENSITIVE if record is classified so | Low/Medium | No for PRIVATE; yes for SENSITIVE |
| `idios.notes.get` | Read one granted note by stable ID; content is bounded and redacted according to policy | PRIVATE; SENSITIVE if classified so | Medium | Yes for SENSITIVE |
| `idios.issues.list` | List issues in an explicitly granted project or exact issue scope | PRIVATE | Low | No |
| `idios.issues.get` | Read one granted issue | PRIVATE; SENSITIVE if classified so | Low/Medium | No for PRIVATE; yes for SENSITIVE |
| `idios.issues.create` | Create an issue in a granted project with typed title/body/priority/date fields | PRIVATE | Medium | Yes |
| `idios.issues.update` | Update an existing granted issue using optimistic concurrency | PRIVATE; SENSITIVE if affected fields are classified so | Medium/High | Yes |
| `idios.issues.transition` | Move an issue to a valid target status through the Issue domain lifecycle | PRIVATE | Medium | Yes |

This list does not imply that every domain is already implemented or available. Each operation is enabled only when its owning IDIOS Application service and schema are present and the host advertises it as available. An unavailable operation is not emulated through another domain or direct SQL.

No v1 operation allows arbitrary filesystem paths, raw SQL, shell/terminal execution, process control, arbitrary network requests, secret retrieval, credential changes, policy/grant administration, backup restore, bulk deletion, or unrestricted export. Those capabilities are out of scope and require separate ADRs and explicit owner review if ever proposed.

### 3. Resource and collection scope

- Object operations require an exact stable resource ID and, for mutations, the observed resource version.
- Collection operations require an explicit named collection scope granted by the owner (for example `projects` or `issues` within one selected project). A collection scope is not a wildcard over the workspace.
- Search filters are constrained by the granted collection scope and registered filter schema. Caller-supplied IDs, filters, or query text cannot widen the grant.
- No path, URL, database key, arbitrary SQL fragment, or filesystem locator is accepted as a resource identity.
- The host resolves every target through the owning domain and rechecks existence, ownership, classification, lifecycle state, and version at execution time.

### 4. Authoritative policy fields

The IDIOS registry is the sole source of effective:
- operation availability and contract version;
- allowed caller and resource kinds;
- data classification and risk;
- owner-confirmation requirement;
- idempotency and cancellation semantics;
- maximum request/result size and execution deadline;
- audit category and retention class.

Caller-supplied risk, classification, summary, policy result, and approval claims are never authoritative. The host generates confirmation text from the canonical operation definition and resolved resource state. The request envelope carries only the operation identity, exact target, typed arguments, request/session/task correlation, grant handle, and expiry/deadline. Viraz's decision assertion remains separately bound to the canonical request digest under ADR-0027.

### 5. Execution boundary

- The host validates the envelope and operation-specific arguments before authorization.
- The host resolves the registry entry and owning Application service; no API handler or Viraz adapter may implement domain rules itself.
- The host computes canonical arguments/resource digest, issues the ADR-0027 one-time decision challenge, and independently checks the active grant, collection/object scope, policy, runtime generation, and owner confirmation.
- The host re-reads current state immediately before mutation and applies If-Match/expected-version checks.
- Mutations use durable operation records and required idempotency keys. A timeout is not interpreted as failure; the caller queries the durable operation. Detailed uncertain-outcome semantics remain CPD-005.
- The host returns a typed result or RFC 9457 error. Results are bounded, contain stable references rather than private storage paths, and are classified/redacted before crossing IPC.
- Audit records operation ID/version, caller/session/task/request IDs, target reference, effective risk/classification, each authorization gate, policy version, idempotency key digest (not raw secret material), and outcome. Sensitive argument values are omitted or redacted.

### 6. Discovery and compatibility

The host provides a read-only registry endpoint at `GET /v1/integrations/viraz/host/operations`. The response includes registry version, operation IDs, operation contract versions, enabled state, supported target kinds, and schema references. It does not disclose internal implementation paths or enable operations.

Viraz may cache discovery only for the current host build/runtime generation. The host remains authoritative on every request. Unknown operation IDs, unsupported contract versions, disabled entries, or stale registry generations fail closed with stable Problem Details codes.

### 7. Consequences

- CPD-004 is resolved as a specification decision. The operation list and common request envelope are normative v1 scope; implementation and conformance remain pending.
- CPD-005 remains open for terminal/nonterminal states, cancellation races, partial effects, uncertain outcomes, and reconciliation. The registry declares per-operation semantics but does not invent a global outcome model.
- Adding an operation requires a spec change, operation-specific schemas, risk/classification review, domain-owner review, and explicit registry entry. It cannot be added merely by exposing an internal function.
- Future destructive, financial, sensitive-egress, security, credential, backup/restore, or external-network operations require separate explicit decisions and cannot inherit permissions from this v1 registry.

## Alternatives considered

- **Generic tool/CRUD endpoint:** rejected; it makes authorization and audit too broad and bypasses domain-specific lifecycle rules.
- **Caller-declared risk/classification:** rejected; the caller is not authoritative for IDIOS-owned resources.
- **Runtime/plugin-extensible registry:** rejected for v1; it expands the trusted computing base and makes operation availability mutable outside a reviewed IDIOS release.
- **Expose all IDIOS internal services:** rejected; internal Application interfaces are not automatically cross-product contracts.

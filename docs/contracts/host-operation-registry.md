# IDIOS Host Operation Registry v1

**Status:** ACCEPTED — normative v1 operation allowlist under [ADR-0028](../decisions/ADR-0028-idios-host-operation-registry.md)  
**Provider:** IDIOS host  
**Consumer:** Viraz host only, over authenticated private product IPC  
**Contract family:** `idios.host-operations`  
**Registry version:** `1.0.0`

## 1. Normative rules

The registry is a closed allowlist. An operation is callable only when its exact ID and contract version are advertised as enabled by the current IDIOS host. Discovery never grants access. Every call must pass ADR-0027's three independent gates.

The operation ID is semantic and stable; it is not an HTTP route, Go symbol, SQL statement, or model-facing free-form tool name. All domain behavior is executed by the owning IDIOS Application service. No cross-product consumer accesses IDIOS storage directly.

Unknown, disabled, deprecated, incompatible, malformed, out-of-scope, expired, or unauthorized requests fail closed.

## 2. v1 catalogue

| Operation ID | Target | Request arguments | Result | Effective classification | Risk / confirmation |
|---|---|---|---|---|---|
| `idios.workspace.search` | Explicitly granted collection scopes | `query`, bounded `collections`, optional registered filters, `limit` (1–50), cursor | Ranked bounded result refs, snippets, classification labels, next cursor | Derived per result; PRIVATE default; SENSITIVE only with explicit grant and policy | Low/Medium; SENSITIVE requires confirmation |
| `idios.projects.list` | Explicit project collection scope | optional status filter, `limit` (1–100), cursor | Project summaries and versions | PRIVATE default, per-record override | Low; no prompt for PRIVATE |
| `idios.projects.get` | Exact project UUIDv7 | no free-form path; optional field projection from allowlist | Project detail projection and version | Resource-derived | Low/Medium; prompt if SENSITIVE |
| `idios.notes.get` | Exact note UUIDv7 | optional bounded excerpt selector; no arbitrary attachment/path read | Note metadata and bounded content | Resource-derived | Medium; prompt if SENSITIVE |
| `idios.issues.list` | Exact granted project or issue collection scope | status/priority/assignee filters from allowlist, `limit` (1–100), cursor | Issue summaries and versions | PRIVATE default, per-record override | Low; no prompt for PRIVATE |
| `idios.issues.get` | Exact issue UUIDv7 | optional allowlisted field projection | Issue detail and version | Resource-derived | Low/Medium; prompt if SENSITIVE |
| `idios.issues.create` | Exact granted project UUIDv7 | title, Markdown description, optional priority, dates, labels from registered vocabulary | Created issue ref, canonical fields, version | PRIVATE | Medium; always confirm |
| `idios.issues.update` | Exact issue UUIDv7 + expected version | allowlisted patch fields only | Updated issue ref, canonical fields, new version | Derived from changed fields/resource | Medium/High; always confirm |
| `idios.issues.transition` | Exact issue UUIDv7 + expected version | target status from current domain enum and optional reason | Updated status, version, transition metadata | PRIVATE or resource-derived | Medium; always confirm |

### Scope constraints

- Collection scopes are explicit named scopes selected by the owner in IDIOS. They are bounded to one workspace profile and the selected domain/collection; a project-scoped issue collection is further bounded to that exact project ID.
- A collection grant is not a wildcard and cannot be expanded by search syntax, filters, pagination, or model-generated IDs.
- The owner may grant exact object IDs instead of a collection scope. Exact object grants do not imply permission to list siblings or discover other records.
- Viraz may not enumerate the workspace to discover resources outside granted scopes.
- The host enforces maximum result count, snippet length, field projection, query length, and pagination lifetime. Cursors are opaque, short-lived, profile- and grant-bound.
- Search results never include SECRET values, credential material, raw file paths, or unrestricted attachment bytes.

## 3. Common request envelope

The common envelope is defined by [host-capability-request.schema.json](../../schemas/host-capability-request.schema.json). The initial typed request variants and result envelopes are defined by [host-operation-payloads.schema.json](../../schemas/host-operation-payloads.schema.json); registry entry metadata is defined by [host-operation-descriptor.schema.json](../../schemas/host-operation-descriptor.schema.json). It includes request/session/task IDs, scope handle, operation ID and contract version, a typed target selector, typed operation arguments, and a caller-requested deadline. It does not accept caller-authoritative risk, classification, or confirmation summaries.

For each operation, the host selects and validates the operation-specific argument schema registered in this document and published through the registry descriptor schema. JSON Schema is necessary but not sufficient: domain validation, grant scope, current resource state, policy, and optimistic concurrency remain mandatory.

## 4. Registry discovery

`GET /v1/integrations/viraz/host/operations` returns:
- `registry_version`;
- `runtime_generation` as an unsigned 64-bit decimal string;
- `operations[]` with `operation_id`, `contract_version`, `enabled`, `target_kinds[]`, and stable schema identifiers.

The response contains no internal paths, SQL schema, implementation names, or secret values. Viraz must re-check the advertised operation ID/version on every invocation; cached discovery is only a UI/model affordance.

## 5. Failure codes

| Code | Meaning | Retry |
|---|---|---|
| `operation_unknown` | Operation ID is not in this registry | No |
| `operation_disabled` | Registered but unavailable in this build/profile | After capability/build change only |
| `operation_version_unsupported` | Caller requested unsupported contract version | After renegotiation |
| `operation_schema_invalid` | Envelope or typed arguments invalid | Correct request |
| `operation_scope_denied` | Target/collection is outside explicit grant | No; owner must create a new grant |
| `operation_resource_changed` | Expected version no longer current | Re-read and request a new decision |
| `operation_confirmation_required` | IDIOS owner confirmation is required | Resume only through the confirmation flow |
| `operation_policy_denied` | Viraz or IDIOS policy denied | No, unless policy/owner scope changes |
| `operation_generation_stale` | Runtime generation changed | Re-establish session and grant |
| `operation_result_too_large` | Result exceeds registry limit | Narrow projection/query |
| `operation_deadline_exceeded` | Deadline reached; outcome may be uncertain | Query durable operation; do not blindly repeat |

## 6. Audit

Every accepted or rejected invocation is recorded with operation ID and contract version, request/session/task IDs, target reference, effective classification/risk, grant and decision correlation IDs, gate outcomes, policy/registry versions, and final operation reference/state. Opaque handles, raw sensitive arguments, private paths, and SECRET values are never written to audit logs.

## 7. Explicit v1 exclusions

No generic `execute`, `invoke`, `sql`, `filesystem.read`, `filesystem.write`, `shell`, `process.spawn`, `network.fetch`, `secrets.get`, arbitrary export, backup restore, policy mutation, grant administration, bulk destructive operation, or unrestricted CRUD operation exists in this registry.

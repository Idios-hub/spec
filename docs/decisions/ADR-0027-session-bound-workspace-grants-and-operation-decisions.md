# ADR-0027: Session-bound workspace grants and per-operation Viraz decisions

- **Status:** Accepted
- **Date:** 2026-12-29
- **Decision owners:** IDIOS system owner
- **Scope:** Viraz requests for IDIOS-owned workspace capabilities
- **Related:** ADR-0021, ADR-0025, ADR-0026; CPD-003 and CPD-004 in the [Contract Detail Register](../contracts/contract-detail-register.md)

## Context

Viraz may need selected workspace context and may request operations against IDIOS-owned resources. A grant that permits access to a resource or operation category is not the same as approval to perform a particular action. IDIOS remains the authority for its own data, operation registry, effective risk/classification, and host-side authorization. Viraz remains responsible for its own assistant policy and approval decision.

The v1 IPC trust model accepts the interactive OS user as the local trust principal. It does not claim cryptographic proof of a signed Viraz executable. The integration therefore needs a clear, replay-resistant protocol binding each Viraz decision to one exact operation without adding a separate cross-product signing-key infrastructure that would not strengthen the accepted same-user threat boundary.

## Decision

**Use three independent gates: an explicit IDIOS-issued session grant, a per-operation Viraz policy decision, and IDIOS's own authorization/owner-confirmation policy. None substitutes for another.**

### 1. IDIOS-issued scope grant

1. Only the IDIOS host creates, narrows, expires, and revokes a workspace grant. Nodecode, Cells, model output, and Viraz itself cannot mint or broaden one.
2. The owner selects the exact resource references, operation IDs, and maximum data classification in the IDIOS-owned UI. A grant contains no wildcard resources or wildcard operations.
3. The grant is bound to the authenticated Viraz peer connection/launch instance, IDIOS workspace profile, Viraz profile, one Viraz session, the current IDIOS runtime generation, exact resource IDs, exact operation IDs, classification ceiling, policy generation, and expiry.
4. The host generates a cryptographically random opaque handle of at least 256 bits. Store only a verifier/hash where practical. Deliver the handle only over authenticated private IPC to the Viraz host process. Never expose it to browser JavaScript, URLs, model context, command-line arguments, logs, or Nodecode/Cells.
5. The grant has a maximum absolute lifetime of 30 minutes and is not silently renewed. The owner must explicitly approve a new grant after expiry. The host may impose a shorter lifetime.
6. A grant is revoked immediately on explicit owner revocation, Viraz session termination, profile switch, runtime-generation change, relevant policy-generation change, or loss of the authenticated peer beyond the existing 30-second attachment lease.
7. Revocation blocks new operations immediately. In-flight work is cancelled when safe; otherwise it is marked/reconciled according to the operation outcome contract. Revocation never rewrites an already committed result.
8. Grant scope is an access ceiling, not blanket permission to execute every operation in that scope.

### 2. Per-operation Viraz policy decision

1. Before calling the IDIOS operation endpoint, Viraz evaluates the exact proposed operation under its own policy and any Viraz-side owner-approval requirements.
2. IDIOS creates a one-time decision challenge bound to the authenticated IPC connection, a cryptographically random 256-bit nonce, grant, session, task, peer instance, runtime generation, request ID, operation ID, canonical complete-request digest (operation, resource identity/version, and canonical arguments), and a short expiry (60 seconds maximum).
3. Viraz returns a typed decision assertion on the same authenticated IPC connection. An allow assertion includes the challenge ID, unique decision ID, exact bound identifiers/digest, Viraz policy version, decision basis (policy_allowed or owner_approved), and issue/expiry times.
4. IDIOS accepts the assertion only for the matching live challenge, authenticated connection, active grant/session/generation, exact canonical complete-request digest, and unexpired operation. The challenge ID, nonce, and decision ID are single-use; replay or mismatch fails closed.
5. A deny, missing, expired, mismatched, replayed, or malformed assertion rejects the operation. Viraz cannot use a decision assertion to expand the IDIOS grant.
6. The assertion is an authenticated-peer statement, not a digital signature or proof of executable identity. This is consistent with ADR-0025's accepted same-user trust boundary. Nodecode/Cells must never receive the IPC channel or the ability to issue these assertions.

### 3. Independent IDIOS authorization and owner confirmation

1. IDIOS resolves the operation ID in its own registry and validates the operation-specific schema. It ignores caller-declared risk, classification, target summary, and policy claims as authority.
2. IDIOS canonicalizes arguments and resource identity/version, computes effective risk and data classification, re-reads current resource state, and checks grant scope and current workspace policy.
3. IDIOS applies its own confirmation policy. High/critical-risk, destructive, irreversible, sensitive-data egress, credential/security, and other registry-designated consequential operations require explicit confirmation in the IDIOS-owned UI, even if Viraz reports owner approval.
4. Low-risk operations may proceed without a second prompt only when the IDIOS operation registry and owner policy explicitly permit it, the grant covers the exact operation/resource, and Viraz has returned a valid allow assertion.
5. The IDIOS confirmation screen is generated from IDIOS-canonicalized target, arguments, data movement, and impact. Viraz-provided summaries are untrusted display hints.
6. The final execution decision is the intersection of all gates: valid grant AND valid Viraz allow assertion AND IDIOS authorization AND any required IDIOS owner confirmation.

### 4. Revocation, expiry, and audit

- Grant and decision lifetimes use host-controlled UTC expiry values for cross-process representation and monotonic timers for in-process enforcement.
- Runtime generation changes invalidate every grant and pending decision challenge from the previous generation.
- IDIOS records grant creation/revocation, challenge issuance, accepted/rejected decision, owner confirmation, execution admission, and final outcome in its security audit stream. Logs contain IDs and redacted metadata, never opaque grant handles or sensitive arguments.
- Audit records identify whether each gate passed and the policy versions used. They do not imply that a completed operation was successful until its durable outcome is known.

## Alternatives considered

- **Grant as blanket approval:** rejected; permission scope and approval of a concrete action are different decisions.
- **Trust the IPC caller without a decision assertion:** rejected; it makes the Viraz policy gate implicit and difficult to audit or correlate.
- **Signed Viraz assertion with a separate signing-key infrastructure:** not selected for v1. ADR-0025 explicitly treats malicious same-user code as within the owner's OS trust domain; a signing key available to a same-user Viraz process would not create a meaningful boundary against that actor, while adding provisioning, rotation, recovery, and pinning complexity. Reconsider only if the threat model changes.
- **Two-phase preview/commit for every operation:** not selected as a universal requirement. The one-time challenge binds the decision to IDIOS-canonicalized request content; a dedicated preview/commit flow may be added for operation classes that need stable human-readable previews or long-running confirmation.
- **Viraz approval replacing IDIOS confirmation:** rejected; IDIOS is authoritative for its resources and must apply its own risk policy.

## Consequences and follow-up

- CPD-003 is resolved for the v1 grant/approval architecture.
- Machine-readable contracts are published in workspace-capability-grant.schema.json, viraz-policy-decision-challenge.schema.json, and viraz-policy-decision.schema.json. The 64-bit runtime generation is encoded as a decimal string on JSON wire to avoid JavaScript integer precision loss.
- CPD-004 remains open for the full IDIOS operation registry and operation-specific schemas. The schemas here define the common envelope only.
- CPD-005 remains open for durable operation/task outcomes and reconciliation.
- This decision is specification-only; implementation and security conformance remain pending.


## Accepted addendum — exact named collection scopes (2026-12-30)

The owner delegated this contract refinement as part of ADR-0028. The phrase “exact resource references” includes either (a) exact object UUIDs or (b) an explicitly selected, named collection scope. This does not introduce wildcard access.

- A collection scope names one IDIOS domain collection selected in the IDIOS-owned UI. Initial supported scope names are projects, notes, issues, and plans.
- An issues collection scope MUST be bounded to one exact parent project UUID. It cannot enumerate issues across all projects.
- A projects, notes, or plans collection scope is limited to that named collection in the current workspace profile and remains subject to classification and policy filters.
- A grant may contain object references, collection scopes, or both; it MUST contain at least one. Empty scope sets are invalid.
- Operation ID scope remains exact. A collection grant does not grant every operation; both collection scope and exact operation ID must match.
- Search filters, sort keys, pagination, query syntax, and model-generated identifiers cannot broaden the named collection scope. The host enforces the registered query/filter schema and bounded result limits.
- A collection scope is not a permission to export the entire collection, access attachments, or retrieve SECRET values.

The machine-readable grant contract is updated in [workspace-capability-grant.schema.json](../../schemas/workspace-capability-grant.schema.json). This addendum is part of ADR-0027 and is required to support the bounded v1 list/search operations in ADR-0028.

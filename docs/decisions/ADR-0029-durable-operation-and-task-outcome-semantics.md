# ADR-0029: Durable operation and task outcome semantics

- **Status:** Accepted
- **Date:** 2026-12-30
- **Decision owners:** IDIOS system owner (delegated architecture decision)
- **Scope:** Durable commands, side effects, long-running tasks, cancellation, uncertain outcomes and recovery across IDIOS, Shelf and Viraz
- **Related:** ADR-0017, ADR-0026, ADR-0027, ADR-0028; CPD-004 and CPD-005

## Context

The products need to distinguish a request being accepted from an effect being committed. A request can time out after the provider has performed a side effect; cancellation can arrive after commit; a task can contain multiple independently committed operations; and a process can crash between an external effect and local persistence.

Treating every timeout as failure or every cancellation request as a completed cancellation can cause duplicate or contradictory effects. A single status field is also insufficient to report partial effects honestly.

## Decision

**Every side-effecting command creates a durable Operation record. A Task is a separate durable orchestration record for work that spans time or coordinates multiple steps.** A Task may own zero or more child Operations. A Task is not a substitute for the authoritative Operation record.

### 1. Operation versus Task

- A Request is one transport exchange; a Command is the requested business intent.
- An Operation records one side-effecting intent and its authoritative outcome. It is owned by the product/domain that owns the affected resource.
- Every mutation returns an Operation ID, even if it completes synchronously. A synchronous response may report `succeeded` only after commit.
- A Task represents longer-running orchestration, computation, or a multi-step workflow. It may have no side effects, one operation, or multiple child operations.
- Each child Operation has its own ID, idempotency identity, state, effect certainty, and audit record.
- Viraz owns assistant Tasks. IDIOS owns IDIOS workspace Operations. Shelf owns Reader Operations. A Viraz Task may reference an IDIOS Operation but cannot become its owner or rewrite its outcome.

### 2. Operation state model

| State | Meaning | Terminal |
|---|---|---|
| `queued` | Durably admitted; no execution has started | No |
| `running` | Execution has started | No |
| `cancel_requested` | A cancellation request was accepted; provider is determining/stopping at a safe boundary | No |
| `succeeded` | The complete intended effect is authoritatively committed | Yes |
| `failed` | Execution ended and the provider knows the outcome; zero or partial effects are explicitly reported | Yes |
| `cancelled` | Provider proves no intended effect committed, or a documented compensation completed and is separately recorded | Yes |
| `outcome_unknown` | Provider cannot establish whether an effect committed; no automatic retry is safe | No; reconciliation required |

The provider must also report an independent `effect_status`:
- `none`: provider can prove no side effect committed.
- `partial`: a subset of intended effects committed and is enumerated in the result.
- `committed`: the complete intended effect committed.
- `unknown`: effect cannot yet be established.

Valid combinations:
- `succeeded` requires `committed`.
- `cancelled` requires `none`, or a `compensated` result that identifies the separate compensation Operation; compensation does not erase the original effect history.
- `failed` requires `none` or `partial`.
- `outcome_unknown` requires `unknown`.
- `queued` normally has `none`; `running` and `cancel_requested` may report `none`, `partial`, or `unknown` as evidence evolves.

Allowed transitions:
- `queued → running | cancelled | failed`
- `running → cancel_requested | succeeded | failed | cancelled | outcome_unknown`
- `cancel_requested → cancelled | succeeded | failed | outcome_unknown`
- `outcome_unknown → succeeded | failed | cancelled | outcome_unknown`, but only through an owner-controlled reconciliation decision with evidence.
- Terminal states never transition to another terminal state. Corrections are appended as a new event/compensation Operation; history is not rewritten.

A provider may add product-specific metadata, but may not change these common meanings or add a new common state without a contract-version change.

### 3. Task state and aggregation

Task states are `queued`, `running`, `cancel_requested`, `succeeded`, `partially_succeeded`, `failed`, `cancelled`, and `outcome_unknown`.

- `succeeded`: all required steps completed and all required child Operations succeeded.
- `partially_succeeded`: the workflow is terminal, at least one intended effect committed, and one or more required/optional steps failed or were cancelled. The result lists completed, failed, skipped and compensated steps.
- `failed`: the workflow is terminal, no intended effect committed, and no unresolved child Operation remains.
- `cancelled`: the workflow stopped and no intended effect committed; if any effect committed before cancellation, the Task is `partially_succeeded`, not `cancelled`.
- `outcome_unknown`: at least one required child Operation has an unresolved `outcome_unknown`, or the Task owner cannot establish whether its own external effect occurred. This state is nonterminal.
- Task aggregation never overwrites child Operation state. A Task can be `partially_succeeded` while a separately optional child step is reported as failed; it cannot be terminal while a required child effect remains unknown.

A Task result MUST include a bounded step summary and references to its child Operations. It must not infer success from a model response, stream ending, or Nodecode command-admission message.

### 4. Cancellation

- Cancellation is a durable request, not proof of rollback.
- The cancellation endpoint is idempotent. It returns the current Operation/Task state and whether cancellation was accepted, already pending, too late, or unsupported.
- A queued Operation may transition directly to `cancelled` only if the provider proves it never began.
- A running Operation first enters `cancel_requested`. The provider checks safe cancellation boundaries and persists the final outcome.
- If the intended effect already committed, the Operation remains/becomes `succeeded`; cancellation is reported as too late.
- If the provider cannot prove the outcome, it enters `outcome_unknown`.
- A compensating action is a new Operation with its own idempotency key, authorization, audit and result. The original Operation remains immutable.
- Client disconnect does not cancel durable user-requested work. Only an endpoint explicitly declared connection-scoped may cancel on disconnect.

### 5. Idempotency and retry safety

- Every side-effecting command requires an Idempotency-Key. The provider binds it to peer, product profile, operation ID, and canonical request fingerprint.
- Same key + same fingerprint returns the existing Operation/Task identity and current known state; it never starts a duplicate effect.
- Same key + different fingerprint returns `409 idempotency_key_reused`.
- An `outcome_unknown` key remains reserved until reconciliation resolves the outcome; expiry must never permit a duplicate.
- An active operation's key remains reserved until terminal state plus at least 24 hours.
- A terminal failed Operation with `effect_status=none` remains the result for its original key. A deliberate new attempt requires a new key and a new Operation, and is allowed only after the provider has proven no effect committed.
- A new attempt is forbidden while effect status is `partial` or `unknown`; the caller must reconcile or explicitly handle the partial result first.
- Where the idempotency record and local side effect share a transactional store, they commit atomically. External effects use an outbox/provider idempotency token/reconciliation record as applicable. Exactly-once execution is never claimed when the external system cannot provide it.

### 6. Reconciliation and restart

- The owning product is the sole authority that resolves its Operation outcome. A consumer cannot mark another product's operation succeeded, failed, or cancelled.
- Each operation registry entry declares whether it is local-transactional, externally idempotent, query-reconcilable, compensatable, or manual-reconciliation-only.
- On restart, the owner scans nonterminal Operations and Tasks. It resumes only work whose contract explicitly makes resume safe; otherwise it queries the external provider or enters `outcome_unknown`.
- A process must persist the operation intent and idempotency identity before dispatching an external side effect.
- Reconciliation records evidence source, time, actor (system or owner), and resulting decision. If evidence remains insufficient, the state stays `outcome_unknown`; there is no timeout-based guess.
- The product may become generally ready while an isolated operation remains `outcome_unknown`, but that operation cannot be retried and any dependent workflow remains blocked until reconciled.
- Runtime generation changes do not erase operation IDs or outcomes. New runtime instances resume/reconcile using the owning store and reject stale mutating requests from old generations.

### 7. HTTP and event behavior

- Every side-effecting command returns a durable Operation ID, state, and `effect_status`; use HTTP 202 when work remains asynchronous and 200/201 only after the represented commit is confirmed.
- `GET` of an Operation/Task is authoritative and safe to repeat.
- Cancellation returns 202 while cancellation is pending; a terminal result may be returned directly when already known.
- A timeout/504 after dispatch does not mean failure. If an operation ID is known, query it. Otherwise retry the same intent with the same Idempotency-Key.
- Durable state transition and result persistence precede publication of the corresponding durable event.
- Durable events include operation/task IDs, previous/new state, effect status, and safe result summary. Transient token/output deltas are not state evidence.

### 8. Required operation metadata

Every operation registry entry must declare:
- whether it creates a durable Operation;
- idempotency policy and key retention;
- cancellation mode and safe cancellation boundary;
- effect/reconciliation strategy;
- whether compensation is supported and the compensating operation ID;
- maximum execution deadline;
- audit category and result redaction policy.

The common machine-readable representation is [operation-task-state.schema.json](../../schemas/operation-task-state.schema.json). Common endpoint and event details are in [operation-semantics.md](../contracts/operation-semantics.md).

## Alternatives considered

- **One Task record for every mutation:** rejected; it conflates orchestration with the domain side effect and obscures ownership.
- **No durable Operation for synchronous mutations:** rejected; callers still need a stable receipt and retry identity after a lost response.
- **Treat cancellation request as cancellation completion:** rejected; a side effect may already be committed.
- **Treat timeout as failure and retry with a new key:** rejected; can duplicate an external side effect.
- **Represent partial effects as ordinary failure without structured effect status:** rejected; consumers cannot safely decide whether retry/compensation is appropriate.
- **Force every unknown outcome to block the whole product runtime:** rejected; isolate unresolved operations while preventing their retry and dependent workflow completion.

## Consequences

- CPD-005 is resolved as a specification decision. The implementation and per-product conformance work remain pending.
- Operation and Task records are separate and owner-scoped; cross-product Task references do not transfer operation authority.
- Every side-effecting command has a durable operation receipt, and uncertain effects remain explicitly unresolved until evidence is available.
- CPD-006 event replay/resynchronization and CPD-012 endpoint-specific retry mapping remain separate contract items.

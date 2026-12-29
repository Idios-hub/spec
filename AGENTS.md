# Agent Instructions — IDIOS Specification

## 1. Repository identity
This is the normative cross-product architecture and contract authority for the IDIOS product family. It is not an application repository, shared code library, runtime, or general project journal. It covers IDIOS, Shelf, Viraz, the Nodecode upstream/fork relationship, and retired components.

## 2. Accepted repository ownership baseline
- **IDIOS (Idios-hub/idios):** primary personal workspace and composition root. Owns IDIOS workspace data, domain behavior, local host/API, CLI, and integrated workspace experience. It is a Go modular monolith, not a fleet of IDIOS microservices.
- **Shelf (Idios-hub/shelf):** independent local-first reading product. Owns canonical Reader data: library, document identity/content, progress, bookmarks, annotations, quotes, migrations, and exports. IDIOS uses public contracts and stable IDs; it does not read Shelf's private database or duplicate authoritative Reader data.
- **Viraz (Idios-hub/viraz):** independent personal AI assistant. Owns assistant identity, tasks/sessions, assistant conversations and durable memory, provider configuration, approvals, audit, and Nodecode supervision. It is not an IDIOS internal package.
- **Nodecode (Idios-hub/nodecode):** organizational fork of official upstream Nodecode for mirroring and temporary patch staging. It is not an IDIOS product or the default production dependency. Viraz owns the immutable upstream version pin.
- **Engine (Idios-hub/engine):** retired. The IDIOS Go Engine remains inside idios. Do not propose a new shared Engine repository without an accepted ADR and evidence from at least two real consumers.

Integration does not imply shared databases, shared private packages, or shared lifecycle.

## 3. Non-negotiable authoring rules
1. Do not invent decisions or mark proposals accepted without explicit owner approval.
2. Do not infer implementation from design. A diagram, schema, roadmap, example, or issue is not proof that behavior exists.
3. Distinguish accepted decisions, proposals, open questions, deferred work, rejected/superseded decisions, implementation facts, and validated evidence.
4. Do not silently expand scope. Record adjacent unresolved topics as open.
5. Assign one explicit owner to every data entity, operation, API, migration, process, and security responsibility.
6. Contracts must not require private source packages, private database schemas, local filesystem layouts, or UI implementation details across repositories.
7. Give stable identifiers to normative requirements, contracts, and ADRs. Link decisions to affected repositories, issues, and contract versions.
8. Material decisions must describe product impact, compatibility, security/privacy, failure behavior, migration/rollback, and verification.
9. Verify implementation claims against the owning repository and cite exact paths, symbols, tests, release artifacts, or commits.
10. Update canonical docs, indexes, status, changelog, contract catalog, and cross-references coherently.
11. Do not create speculative placeholder specs, schemas, APIs, or repository structures.
12. This repository defines and reviews architecture/contracts. Product code, runtime features, implementation tests, and binaries belong in their owning repositories and only in an explicitly authorized implementation phase.

## 4. Decision workflow
For each topic:
1. Inventory the accepted baseline and implementation facts.
2. Inspect relevant product repositories and existing contracts.
3. State problem, actors, trust boundaries, constraints, and unresolved questions.
4. Compare options and trade-offs; keep recommendation separate from decision.
5. Obtain explicit owner direction before treating a new choice as binding.
6. Record an ADR with context, decision, alternatives, consequences, status, and links.
7. Update normative contracts/specifications and repository responsibilities.
8. Check conflicts with existing ADRs and schemas.
9. Record open questions and evidence needed to close them.

An ADR does not silently override another ADR. Mark the older decision superseded and explain the transition.

## 5. Contract design requirements
Every cross-product contract identifies:
- Producer, consumer, data owner, and system of record.
- Contract ID/version, compatibility policy, and lifecycle.
- Transport and trust boundary, including local IPC versus browser-facing HTTP.
- Authentication/peer identity, authorization, scope, and revocation.
- Request/response/event shapes, identifiers, ordering, idempotency, and size limits.
- Timeout, cancellation, retry, backpressure, and partial/unknown outcome semantics.
- Error taxonomy and version-skew behavior.
- Data classification, retention, export, deletion, and secret handling.
- Offline behavior, startup/shutdown, health, and failure isolation.
- Observability/audit requirements without sensitive-data leakage.
- Conformance evidence and compatibility test expectations.

Happy-path-only contracts are incomplete. Cover failure, cancellation, version mismatch, and authorization denial.

## 6. Architecture principles to preserve
- IDIOS remains a modular monolith with domain/application/storage/adapter boundaries.
- Shelf and Viraz remain independent products with independently owned data and lifecycles, even when integrated into IDIOS.
- Product-to-product communication uses explicit, versioned public contracts; no direct cross-product database access.
- Browser code talks to the IDIOS host API, not private product IPC.
- Local-first behavior is core; network access and remote processing are explicit and controlled.
- One personal owner is current scope. Do not introduce team/multi-tenant semantics without a new decision.
- Security boundaries requiring OS enforcement must not be represented as satisfied by an application-level approval prompt.
- Nodecode is untrusted with respect to host authority. Viraz policy/approval and IDIOS host authorization must both pass before host operations.
- Integration must not create duplicate sources of truth.
- Portability, recovery, deletion, and truthful degraded behavior are architectural requirements.

## 7. Specification language and structure
Use MUST, MUST NOT, SHOULD, SHOULD NOT, and MAY precisely. Every MUST must be testable or have a stated verification method.

Prefer:
- docs/decisions/ for ADRs.
- docs/architecture/ for topology, ownership, lifecycle, threat model, and quality attributes.
- docs/contracts/ for normative cross-component contracts.
- docs/repositories/ for repository inventory and responsibility boundaries.
- schemas/ for machine-readable contract schemas.
- docs/implementation/ for sequencing/dependencies, not claims of implementation.
- STATUS.md for accepted/open/implemented/validated state.
- CHANGELOG.md for meaningful specification changes.

Avoid duplicated normative definitions; maintain one canonical definition and link to it.

## 8. Completion review
Verify terminology/IDs, unambiguous ownership, trust boundaries, least privilege, failure/cancellation/retry/offline/version-skew behavior, data lifecycle, ADR/schema consistency, compatibility/migration impact, open-question visibility, links/indexes/status/changelog, and evidence-backed claims.

## 9. Working mode
The current authorized work mode is architecture/specification only. Do not create or modify product implementation code, runtime features, implementation tests, or coding PRs unless the owner explicitly changes this instruction. Architecture documents, ADRs, contracts, schemas, repository guidance, and planning documents are in scope.

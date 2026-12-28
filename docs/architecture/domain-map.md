# Initial IDIOS Domain Map

**Status:** PROPOSED — structural recommendation, not yet a final package/repository split  
**Scope:** Logical product domains inside the IDIOS modular monolith  
**Last updated:** 2026-12-29

This map groups product responsibilities for architecture work. It does not claim that every capability is implemented, and it does not prescribe one Git repository or process per domain.

## Principles

- A domain owns its concepts, invariants, application operations, and authoritative writes.
- Cross-domain workflows coordinate through public application contracts, not private storage tables.
- A feature route or screen is not itself a domain boundary.
- A domain may contain several features, and a feature may use more than one domain through contracts.
- AI agents and automation are clients/orchestrators of domain operations, not alternate owners of the data.
- Extracting a domain into a separate repository requires the criteria in [Repository Inventory](../repositories/inventory.md).

## Proposed logical domains

### 1. Workspace Foundation

**Responsibility:** provide the shared local environment in which all other IDIOS domains operate.

Candidate capabilities:
- workspace/profile identity and preferences;
- local application lifecycle and device access;
- settings and configuration;
- file/document references and managed binary storage;
- notification delivery and user preferences;
- workspace Activity and diagnostics;
- backup, restore, export, import, and migration coordination;
- shared authorization and privacy policy primitives.

**Ownership rule:** feature domains may consume foundation services but must not implement competing configuration, storage, permission, or notification systems.

### 2. Work and Execution Management

**Responsibility:** organize goals and work from high-level projects to individual actionable items.

Candidate capabilities:
- Repositories, Projects, Issues, Labels, Milestones, and their relationships;
- daily/weekly planning, tasks, habits, and goals;
- schedules and local jobs;
- actions exposed by IDIOS;
- work progress and status coordination.

This domain owns work-management lifecycle and progress semantics. It does not own Git hosting; connected code-hosting providers are external adapters.

### 3. Knowledge and Learning

**Responsibility:** capture, preserve, connect, and retrieve knowledge.

Candidate capabilities:
- reading/library integration;
- Notes, Quotes, Concepts, and Graph;
- annotations and source references;
- reading progress and review workflows;
- knowledge links to Projects, Issues, and plans.

The exact split between IDIOS-owned notes/concepts and Shelf-owned document/annotation records is unresolved. The goal is to link these records without maintaining duplicate authoritative copies.

### 4. Personal Life Management

**Responsibility:** support life domains beyond technical work and learning.

Candidate capabilities from the accepted vision:
- personal information and important records;
- relationships and contact context;
- financial information and planning;
- habits, routines, goals, and activities;
- additional life domains introduced through explicit product requirements.

These capabilities are part of the accepted product direction, but no detailed domain model, security classification, or feature inventory has yet been accepted. Sensitive data needs stronger authorization, export, encryption, and audit decisions than ordinary notes.

### 5. Agent Integration and Automation

**Responsibility:** integrate assistant/harness capabilities with IDIOS domains and orchestrate bounded workflows.

Candidate IDIOS-side capabilities:
- host adapter for the first-party Mimi harness;
- context assembly and source manifests;
- task/event integration with the IDIOS application;
- IDIOS capability registry, policy, approvals, and broker;
- scoped persistence and workspace integration;
- provider/model privacy controls;
- scheduled agent work and deterministic automation.

Mimi is a first-party harness project designed for an IDIOS-first integration and possible future independent extraction. It is not automatically a private IDIOS feature or a separate runtime service. Its precise source/product ownership and public host API remain OPEN.

**Ownership rule:** the IDIOS integration coordinates domain operations but does not become an alternative source of truth for Projects, Issues, Shelf records, Notes, or personal-life records. All mutations go through the owning domain's Application API and the accepted risk/approval policy.

Nodecode is the external agent runtime behind Mimi's replaceable runtime adapter, not an IDIOS domain and not the Mimi harness.

### 6. External Integration Adapters

**Responsibility:** connect IDIOS to external systems without transferring domain ownership to them.

Candidate adapters:
- GitHub, GitLab, SourceForge, and other code-hosting providers;
- local and remote AI model providers;
- calendars, email, storage, and other future systems;
- Shelf integration while its product boundary remains separate.

An adapter maps an external system into a bounded IDIOS capability. It does not silently make the remote service the canonical owner of all IDIOS data.

## Cross-domain relationships

- Work items can reference knowledge sources, documents, notes, and concepts.
- Reading and knowledge records can link to Projects/Issues without owning their lifecycle.
- Plans may reference work items and personal goals.
- Mimi may read bounded, user-selected context from any domain; write proposals must be executed by the owning domain service.
- Foundation services provide identity, storage, permissions, notifications, and export primitives to all domains.
- External adapters supply remote data/actions through explicit capabilities and data-flow policies.

## Proposed in-process organization

Within `idios`, use domain-oriented application packages and narrow contracts. Do not organize the whole codebase only by technical layer or only by UI route. A feature's UI may live under its current feature folder while its rules and writes remain in the owning Go domain/application service.

The exact package names, module boundaries, and migration sequence are **OPEN**. See [architecture/repository review Issue #2](https://github.com/Idios-hub/spec/issues/2).

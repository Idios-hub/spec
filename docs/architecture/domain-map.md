# Initial IDIOS Domain Map

**Status:** ACCEPTED initial logical domain map — internal package layout remains an implementation detail  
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

Shelf owns Reader-domain documents, annotations, quotes, bookmarks, and reading progress. IDIOS owns its Notes, Concepts, Graph, and cross-domain links; these may reference Shelf identifiers without copying or owning Shelf records.

### 4. Personal Life Management

**Responsibility:** support life domains beyond technical work and learning.

Candidate capabilities from the accepted vision:
- personal information and important records;
- relationships and contact context;
- financial information and planning;
- habits, routines, goals, and activities;
- additional life domains introduced through explicit product requirements.

These capabilities are part of the accepted product direction, but no detailed domain model, security classification, or feature inventory has yet been accepted. Sensitive data needs stronger authorization, export, encryption, and audit decisions than ordinary notes.

### 5. Viraz Integration and Automation

**Responsibility:** integrate assistant/harness capabilities with IDIOS domains and orchestrate bounded workflows.

Candidate IDIOS-side capabilities:
- public integration adapter for the independent Viraz product;
- scoped context and source manifests for IDIOS-owned records;
- task/event integration with IDIOS application workflows;
- IDIOS workspace-resource authorization and capability endpoints;
- approval hand-off and audit correlation;
- provider/data-flow declarations at the IDIOS boundary;
- scheduled IDIOS-side automation where deterministic execution is preferable.

**Ownership rule:** Viraz owns assistant identity, agent UX, sessions, task orchestration, durable assistant memory, Nodecode supervision, its own policy/approval/audit system, and assistant data lifecycle. IDIOS owns workspace identity, its domain APIs and data, and authorization for access to IDIOS-owned resources. Viraz is independently distributable and is also integrated into IDIOS. It is not an IDIOS-private module.

When Viraz requests an IDIOS operation, IDIOS validates the resource scope and calls the owning domain service. No direct database access is allowed. Nodecode is Viraz's external agent runtime, not an IDIOS domain or the Viraz host.

### 6. External Integration Adapters

**Responsibility:** connect IDIOS to external systems without transferring domain ownership to them.

Candidate adapters:
- GitHub, GitLab, SourceForge, and other code-hosting providers;
- local and remote AI model providers;
- calendars, email, storage, and other future systems;
- Shelf integration as an independently owned Reader product composed into IDIOS.

An adapter maps an external system into a bounded IDIOS capability. It does not silently make the remote service the canonical owner of all IDIOS data.

## Cross-domain relationships

- Work items can reference knowledge sources, documents, notes, and concepts.
- Reading and knowledge records can link to Projects/Issues without owning their lifecycle.
- Plans may reference work items and personal goals.
- Viraz may request bounded, user-selected context from IDIOS through the public integration contract; write proposals must be executed by the owning IDIOS domain service.
- Foundation services provide identity, storage, permissions, notifications, and export primitives to all domains.
- External adapters supply remote data/actions through explicit capabilities and data-flow policies.

## Proposed in-process organization

Within `idios`, use domain-oriented application packages and narrow contracts. Do not organize the whole codebase only by technical layer or only by UI route. A feature's UI may live under its current feature folder while its rules and writes remain in the owning Go domain/application service.

These clusters are the accepted logical map for IDIOS. They are not separate repositories or processes. Package names and file layout are implementation details inside the IDIOS modular monolith; any extraction requires the criteria in ADR-0010. Cross-product runtime contracts are specified in product-integration.md.

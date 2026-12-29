# IDIOS Specification

<p align="center">
  <img src="assets/brand/spec-banner.svg" alt="IDIOS Specification — product, architecture, repositories, and contracts" width="100%">
</p>

The normative product, architecture, repository, interface, and engineering specification for **IDIOS** and the components maintained by the **Idios-hub** organization.

This repository defines what the system is, what it must do, how it is divided, how its parts interact, and which rules every implementation must follow. It is a design and contract repository, not an implementation repository.

## Purpose

The specification is the shared source of truth used to make explicit, reviewable decisions before implementation or repository migration.

<p align="center">
  <img src="assets/brand/product-boundaries.svg" alt="Shelf and Viraz remain standalone products and integrate with IDIOS through explicit contracts" width="100%">
</p>

It will define:

- the IDIOS product vision, scope, users, and functional capabilities;
- system-wide principles, constraints, terminology, and engineering rules;
- the logical architecture, domains, components, and responsibility boundaries;
- repository ownership, dependency direction, and the intended distribution of source code;
- cross-repository contracts, communication patterns, data ownership, and compatibility;
- quality attributes and conformance expectations;
- the rationale, status, and consequences of each architectural decision.

## Specification structure

```text
.
├── README.md
├── AGENTS.md
├── STATUS.md
├── CHANGELOG.md
├── CONTRIBUTING.md
├── docs/
│   ├── README.md
│   ├── product/
│   ├── requirements/
│   ├── architecture/
│   ├── repositories/
│   ├── contracts/
│   ├── rules/
│   └── decisions/
├── schemas/
└── tests/
```

Each directory has an index explaining its scope. Accepted product, Issue-management, system-context, and repository-boundary baselines are recorded; detailed integration contracts and unresolved decisions remain tracked separately.

## Normative status

The specification distinguishes the status of every meaningful statement:

- **EXISTING** — verified in the current implementation or repository state; evidence must be cited.
- **ACCEPTED** — explicitly approved architectural or product decision.
- **PROPOSED** — candidate decision awaiting approval; it is not binding.
- **DEFERRED** — intentionally postponed; not a current implementation requirement.
- **REJECTED** — considered and explicitly not selected.
- **SUPERSEDED** — replaced by a later accepted decision; retain the historical reference.

Never present a proposal as an accepted decision, a target design as implemented behavior, or an assumption as verified fact.

## Decision process

Architecture and product decisions are made incrementally and explicitly. Each decision must identify its scope, context, options considered, selected option (if accepted), rationale, consequences, affected repositories/contracts, and verification criteria where applicable.

Unresolved questions remain visible. They must not be silently answered by implementation or documentation wording.

## Scope boundary

This repository specifies the IDIOS system and the shared rules/contracts needed across its repositories. It does not prescribe unrelated products merely because they live in the same GitHub organization. Independent products such as Viraz and Shelf receive their own product and architecture decisions; any integration with IDIOS must be described through an explicit contract. Mimi is superseded by Viraz.

## Language

Normative specification text is written in English. Discussion may happen in other languages, but accepted requirements and contracts must have one unambiguous normative wording.

## Current state

The repository contains an accepted IDIOS product vision and Project/Issue baseline, an initial modular-monolith architecture baseline, and a verified repository responsibility inventory. The architecture now records the three-product composition, supervised Viraz/Shelf runtimes, Shelf-owned library, coordinated backup format, LAN security defaults, and provisional resource budgets. Implementation and conformance work remains tracked in Issue #2. See [STATUS.md](STATUS.md) and the consolidated [architecture/repository review Issue #2](https://github.com/Idios-hub/spec/issues/2).

# Agent Instructions — IDIOS Specification

## Mission

Maintain this repository as a precise, internally consistent, decision-driven specification. Do not treat it as a general documentation dump.

## Non-negotiable rules

1. **Do not invent decisions.** Never mark a proposal as accepted without explicit owner approval.
2. **Separate fact from intent.** Label verified implementation facts, accepted decisions, proposals, deferred work, rejected options, and superseded decisions.
3. **Do not infer implementation from design.** A target architecture is not evidence that code exists or conforms.
4. **Work incrementally.** Address the specific decision or document requested. Do not silently decide adjacent topics.
5. **Resolve ambiguity.** Normative statements must identify the actor/component, required behavior, conditions, and observable outcome. Avoid vague terms such as "appropriate", "secure", "fast", or "simple" without measurable meaning.
6. **Preserve traceability.** Give stable identifiers to requirements, contracts, rules, and architecture decisions when they become normative.
7. **Record consequences.** A decision must state affected components/repositories, dependencies, compatibility implications, and migration impact.
8. **Respect ownership.** A repository may implement only behavior it owns or behavior explicitly delegated by a contract.
9. **No accidental coupling.** Do not introduce dependencies on private implementation details, internal database schemas, or UI-specific types across repository boundaries.
10. **Verify claims.** When describing existing code, inspect the relevant repository and cite exact paths, symbols, tests, or revisions.
11. **Keep the specification coherent.** Update indexes, cross-references, status records, and affected contracts when an accepted decision changes.
12. **Do not bulk-fill the scaffold.** Empty sections are intentional until their topics are discussed and decided.

## Decision workflow

For each requested topic:

1. Identify what is already known and what remains undecided.
2. Inspect relevant implementation and existing documentation when the topic depends on them.
3. Present the concrete questions, viable options, trade-offs, and recommendation separately.
4. Obtain explicit owner direction before recording a binding decision.
5. Write the decision and its consequences in the appropriate specification location.
6. Update status and traceability references.
7. Check for conflicts with existing accepted decisions.

## Normative language

Use **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**, and **MAY** only with their precise normative meanings. A MUST-level requirement must be testable or have a clearly stated verification method.

## Scope

These instructions govern authoring in this specification repository. They do not automatically define the rules for every implementation repository; shared implementation rules become binding only when explicitly accepted and referenced by the relevant contracts.

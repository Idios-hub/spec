# Contributing to the IDIOS Specification

This repository is developed through explicit, reviewable decisions.

## Before changing a normative document

- Read [AGENTS.md](AGENTS.md), [STATUS.md](STATUS.md), and the relevant document index.
- Check existing accepted decisions and contracts for conflicts.
- Verify implementation claims against the source repository and revision.
- Keep proposals visibly non-binding until explicitly approved.

## Writing requirements and contracts

Every normative statement should be atomic, unambiguous, and verifiable. Use stable identifiers when a requirement or contract is accepted. State the owner, scope, preconditions, behavior, failure behavior, and compatibility expectations where relevant.

## Architectural decisions

Substantive choices belong in the decisions area. Record context, options, trade-offs, the selected option, rationale, consequences, affected repositories, and verification/migration implications. Do not rewrite history when a decision changes; supersede it with a new decision and link both records.

## Scope discipline

A change should address the requested topic. Do not use a documentation change to silently decide unrelated product features, repository boundaries, technologies, or runtime topology.

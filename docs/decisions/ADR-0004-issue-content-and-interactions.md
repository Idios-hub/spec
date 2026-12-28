# ADR-0004: Issue content and interactions

- **Status:** Accepted with open details
- **Date:** 2026-12-29
- **Decision owners:** IDIOS product owner

## Context

Issues need enough expressive capacity to document work, reference supporting material, and break down small steps without turning every step into an independent Issue. The product also needs a clear baseline for discussion and change notifications.

## Decisions

1. Issue descriptions use Markdown.
2. There is no separate Issue Comment or threaded discussion system. The description is the editable explanatory content field.
3. Issues support both direct file attachments and links to files already stored in IDIOS.
4. Issues support both lightweight internal Checklists and Sub-issues. Checklists are for small steps that do not need independent Issue identity/lifecycle; Sub-issues are for independently trackable work. The accepted Checklist structure and progress behavior are recorded separately in [ADR-0005](ADR-0005-checklist-structure-and-progress.md).
5. The accepted baseline does not include an Issue Watch/Subscribe feature.

## Consequences

- Markdown is the baseline description format; a dedicated Rich Text editor is not required.
- The Issue data model and UI must support both attached files and references to existing IDIOS files.
- Checklist items and Sub-issues are distinct concepts and must not be conflated. Checklist completion contributes to Issue progress; the exact calculation and combination with Sub-issue progress remain open.
- No separate comment thread or arbitrary Issue-following subscription is required by this baseline.
- Notifications related to assignment/contribution are not rejected by the no-watch decision; their semantics remain open.

## Open questions

- What are the Checklist ordering and editing/deletion rules?
- What is the exact Issue progress formula, including the combination of Checklist and Sub-issue progress, and how does it propagate to Projects and Milestones?
- Where are direct attachments stored, and what are the size/type limits, preview, versioning, and permission rules?
- What happens to Issue references when a linked file is moved or deleted?
- Are any communication mechanisms outside the Issue Comment model required?
- Which events notify assignees and contributors, through which channels, and with what preferences/controls?

## Affected requirements

- [Project and Issue Management](../requirements/project-and-issue-management.md)

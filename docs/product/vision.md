# IDIOS Product Vision

**Status:** ACCEPTED  
**Scope:** IDIOS product definition  
**Last updated:** 2026-12-29

This document records explicitly accepted product direction. It does not claim that the current implementation already satisfies these requirements.

## Product identity

IDIOS is a comprehensive personal life-management system. It helps one person collect, organize, connect, understand, plan, and manage information and activity across their life.

IDIOS is not defined solely as a learning system, developer workspace, notes application, or dashboard over third-party services.

## Product domains

IDIOS covers three peer-level domains:

1. **Intellectual life:** knowledge, learning, notes, reading, ideas, research, and personal projects.
2. **Everyday management:** goals, planning, tasks, habits, and activities.
3. **Wider personal life:** personal information, relationships, finances, and other relevant areas of an individual's life.

These are peer domains within one personal system. Other domains are not subordinate to intellectual learning.

## Two complementary roles

IDIOS has two complementary roles:

- **Unified personal information system:** collect, organize, connect, and present personal information, knowledge, plans, tasks, and resources.
- **Active management assistant:** help plan and make decisions, track matters, identify conflicts or problems, and participate in execution.

The long-term direction is for IDIOS to gain substantial autonomy in managing routine matters. This is a product aspiration, not blanket authorization for any present or future action.

## Autonomy and approval

The accepted principle is risk-based autonomy:

- Routine, low-risk, reversible actions may be automated within the scope granted by the user.
- Sensitive or high-impact actions require user approval. Examples include financial transactions, deleting important data, and sending messages on the user's behalf.

The detailed risk taxonomy, permission scopes, approval experience, audit requirements, revocation, and rollback rules remain **OPEN**.

## Primary personal environment

The long-term direction is for IDIOS to become the user's primary environment and source of truth for their digital life. Information and activities should increasingly be managed within IDIOS rather than merely displayed from third-party tools.

This does not prohibit integrations. The authority model for external services, synchronization, import/export, and conflict handling remains **OPEN**.

## Product and module structure

The accepted design principle is:

**Integrated by default, separable by design.**

Modules should work together as one integrated product and experience. Their internal boundaries should nevertheless allow them to be extracted and developed as independent products relatively easily when appropriate.

This does not require every module to be independently runnable or product-complete from the beginning. Module independence does not imply a separate Git repository.

## Primary user and collaboration scope

The initial product is for one individual managing their own life. It is not initially a team or collaboration product.

The current scope has one owner/personal space. Multiple devices belonging to or used by that owner may access the same system; they are not separate users or collaborators.

Multi-user accounts and collaboration are **OUT OF SCOPE** for the current scope, without permanently ruling them out as a future direction.

## Local-first, privacy, and ownership

### Local-first operation

Core data and essential functionality must remain available on the local device without an internet connection. Cloud services, online capabilities, and synchronization are complementary rather than prerequisites for core operation.

The database technology, encryption design, synchronization protocol, conflict resolution, backup strategy, and detailed multi-device behavior remain **OPEN**.

### User ownership and portability

All IDIOS data belongs to the user. The user must be able to fully export, transfer, back up, and delete their data without mandatory dependence on IDIOS or a particular service. The product must avoid vendor lock-in.

Exact export formats, import compatibility, treatment of derived data, and deletion semantics remain **OPEN**.

### Privacy by design

Personal data must not leave the user's device without the user's knowledge and control. Local processing is preferred. When cloud AI or other remote processing is used, IDIOS must disclose what information is sent and give the user control over that sharing.

The threat model, data classification, encryption and key management, permissions, audit logs, redaction, consent details, and provider-specific policies remain **OPEN**.

## Supported environments and access

### Desktop platforms

The target desktop platforms are macOS, Windows, and Linux.

Native Android and iOS applications are not part of the current plan. This is a current scope boundary, not a permanent rejection of mobile applications.

### Desktop and Web experiences

The product is intended to provide both a standalone desktop application as the primary desktop experience and a locally accessible Web interface.

The exact architectural relationship between the desktop application and Web interface remains **OPEN**.

### Local network access

The local Web interface must be reachable by other devices on the same local network without requiring internet access. For example, a device hosting IDIOS may allow a laptop or phone browser on the same LAN to connect to it.

This requirement does not imply a native mobile application or multi-user collaboration.

## Inspiration, not specification

Obsidian is an inspiration for an integrated environment for notes, repositories, and related material. It is not a binding product template, nor does this analogy prescribe a final interface or architecture.

## Explicitly unresolved areas

The following are not decided by this document:

- detailed feature inventory and domain model beyond accepted product scope;
- visual design and interaction details;
- data model, storage technology, encryption, backup, and synchronization;
- desktop/Web process and deployment architecture;
- external integration authority and synchronization rules;
- detailed autonomy, permission, and approval policies;
- future mobile and multi-user scope.

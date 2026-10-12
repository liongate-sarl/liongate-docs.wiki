# Development & Engineering Standards

---

## Purpose

This module is the **single source of truth** for the technical practices, conventions, and guidelines that govern how software is designed, developed, reviewed, tested, and maintained across the LIONGATE engineering team.

It exists to remove inconsistency that comes from technical practices living across scattered documents, repositories, and individual developer knowledge - reducing onboarding friction and protecting long-term maintainability and quality.

> [!NOTE]
> This module defines **principles and guidelines**, not unnecessary restrictions. Where a standard is mandatory vs. recommended is called out explicitly per section; anything not yet marked is open for engineering-team discussion (see [Open Points](#9-open-points)).

**Out of scope:** framework-specific guides (Vue, React, Node.js, etc.), product/business documentation, individual project implementation details.

---

## 1. Development Workflow Standards

Covers branching strategy, feature development workflow, pull request process, code review expectations, merge requirements, and release preparation.

- [Development Workflow](Development--Workflow) - the git side of delivery: branch, commit, pull request, merge, and how each maps to a board column
- [Branching Strategy](Development--Branching-Strategy) - how branching actually works today
- [Release Management Tools](DevOps--Release-Management-Tools) - full release lifecycle, scoping to post-release follow-up

> [!NOTE]
> The ticket lifecycle itself - the board columns, their owners, and the Definition of Ready and Done - is owned by [Ticket & Issue Workflow](ProjectManagement--Ticket-And-Issue-Workflow) and [Ticket Standards](ProjectManagement--Ticket-Standards). This module covers what happens in git between those columns.

---

## 2. Coding Standards

Covers code organization principles, naming conventions, file/folder structure rules, clean code practices, reusable component/service guidelines, and error handling standards.

> [!CAUTION]
> No dedicated wiki page exists for this yet. Tracked as an open documentation gap under this module - flag to the Epic (Complete Project Wiki Documentation) if you pick this up.

---

## 3. Git & Version Control Standards

Covers branch naming conventions, commit message conventions, commit structure, pull request standards, and conflict resolution practices.

- [Development Workflow](Development--Workflow) - ticket-to-branch-to-PR traceability
- [Branching Strategy](Development--Branching-Strategy) - how branching actually works today
- [COMMIT_MESSSAGE_TEMPLATE](https://github.com/liongate-sarl/liongate-docs/blob/main/Templates/COMMIT_MESSSAGE_TEMPLATE.md) - Conventional Commits format, type table, and worked example
- [Ticket Standards](ProjectManagement--Ticket-Standards) - the ticket format a branch is cut against

---

## 4. Testing Standards

Covers required testing levels, unit testing practices, integration testing guidelines, test naming conventions, and minimum quality expectations before merging.

- [Testing Strategy](Development--Testing-Strategy) - current test coverage state and target testing approach

---

## 5. Documentation Standards

Covers when documentation is required, documentation structure rules, naming conventions, and maintenance responsibilities.

- [Home](Home) - wiki entry point and structure; supersedes the earlier Wiki Structure Review page
- [Getting Started](Onboarding--Index) - onboarding doc, references setup and conventions

---

## 6. Security & Quality Standards

Covers secure coding practices, dependency management, environment variable handling, code quality checks, and performance considerations.

- [Information Security Policy](Security--Information-Security-Policy#secure-development) - secure coding, dependency management and secret scanning
- [Secret Management Guidelines](Security--Secret-Management-Guidelines#environment-variables) - environment variable handling
- [Testing Strategy](Development--Testing-Strategy) and [Code Style & Formatting](Development--Code-Style-And-Formatting) - code quality checks

> [!CAUTION]
> No dedicated wiki page exists for performance considerations yet. Tracked as an open documentation gap under this module.

---

## 7. Tooling & Environment Standards

Covers required development tools, local environment setup expectations, recommended extensions/configurations, and development environment consistency.

- [Development Tools](Onboarding--Development-Tools)
- [Hardware & Equipment](Onboarding--Hardware-And-Equipment)
- [Software & Accounts](Onboarding--Software-And-Accounts)
- [Getting Started](Onboarding--Index) - local setup and developer onboarding

---

## 8. Engineering Principles

Shared engineering values guiding all of the above: maintainability, scalability, simplicity, automation, continuous improvement.

> [!NOTE]
> No dedicated wiki page exists for this yet - content to be authored directly in this module rather than linked, since it's a values statement rather than a process doc.

---

## 9. Open Points

- Which standards above are **mandatory** vs. **recommended**? (to be decided by engineering stakeholders)
- Who owns future updates and approvals to this module once created?
- [Coding Standards](#2-coding-standards) currently has no home - it needs a new wiki page, not just links. Security standards now live in the [Security](Security--Index) section.

---

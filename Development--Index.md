# Development & Engineering Standards

---

## Purpose

This module is the **single source of truth** for the technical practices, conventions, and guidelines that govern how software is designed, developed, reviewed, tested, and maintained across the LIONGATE engineering team.

It exists to remove inconsistency that comes from technical practices living across scattered documents, repositories, and individual developer knowledge — reducing onboarding friction and protecting long-term maintainability and quality.

> [!NOTE]
> This module defines **principles and guidelines**, not unnecessary restrictions. Where a standard is mandatory vs. recommended is called out explicitly per section; anything not yet marked is open for engineering-team discussion (see [Open Points](#9-open-points)).

**Out of scope:** framework-specific guides (Vue, React, Node.js, etc.), product/business documentation, individual project implementation details.

---

## 1. Development Workflow Standards

Covers branching strategy, feature development workflow, pull request process, code review expectations, merge requirements, and release preparation.

- [Development Workflow](https://github.com/liongate-sarl/liongate-docs/wiki/Development-Workflow) — the operational state machine (Ideas → Approved), issue lifecycle, quality gates
- [Branching Strategy](https://github.com/liongate-sarl/liongate-docs/wiki/Current-Branching-Strategy) — how branching actually works today
- [Release Management Process](https://github.com/liongate-sarl/liongate-docs/wiki/Release-Management-Process) — full release lifecycle, scoping to post-release follow-up

---

## 2. Coding Standards

Covers code organization principles, naming conventions, file/folder structure rules, clean code practices, reusable component/service guidelines, and error handling standards.

> [!CAUTION]
> No dedicated wiki page exists for this yet. Tracked as an open documentation gap under this module — flag to the Epic (Complete Project Wiki Documentation) if you pick this up.

---

## 3. Git & Version Control Standards

Covers branch naming conventions, commit message conventions, commit structure, pull request standards, and conflict resolution practices.

- [Development Workflow](https://github.com/liongate-sarl/liongate-docs/wiki/Development-Workflow) — issue tracking and ticket-to-branch traceability
- [Branching Strategy](https://github.com/liongate-sarl/liongate-docs/wiki/Current-Branching-Strategy) — how branching actually works today
- `COMMIT_MESSSAGE_TEMPLATE.md` — repo-level Conventional Commits format, type table, and worked example (linked from Development Workflow §3.3)
- `ISSUE_TEMPLATE.md` — repo-level structured issue template (linked from Development Workflow §3.2)

---

## 4. Testing Standards

Covers required testing levels, unit testing practices, integration testing guidelines, test naming conventions, and minimum quality expectations before merging.

- [Testing Strategy](https://github.com/liongate-sarl/liongate-docs/wiki/Testing-Strategy) — current test coverage state and target testing approach

---

## 5. Documentation Standards

Covers when documentation is required, documentation structure rules, naming conventions, and maintenance responsibilities.

- [Home](https://github.com/liongate-sarl/liongate-docs/wiki/Home) — wiki entry point and structure; supersedes the earlier Wiki Structure Review page
- [Getting Started](https://github.com/liongate-sarl/liongate-docs/wiki/Getting-Started) — onboarding doc, references setup and conventions

---

## 6. Security & Quality Standards

Covers secure coding practices, dependency management, environment variable handling, code quality checks, and performance considerations.

> [!CAUTION]
> No dedicated wiki page exists for this yet. Tracked as an open documentation gap under this module.

---

## 7. Tooling & Environment Standards

Covers required development tools, local environment setup expectations, recommended extensions/configurations, and development environment consistency.

- [Hardware, Software & Development Tools](https://github.com/liongate-sarl/liongate-docs/wiki/Hardware-Software-Development-Tools)
- [Getting Started](https://github.com/liongate-sarl/liongate-docs/wiki/Getting-Started) — local setup and developer onboarding

---

## 8. Engineering Principles

Shared engineering values guiding all of the above: maintainability, scalability, simplicity, automation, continuous improvement.

> [!NOTE]
> No dedicated wiki page exists for this yet — content to be authored directly in this module rather than linked, since it's a values statement rather than a process doc.

---

## 9. Open Points

- Which standards above are **mandatory** vs. **recommended**? (to be decided by engineering stakeholders)
- Who owns future updates and approvals to this module once created?
- Coding Standards and Security & Quality Standards currently have no home — need new wiki pages, not just links.

---

## 10. Definition of Done (for this module)

- [ ] Module created in the project wiki, linked from the main wiki navigation
- [ ] All 8 sections documented with either a direct link or a called-out gap
- [ ] Reviewed by engineering stakeholders
- [ ] Validated against current development practices
- [ ] Team informed about the new standards

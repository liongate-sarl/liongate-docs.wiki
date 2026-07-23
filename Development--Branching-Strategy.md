# Branching Strategy Guide

---

## 1. Purpose

This guide defines the **standard Git branching strategy** for engineering projects: how branches are created, named, used, reviewed, merged, and retired.

It exists to prevent the problems that come from inconsistent Git practices as teams grow:

- Unclear branch responsibilities
- Poor traceability between code changes and tasks
- Increased merge conflicts
- Risk of unstable code reaching production
- Difficult repository maintenance

This guide is part of the [Development & Engineering Standards](./Development-Engineering-Standards.md) module.

**Out of scope:** Git command reference documentation, Git installation instructions, repository-specific CI/CD configuration.

---

## 2. Branch Architecture

### 2.1 Protected Branches

Used for stable and integration code. Direct pushes are disallowed; changes land only via reviewed Pull Requests.

| Branch    | Purpose                                                                |
| --------- | ---------------------------------------------------------------------- |
| `main`    | Always reflects the latest stable, production-ready code               |
| `develop` | Integration branch; latest state of work destined for the next release |

### 2.2 Short-Lived Branches

Created for a single unit of work and removed once merged.

| Type    | Prefix     | Used for                                      |
| ------- | ---------- | --------------------------------------------- |
| Feature | `feature/` | New functionality                             |
| Fix     | `fix/`     | Bug fixes                                     |
| Release | `release/` | Stabilizing a release candidate before `main` |
| Hotfix  | `hotfix/`  | Urgent patches against production             |

---

## 3. Branch Naming Convention

Branch names must be consistent, ticket-traceable, and machine-parseable.

```
<type>/<TICKET-ID>-<short-description>
```

- **type** — one of `feature`, `fix`, `release`, `hotfix`
- **TICKET-ID** — the ticket the branch implements, so board automation and PM tooling can link branch → ticket
- **short-description** — lowercase, hyphen-separated, brief

**Examples:**

```
feature/LG-DOCS-014-branching-strategy-guide
fix/LG-BUG-102-footer-email-domain
hotfix/LG-INC-003-checkout-500-error
release/2026.08.0
```

> [!NOTE]
> A branch with no ticket ID is a signal the work doesn't have an issue yet — see [Development Workflow §3.1](./Development-Workflow.md).

---

## 4. Branch Lifecycle

### Task → Objective → Procedure → Result

**Objective:** every branch has a clear origin, a clear destination, and a defined end of life.

**Procedure:**

1. **Create from** — feature/fix branches are cut from `develop`; hotfix branches are cut from `main`
2. **Merge to** — feature/fix branches merge back into `develop`; hotfix branches merge into both `main` and `develop`; release branches merge into `main` (and are back-merged into `develop`)
3. **Remove when** — a branch is deleted immediately after its Pull Request is merged; long-lived local copies are not kept

**Result:** no branch outlives the work it represents, and history stays traceable from ticket → branch → PR → merge commit.

---

## 5. Pull Request & Review Process

- All changes reach a protected branch through a Pull Request — no direct pushes
- PR description follows the standard PR template, including the `Closes #<issue-number>` line so the board's Code Review automation triggers correctly
- At least one approval is required before merge
- Reviewers check code quality, adherence to [Coding Standards](./Development-Engineering-Standards.md#2-coding-standards) (once published), and Acceptance Criteria from the linked ticket
- Reviewer feedback loops back through **Changes Requested** per the [Development Workflow](./Development-Workflow.md) lifecycle

### PR Template Summary

Every Pull Request is opened using the standard PR template, which requires: a Summary of what the PR does and why; the Related Ticket (`Closes #<issue-number>`); Type of Change (feat/fix/docs/style/refactor/perf/test/devops/chore/revert); a bullet list of Changes Made; Screenshots/Evidence (required for UI/UX tickets, before/after Lighthouse scores for performance/accessibility tickets); How to Test steps for the reviewer; Additional Notes on tradeoffs or follow-ups; and a Checklist confirming the ticket ID, `Closes #` line, Acceptance Criteria, tests, CI status, and scope are all accounted for before merge.

The full template is maintained as its own standalone document:

📄 **[Pull Request Template](./PULL_REQUEST_TEMPLATE.md)**

All Pull Requests must be opened using this template.

---

## 6. Quality & Repository Standards

- **Required checks before merge:** CI must pass (lint, test, build) before a PR is mergeable
- **Merge practice:** squash noisy WIP commits before merging where the workflow allows it, so `develop`/`main` history reads cleanly — see [Commit Message Guidelines](./COMMIT_MESSSAGE_TEMPLATE.md)
- **Branch cleanup:** merged branches are deleted from the remote immediately; stale unmerged branches are reviewed and pruned periodically

---

## 7. Why This Matters

Following this strategy improves:

- **Collaboration** — clear ownership per branch, no stepping on others' work
- **Code quality** — nothing reaches a protected branch without review and passing checks
- **Production stability** — `main` is always deployable; hotfixes have a defined, fast path
- **Repository maintainability** — no accumulation of stale or ambiguously-named branches

---

## 8. Risks & Open Points

- **Risk:** developers may not consistently follow the defined workflow → **Mitigation:** enforce branch protection rules and required PR approvals at the repository settings level, not just in documentation
- **Risk:** the strategy may become outdated as team practices evolve → **Mitigation:** review and update this guide periodically, owned by Engineering
- **Open Point:** should platform-specific rules (GitHub vs. GitLab) be documented separately from this platform-agnostic guide?

---

## 9. Definition of Done

- [ ] Branch types and responsibilities documented
- [ ] Naming conventions defined
- [ ] Branch lifecycle rules documented
- [ ] Pull Request and review requirements documented
- [ ] Quality checks and merge rules defined
- [ ] Repository cleanup practices documented
- [ ] Guide linked under [Development & Engineering Standards](./Development-Engineering-Standards.md)

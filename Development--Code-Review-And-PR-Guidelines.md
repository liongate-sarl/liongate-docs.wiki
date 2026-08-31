## 1. Introduction & Objectives

**Purpose:** Code review exists to maintain code quality, spread knowledge across the team, and catch bugs before they reach production - not to gatekeep or slow delivery down.

**Scope:** These guidelines apply to all Pull Requests across LIONGATE engineering repositories, regardless of team or project.

This document is part of the [Development & Engineering Standards](Development--Index) module and complements the [Branching Strategy Guide](Development--Branching-Strategy), which covers branch mechanics, and the [Pull Request Template](https://github.com/liongate-sarl/liongate-docs/blob/main/Templates/PULL_REQUEST_TEMPLATE.md), which this document governs the use of.

---

## 2. Pull Request (PR) Submission Standards

- **Size limits** - keep PRs small and reviewable; a PR that grows far beyond a few hundred changed lines should usually be split into smaller, independently mergeable pieces
- **PR template** - every PR is opened using the standard [Pull Request Template](https://github.com/liongate-sarl/liongate-docs/blob/main/Templates/PULL_REQUEST_TEMPLATE.md) (Summary, Related Ticket, Type of Change, Changes Made, Screenshots/Evidence, How to Test, Additional Notes, Checklist) - see [Branching Strategy Guide §5](Development--Branching-Strategy#5-pull-request--review-process)
- **Context** - the PR must link its ticket via `Closes #<issue-number>`, and include screenshots or a short GIF for any UI-visible change
- **Testing requirements** - the author self-tests the change before requesting review, and includes or updates automated tests per the [Testing Strategy](Development--Testing-Strategy):
  - **Unit tests** for any new or changed business logic, written in the same PR as the code
  - **Integration tests** for any change that crosses a component or service boundary (database access, API-to-API calls, third-party integrations)
  - **End-to-end tests** only where the change touches a critical user workflow already covered by E2E suites - not required for every PR
  - A PR touching testable logic with no automated test changes should explain why in **Additional Notes**; "tested manually" is not a substitute for automated coverage on logic that can be unit tested

---

## 3. Reviewer Expectations & Etiquette

- **Response SLA** - reviewers give an initial response (approval, changes requested, or a comment acknowledging they're looking) within 24 business hours of a PR being opened or re-requested
- **Tone & empathy** - feedback addresses the code, not the author; frame comments as questions or suggestions where reasonable ("what do you think about..." rather than "this is wrong"), and assume good intent
- **Comment classification** - reviewers label non-trivial comments by severity so authors can triage at a glance:
  - `[Blocker]` - must be resolved before merge
  - `[Chore]` - should be addressed, but doesn't need to block this PR (can be a follow-up ticket)
  - `[Nitpick]` - optional stylistic preference; author's call

---

## 4. Code Quality & Technical Checklist

- **Readability** - clear naming, small focused functions, comments explain _why_ not _what_; anything a linter can enforce is enforced by tooling, not review comments (see [Coding Standards](Development--Index#2-coding-standards), once published)
- **Architecture** - the change fits the system's existing design, doesn't introduce a new pattern where an established one already covers the case, and doesn't couple unrelated concerns
- **Security** - inputs are validated, no secrets or credentials are hardcoded or logged, and the change doesn't introduce an obvious injection, auth-bypass, or data-exposure risk
- **Performance** - no unbounded loops over unbounded data, no N+1 queries introduced without justification, and no obviously wasteful memory/allocation patterns for the scale the code runs at
- **Testing** - reviewers confirm the right level of automated test was added for the change, per the [Testing Strategy](Development--Testing-Strategy#3-test-taxonomy) taxonomy (unit for isolated logic, integration for boundary-crossing changes, E2E only for critical-path additions) - not just that _some_ test exists

---

## 5. Merging & Approval Workflow

- **Approval criteria** - a PR requires at least one approval before merge; changes to shared infrastructure, security-sensitive code, or core architecture require a Tech Lead's approval specifically. A [Reviewer](ProjectManagement--Roles-And-Responsibilities#reviewer) is a hat any developer wears, never for their own change
- **CI/CD checks** - all required CI checks must pass before a PR is mergeable, per [Branching Strategy Guide §6](Development--Branching-Strategy#6-quality--repository-standards) and the [Testing Strategy §5](Development--Testing-Strategy#5-quality-gates) quality gates: automated test execution (unit + integration, and E2E where applicable), build validation, lint/static analysis, and coverage expectations proportionate to the change's risk - no merging with a red or skipped check
- **Flaky tests** - a failing check caused by a known flaky test (per [Testing Strategy §6](Development--Testing-Strategy#6-test-reliability--maintenance)) is not grounds to bypass the gate; flag it, link the existing flaky-test ticket (or open one), and get it fixed or quarantined rather than re-running until green
- **Merge strategy** - Squash and Merge is the default, so `develop`/`main` history stays one commit per PR; noisy WIP commits are squashed away automatically rather than needing manual cleanup

---

## 6. Escalation & Conflict Resolution

- **Deadlock protocol** - if author and reviewer can't reach agreement after discussing in the PR thread, the next step is a short synchronous conversation (call or in-person) rather than continuing to go back and forth in comments; if still unresolved, escalate to a tech lead
- **Tie-breaker** - the Tech Lead has final say when a decision can't be reached through discussion, being [accountable for code review](ProjectManagement--Roles-And-Responsibilities#raci); where the Tech Lead is a party to the disagreement, a reviewer not involved in it decides

---

## 7. Open Points

- [ ] Confirm whether changes to shared infrastructure need a **second** reviewer, or whether a single Tech Lead approval is enough. §5 currently says the latter.
- [ ] Confirm who arbitrates a review deadlock the Tech Lead is themselves party to.

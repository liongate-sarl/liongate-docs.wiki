
## Purpose

Describe the git side of delivery: what a developer does between picking up a planned ticket and handing the change to QA on staging. Branches, commits, pull requests, merges.

The board lifecycle — the columns, who owns each one, what moves a ticket between them — is owned by [Ticket & Issue Workflow](ProjectManagement--Ticket-And-Issue-Workflow). This page does not restate it.

---

## Overview

Two systems track the same piece of work and have to move together:

- **The board** records *where* the work is: one card, moving through the columns from `Ideas` to `Done`.
- **Git** records *what* the work changed: one branch, its commits, one pull request.

The contract between them is that a card moves because a git event happened, never ahead of it. A card in `To Review` with no open pull request is the failure this rule exists to prevent.

### The full board lifecycle

A card moves left to right through these columns. The definitions, owners, and exit criteria are on [Workflow states](ProjectManagement--Ticket-And-Issue-Workflow#workflow-states); the one-line meaning below is what each column is for on the board.

| # | Column | What it means |
| --- | --- | --- |
| 1 | `Ideas` | New ideas to evaluate |
| 2 | `Inbox` | Issues awaiting PM review |
| 3 | `Triage` | Prioritise and groom issues |
| 4 | `Backlog` | Approved issues awaiting planning |
| 5 | `Needs Clarification` | Waiting for clarification |
| 6 | `To Do` | Planned and ready for development |
| 7 | `In Progress` | Development in progress |
| 8 | `To Review` | Issue awaiting review |
| 9 | `In Review` | Issue is being reviewed |
| 10 | `Changes Requested` | Changes required after review |
| 11 | `Approved` | Changes approved and awaiting the next stage |
| 12 | `To Test` | Deployed and awaiting testing |
| 13 | `Testing` | Currently being tested |
| 14 | `Bug` | Issue found during testing |
| 15 | `Done` | Tested and completed successfully |

### The columns a developer acts in

A developer works the middle of that flow, from `To Do` to `To Test`. The table below says what has to be true in git for each of those columns.

| Column | What has happened in git |
| --- | --- |
| `To Do` | Nothing yet |
| `In Progress` | Branch cut from `develop` |
| `To Review` | Pull request opened against `develop` |
| `In Review` | Review activity on the pull request |
| `Changes Requested` | Review activity on the pull request |
| `Approved` | Pull request approved, not yet merged |
| `To Test` | Merged into `develop` and deployed to staging |

`In Review` and `Changes Requested` have no git event of their own: both are review activity on the pull request opened at `To Review`. `Testing`, `Bug`, and `Done` are QA columns with no developer git action.

> [!IMPORTANT]
> `Approved` is a pull-request outcome, not a sign-off. It means a reviewer approved the change and it is not yet merged, which is why it sits mid-flow rather than at the end. `To Test` is where a developer's involvement normally ends, and [`Done` stops at staging](ProjectManagement--Ticket-Standards#definition-of-done).

---

## Working a ticket

### 1. Start from a ticket

Work begins from an issue that is in `To Do` and assigned to you. The issue is the reference for scope and acceptance criteria — see [Ticket Standards](ProjectManagement--Ticket-Standards) for what it must contain.

If there is no issue, raise one first. Everything downstream — branch name, commit footer, pull request link — is keyed to the issue number, so work started without one has no traceable path back to the board.

### 2. Branch

Cut from `develop` (from `main` for a hotfix), named `<type>/<issue-number>-<short-description>`. Full rules, protected branches, and merge targets: [Branching Strategy](Development--Branching-Strategy).

### 3. Commit

Conventional Commits with a `Refs: <TICKET-ID>` footer on every commit, one logical change per commit. Format, type table, and a worked example: [Commit Message Guidelines](https://github.com/liongate-sarl/liongate-docs/blob/main/Templates/COMMIT_MESSSAGE_TEMPLATE.md).

The footer is what makes a commit traceable in isolation — a `git log` line has to be readable without the pull request that carried it.

### 4. Open a pull request

Against `develop`, using the [Pull Request Template](https://github.com/liongate-sarl/liongate-docs/blob/main/Templates/PULL_REQUEST_TEMPLATE.md), linking the issue with `Closes #<issue-number>`. Self-test before requesting review, and include the automated tests the change calls for. Submission standards: [Code Review & PR Guidelines §2](Development--Code-Review-And-PR-Guidelines#2-pull-request-pr-submission-standards).

The pull request is attached to the issue's card and never gets one of its own — see [Ticket & Issue Workflow](ProjectManagement--Ticket-And-Issue-Workflow#overview).

### 5. Review and merge

Reviewer expectations, comment severity, approval criteria, and the squash-and-merge default: [Code Review & PR Guidelines](Development--Code-Review-And-PR-Guidelines).

Rework re-enters at `To Review`, whether it came from `Changes Requested` or from a defect QA found after deployment. No fix reaches QA without being reviewed again.

### 6. Hand over to staging

Merging into `develop` and deploying to staging puts the card in `To Test`. The developer's part ends there. QA then moves it through `Testing`, raises a `Bug` card if it fails, and only on a clean pass does the card reach `Done`.

---

## Hotfixes

A hotfix takes the same columns and the same review and verification as anything else. Two things differ, and both are git-side:

- **The branch is cut from `main`, not `develop`**, and merges back into both — see [Branching Strategy §4](Development--Branching-Strategy#4-branch-lifecycle).
- **It does not wait for the sprint boundary.** It ships as soon as QA confirms it, per [Release](ProjectManagement--Sprint-Process#release).

The urgency is carried by `Priority: Critical` and `Type: Hotfix` on the ticket, not by skipping columns.

---

## Local environment standards

Two rules every repository is held to, independent of stack:

- **One-command startup.** Docker Compose or a dev container brings the full local environment up. A README describing a manual sequence of installs is not a substitute.
- **No secrets in git.** `.env.example` is committed with every key present and no real values; `.env` is git-ignored. Real credentials come from the approved secret store.

Step-by-step setup for a new machine is on [Local Development Setup](Onboarding--Local-Development-Setup).

---

## Open Points

- [ ] **How is a hotfix verified?** It is cut from `main`, but staging deploys `develop`. Confirm what a hotfix is verified against before it ships.
- [ ] Confirm whether `Approved` → `To Test` (merge and deploy to staging) is automated by the pipeline or moved by hand. The [column owner](ProjectManagement--Ticket-And-Issue-Workflow#workflow-states) is the Tech Lead either way.
- [ ] The commit and pull request templates exist both in the `liongate-docs` repository and as wiki pages ([Commit Message Guide](Commit-Message-Guide), [Pull Request Template](Pull-Request-Template), [Issue Template](Issue-Template)). Decide which copy is canonical and retire the other; the wiki copies are currently unlinked from the sidebar.

---

## References

- [Ticket & Issue Workflow](ProjectManagement--Ticket-And-Issue-Workflow): the board lifecycle this page hangs off
- [Ticket Standards](ProjectManagement--Ticket-Standards): ticket format, Definition of Ready, Definition of Done
- [Branching Strategy](Development--Branching-Strategy)
- [Code Review & PR Guidelines](Development--Code-Review-And-PR-Guidelines)
- [Testing Strategy](Development--Testing-Strategy)
- [Local Development Setup](Onboarding--Local-Development-Setup)

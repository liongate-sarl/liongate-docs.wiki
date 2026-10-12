
## Purpose

Define the lifecycle a ticket moves through, from the moment it is raised to the moment it is verified on staging, so every transition has a clear owner and a clear gate. Production release is tracked by the [release tag and milestone](ProjectManagement--Tools-And-Reporting#milestones), not by this board.

---

## Overview

Work is tracked as **GitHub Issues** on a **GitHub Projects** board. Two layers describe where an issue is:

- **Native GitHub state**: every issue is **Open** or **Closed**. A close is recorded as *completed* or *not planned*, and an issue can always be reopened.
- **Workflow state**: the **board column** (the `Status` field) the issue sits in, which reflects where the work actually is.

The board columns are the lifecycle. What a ticket must contain, and the quality gates at each end, are on [Ticket Standards](ProjectManagement--Ticket-Standards).

**This page owns the lifecycle.** [Development Workflow](Development--Workflow) owns the git side (branches, commits, pull requests, merges) and links here for the columns instead of restating them.

**The board holds issues, not pull requests.** A pull request references the issue it implements (`Closes #123`) and is reviewed alongside it, but it does not get its own card. Tracking both counts one piece of work twice in throughput and cycle time.

---

## Issue hierarchy

Three levels, linked with GitHub sub-issues:

```text
Epic
 └── Story
      ├── Task
      ├── Bugfix
      └── Spike
```

| Level | Meaning |
| --- | --- |
| **Epic** | A body of work spanning several sprints. Groups Stories and gives progress a place to roll up to. Anything sized above Effort 5 becomes an Epic with children. |
| **Story** | A user-facing requirement that can be completed within one sprint. |
| **Executable issue** | The unit someone actually picks up: Task, Bugfix, Spike, Chore, and the rest. |

An executable issue may hang directly off an Epic when a Story layer would add nothing. Every issue that is not an Epic should have a parent, otherwise Epic progress is incomplete. This is the rule we work to; it is not yet true of every existing issue.

---

## Issue type

Every issue carries exactly **one Type**, the native GitHub issue type, set at [Triage](ProjectManagement--Work-Intake-And-Prioritization). Type describes the *nature* of the work; [labels](ProjectManagement--Tools-And-Reporting#labels) describe its area and state.

Several types can plausibly fit one issue, so apply them in this order and stop at the first match:

1. An urgent fix for a production issue → **Hotfix**
2. Something is broken → **Bugfix**
3. A vulnerability or security hardening → **Security**
4. Research needed before implementation is possible → **Spike**
5. A container for other issues → **Epic** or **Story**
6. Otherwise, the nature of the work → **Feature** (new capability) · **Enhancement** (improve an existing one) · **UI / UX** · **Refactor** · **Technical Debt** · **Documentation** · **Test** · **DevOps** · **Integration** · **Chore**
7. Nothing above fits → **Task**

The organisation also defines **Sprint Meeting** and **Other Meeting**. They record meetings, not work, and sit outside the precedence rule.

A slow page is a good example: it is a `Bugfix` if something regressed, but `Technical Debt` or `Enhancement` if it has always been slow. The rule decides it: rule 2 fires first only when something is actually broken.

---

## Workflow states

The board has fifteen columns. The list below was checked against the live Website, Documentation, DevOps/IT, Odoo ERP and Dorothy Roffat boards on 2026-10-12; they all carry the same fifteen. Each column has one owner.

| # | Column | Owner | Purpose | Exit |
| --- | --- | --- | --- | --- |
| 1 | **Ideas** | PM | Unvalidated proposals. May never become work. | Promoted to Inbox, or closed |
| 2 | **Inbox** | PM | Every new request lands here awaiting first review. | Triaged |
| 3 | **Triage** | PM (Tech Lead consulted) | Validity, duplicates, classification, and grooming. | Accepted → Backlog; otherwise closed as *not planned* |
| 4 | **Backlog** | PM | Accepted and prioritised, awaiting planning. | Planned into a sprint |
| 5 | **Needs Clarification** | PM | Cannot proceed until the requester or PM answers a question. | Answered → back to the column it left |
| 6 | **To Do** | PM | Planned and ready for development; meets the [Definition of Ready](ProjectManagement--Ticket-Standards#definition-of-ready). | Developer starts work |
| 7 | **In Progress** | Developer | Implementation underway. | Pull request opened |
| 8 | **To Review** | Reviewer | Pull request open, awaiting a reviewer. | A reviewer picks it up |
| 9 | **In Review** | Reviewer | Pull request under technical review. | Reviewer approves → `Approved`; changes needed → `Changes Requested` |
| 10 | **Changes Requested** | Developer | Rework following review feedback. | Pull request updated → To Review |
| 11 | **Approved** | Reviewer | Pull request approved, awaiting merge. | Merged into `develop` and deployed to staging → To Test |
| 12 | **To Test** | QA | Deployed to staging, awaiting verification. | QA picks it up |
| 13 | **Testing** | QA | Verification against the acceptance criteria. | Pass → Done; fail → Bug |
| 14 | **Bug** | Developer | Defects found during verification. | Fixed → To Review |
| 15 | **Done** | QA | Verified on staging. | Terminal on the board |

**There is no deployment column.** A merge into `develop` triggers the pipeline, which deploys to staging automatically (see [Deployment: Staging](DevOps--Deployment-Staging)). The card therefore goes from `Approved` straight to `To Test`.

**`Done` means verified on staging, not live.** The change reaches staging *before* verification. Nothing on this board records a production release.

**Live means it is in a tagged release.** Production is tracked by the release tag and the [milestone](ProjectManagement--Tools-And-Reporting#milestones) it ships under. So `Done` answers "has this been verified?" and the release answers "has this shipped?". Reading `Done` as shipped is the mistake this split exists to prevent.

`Changes Requested` and `Bug` are rework loops, kept as their own columns rather than sending an item back to `In Progress`. Keeping them separate means rework shows up in the metrics instead of hiding inside `In Progress`. Both re-enter the flow at `To Review`, so no fix reaches QA without being reviewed again.

The board pairs a queue with an active state twice: `To Review`/`In Review` and `To Test`/`Testing`. The queue column is where waiting time accumulates, which is what makes a bottleneck visible before anyone has to report it.

Sprints are not columns. Which sprint an item belongs to is recorded in the **`Spring`** field (the board's name for the sprint field; its iterations are called "Spring 5", "Spring 6" and so on), set at [Sprint Planning](ProjectManagement--Sprint-Process#sprint-planning).

---

## Phases

The fifteen columns group into five phases, each with one accountable role:

| Phase | Columns | Accountable | Goal |
| --- | --- | --- | --- |
| **Intake** | Ideas → Inbox | PM | Capture everything |
| **Qualification** | Triage → Backlog (and Needs Clarification) | PM | Decide what is real work, then refine and estimate it. The Tech Lead is consulted. |
| **Development** | To Do → In Progress → To Review → In Review → Changes Requested → Approved | Developer | Build it and review it. The Reviewer approves or sends it back. |
| **Verification** | To Test → Testing → Bug | QA | Confirm it does what was asked |
| **Completion** | Done | QA | Confirm it is verified; release is tracked by tag and milestone |

Deployment to staging happens at the end of Development, on merge, and **before** verification, because the team tests on staging rather than locally. That is the biggest difference between this board and a conventional verify-then-ship flow, and it is why `Done` cannot mean shipped.

Qualification happens at [Backlog Grooming](ProjectManagement--Sprint-Process#backlog-grooming). The board runs grooming inside `Triage` rather than as a separate refinement column.

---

## How an issue moves

1. **Raised** into `Inbox`, or `Ideas` if it is a proposal rather than a request. See [Work Intake & Prioritization](ProjectManagement--Work-Intake-And-Prioritization).
2. **Triaged and groomed**: the PM confirms it is valid and not a duplicate, sets Type, Priority, area labels and parent Epic, then the item is clarified, broken down if too large, and given an Effort. Accepted work moves to `Backlog`.
3. **Planned** into a sprint: the `Spring` field is set and the issue assigned, moving it to `To Do` once it meets the Definition of Ready.
4. **Implemented**: the developer starts work, moving it to `In Progress`, then opens a pull request referencing the issue, moving it to `To Review`.
5. **Reviewed**: a reviewer picks it up, moving it to `In Review`. Approval moves it to `Approved`; requested changes move it to `Changes Requested` and back to `To Review` once addressed.
6. **Deployed to staging**: once the pull request is merged into `develop`, the pipeline deploys it and the issue moves from `Approved` to `To Test`.
7. **Verified**: QA picks it up, moving it to `Testing`, and checks it against the acceptance criteria. Passing moves it to `Done`; failing moves it to `Bug` and back through `To Review` once fixed.
8. **Released** to production at the sprint boundary, under its milestone and a release tag. The board does not record this step. See [Release](ProjectManagement--Sprint-Process#release).
9. **Reopened** if a regression surfaces later.

Steps 6 and 8 are separate deployments to separate environments. Conflating them is the error this page is written to prevent.

Branch naming, commit messages, and pull request mechanics are on [Development Workflow](Development--Workflow). This page owns the board; that page owns the git side.

---

## Blocked work

An issue that cannot progress stays in its current column. Do not move it backwards and do not park it in a separate queue.

1. Comment on the issue explaining what is blocking it and who can unblock it.
2. If the block is a missing answer from the requester or PM and work has not started, move it to `Needs Clarification`. Once answered, it returns to the column it left.
3. Raise it at the next [Daily Stand-up](ProjectManagement--Sprint-Process#daily-stand-up).

Work that is already in flight stays where it is: a card parked in a side column loses its place in the flow, so you can no longer see where it came back from or how long it sat.

> [!NOTE]
> The earlier version of this page relied on `blocked` and `needs-info` labels. Neither label exists in the `liongate-website` or `liongate-docs` repositories, so the rule above uses a comment and the `Needs Clarification` column instead. See Open Points.

---

## Metadata conventions

Every issue carries a Type, a Priority, its area labels, a parent, an assignee once work starts, a `Spring` once planned, and an Effort before it can enter `To Do`. Each field, its scale, and who sets it are documented on [Tools & Reporting](ProjectManagement--Tools-And-Reporting#fields).

---

## Open Points

- [ ] **Production release has no board state.** `Done` means verified on staging, so the board cannot answer "what is live". Release tags and milestones cover it, but milestones are closed late today (see [Milestones](ProjectManagement--Tools-And-Reporting#milestones)). Decide whether to add a `Released` column after `Done` or to enforce milestone closure.
- [ ] Decide whether `Needs Clarification` stays. It exists on every board and is empty on the Website board today. If it stays, create `blocked` and `needs-info` labels or drop them from the docs.
- [ ] The AI board (project 15) carries 17 statuses, including `Duplicate` and `To Deploy`. Align it with the other boards or decide that the extra two are wanted everywhere.
- [ ] Confirm where grooming ends. The board grooms in `Triage` and holds "approved issues awaiting planning" in `Backlog`, so the boundary between the two is a judgement call today.
- [ ] The move from `Approved` to `To Test` is made by hand: the Website project-automation workflow is switched off. Decide whether to enable it, so the card follows the merge and staging deploy.

---

## References

- [Ticket Standards](ProjectManagement--Ticket-Standards)
- [Work Intake & Prioritization](ProjectManagement--Work-Intake-And-Prioritization)
- [Sprint Process](ProjectManagement--Sprint-Process)
- [Tools & Reporting](ProjectManagement--Tools-And-Reporting)
- [Roles & Responsibilities](ProjectManagement--Roles-And-Responsibilities)
- [Development Workflow](Development--Workflow)
- [Deployment: Staging](DevOps--Deployment-Staging)

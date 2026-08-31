
## Purpose

Define the lifecycle a ticket moves through, from the moment it is raised to the moment it is verified on staging, so every transition has a clear owner and a clear gate. Production release is tracked by the [milestone](ProjectManagement--Tools-And-Reporting#milestones), not by this board.

---

## Overview

Work is tracked as **GitHub Issues** on a **GitHub Projects** board. Two layers describe where an issue is:

- **Native GitHub state**: every issue is **Open** or **Closed**. A close is recorded as *completed* or *not planned*, and an issue can always be reopened.
- **Workflow state**: the **board column** the issue sits in, which reflects where the work actually is.

The board columns are the lifecycle. What a ticket must contain, and the quality gates at each end, are on [Ticket Standards](ProjectManagement--Ticket-Standards).

**The board holds issues, not pull requests.** A pull request references the issue it implements (`Closes #123`) and is reviewed alongside it, but it does not get its own card. Tracking both counts one piece of work twice in throughput and cycle time.

---

## Issue hierarchy

Three levels, linked with GitHub sub-issues:

```text
Epic
 └── Story
      ├── Task
      ├── Bug
      └── Spike
```

| Level | Meaning |
| --- | --- |
| **Epic** | A body of work spanning several sprints. Groups Stories and gives progress a place to roll up to. |
| **Story** | A user-facing requirement that can be completed within one sprint. |
| **Executable issue** | The unit someone actually picks up: Task, Bug, Spike, Chore, and the rest. |

An executable issue may hang directly off an Epic when a Story layer would add nothing. Every issue that is not an Epic should have a parent, otherwise Epic progress is incomplete.

---

## Issue type

Every issue carries exactly **one Type**, set at [Triage](ProjectManagement--Work-Intake-And-Prioritization). Type describes the *nature* of the work; [labels](ProjectManagement--Tools-And-Reporting#labels) describe its area and triage state.

Several types can plausibly fit one issue, so apply them in this order and stop at the first match:

1. An urgent fix for a production issue → **Hotfix**
2. Something is broken → **Bug**
3. A vulnerability or security hardening → **Security**
4. Research needed before implementation is possible → **Spike**
5. A container for other issues → **Epic** or **Story**
6. Otherwise, the nature of the work → **Feature** (new capability) · **Enhancement** (improve an existing one) · **UI / UX** · **Refactor** · **Technical Debt** · **Documentation** · **Test** · **DevOps** · **Integration** · **Chore**
7. Nothing above fits → **Task**

A slow page is a good example: it is a `Bug` if something regressed, but `Technical Debt` or `Enhancement` if it has always been slow. The rule decides it: rule 2 fires first only when something is actually broken.

---

## Workflow states

| # | Column | Owner | Purpose | Exit |
| --- | --- | --- | --- | --- |
| 1 | **Ideas** | PM | Unvalidated proposals. May never become work. | Promoted to Inbox, or closed |
| 2 | **Inbox** | PM | Every new request lands here awaiting first review. | Triaged |
| 3 | **Triage** | PM, with Tech Lead where technical input is needed | Validity, duplicates, classification, and grooming. | Accepted → Backlog; otherwise closed as *not planned* |
| 4 | **Backlog** | PM | Accepted and prioritised, awaiting planning. | Planned into a sprint |
| 5 | **To Do** | PM + Tech Lead | Planned and ready for development; meets the [Definition of Ready](ProjectManagement--Ticket-Standards#definition-of-ready). | Developer starts work |
| 6 | **In Progress** | Developer | Implementation underway. | Pull request opened |
| 7 | **To Review** | Reviewer | Pull request open, awaiting a reviewer. | A reviewer picks it up |
| 8 | **In Review** | Reviewer | Pull request under technical review. | Reviewer approves → `Approved`; changes needed → `Changes Requested` |
| 9 | **Changes Requested** | Developer | Rework following review feedback. | Pull request updated → To Review |
| 10 | **Approved** | Reviewer | Pull request approved, awaiting merge and deployment. | Merged → To Deploy |
| 11 | **To Deploy** | Tech Lead | Approved and awaiting deployment to staging. | Deployed to staging → To Test |
| 12 | **To Test** | QA | Deployed to staging, awaiting verification. | QA picks it up |
| 13 | **Testing** | QA | Verification against the acceptance criteria. | Pass → Done; fail → Bug |
| 14 | **Bug** | Developer | Defects found during verification. | Fixed → To Review |
| 15 | **Done** | QA + Tech Lead | Verified on staging. | Terminal on the board |

**`Done` means verified on staging, not live.** Deployment happens at `To Deploy`, *before* verification, and it targets staging. Nothing on this board records a production release.

**Live means the milestone is closed.** Production is tracked by the [milestone](ProjectManagement--Tools-And-Reporting#milestones), which closes once everything in it is in production. So `Done` answers "has this been verified?" and the milestone answers "has this shipped?". Reading `Done` as shipped is the mistake this split exists to prevent.

`Changes Requested` and `Bug` are rework loops, kept as their own columns rather than sending an item back to `In Progress`. Keeping them separate means rework shows up in the metrics instead of hiding inside `In Progress`. Both re-enter the flow at `To Review`, so no fix reaches QA without being reviewed again.

The board pairs a queue with an active state twice — `To Review`/`In Review` and `To Test`/`Testing` — and `To Deploy` plays the same role ahead of the deployment itself. The queue column is where waiting time accumulates, which is what makes a bottleneck visible before anyone has to report it.

Sprints are not columns. Which sprint an item belongs to is recorded in the **Iteration** field, set at [Sprint Planning](ProjectManagement--Sprint-Process#sprint-planning).

---

## Phases

The fifteen columns group into six phases, each with one accountable role:

| Phase | Columns | Accountable | Goal |
| --- | --- | --- | --- |
| **Intake** | Ideas → Inbox | PM | Capture everything |
| **Qualification** | Triage → Backlog | PM + Tech Lead | Decide what is real work, then refine and estimate it |
| **Development** | To Do → In Progress → To Review → In Review → Changes Requested → Approved | Developer / Reviewer | Build it and review it |
| **Deployment** | To Deploy | Tech Lead | Get the approved change onto staging |
| **Verification** | To Test → Testing → Bug | QA | Confirm it does what was asked |
| **Completion** | Done | QA + Tech Lead | Confirm it is verified; release is tracked by milestone |

Deployment sits **before** verification, because the team tests on staging rather than locally. That is the single biggest difference between this board and a conventional verify-then-ship flow, and it is why `Done` cannot mean shipped.

Qualification happens at [Backlog Grooming](ProjectManagement--Sprint-Process#backlog-grooming). Note that the board runs grooming inside `Triage` rather than as a separate refinement column.

---

## How an issue moves

1. **Raised** into `Inbox`, or `Ideas` if it is a proposal rather than a request. See [Work Intake & Prioritization](ProjectManagement--Work-Intake-And-Prioritization).
2. **Triaged and groomed**: the PM confirms it is valid and not a duplicate, sets Type, Priority, Size, area labels and parent Epic, then the item is clarified, broken down if too large, and estimated. Accepted work moves to `Backlog`.
3. **Planned** into a sprint: the Iteration is set and the issue assigned, moving it to `To Do` once it meets the Definition of Ready.
4. **Implemented**: the developer starts work, moving it to `In Progress`, then opens a pull request referencing the issue, moving it to `To Review`.
5. **Reviewed**: a reviewer picks it up, moving it to `In Review`. Approval moves it to `Approved`; requested changes move it to `Changes Requested` and back to `To Review` once addressed.
6. **Deployed to staging**: once merged, the change is deployed, moving the issue from `To Deploy` to `To Test`.
7. **Verified**: QA picks it up, moving it to `Testing`, and checks it against the acceptance criteria. Passing moves it to `Done`; failing moves it to `Bug` and back through `To Review` once fixed.
8. **Released** to production at the sprint boundary as part of its milestone. The board does not record this step; the milestone does. See [Release](ProjectManagement--Sprint-Process#release).
9. **Reopened** if a regression surfaces later.

Steps 6 and 8 are separate deployments to separate environments. Conflating them is the error this page is written to prevent.

Branch naming, commit messages, and pull request mechanics are on [Development Workflow](Development--Workflow). This page owns the board; that page owns the git side.

---

## Blocked work

An issue that cannot progress stays in its current column. Do not move it backwards and do not park it in a separate queue.

1. Apply `blocked` (an external dependency or decision) or `needs-info` (missing requirements or access).
2. Comment on the issue explaining what is blocking it and who can unblock it.
3. Remove the label once resolved; the issue continues from where it stopped.

Blocked items are raised at the next [Daily Stand-up](ProjectManagement--Sprint-Process#daily-stand-up).

A label rather than a column, because a parked card loses its place in the flow: you can no longer see where it came back from, or how long it sat. The label keeps both.

> [!NOTE]
> The board previously carried a `Needs Clarification` column, which is the parking queue this rule exists to avoid. It was empty and has been retired in favour of `needs-info`.

---

## Metadata conventions

Every issue carries a Type, a Priority, its area labels, a parent, an assignee once work starts, an Iteration once planned, and an Effort and Estimate before it can enter `To Do`. Each field, its scale, and who sets it are documented on [Tools & Reporting](ProjectManagement--Tools-And-Reporting#fields).

---

## Open Points

- [ ] **Production release has no board state.** `Done` means verified on staging, so the board cannot answer "what is live". The milestone covers it, but only if milestones are closed rigorously. Decide whether to add a `Released` column after `Done` or to rely on the milestone.
- [ ] Confirm where grooming ends. The board grooms in `Triage` and holds "approved issues awaiting planning" in `Backlog`, so the boundary between the two is a judgement call today.
- [ ] Retire the `Duplicate` and `Needs Clarification` columns from the board. Both are documented here as retired; the columns themselves still exist.

> [!NOTE]
> The fifteen columns above were verified against the live board on 2026-08-28. The board also carries `Duplicate` and `Needs Clarification`, which are deliberately not documented as workflow states — see [Triage](ProjectManagement--Work-Intake-And-Prioritization#triage) and [Blocked work](#blocked-work) for what replaces them.

---

## References

- [Ticket Standards](ProjectManagement--Ticket-Standards)
- [Work Intake & Prioritization](ProjectManagement--Work-Intake-And-Prioritization)
- [Sprint Process](ProjectManagement--Sprint-Process)
- [Tools & Reporting](ProjectManagement--Tools-And-Reporting)
- [Roles & Responsibilities](ProjectManagement--Roles-And-Responsibilities)
- [Development Workflow](Development--Workflow)

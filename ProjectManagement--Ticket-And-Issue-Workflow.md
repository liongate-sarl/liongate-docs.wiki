# Ticket & Issue Workflow

## Purpose

Define the lifecycle a ticket moves through, from the moment it is raised to the moment it is live in production, so every transition has a clear owner and a clear gate.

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
| 3 | **Triage** | PM, with Tech Lead where technical input is needed | Validity, duplicates, classification. | Accepted → Backlog; otherwise closed as *not planned* |
| 4 | **Backlog** | PM | Accepted and prioritised, not yet refined. | Enters grooming |
| 5 | **Ready** | PM + Tech Lead | Refined; meets the [Definition of Ready](ProjectManagement--Ticket-Standards#definition-of-ready). | Pulled into a sprint |
| 6 | **In Progress** | Developer | Implementation underway. | Pull request opened |
| 7 | **Code Review** | Reviewer | Pull request under technical review. | Approved and merged → QA Testing; changes needed → Changes Requested |
| 8 | **Changes Requested** | Developer | Rework following review feedback. | Pull request updated → Code Review |
| 9 | **QA Testing** | QA | Verification against the acceptance criteria. | Pass → Ready for Release; fail → Bug Fixing |
| 10 | **Bug Fixing** | Developer | Defects found during verification. | Fixed → Code Review |
| 11 | **Ready for Release** | QA + Tech Lead | Verified and awaiting deployment. | Deployed |
| 12 | **Done** | QA + Tech Lead | Live in production. | Terminal |

**`Done` means deployed.** An item that is merged but not released sits in `Ready for Release`, not `Done`. See [Release](ProjectManagement--Sprint-Process#release) for what moves it.

`Changes Requested` and `Bug Fixing` are rework loops, kept as their own columns rather than sending an item back to `In Progress`. Keeping them separate means rework shows up in the metrics instead of hiding inside `In Progress`.

Sprints are not columns. Which sprint an item belongs to is recorded in the **Iteration** field, set at [Sprint Planning](ProjectManagement--Sprint-Process#sprint-planning).

---

## Phases

The twelve columns group into five phases, each with one accountable role:

| Phase | Columns | Accountable | Goal |
| --- | --- | --- | --- |
| **Intake** | Ideas → Inbox → Triage | PM | Capture everything; decide what is real work |
| **Qualification** | Backlog → Ready | PM + Tech Lead | Refine and estimate until the item can be planned |
| **Development** | In Progress → Code Review → Changes Requested | Developer / Reviewer | Build it and review it |
| **Quality Assurance** | QA Testing → Bug Fixing | QA | Confirm it does what was asked |
| **Release** | Ready for Release → Done | QA + Tech Lead | Get it into production |

Qualification happens at [Backlog Grooming](ProjectManagement--Sprint-Process#backlog-grooming).

---

## How an issue moves

1. **Raised** into `Inbox`, or `Ideas` if it is a proposal rather than a request. See [Work Intake & Prioritization](ProjectManagement--Work-Intake-And-Prioritization).
2. **Triaged**: the PM confirms it is valid and not a duplicate, then sets Type, Priority, Size, area labels, and parent Epic. Accepted work moves to `Backlog`.
3. **Groomed**: clarified, broken down if too large, and estimated until it meets the Definition of Ready, then moved to `Ready`.
4. **Planned** into a sprint: the Iteration is set and the issue assigned, moving it to `In Progress`.
5. **Implemented**: the developer opens a pull request referencing the issue, moving it to `Code Review`.
6. **Reviewed**: approved and merged moves it to `QA Testing`; requested changes move it to `Changes Requested` and back again once addressed.
7. **Verified**: QA checks it against the acceptance criteria. Passing moves it to `Ready for Release`; failing moves it to `Bug Fixing` and back through review once fixed.
8. **Released** at the sprint boundary, moving it to `Done`. The issue is closed when the deployment is confirmed.
9. **Reopened** if a regression surfaces later.

Branch naming, commit messages, and pull request mechanics are on [Development Workflow](Development--Workflow). This page owns the board; that page owns the git side.

---

## Blocked work

An issue that cannot progress stays in its current column. Do not move it backwards and do not park it in a separate queue.

1. Apply `blocked` (an external dependency or decision) or `needs-info` (missing requirements or access).
2. Comment on the issue explaining what is blocking it and who can unblock it.
3. Remove the label once resolved; the issue continues from where it stopped.

Blocked items are raised at the next [Daily Stand-up](ProjectManagement--Sprint-Process#daily-stand-up).

---

## Metadata conventions

Every issue carries a Type, a Priority, its area labels, a parent, an assignee once work starts, an Iteration once planned, and an Effort and Estimate before it can leave `Ready`. Each field, its scale, and who sets it are documented on [Tools & Reporting](ProjectManagement--Tools-And-Reporting#fields).

---

## Open Points

- [ ] Confirm whether a second reviewer is required for changes to shared infrastructure.

---

## References

- [Ticket Standards](ProjectManagement--Ticket-Standards)
- [Work Intake & Prioritization](ProjectManagement--Work-Intake-And-Prioritization)
- [Sprint Process](ProjectManagement--Sprint-Process)
- [Tools & Reporting](ProjectManagement--Tools-And-Reporting)
- [Roles & Responsibilities](ProjectManagement--Roles-And-Responsibilities)
- [Development Workflow](Development--Workflow)

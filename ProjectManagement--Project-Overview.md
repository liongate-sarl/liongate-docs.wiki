
## Purpose

Explain how the LionGate team plans, tracks, and delivers work, so any team member understands the delivery model at a glance.

---

## Overview

This section documents how the team organises and delivers its work: the methodology, the ceremonies, the roles, and the path a piece of work takes from request to done. Written for LionGate engineers, it is the source of truth for how we work here.

Start here, then follow the links for detail.

---

## Methodology

LionGate runs **Scrum**: work is delivered in fixed-length sprints from a prioritised backlog, and the team adjusts both its plan and its process at the end of each one.

In practice:

- Sprints are two weeks.
- The backlog lives in GitHub Projects, ordered by the PM.
- Every sprint ends with a retrospective that can change how the next one runs.

We follow it pragmatically. A ceremony that stops earning its time gets changed at a retrospective rather than endured.

---

## Sprint cadence

Each sprint runs for two weeks — ten working days, 80 hours per person — around four ceremonies: a **Daily Stand-up** every morning, **Backlog Grooming** the day before the sprint ends, **Sprint Planning** on the boundary, and a **Sprint Retrospective** at the end.

Timeboxes, facilitators, agendas, and the inputs and outputs of each are on [Sprint Process](ProjectManagement--Sprint-Process), which holds the authoritative copy.

Work ships on the sprint boundary, every fortnight. The Tech Lead and QA approve it together; there is no separate release manager and no Sprint Review.

---

## Roles

| Role | Focus |
| --- | --- |
| **Project Manager (PM)** | Owns priorities, the backlog, and stakeholder communication. |
| **Tech Lead** | Owns technical direction and quality. |
| **Reviewer** | Reviews a given pull request. A hat any developer or the Tech Lead wears. |
| **QA** | Owns verification against the Definition of Done. |
| **Developers** | Build the work, from a ready ticket to a reviewed, tested change. |

The team is currently around ten people and grows as members join. Full responsibilities and decision rights are on [Roles & Responsibilities](ProjectManagement--Roles-And-Responsibilities).

---

## How work flows

Every piece of work passes through six phases, tracked as columns on the board:

| Phase | Accountable | What happens |
| --- | --- | --- |
| **Intake** | PM | A request is captured and queued for review |
| **Qualification** | PM + Tech Lead | It is triaged, classified, groomed and estimated until it meets the [Definition of Ready](ProjectManagement--Ticket-Standards#definition-of-ready) |
| **Development** | Developer / Reviewer | It is planned into a sprint, built, and reviewed |
| **Deployment** | Tech Lead | The approved change is deployed to staging |
| **Verification** | QA | It is verified on staging against its acceptance criteria |
| **Completion** | QA + Tech Lead | It reaches the [Definition of Done](ProjectManagement--Ticket-Standards#definition-of-done) and waits in its milestone for release |

**We deploy before we verify.** The change goes to staging first and QA tests it there, so `Done` means verified on staging — not live.

**Live means the milestone is closed.** Production is tracked by the milestone, not by a board column. The fifteen columns behind these phases are on [Ticket & Issue Workflow](ProjectManagement--Ticket-And-Issue-Workflow).

**GitHub Projects** is the system of record throughout. The backlog, the board, and the issue lifecycle all live there.

---

## Section pages

Read in this order. Each page assumes the one before it.

| # | Page | Covers |
| --- | --- | --- |
| 1 | [Roles & Responsibilities](ProjectManagement--Roles-And-Responsibilities) | Who does what, and who decides what |
| 2 | [Work Intake & Prioritization](ProjectManagement--Work-Intake-And-Prioritization) | How work arrives, gets triaged, sized, and ordered |
| 3 | [Ticket Standards](ProjectManagement--Ticket-Standards) | How to write a ticket, and when it is ready and done |
| 4 | [Sprint Process](ProjectManagement--Sprint-Process) | The two-week cadence, capacity, and the release |
| 5 | [Ticket & Issue Workflow](ProjectManagement--Ticket-And-Issue-Workflow) | The board columns and how an issue moves through them |
| 6 | [Tools & Reporting](ProjectManagement--Tools-And-Reporting) | GitHub Projects fields, labels, and the metrics we track |

---

## Open Points

This page summarises; the open questions sit with the pages that own them. The one affecting everything here is that no role has a named person yet — tracked on [Roles & Responsibilities](ProjectManagement--Roles-And-Responsibilities#open-points).

---

## References

- [Development Workflow](Development--Workflow): the git side of delivery, covering branches, commits, and pull requests
- [Team Structure & RACI Matrix](Onboarding--Team-Structure-And-RACI-Matrix): service and repository ownership

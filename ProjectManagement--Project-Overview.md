# Project Overview

## Purpose

Explain how the LionGate team plans, tracks, and delivers work, so any team member understands the delivery model at a glance.

---

## Overview

This section documents how the team organises and delivers its work — the methodology, the sprint rhythm, the ceremonies, the roles, and the path a piece of work takes from request to done. It is written for LionGate engineers and is the source of truth for how we work here.

Start on this page for the shape of the process, then follow the links into each page for the detail.

---

## Methodology

LionGate runs **Scrum** — iterative delivery built around fixed-length sprints, a prioritised backlog, and a small set of recurring ceremonies that keep the team aligned.

In practice:

- Work is delivered in **two-week sprints**.
- Work is pulled from a **prioritised backlog** managed in GitHub Projects.
- The team **inspects and adapts** its plan and its process at the end of every sprint.

We follow Scrum pragmatically rather than dogmatically. The goal is predictable delivery and a tight feedback loop, not ceremony for its own sake.

---

## Sprint cadence

Each sprint runs for two weeks around these ceremonies:

| Ceremony | When | Timebox |
| --- | --- | --- |
| **Daily Stand-up** | Every working day, 08:45–09:00 | 15 min |
| **Backlog Grooming** | Day before sprint end | — |
| **Sprint Planning** | Sprint boundary | — |
| **Sprint Retrospective** | End of sprint | — |


Work ships on the sprint boundary, every fortnight. The Tech Lead and QA approve it together; there is no separate release manager and no Sprint Review. Agendas, facilitators, and the inputs and outputs of each ceremony are on [Sprint Process](ProjectManagement--Sprint-Process).

---

## Roles

| Role | Focus |
| --- | --- |
| **Project Manager (PM)** | Owns priorities, the backlog, and stakeholder communication. |
| **Tech Lead** | Owns technical direction and quality. |
| **Reviewer** | Reviews a given pull request — a hat any developer or the Tech Lead wears. |
| **QA** | Owns verification against the Definition of Done. |
| **Developers** | Build the work, from a ready ticket to a reviewed, tested change. |

The team is currently around ten people and grows as members join. Full responsibilities and decision rights are on [Roles & Responsibilities](ProjectManagement--Roles-And-Responsibilities).

---

## How work flows

Every piece of work passes through five phases, tracked as columns on the board:

| Phase | Accountable | What happens |
| --- | --- | --- |
| **Intake** | PM | A request is captured, triaged, and either accepted or closed with a reason |
| **Qualification** | PM + Tech Lead | It is refined and estimated at grooming until it meets the [Definition of Ready](ProjectManagement--Ticket-Standards#definition-of-ready) |
| **Development** | Developer / Reviewer | It is planned into a sprint, built, and reviewed |
| **Quality Assurance** | QA | It is verified against its acceptance criteria |
| **Release** | Tech Lead + QA | It ships at the sprint boundary and reaches the [Definition of Done](ProjectManagement--Ticket-Standards#definition-of-done) |

**Done means deployed.** Work that is merged and verified but not yet released is not finished — it waits in `Ready for Release`. The twelve columns behind these phases are on [Ticket & Issue Workflow](ProjectManagement--Ticket-And-Issue-Workflow).

**GitHub Projects** is the system of record throughout — the backlog, the board, and the issue lifecycle all live there.

---

## Section pages

Read in this order — each page assumes the one before it:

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

- [ ] Risk management is not documented in this section. There is no risk register, escalation path, or delivery-risk review defined — decide whether that belongs here or under operations.
- [ ] Roadmap and longer-range planning are not covered here. Sprint Planning handles the next two weeks only; decide where the product-level roadmap lives.
- [ ] Assign a named person to each role.

---

## References

- [Development Workflow](Development--Workflow) — the git side of delivery: branches, commits, and pull requests
- [Team Structure & RACI Matrix](Onboarding--Team-Structure-And-RACI-Matrix) — service and repository ownership

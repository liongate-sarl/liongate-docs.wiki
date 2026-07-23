# Sprint Process

## Purpose

Describe how a sprint runs — the two-week cadence, each ceremony's goal and outputs, and how a release leaves the sprint — so every sprint follows the same rhythm.

---

## Overview

The team runs **two-week sprints**. Each one follows the same cadence:

| Ceremony | When | Timebox | Facilitator |
| --- | --- | --- | --- |
| [Daily Stand-up](#daily-stand-up) | Every working day, 08:45–09:00 | 15 min | Team |
| [Backlog Grooming](#backlog-grooming) | Day before sprint end | _TBD_ | PM |
| [Sprint Planning](#sprint-planning) | Sprint boundary | _TBD_ | PM |
| [Sprint Retrospective](#sprint-retrospective) | End of sprint | _TBD_ | PM / rotating |
| [Release](#release) | Sprint boundary | — | Tech Lead + QA |

A sprint is 80 hours per person, of which at most 60 are committed to planned work — see [Capacity](#capacity).

---

## Daily Stand-up

- **When:** every working day, 08:45–09:00 (15 minutes).
- **Goal:** synchronise the team and surface blockers early.
- **Format:** each member answers three questions — what did I do since yesterday, what will I do today, and what is blocking me. Anything needing discussion is taken offline with the people involved, so the stand-up stays inside its timebox.

Items carrying `blocked` or `needs-info` are raised here.

This is a team synchronisation point, not a status report to management.

---

## Backlog Grooming

- **When:** the day before the sprint ends.
- **Goal:** get the top of the backlog ready to be planned.
- **Activities:** clarify requirements and acceptance criteria, break down items that are too large, and estimate — until they meet the [Definition of Ready](ProjectManagement--Ticket-Standards#definition-of-ready).
- **Output:** groomed, estimated items moved from `Backlog` to `Ready`.

Grooming is the qualification step of the [workflow](ProjectManagement--Ticket-And-Issue-Workflow#phases). Nothing reaches a sprint without passing through it. Estimation practice is on [Work Intake & Prioritization](ProjectManagement--Work-Intake-And-Prioritization#estimation).

---

## Sprint Planning

- **When:** the sprint boundary, at the start of the new sprint.
- **Goal:** agree the sprint scope and goal.
- **Activities:** review priorities, pull items from `Ready` into the sprint, assign them, run the capacity check below, set the Iteration field, and confirm the sprint goal.
- **Output:** a committed sprint backlog on the board, with no assignee over capacity.

---

## Capacity

A sprint is **80 hours** per person — ten working days at eight hours. No one is committed to all of it.

**An assignee takes at most 60 hours of work in a sprint.**

The remaining 20 hours is not slack. It is the code review, the ceremonies, the questions from other people, the support interruption, and the item that turns out harder than it looked. That work happens in every sprint whether or not the plan admits it, so the plan admits it.

At planning, sum the [Estimate](ProjectManagement--Work-Intake-And-Prioritization#estimation) hours of everything assigned to each person:

```text
bangsiren    15 + 15 + 24 + 4   =  58 h  ✔
dev-two      40 + 15 + 8        =  63 h  ✘  move one item out
```

Anyone over 60 has work moved out before the sprint is committed. Team capacity is the number of people multiplied by 60 hours.

What this means in practice:

- **A 13-point item (40 h) uses two thirds of someone's sprint.** It is the largest a single issue gets; one of those plus 20 hours of anything else is a full commitment. Anything bigger is split before planning.

Capacity is enforced per assignee, not per column. How many items sit in a column is a symptom; what a person has committed to is the thing that can actually be decided.

---

## Sprint Retrospective

- **When:** the end of the sprint.
- **Goal:** improve how the team works.
- **Activities:** review what went well and what did not, and agree a small number of concrete, owned improvement actions. Delivery metrics inform the discussion rather than drive it.
- **Output:** retrospective actions carried into the next sprint.

---

## Release

Verified work does not wait for someone to decide it is time to ship. **The sprint boundary is the trigger.**

- **When:** at every sprint boundary, once per fortnight.
- **What:** everything in `Ready for Release` belonging to the target [milestone](ProjectManagement--Tools-And-Reporting#milestones).
- **Who:** the **Tech Lead** confirms technical readiness and the **QA** confirms every item passed verification. Both are required; there is no separate release manager, and neither role releases alone.
- **After:** deployed items move to `Done`, and the milestone closes once all of its items are in production.

A **Hotfix** does not wait for the boundary. It follows the same review and verification path, then ships as soon as QA confirms it.

---

## What we do not run

**There is no Sprint Review.** We do not hold a demo of the increment to stakeholders at the sprint boundary. Acceptance is QA verification against the acceptance criteria recorded on the ticket, and shipped work is visible through the milestone.

This is a deliberate choice for the team's current size, not an oversight. If stakeholders begin needing a regular view of completed work, this is the gap to close first.

---

## Open Points

- [ ] Confirm the timeboxes for grooming, planning, and the retrospective.
- [ ] Confirm whether the retrospective facilitator rotates, and in what order.
- [ ] Decide how retrospective actions are tracked so they are not lost between sprints.
- [ ] Confirm the deployment window at the sprint boundary — same day as planning, or the day before.

---

## References

- [Project Management & Delivery](ProjectManagement--Project-Overview)
- [Work Intake & Prioritization](ProjectManagement--Work-Intake-And-Prioritization)
- [Ticket Standards](ProjectManagement--Ticket-Standards)
- [Ticket & Issue Workflow](ProjectManagement--Ticket-And-Issue-Workflow)
- [Tools & Reporting](ProjectManagement--Tools-And-Reporting)
- [Roles & Responsibilities](ProjectManagement--Roles-And-Responsibilities)

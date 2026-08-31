
## Purpose

Describe how a sprint runs: the two-week cadence, each ceremony's goal and outputs, and how a release leaves the sprint, so every sprint follows the same rhythm.

---

## Overview

The team runs **two-week sprints**. Each one follows the same cadence:

| Ceremony | When | Timebox | Facilitator |
| --- | --- | --- | --- |
| [Daily Stand-up](#daily-stand-up) | Every working day, 08:45–09:00 | 15 min | Team |
| [Backlog Grooming](#backlog-grooming) | Day before sprint end | _TBD_ | PM |
| [Sprint Planning](#sprint-planning) | Sprint boundary | _TBD_ | PM |
| [Sprint Retrospective](#sprint-retrospective) | End of sprint | _TBD_ | PM / rotating |
| [Release](#release) | Sprint boundary | n/a | Tech Lead + QA |

A sprint is 80 hours per person, of which at most 60 are committed to planned work. See [Capacity](#capacity).

---

## Daily Stand-up

- **When:** every working day, 08:45–09:00 (15 minutes).
- **Goal:** synchronise the team and surface blockers early.
- **Format:** each member answers three questions: what did I do since yesterday, what will I do today, and what is blocking me. Anything needing discussion is taken offline with the people involved, so the stand-up stays inside its timebox.

Items carrying `blocked` or `needs-info` are raised here.

This is a team synchronisation point, not a status report to management.

---

## Backlog Grooming

- **When:** the day before the sprint ends.
- **Goal:** get the top of the backlog ready to be planned.
- **Activities:** clarify requirements and acceptance criteria, break down items that are too large, and estimate, until they meet the [Definition of Ready](ProjectManagement--Ticket-Standards#definition-of-ready).
- **Output:** groomed, estimated items moved from `Triage` to `Backlog`.

Grooming is the qualification step of the [workflow](ProjectManagement--Ticket-And-Issue-Workflow#phases). Nothing reaches a sprint without passing through it. Estimation practice is on [Work Intake & Prioritization](ProjectManagement--Work-Intake-And-Prioritization#estimation).

---

## Sprint Planning

- **When:** the sprint boundary, at the start of the new sprint.
- **Goal:** agree the sprint scope and goal.
- **Activities:** review priorities, pull items from `Backlog` into the sprint, assign them, run the capacity check below, set the Iteration field, and confirm the sprint goal.
- **Output:** items moved to `To Do`, each one meeting the [Definition of Ready](ProjectManagement--Ticket-Standards#definition-of-ready).
- **Output:** a committed sprint backlog on the board, with no assignee over capacity.

---

## Capacity

A sprint is **80 hours** per person: ten working days at eight hours. No one is committed to all of it.

**An assignee takes at most 60 hours of work in a sprint.**

The remaining 20 hours covers code review, the ceremonies, questions from other people, support interruptions, and the item that turns out harder than it looked. That work lands in every sprint, so the plan leaves room for it.

At planning, sum the [Estimate](ProjectManagement--Work-Intake-And-Prioritization#estimation) hours of everything assigned to each person:

```text
bangsiren    15 + 15 + 24 + 4   =  58 h  ✔
dev-two      24 + 24 + 15       =  63 h  ✘  move one item out
```

Anyone over 60 has work moved out before the sprint is committed. Team capacity is the number of people multiplied by 60 hours.

What this means in practice:

- **An 8-point item (24 h) uses two fifths of someone's sprint.** 8 is the top of the [Effort scale](ProjectManagement--Work-Intake-And-Prioritization#estimation), so it is the largest a single issue gets. Anything the team sizes above it is split before planning.

Capacity is enforced per assignee rather than per column. A column count only shows where work has piled up after the fact; what someone commits to at planning is the part we can actually decide.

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
- **What:** everything in `Done` belonging to the target [milestone](ProjectManagement--Tools-And-Reporting#milestones). `Done` means verified on staging, so a release promotes staging-verified work to production.
- **Who:** the **Tech Lead** confirms technical readiness and the **QA** confirms every item passed verification. Both are required; there is no separate release manager, and neither role releases alone.
- **After:** the milestone closes once all of its items are in production.

The board does not move when a release happens — items are already in `Done`. **The milestone closing is the only record that work went live**, which is why closing it promptly matters. See [Milestones](ProjectManagement--Tools-And-Reporting#milestones).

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
- [ ] Confirm the deployment window at the sprint boundary: same day as planning, or the day before.
- [ ] Confirm who promotes staging-verified work to production, and how the milestone gets closed once it is there.

---

## References

- [Project Overview](ProjectManagement--Project-Overview)
- [Work Intake & Prioritization](ProjectManagement--Work-Intake-And-Prioritization)
- [Ticket Standards](ProjectManagement--Ticket-Standards)
- [Ticket & Issue Workflow](ProjectManagement--Ticket-And-Issue-Workflow)
- [Tools & Reporting](ProjectManagement--Tools-And-Reporting)
- [Roles & Responsibilities](ProjectManagement--Roles-And-Responsibilities)

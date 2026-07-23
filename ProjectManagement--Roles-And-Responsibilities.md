# Roles & Responsibilities

## Purpose

Define who does what in delivery — the roles, their responsibilities, and their decision rights — so ownership is clear and nothing falls between the cracks.

---

## Overview

Five roles carry delivery work. The descriptions below cover what each owns day to day; the RACI further down covers who decides and who is consulted on each activity.

This page is about **delivery activities**. Ownership of services, repositories, and subject-matter areas is a separate concern documented on [Team Structure & RACI Matrix](Onboarding--Team-Structure-And-RACI-Matrix).

---

## Roles

### Project Manager (PM)

Owns the backlog and priorities. Runs triage and sprint planning, maintains and orders the backlog, manages stakeholder communication, tracks delivery, removes non-technical blockers, and reports on progress.

There is no separate Product Owner. The PM covers that scope — deciding what gets built and in what order.

### Tech Lead

Owns technical direction and quality. Guides architecture and design decisions, sets and upholds engineering standards, leads technical review, unblocks the team technically, balances technical debt against delivery, and confirms technical readiness at [release](ProjectManagement--Sprint-Process#release).

### Reviewer

Reviews a specific pull request. This is a hat, not a headcount — any developer or the Tech Lead wears it for a given change, and never for their own. The reviewer decides whether a change is approved, or sent back to `Changes Requested` with what needs fixing.

### QA

Owns verification. Defines and executes the test approach, verifies work against the acceptance criteria and the [Definition of Done](ProjectManagement--Ticket-Standards#definition-of-done), reports defects, and confirms at release that every item in scope has passed.

### Developers

Build the work. Pick up ready tickets, implement to the acceptance criteria, write and run tests, respond to review feedback, fix defects found in QA, and keep tickets updated as work progresses.

---

## Release ownership

There is no Release Manager. Releasing takes **two people**: the Tech Lead confirms technical readiness, and QA confirms every item in the milestone passed verification. Neither releases alone.

This splits the decision without inventing a role, and it means a release is never waiting on one person's availability. The trigger is the sprint boundary, not anyone's judgement about whether it is time — see [Release](ProjectManagement--Sprint-Process#release).

---

## RACI

Who is **R**esponsible, **A**ccountable, **C**onsulted, or **I**nformed for each delivery activity:

| Activity | PM | Tech Lead | QA | Developers |
| --- | --- | --- | --- | --- |
| Triage & classification | A/R | C | I | I |
| Backlog prioritisation | A/R | C | C | I |
| Estimation | I | C | C | A/R |
| Sprint planning | A/R | C | C | R |
| Design / architecture decisions | I | A/R | C | C |
| Implementation | I | C | I | A/R |
| Code review | I | A | I | R |
| QA / verification | I | C | A/R | C |
| Release approval | C | A/R | R | I |
| Deployment | I | A/R | C | I |
| Stakeholder communication | A/R | C | I | I |

_A = Accountable · R = Responsible · C = Consulted · I = Informed_

Each activity has exactly one **A**. Where a role is both (A/R), it owns the outcome and does the work.

Release approval is the one activity requiring two roles to act: the Tech Lead is accountable for the release happening, QA is responsible for confirming it is safe to ship. The Tech Lead cannot release without QA's confirmation.

---

## Open Points

- [ ] Assign a named person to each role.
- [ ] Confirm the RACI matches how the team operates, and ratify it.
- [ ] Decide who covers release approval when the Tech Lead or QA is away.

---

## References

- [Project Management & Delivery](ProjectManagement--Project-Overview)
- [Sprint Process](ProjectManagement--Sprint-Process)
- [Ticket & Issue Workflow](ProjectManagement--Ticket-And-Issue-Workflow)
- [Ticket Standards](ProjectManagement--Ticket-Standards)
- [Team Structure & RACI Matrix](Onboarding--Team-Structure-And-RACI-Matrix) — service and repository ownership

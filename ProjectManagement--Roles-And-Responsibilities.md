
## Purpose

Define who does what in delivery: the roles, their responsibilities, and their decision rights, so ownership is clear and nothing falls between the cracks.

---

## Overview

Six roles carry delivery work. The descriptions below cover what each owns day to day; the RACI further down covers who decides and who is consulted on each activity.

This page names roles, not people. Who holds a role changes over time, and the wiki should not need an edit when it does. This page is about **delivery activities**. Ownership of services, repositories, and subject-matter areas is a separate concern documented on [Team Structure & RACI Matrix](Onboarding--Team-Structure-And-RACI-Matrix).

---

## Roles

### Project Manager (PM)

Owns the backlog and priorities. Runs triage and sprint planning, maintains and orders the backlog, manages stakeholder communication, tracks delivery, removes non-technical blockers, and reports on progress.

There is no separate Product Owner. The PM covers that scope, deciding what gets built and in what order.

### Tech Lead

Owns technical direction and quality. Guides architecture and design decisions, sets and upholds engineering standards, leads technical review, unblocks the team technically, balances technical debt against delivery, and approves each [release](ProjectManagement--Sprint-Process#release).

### Reviewer

Reviews a specific pull request. This is a hat, not a headcount. Any developer or the Tech Lead wears it for a given change, and never for their own. The reviewer decides whether a change is approved, or sent back to `Changes Requested` with what needs fixing.

### QA

Owns verification. Defines and executes the test approach, verifies work against the acceptance criteria and the [Definition of Done](ProjectManagement--Ticket-Standards#definition-of-done), reports defects, and confirms before release that every item in scope has passed verification on staging.

### Developers

Build the work. Pick up ready tickets, implement to the acceptance criteria, write and run tests, respond to review feedback, fix defects found in QA, and keep tickets updated as work progresses.

### DevOps

Runs the pipelines and deploys. Owns the automated staging deployment on merge and the production deployment at the sprint boundary, and keeps the release tag and rollback plan ready. See [Release Process: Website Projects](DevOps--Release-Process-Website-Projects).

---

## Release ownership

There is no Release Manager. A release takes **three roles acting in order**, and none of them can do the others' part:

1. **QA** confirms every item in the milestone passed verification on staging.
2. **Tech Lead** approves the release.
3. **DevOps** deploys it to production. The Tech Lead and DevOps then verify it in production.

This splits the decision without inventing a role. The trigger is the sprint boundary, not anyone's judgement about whether it is time. See [Release](ProjectManagement--Sprint-Process#release).

**When someone is away:** the Tech Lead covers first, then another competent team member. A release is not held because one person is unavailable.

---

## RACI

Who is **R**esponsible, **A**ccountable, **C**onsulted, or **I**nformed for each delivery activity:

| Activity | PM | Tech Lead | QA | Developers | DevOps |
| --- | --- | --- | --- | --- | --- |
| Triage & classification | A/R | C | I | I | I |
| Backlog prioritisation | A/R | C | C | I | I |
| Estimation | I | C | C | A/R | I |
| Sprint planning | A/R | C | C | R | I |
| Design / architecture decisions | I | A/R | C | C | C |
| Implementation | I | C | I | A/R | I |
| Code review | I | A | I | R | I |
| QA / verification | I | C | A/R | C | I |
| Release approval | C | A/R | R | I | C |
| Deployment | I | C | I | I | A/R |
| Stakeholder communication | A/R | C | I | I | I |

_A = Accountable · R = Responsible · C = Consulted · I = Informed_

Each activity has exactly one **A**. Where a role is both (A/R), it owns the outcome and does the work.

Release approval and deployment are separate rows on purpose. The Tech Lead is accountable for approving the release and QA is responsible for confirming it is safe to ship; DevOps is accountable for the deployment itself. The Tech Lead cannot approve without QA's confirmation. This matches the release and deployment row on [Team Structure & RACI Matrix](Onboarding--Team-Structure-And-RACI-Matrix), where DevOps is R/A.

---

## Open Points

None. The roles and the RACI were confirmed on 2026-10-12.

---

## References

- [Project Overview](ProjectManagement--Project-Overview)
- [Sprint Process](ProjectManagement--Sprint-Process)
- [Ticket & Issue Workflow](ProjectManagement--Ticket-And-Issue-Workflow)
- [Ticket Standards](ProjectManagement--Ticket-Standards)
- [Team Structure & RACI Matrix](Onboarding--Team-Structure-And-RACI-Matrix): service and repository ownership

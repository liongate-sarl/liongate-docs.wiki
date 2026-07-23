# Ticket Standards

## Purpose

Give the standard structure for writing a ticket and state the shared quality gates — when an item is ready to be worked, and when it is truly done — so every issue is complete, consistent, and held to one bar.

---

## Overview

A ticket is the unit of work at LionGate. This page covers three things that travel together:

- **The format** — the six sections every ticket contains.
- **The Definition of Ready** — the bar an item clears before it can be planned into a sprint.
- **The Definition of Done** — the bar it clears before it can be closed.

Where a ticket sits at any moment is a separate concern, covered on [Ticket & Issue Workflow](ProjectManagement--Ticket-And-Issue-Workflow).

---

## The standard ticket format

Every ticket follows the same six sections. The first two frame the *why*, the middle two the *what* and how we will know it is finished, and the last two capture risk and the completion bar.

| Section | What it captures |
| --- | --- |
| **1. Description** | What needs to be done, and the outcome it enables. |
| **2. Context / Background** | Why this matters now — the current situation and the problem being solved. |
| **3. Detailed Description** | The specifics of the work; what the deliverable must include. |
| **4. Acceptance Criteria** | A checklist of conditions that must be true for the work to be accepted. |
| **5. Risks & Open Points** | Known risks, and questions still to be resolved. |
| **6. Definition of Done** | The checklist that confirms the ticket is complete. |

Sections 4 and 6 use checkboxes so progress is visible on the issue itself. Unknowns go under **Open Points** rather than blocking the ticket from being raised at all.

### Template

Copy this into a new issue:

```markdown
## 1. Description
<What needs to be done, and the outcome it enables.>

---
## 2. Context / Background
<Why this matters now — the current situation and the problem being solved.>

---
## 3. Detailed Description
<The specifics. What the deliverable must include.>

---
## 4. Acceptance Criteria
- [ ] <Condition that must be true for the work to be accepted.>
- [ ] <...>

---
## 5. Risks & Open Points
### Risks
- <Known risk.>
### Open Points
- <Question still to be resolved.>

---
## 6. Definition of Done
- [ ] <Completion condition.>
- [ ] <...>
```

---

## Definition of Ready

An item is **Ready** to be pulled into a sprint when:

- [ ] It has a clear description and context.
- [ ] Acceptance criteria are defined and testable.
- [ ] It is written to the standard ticket format above.
- [ ] Dependencies and blockers are identified.
- [ ] Type, Priority, area labels, and a parent are set.
- [ ] It has an **Effort** and the matching **Estimate**.
- [ ] It is small enough to complete within one sprint — larger items are split.

The Definition of Ready is checked during [Backlog Grooming](ProjectManagement--Sprint-Process#backlog-grooming), and it is the gate for leaving the `Ready` column. An item that fails any line goes back for refinement rather than into a sprint.

---

## Definition of Done

An item is **Done** when:

- [ ] All acceptance criteria are met.
- [ ] Code is reviewed and approved.
- [ ] Tests are written and passing.
- [ ] QA has verified the work.
- [ ] Relevant documentation is updated.
- [ ] The change is merged.
- [ ] **The change is deployed to production**, and the issue closed.

**Done means live.** Work that is merged and verified but not yet deployed sits in `Ready for Release`, not `Done` — see [Release](ProjectManagement--Sprint-Process#release). Treating merge as the finish line hides everything waiting to ship, which is usually where delivery actually stalls.

---

## Open Points

- [ ] Decide whether distinct templates are needed per work type — Bug, Feature, Spike, and the rest.
- [ ] Review and ratify both checklists with the team.
- [ ] Confirm what "tests are written and passing" requires per work type — an Epic or a Spike will not meet it the same way a Feature does.

---

## References

- [Ticket & Issue Workflow](ProjectManagement--Ticket-And-Issue-Workflow)
- [Sprint Process](ProjectManagement--Sprint-Process)
- [Work Intake & Prioritization](ProjectManagement--Work-Intake-And-Prioritization)
- [Tools & Reporting](ProjectManagement--Tools-And-Reporting)
- [Code Review & PR Guidelines](Development--Code-Review-And-PR-Guidelines) — what "reviewed and approved" requires

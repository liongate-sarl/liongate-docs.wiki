
## Purpose

Give the standard structure for writing a ticket and state the shared quality gates: when an item is ready to be worked, and when it is truly done. Every issue is then complete and held to one bar.

---

## Overview

A ticket is the unit of work at LionGate. This page covers three things that travel together:

- **The format**: the template each ticket is written from.
- **The Definition of Ready**: the bar an item clears before it can be planned into a sprint.
- **The Definition of Done**: the bar it clears before it can be closed.

Where a ticket sits at any moment is a separate concern, covered on [Ticket & Issue Workflow](ProjectManagement--Ticket-And-Issue-Workflow).

---

## The standard ticket format

**There is one template per issue type.** The `liongate-website` repository holds 18 of them in its `.github` folder, one for each issue type except Test. Pick the template that matches the ticket's [Type](ProjectManagement--Ticket-And-Issue-Workflow#issue-type), so the right questions are asked for that kind of work. A Bugfix needs steps to reproduce; a Spike needs a time-box; neither needs the other's sections.

The templates are short and share the same spine: a **Summary** (or the type's own opening question), the sections specific to that type, and a **Definition of Done** checklist at the bottom. Copy the one you need into a new issue. The Test type has no template yet.

### Type templates

#### Hotfix

Urgent production fix. Title prefix: `[HOTFIX]`

```markdown
### Summary
_One line, prod impact._

### Impact
_Who/what affected, since when, severity._

### Fix & Rollback Plan
**Fix:**
 
**Rollback:** 

### Definition of Done
- [ ] Deployed to production
- [ ] Verified post-deploy
- [ ] Regression test added
```

#### Bugfix

Defect in existing functionality. Title prefix: `[BUG]`

```markdown
### Summary
_One line._

### Steps to Reproduce
1. 
2. 

### Expected vs Actual
**Expected:**

**Actual:** 

### Severity
Low / Medium / High / Critical

### Definition of Done
- [ ] Reviewed & merged
- [ ] Tested
- [ ] Deployed / verified
- [ ] Regression test added
```

#### Security

Vulnerability, hardening, or compliance. Title prefix: `[SECURITY]`

```markdown
### Summary
_What issue/requirement._

### Severity
Low / Medium / High / Critical

### Affected Components
- 

### Remediation
_Fix approach._

### Definition of Done
- [ ] Reviewed & merged
- [ ] Tested
- [ ] Deployed / verified
- [ ] Verified by re-scan/re-test
```

#### Spike

Time-boxed research, no shippable code expected. Title prefix: `[SPIKE]`

```markdown
### Question
_What we need to find out._

### Time-box
_Max effort: X days/hours._

### Expected Outcome
_Doc, recommendation, decision, throwaway PoC._

### Definition of Done
- [ ] Question answered or deemed unanswerable
- [ ] Findings shared
- [ ] Follow-up ticket(s) created if needed
```

#### Epic

Large body of work spanning several tickets. Title prefix: `[EPIC]`

```markdown
### Summary
_Goal of this epic._

### Why now
_Business/technical driver, links._

### Scope
**In:**
 
**Out:** 

### Success Criteria
- 

### Child Tickets
- [ ] #ID – title
```

#### Story

Small user-facing increment. Title prefix: `[STORY]`

```markdown
### Summary
_What & why, one line._

### User Story
As a **[role]**, 

I want **[action]**, 

so that **[benefit]**.

### Acceptance Criteria
- [ ] Given ..., when ..., then ...

### Definition of Done
- [ ] Reviewed & merged
- [ ] Tested
- [ ] Deployed / verified
```

#### Feature

New capability for users. Title prefix: `[FEATURE]`

```markdown
### Summary
_What & why, one line._

### User Story
As a **[role]**, 

I want **[capability]**, 

so that **[benefit]**.

### Acceptance Criteria
- [ ] Given ..., when ..., then ...

### Technical Notes
_Key approach / impacted areas, if any._

### Definition of Done
- [ ] Reviewed & merged
- [ ] Tested
- [ ] Deployed / verified
- [ ] Acceptance criteria validated
```

#### Enhancement

Improvement to existing functionality. Title prefix: `[ENHANCEMENT]`

```markdown
### Summary
_What's being improved & why._

### Current → Requested
**Current:**
 
**Requested:** 

### Acceptance Criteria
- [ ] Given ..., when ..., then ...

### Definition of Done
- [ ] Reviewed & merged
- [ ] Tested
- [ ] Deployed / verified
```

#### UI / UX

Interface or experience work. Title prefix: `[UI-UX]`

```markdown
### Summary
_What & why._

### Mockup
_Figma link._

### Acceptance Criteria
- [ ] Matches design (states, responsive)
- [ ] Accessible (contrast, keyboard, screen reader)

### Definition of Done
- [ ] Reviewed & merged
- [ ] Tested
- [ ] Deployed / verified
```

#### Refactor

Code restructuring, no behavior change. Title prefix: `[REFACTOR]`

```markdown
### Summary
_What's being refactored & why._

### Current → Desired
**Current:**
 
**Desired:** 

### Acceptance Criteria
- [ ] No functional regression
- [ ] Existing tests still pass

### Definition of Done
- [ ] Reviewed & merged
- [ ] Tested
- [ ] Deployed / verified
```

#### Technical Debt

Known deficiency to address. Title prefix: `[TECH-DEBT]`

```markdown
### Summary
_What debt, where._

### Impact if left unaddressed
- 

### Proposed Fix
_Approach._

### Definition of Done
- [ ] Reviewed & merged
- [ ] Tested
- [ ] Deployed / verified
```

#### Documentation

Write or update documentation. Title prefix: `[DOCUMENTATION]`

```markdown
### Summary
_What & for whom (audience)._

### Scope
- [ ] 

### Definition of Done
- [ ] Reviewed
- [ ] Published in the right location
```

#### DevOps

Infra, CI/CD, environment or tooling work. Title prefix: `[DEVOPS]`

```markdown
### Summary
_What & why._

### Environments Impacted
Dev / Staging / Prod / CI

### Rollback Plan
_How to revert if needed._

### Definition of Done
- [ ] Reviewed & merged
- [ ] Tested
- [ ] Deployed / verified
```

#### Integration

Connect an external system/API. Title prefix: `[INTEGRATION]`

```markdown
### Summary
_What system & why._

### Technical Notes
_Endpoint/auth, data mapping, error handling._

### Acceptance Criteria
- [ ] Given ..., when ..., then ...
- [ ] Failure/timeout handled gracefully

### Definition of Done
- [ ] Reviewed & merged
- [ ] Tested
- [ ] Deployed / verified
```

#### Chore

Routine maintenance, not a bug or feature. Title prefix: `[CHORE]`

```markdown
### Summary
_What needs doing & why._

### Scope
- [ ] 

### Definition of Done
- [ ] Reviewed & merged
- [ ] Tested
- [ ] Deployed / verified
```

#### Task

Well-defined unit of work. Title prefix: `[TASK]`

```markdown
### Summary
_What needs doing._

### Steps
- [ ] 
- [ ] 

### Definition of Done
- [ ] Reviewed & merged
- [ ] Tested
- [ ] Deployed / verified
```

#### Sprint Meeting

Sprint planning, review, or retro. Title prefix: `[SPRINT]`

```markdown
### Type & Date
Planning / Review / Retro — _date_

### Agenda
- 

### Decisions
- 

### Action Items
- [ ] Action – Owner – Due date
```

#### Other Meeting

Any non-sprint meeting needing a written record. Title prefix: `[MEETING]`

```markdown
### Purpose & Date
_Purpose — date._

### Agenda
- 

### Decisions
- 

### Action Items
- [ ] Action – Owner – Due date
```

Checkboxes in the acceptance criteria, steps and Definition of Done keep progress visible on the issue itself. Unknowns are written into the ticket rather than blocking it from being raised.

### Full form

When a piece of work needs more than its type template offers, such as a cross-cutting Feature or Epic that others must be able to read cold, use the longer six-section form below. The [Issue Template](Issue-Template) page extends it further with a user story, technical notes, mockups, a test plan, dependencies and attachments.

| Section | What it captures |
| --- | --- |
| **1. Description** | What needs to be done, and the outcome it enables. |
| **2. Context / Background** | Why this matters now: the current situation and the problem being solved. |
| **3. Detailed Description** | The specifics of the work; what the deliverable must include. |
| **4. Acceptance Criteria** | A checklist of conditions that must be true for the work to be accepted. |
| **5. Risks & Open Points** | Known risks, and questions still to be resolved. |
| **6. Definition of Done** | The checklist that confirms the ticket is complete. |

#### Full-form template

Copy this into a new issue:

```markdown
## 1. Description
<What needs to be done, and the outcome it enables.>

---
## 2. Context / Background
<Why this matters now: the current situation and the problem being solved.>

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
- [ ] Acceptance criteria are defined and testable. Where the type's template has none (Task, Chore, Spike), its Steps, Scope or Question stand in for them.
- [ ] It is written from the template for its type.
- [ ] Dependencies and blockers are identified.
- [ ] Type, Priority, area labels, and a parent are set.
- [ ] It has an **Effort** (1, 2, 3 or 5). The hours follow from the [conversion table](ProjectManagement--Work-Intake-And-Prioritization#estimation); there is no separate Estimate to fill in.
- [ ] It is small enough to complete within one sprint. An item the team would size at 8 is split into an Epic with children.

The Definition of Ready is checked during [Backlog Grooming](ProjectManagement--Sprint-Process#backlog-grooming), and it is the gate for entering the `To Do` column. An item that fails any line goes back for refinement rather than into a sprint.

---

## Definition of Done

An item is **Done** when:

- [ ] All acceptance criteria are met.
- [ ] Code is reviewed and approved.
- [ ] Tests are written and passing, at the levels the [Testing Strategy](Development--Testing-Strategy#3-test-taxonomy) calls for.
- [ ] Relevant documentation is updated.
- [ ] The change is merged.
- [ ] The change is deployed to staging.
- [ ] **QA has verified the work on staging**, and the issue closed.

**Done means verified on staging.** The change is deployed before it is tested, so a merge alone is not enough — an item sits in `To Test` until QA picks it up. See [Ticket & Issue Workflow](ProjectManagement--Ticket-And-Issue-Workflow#workflow-states).

The type templates each end with a checklist built on the same bar (reviewed and merged, tested, deployed and verified), plus whatever the type adds, such as a regression test for a Bugfix.

**This is the minimum bar for every ticket.** Some tickets carry extra checks, such as the reporter's approval or user acceptance testing in the [Issue Template](Issue-Template), or production QA on a release ticket. Those are checks specific to that piece of work; they are written into its own Definition of Done section and do not change the minimum.

**Live is a separate question, answered by the release.** Reaching `Done` does not mean the change is in production; it means it is ready to be. A change is live once it ships in a tagged release, and the [milestone](ProjectManagement--Tools-And-Reporting#milestones) for that release lists what went with it. Treating `Done` as shipped hides everything waiting to go out.

---

## Open Points

- [ ] The type templates sit in `.github/` of `liongate-website`. GitHub only offers templates from `.github/ISSUE_TEMPLATE/`, so they do not appear in the new-issue chooser. Move them, and add the missing Test template.
- [ ] The other repositories, including `liongate-docs` and `liongate-infra`, have no type templates. Decide whether to copy the set to them.
- [ ] The Definition of Done in the `Templates/ISSUE_TEMPLATE.md` file of the `liongate-docs` repository adds UAT and reporter approval, and its header lists `Urgent` priority and Effort 8 and 13. Align it with this page, or decide that it should win.
- [ ] Review and ratify both checklists with the team.

---

## References

- [Ticket & Issue Workflow](ProjectManagement--Ticket-And-Issue-Workflow)
- [Sprint Process](ProjectManagement--Sprint-Process)
- [Work Intake & Prioritization](ProjectManagement--Work-Intake-And-Prioritization)
- [Tools & Reporting](ProjectManagement--Tools-And-Reporting)
- [Code Review & PR Guidelines](Development--Code-Review-And-PR-Guidelines): what "reviewed and approved" requires
- [Testing Strategy](Development--Testing-Strategy): what "tests written and passing" requires

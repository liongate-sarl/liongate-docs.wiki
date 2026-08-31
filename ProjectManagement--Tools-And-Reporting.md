
## Purpose

Document the tools the team uses to plan and track work, define every field on the board, and describe what we measure, so tooling is applied consistently and delivery is visible.

---

## Overview

**GitHub Projects** is the single source of truth for all work. Everything on this page follows from that: the board holds the backlog and the sprint, issues hold the work, fields carry the planning data, and the insights are derived from all three. There is no parallel spreadsheet or side-board.

---

## GitHub Projects

The board holds:

- **The backlog**: every issue, ordered by priority.
- **The workflow**: the [fifteen columns](ProjectManagement--Ticket-And-Issue-Workflow#workflow-states) showing where each item is.
- **Iterations**: the two-week sprints work is planned into. See [Sprint Process](ProjectManagement--Sprint-Process).
- **Insights**: the charts behind the metrics below.

The board holds **issues, not pull requests** — a pull request rides on the card of the issue it implements. See [Ticket & Issue Workflow](ProjectManagement--Ticket-And-Issue-Workflow#overview).

Work in progress is limited **per assignee at Sprint Planning**, not per column. See [Capacity](ProjectManagement--Sprint-Process#capacity). A column count tells you where work has piled up; it cannot stop anyone taking on too much, because the limit has to apply at the moment the commitment is made.

---

## GitHub Issues

Every piece of work is a GitHub Issue, written to the [standard ticket format](ProjectManagement--Ticket-Standards) and moved through the [issue lifecycle](ProjectManagement--Ticket-And-Issue-Workflow).

---

## Fields

Each field has one job. Several of them look like they measure the same thing; they do not, and mixing them is how a board stops being trustworthy.

| Field | Scale | Set when | By whom | What it is for |
| --- | --- | --- | --- | --- |
| **Type** | One of the configured types | Triage | PM | The nature of the work. See the [precedence rule](ProjectManagement--Ticket-And-Issue-Workflow#issue-type). |
| **Priority** | Critical / High / Medium / Low | Triage | PM | Urgency and ordering. Not a measure of size. |
| **Size** | XS / S / M / L / XL | Triage | PM + Tech Lead | A coarse first read, before anything has been refined. Lets an Epic or a quarter be sized without grooming every child issue. |
| **Effort** | Story points: 1, 2, 3, 5, 8 | Grooming | The team, together | Relative complexity. Drives velocity. 8 is the ceiling; larger items are split. |
| **Estimate** | Hours | Grooming | The team, together | The hours equivalent of Effort. **The field the [capacity check](ProjectManagement--Sprint-Process#capacity) uses.** |
| **Iteration** | Two-week sprint | Sprint Planning | PM | Which sprint the item belongs to. |
| **Milestone** | `Release vX.Y` | Triage or planning | PM | Which release the item ships in. |
| **Parent** | Epic or Story | Triage | PM | Where the item sits in the [hierarchy](ProjectManagement--Ticket-And-Issue-Workflow#issue-hierarchy). |

### Why three sizing fields

Size, Effort, and Estimate are **one sizing on three scales**, not three separate judgements:

| Scale | Answers | Used for |
| --- | --- | --- |
| **Size** | Roughly how big? | Sizing an Epic or a quarter without grooming every child |
| **Effort** | How complex, relative to other work? | Velocity |
| **Estimate** | How many hours? | The 60-hour capacity check at planning |

Points are what a team can actually judge; nobody can intuit "eleven hours", but most people can tell that one job is roughly twice another. Hours are what a capacity rule needs. The [conversion table](ProjectManagement--Work-Intake-And-Prioritization#estimation) ties them together so they cannot drift: an Effort of 5 is always 7–8 hours and always Size L.

Two rules keep this from decaying:

- **Set Effort first, then read Estimate off the table.** Estimate is derived, not independently guessed. Guessing both is how the scales come apart.
- **Never mix scales in a total.** Velocity sums points; capacity sums hours. A figure that adds one to the other means nothing.

There is no field recording actual time spent, so forecast accuracy is not measured directly. Whether a sprint finishes what it committed to is the proxy, reviewed at the [retrospective](ProjectManagement--Sprint-Process#sprint-retrospective).

---

## Labels

Labels carry what Type cannot: which part of the product the work touches, and what is currently true about the ticket. One Type per issue, any number of labels.

| Group | Labels |
| --- | --- |
| **Area / domain** | `accessibility`, `branding`, `content`, `design-system`, `i18n`, `mobile`, `performance`, `seo`, `ui`, `ux` |
| **Triage / state** | `blocked`, `needs-info`, `duplicate`, `invalid`, `question`, `wontfix`, `help wanted`, `good first issue` |

`blocked` and `needs-info` follow the [blocked work rule](ProjectManagement--Ticket-And-Issue-Workflow#blocked-work): label it, comment why, leave the card where it is.

**Retired:** `bug`, `enhancement`, and `documentation` duplicate the Type field. Recording the same fact twice means the two eventually disagree, and neither can then be trusted for filtering or reporting.

---

## Milestones

A milestone is a **release**, named `Release vX.Y`. It answers "what is shipping in this version", where the Iteration field answers "what are we working on this fortnight". The two are independent: a milestone may span several sprints.

An item is assigned to a milestone at triage or planning, and the milestone closes when everything in it is in production. The milestone's completion percentage is the readiness view for the [release](ProjectManagement--Sprint-Process#release).

> [!IMPORTANT]
> **The milestone is the only record of what is in production.** The board stops at `Done`, which means verified on staging. If milestones are not closed promptly, nothing anywhere answers "has this shipped?".

---

## Metrics

How we use them:

- **Measure to improve, not to judge.** Metrics inform the [retrospective](ProjectManagement--Sprint-Process#sprint-retrospective) and planning. They are not used to rank individuals.
- **Prefer trends over single numbers.** One sprint's velocity means little; the direction over several sprints is what matters.

| Metric | What it tells us | Where it comes from |
| --- | --- | --- |
| **Velocity** | Points completed per sprint | Sum of `Effort` per Iteration |
| **Committed hours** | Whether anyone was planned beyond capacity | Sum of `Estimate` per assignee per Iteration |
| **Sprint burndown** | Whether the sprint is on track for its committed scope | Remaining work over the sprint |
| **Cycle time** | How long an item takes from `In Progress` to `Done` | Column timestamps |
| **Throughput** | Items completed per sprint | Count reaching `Done` |
| **Verification queue** | How much deployed work is waiting on QA | Items in `To Test` |
| **Release queue** | How much verified work is waiting to ship | Items in `Done` whose milestone is still open |
| **Rework rate** | How often work comes back, a quality signal | Items entering `Changes Requested` or `Bug` |

Velocity is only meaningful once `Effort` is filled consistently. Until then, use **throughput**, a straight count of items, which needs no estimate to be trustworthy.

A sprint that repeatedly finishes well under its committed hours means the 60-hour figure is too high for how this team actually works, and the [capacity](ProjectManagement--Sprint-Process#capacity) rule should be adjusted rather than quietly ignored.

### Where it is reported

GitHub Projects insights provide burndown, velocity, and custom charts directly from the board. Key figures are reviewed at the [Sprint Retrospective](ProjectManagement--Sprint-Process#sprint-retrospective), to reflect, and at [Sprint Planning](ProjectManagement--Sprint-Process#sprint-planning), to set realistic scope.

---

## Future direction

GitHub Projects is the current tool. A move to Jira or similar is possible as the team grows. If that happens, this page and [Ticket & Issue Workflow](ProjectManagement--Ticket-And-Issue-Workflow) are updated to match, keeping the process stable even when the tool changes.

---

## Open Points

- [ ] Confirm the reporting cadence and audience: whether a stakeholder summary exists beyond the team.
- [ ] Capture any other tools in regular use for planning or communication.

---

## References

- [Ticket & Issue Workflow](ProjectManagement--Ticket-And-Issue-Workflow)
- [Ticket Standards](ProjectManagement--Ticket-Standards)
- [Work Intake & Prioritization](ProjectManagement--Work-Intake-And-Prioritization)
- [Sprint Process](ProjectManagement--Sprint-Process)
- [Project Overview](ProjectManagement--Project-Overview)

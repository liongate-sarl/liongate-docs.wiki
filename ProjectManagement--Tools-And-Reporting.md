
## Purpose

Document the tools the team uses to plan and track work, define every field on the board, and describe what we measure, so tooling is applied consistently and delivery is visible.

---

## Overview

**GitHub Projects** is the single source of truth for all work. Everything on this page follows from that: the board holds the backlog and the sprint, issues hold the work, fields carry the planning data, and the insights are derived from all three. There is no parallel spreadsheet or side-board.

---

## GitHub Projects

There is one GitHub Project per workstream: Website, Documentation, DevOps/IT, Odoo ERP, AI, Dorothy Roffat and others. They share the same fifteen-column `Status` field, so this page applies to all of them. The field sets differ slightly (see [Fields](#fields)).

A board holds:

- **The backlog**: every issue, ordered by priority.
- **The workflow**: the [fifteen columns](ProjectManagement--Ticket-And-Issue-Workflow#workflow-states) showing where each item is.
- **Sprints**: the two-week sprints work is planned into, in the `Spring` field. See [Sprint Process](ProjectManagement--Sprint-Process).
- **Insights**: the charts behind the metrics below.

The board holds **issues, not pull requests** — a pull request rides on the card of the issue it implements. See [Ticket & Issue Workflow](ProjectManagement--Ticket-And-Issue-Workflow#overview).

Card moves are made by hand. The Website repository has workflows for project automation, auto-labelling, releases and stale issues, but all four are switched off (`if: false`).

Work in progress is limited **per assignee at Sprint Planning**, not per column. See [Capacity](ProjectManagement--Sprint-Process#capacity). A column count tells you where work has piled up; it cannot stop anyone taking on too much, because the limit has to apply at the moment the commitment is made.

---

## GitHub Issues

Every piece of work is a GitHub Issue, written to the [standard ticket format](ProjectManagement--Ticket-Standards) and moved through the [issue lifecycle](ProjectManagement--Ticket-And-Issue-Workflow).

---

## Fields

Each field has one job. The fields below were checked on the live boards on 2026-10-12.

| Field | Scale | Set when | By whom | What it is for |
| --- | --- | --- | --- | --- |
| **Type** | One of the organisation's issue types | Triage | PM | The nature of the work. A native GitHub issue type, not a Project field. See the [precedence rule](ProjectManagement--Ticket-And-Issue-Workflow#issue-type). |
| **Priority** | Critical / High / Medium / Low | Triage | PM | Urgency and ordering. Not a measure of size. The field exists but has no options configured yet. |
| **Effort** | Story points: 1, 2, 3, 5 | Grooming | The team, together | Relative complexity. Drives velocity. Larger items become Epics and are split. |
| **Spring** | Two-week sprint (iterations named "Spring N") | Sprint Planning | PM | Which sprint the item belongs to. The field name is spelled `Spring` on every board. |
| **Milestone** | `Release vX.Y` | Triage or planning | PM | Which release the item ships in. A repository milestone, not a Project field. |
| **Parent issue** | Epic or Story | Triage | PM | Where the item sits in the [hierarchy](ProjectManagement--Ticket-And-Issue-Workflow#issue-hierarchy). |

Status, Assignees, Labels, Linked pull requests, Reviewers and Sub-issues progress are built-in GitHub fields.

**Fields that exist only on some boards.** `Size` (XS to XL) exists on the Documentation board, and a numeric `Estimate` on the Documentation and DevOps/IT boards. The Website board has neither, and no item on any board has a value in them, so this module does not use them. Hours come from Effort (below).

**Effort is not filled in yet.** The `Effort` field exists on every board, but none of the current Website or Documentation items has a value. Velocity and committed hours cannot be reported until it is. See [Open Points](#open-points).

### Effort and hours

Effort is the only sizing judgement. Hours are read off the [conversion table](ProjectManagement--Work-Intake-And-Prioritization#estimation) when the capacity check needs them, so there is nothing to keep in step:

| Scale | Answers | Used for |
| --- | --- | --- |
| **Effort** | How complex, relative to other work? | Velocity |
| **Hours** (derived) | How many hours? | The 60-hour capacity check at planning |

Two rules keep this from decaying:

- **Set Effort first and derive the hours.** Do not guess both.
- **Never mix scales in a total.** Velocity sums points; capacity sums hours. A figure that adds one to the other means nothing.

There is no field recording actual time spent, so forecast accuracy is not measured directly. Whether a sprint finishes what it committed to is the proxy, reviewed at the [retrospective](ProjectManagement--Sprint-Process#sprint-retrospective).

---

## Labels

Labels carry what Type cannot: which part of the product the work touches, and what is currently true about the ticket. One Type per issue, any number of labels. Labels belong to a repository, so the set differs between repositories.

The `liongate-website` repository uses these:

| Group | Labels |
| --- | --- |
| **Area / domain** | `frontend`, `ui/ux`, `branding`, `content`, `i18n`, `backend`, `odoo`, `performance`, `seo`, `responsive`, `accessibility`, `design-system`, `legal`, `compliance`, `security`, `analytics`, `devops`, `ci/cd` |
| **Other** | `technical-debt`, `qa`, `reliability`, `maintenance`, `dependencies`, `question` |

**Type labels still in use.** `bug`, `enhancement` and `documentation` mirror the Type field, and they are still on many issues (in `liongate-website`, 60, 72 and 12 respectively). The issue templates add them automatically: the Bugfix template applies `bug`, the Enhancement template `enhancement`. The native **Type is the classification of record**; keep the label consistent with it, and where the two disagree, Type wins. Whether to retire these labels is an open point.

**Not created yet.** `blocked`, `needs-info`, `help wanted` and `good first issue` do not exist in `liongate-website`. The `duplicate`, `invalid`, `wontfix`, `help wanted` and `good first issue` labels exist in `liongate-docs` only. See the [blocked work rule](ProjectManagement--Ticket-And-Issue-Workflow#blocked-work).

---

## Milestones

A milestone is a **release**, named `Release vX.Y`, and belongs to one repository. It answers "what is shipping in this version", where the `Spring` field answers "what are we working on this fortnight". The two are independent: a milestone may span several sprints.

An item is assigned to a milestone at triage or planning, and the milestone closes when everything in it is in production. The milestone's completion percentage is the readiness view for the [release](ProjectManagement--Sprint-Process#release).

A release is also **tagged in git**, and the tag and the pipeline run record the deployment itself. The milestone records which issues went with it.

> [!IMPORTANT]
> The board stops at `Done`, which means verified on staging, so the tag and the milestone are what answer "has this shipped?". On 2026-10-12 that is not reliable: in `liongate-website`, `Release v2.0` (due 2026-08-14) is still open with two open issues, and `Release v2.1` (due 2026-08-28) is open with all its issues closed. In `liongate-infra`, `Release v0.4` is open with no open issues. Close milestones when the release ships.

The Website milestones also do not line up with its tags: the latest tag is `v1.0.0` (2026-10-01), while the milestones are `v1.1`, `v2.0` and `v2.1`. `liongate-infra` tags and milestones agree (`v0.1` to `v0.3`).

---

## Metrics

How we use them:

- **Measure to improve, not to judge.** Metrics inform the [retrospective](ProjectManagement--Sprint-Process#sprint-retrospective) and planning. They are not used to rank individuals.
- **Prefer trends over single numbers.** One sprint's velocity means little; the direction over several sprints is what matters.

| Metric | What it tells us | Where it comes from |
| --- | --- | --- |
| **Velocity** | Points completed per sprint | Sum of `Effort` per `Spring` |
| **Committed hours** | Whether anyone was planned beyond capacity | Hours derived from `Effort`, per assignee per `Spring` |
| **Sprint burndown** | Whether the sprint is on track for its committed scope | Remaining work over the sprint |
| **Cycle time** | How long an item takes from `In Progress` to `Done` | Column timestamps |
| **Throughput** | Items completed per sprint | Count reaching `Done` |
| **Verification queue** | How much deployed work is waiting on QA | Items in `To Test` |
| **Release queue** | How much verified work is waiting to ship | Items in `Done` whose milestone is still open (only meaningful if milestones are closed on time) |
| **Rework rate** | How often work comes back, a quality signal | Items entering `Changes Requested` or `Bug` |

Velocity is only meaningful once `Effort` is filled consistently, and today it is empty. Until then, use **throughput**, a straight count of items, which needs no estimate to be trustworthy.

A sprint that repeatedly finishes well under its committed hours means the 60-hour figure is too high for how this team actually works, and the [capacity](ProjectManagement--Sprint-Process#capacity) rule should be adjusted rather than quietly ignored.

### Where it is reported

GitHub Projects insights provide burndown, velocity, and custom charts directly from the board. Key figures are reviewed at the [Sprint Retrospective](ProjectManagement--Sprint-Process#sprint-retrospective), to reflect, and at [Sprint Planning](ProjectManagement--Sprint-Process#sprint-planning), to set realistic scope.

---

## Future direction

GitHub Projects is the current tool. A move to Jira or similar is possible as the team grows. If that happens, this page and [Ticket & Issue Workflow](ProjectManagement--Ticket-And-Issue-Workflow) are updated to match, keeping the process stable even when the tool changes.

---

## Open Points

- [ ] Fill in `Effort` on new items from now on, so velocity and committed hours can be reported. Backfilling old items is optional.
- [ ] Configure the `Priority` options on every board.
- [ ] Decide whether the `bug`, `enhancement` and `documentation` labels are retired, and create `blocked` and `needs-info` if the blocked-work rule keeps them.
- [ ] Align the Website milestone names with its release tags, and close the milestones that have shipped.
- [ ] Confirm which of the metrics above are actually reviewed at the retrospective, and the reporting cadence and audience: whether a stakeholder summary exists beyond the team.
- [ ] Capture any other tools in regular use for planning or communication.

---

## References

- [Ticket & Issue Workflow](ProjectManagement--Ticket-And-Issue-Workflow)
- [Ticket Standards](ProjectManagement--Ticket-Standards)
- [Work Intake & Prioritization](ProjectManagement--Work-Intake-And-Prioritization)
- [Sprint Process](ProjectManagement--Sprint-Process)
- [Project Overview](ProjectManagement--Project-Overview)

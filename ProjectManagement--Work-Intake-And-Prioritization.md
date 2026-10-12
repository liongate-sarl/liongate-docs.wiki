
## Purpose

Define how new work enters the pipeline, how it is classified and ordered, and how it is sized, so nothing gets lost and the backlog reflects what matters most.

---

## Overview

Everything the team works on passes through the same three columns before it reaches the backlog:

```text
Ideas  ──►  Inbox  ──►  Triage  ──►  Backlog  ──►  To Do
```

`Ideas` and `Inbox` look similar but answer different questions. **Ideas** is a pool of things we might do one day: proposals with no commitment attached and no obligation to review them on any schedule. **Inbox** is a queue of things someone has actually asked for, and every item in it is owed a review.

Keeping them apart means a speculative suggestion cannot quietly become an unanswered request, and the Inbox stays a queue that is meant to reach zero.

Once an item meets the [Definition of Ready](ProjectManagement--Ticket-Standards#definition-of-ready) it is planned into a sprint through [Sprint Process](ProjectManagement--Sprint-Process).

---

## How work enters the pipeline

### Ideas

Anyone can add a proposal. Nothing here is a commitment, and an idea may sit indefinitely.

An idea is promoted to `Inbox` when someone is prepared to sponsor it, or closed when it is superseded or clearly not something we will do. The PM reviews the pool periodically so it does not turn into a graveyard.

### Inbox

Every request, bug report, or piece of work raised by anyone lands here first, written to the [standard ticket format](ProjectManagement--Ticket-Standards).

No work starts from a verbal ask alone. If it is not an issue, it does not exist.

### Triage

The PM reviews the Inbox on a regular cadence, with the Tech Lead where technical judgement is needed, and decides:

- **Is it valid?** Is the problem real, and understood well enough to act on?
- **Is it a duplicate?** If so, close it as *not planned*, link to the original, and apply `duplicate` where the repository has that label. Duplicates are closed, not parked — an open duplicate inflates the board permanently and stops the Inbox ever reaching zero.
- **Is it in scope?** Work we are not going to do is closed with a reason, not left open indefinitely.

Accepted items are classified before they move on:

| Field | Set to |
| --- | --- |
| **Type** | One native issue type, using the [precedence rule](ProjectManagement--Ticket-And-Issue-Workflow#issue-type) |
| **Priority** | Critical, High, Medium, or Low (see below) |
| **Area labels** | The domains the work touches, from the labels the repository has |
| **Parent** | The Epic or Story it belongs to |
| **Milestone** | The release it is expected to ship in, where that is already known |

The item then moves to `Backlog`. Effort is set at grooming, not at triage.

### Backlog

Accepted, classified, groomed, and ordered by priority. Items wait here until they are planned into a sprint.

The board grooms inside `Triage` rather than in a separate refinement column, so an item reaching `Backlog` is already estimated. See [Open Points](#open-points).

---

## Prioritization

The PM owns the order of the backlog. Every item carries a priority so its urgency is explicit rather than implied by its position:

| Priority | Meaning | Response |
| --- | --- | --- |
| **Critical** | Production is affected: an outage, data loss, or a security exposure. The PM marks it. | Interrupts current work. Usually raised as a `Hotfix`. |
| **High** | Needed this sprint or the next. | Planned into the next sprint. |
| **Medium** | Scheduled in the normal course of work. | Planned when capacity allows. |
| **Low** | Worth doing eventually. | No commitment to a date. |

Priority describes urgency and says nothing about size. A Critical item can be a one-line fix; a Low item can take a fortnight.

It is set at triage and can change at any time. It reflects what matters now, not what mattered when the ticket was raised.

The `Priority` field exists on every board, but no options are configured in it yet, so no item carries a value today. The four levels above are the agreed scale; see [Open Points](#open-points).

---

## Estimation

Estimation happens at [Backlog Grooming](ProjectManagement--Sprint-Process#backlog-grooming) and is agreed by the team together, for example with planning poker, rather than assigned by one person. An item cannot enter `To Do` without an Effort, because the [Definition of Ready](ProjectManagement--Ticket-Standards#definition-of-ready) requires one.

The team agrees an **Effort** in story points on a Fibonacci scale: **1, 2, 3, 5**. Points express relative complexity, which is what a team can judge reliably; nobody can intuit "eleven hours", but most people can tell that one job is roughly twice another.

Each value converts to hours. Hours are what the [capacity check](ProjectManagement--Sprint-Process#capacity) uses, since a commitment measured in hours needs hours to check it. The hours are derived from this table; they are not stored in a separate field.

| Effort | Hours |
| --- | --- |
| 1 | ≤ 2 h |
| 2 | 3–4 h |
| 3 | 5–6 h |
| 5 | 7–8 h |

Where the conversion is applied, use the top of the band so the capacity check errs on the safe side.

**Effort 5, about 8 hours, is the ceiling for a single issue.** If the team would size something at 8, it is not an executable issue: it becomes an Epic (or a Story) and is broken into children of Effort 5 or less before planning.

The `Effort` field is defined on [Tools & Reporting](ProjectManagement--Tools-And-Reporting#fields).

---

## Principles

- **One front door.** All work enters through Inbox, so nothing bypasses triage and lands straight in a sprint.
- **Every request becomes an issue.** A conversation is not a commitment until it is written down.
- **Declining is a decision, not a silence.** Work we will not do is closed with a reason, so the requester gets an answer.
- **Triage runs on a cadence.** The Inbox is reviewed on a schedule, not whenever someone remembers.

---

## Open Points

- [ ] Confirm the triage cadence: how often the Inbox is reviewed.
- [ ] Confirm the intake channel for people outside the team: a GitHub issue form, or a request routed by the PM.
- [ ] Decide how often the Ideas pool is reviewed and pruned.
- [ ] Confirm whether the Tech Lead must instruct a Critical item as well as the PM marking it, and how it interrupts an in-flight sprint.
- [ ] Configure the `Priority` options (Critical, High, Medium, Low) on the boards, or record how urgency is carried instead.

---

## References

- [Ticket & Issue Workflow](ProjectManagement--Ticket-And-Issue-Workflow)
- [Ticket Standards](ProjectManagement--Ticket-Standards)
- [Sprint Process](ProjectManagement--Sprint-Process)
- [Tools & Reporting](ProjectManagement--Tools-And-Reporting)
- [Roles & Responsibilities](ProjectManagement--Roles-And-Responsibilities)

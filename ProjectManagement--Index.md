

## Purpose

This module is the **single source of truth** for how work is planned, tracked, and delivered at LIONGATE: the methodology, the roles, the path a request takes from raised to released, and the conventions that keep the board trustworthy.

It exists so that delivery practice does not live in individual memory, chat threads, and habit. Anyone should be able to answer "what happens to this ticket next, and who decides" without asking.

> [!NOTE]
> This module documents **the standard path we commit to following**, not a description of whatever the board happens to look like today. Where a rule is still unconfirmed it is called out under Open Points on the relevant page.

**Out of scope:** git mechanics (branches, commits, pull requests), which live in [Development Workflow](Development--Workflow); service and repository ownership, which lives in [Team Structure & RACI Matrix](Onboarding--Team-Structure-And-RACI-Matrix); product roadmap, business strategy, and risk management.

---

## 1. Delivery Model

Covers the methodology, the sprint rhythm at a glance, the roles involved, and the six phases every piece of work passes through.

- [Project Overview](ProjectManagement--Project-Overview) - the delivery model at a glance, and the recommended reading order for this module

---

## 2. Roles & Ownership

Covers who does what in delivery, who decides, who is consulted, and who owns release approval in the absence of a release manager.

- [Roles & Responsibilities](ProjectManagement--Roles-And-Responsibilities) - role definitions, the delivery RACI, and release ownership

---

## 3. Work Intake & Prioritisation

Covers how a request enters the pipeline, how it is triaged and classified, how urgency is expressed, and how work is sized.

- [Work Intake & Prioritization](ProjectManagement--Work-Intake-And-Prioritization) - the Ideas, Inbox and Triage queues, priority levels, and the estimation scales

---

## 4. Ticket Standards & Quality Gates

Covers what a ticket must contain, the Definition of Ready, and the Definition of Done.

- [Ticket Standards](ProjectManagement--Ticket-Standards) - the six-section ticket format, the copy-paste template, and both quality gates

---

## 5. Sprint Execution

Covers the two-week cadence, each ceremony, the per-assignee capacity rule, and how a release leaves the sprint.

- [Sprint Process](ProjectManagement--Sprint-Process) - ceremonies, the 60-hour capacity check, and the release trigger

---

## 6. Issue Lifecycle

Covers the board columns, the issue hierarchy, how a type is chosen, and how blocked work is handled.

- [Ticket & Issue Workflow](ProjectManagement--Ticket-And-Issue-Workflow) - the fifteen columns, the Epic to Story hierarchy, and the type precedence rule

---

## 7. Tooling & Reporting

Covers the GitHub Projects conventions that make the rest of this module enforceable: fields, labels, milestones, and the metrics derived from them.

- [Tools & Reporting](ProjectManagement--Tools-And-Reporting) - field definitions, the label taxonomy, milestones, and delivery metrics

---

## 8. Open Points

- Named owners are not yet assigned to the PM, Tech Lead, and QA roles.
- Ceremony timeboxes and the triage cadence are still unconfirmed. Board column names are now verified against the live board.
- **Production release has no board state.** `Done` means verified on staging, so the [milestone](ProjectManagement--Tools-And-Reporting#milestones) is the only record of what is live. Decide whether to add a `Released` column or to rely on disciplined milestone closure.
- **Effort 8 maps to a 15-hour band** (9–24 h), where every other value maps to a 1–2 hour range. That makes "read the Estimate off the table" impossible at XL. Either the band splits, or the rule admits an exception.
- The `Duplicate` and `Needs Clarification` columns still exist on the board. Both are documented as retired here, in favour of closing duplicates and labelling blocked work.

---

## 9. Definition of Done (for this module)

- [x] Module created and linked from the main navigation
- [x] All 7 topic areas documented with a direct link
- [x] Lifecycle verified against the live board (2026-08-28)
- [x] Lifecycle ownership resolved against the Development module
- [ ] Reviewed and ratified by the team
- [ ] Named owners assigned to each role

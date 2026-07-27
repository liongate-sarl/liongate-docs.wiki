# Feature Specs & User Journeys

---

## Purpose

Two things, deliberately kept apart: the **end-to-end user journeys** through LIONGATE's platforms, described from the user's point of view - and **where feature specifications live and how to find them**.

They are separated because they change at different rates. A specification changes within a sprint and lives where the work happens - in GitHub Issues on the board. A journey changes rarely and explains the platform end to end, which the tracker cannot. So journeys are documented here, and **no specification is ever copied into this page**: a copy would diverge from the issue within a sprint and become a second source of truth.

---

## User journeys

Five journeys are proposed as the canonical set, pending stakeholder confirmation (see Open Points). Each is described as **what the user does and experiences** - never how the system implements it. Terms used here are defined in the [Business Domain Glossary](Overview--Business-Domain-Glossary).

> [!NOTE]
> The user-visible steps below are validated against the current build of the website. The hand-offs into the ERP describe designed behaviour - both platforms are [in development](Overview--Product-Overview#the-platforms) - and every journey must be revalidated when the platforms go live.

### 1. From enquiry to follow-up

**Trigger:** a prospective client - of either pole - wants to talk to LIONGATE: a project, a quote, a question.

**Steps:**

1. The visitor arrives on the website in French or English; the site follows their browser language and can be switched at any time.
2. They explore: the home page, the pole pages (IT or Cosmetics), the references, the blog.
3. They make contact one of two ways: the general contact page, where they pick the pole themselves - or a pole page's *request a quote* call-to-action, which opens the form with the pole and purpose already selected.
4. They fill in the form: name, contact details, subject, message. Missing or invalid entries are flagged in their language before anything is sent.
5. They submit and see a confirmation.

**Outcome:** the enquiry is recorded as a lead in that pole's sales pipeline, and the pole's sales team follows up. For the visitor, the journey ends at the confirmation and the follow-up contact.

**Alternative paths:** general enquiry vs. quote request; IT vs. Cosmetics routing; the validation loop (correct and resubmit); abandoning the form, which records nothing.

```mermaid
flowchart TD
    A[Visitor arrives - FR or EN] --> B[Explores: poles, references, blog]
    B --> C{How do they make contact?}
    C -- Request a quote on a pole page --> D[Form opens with pole and purpose pre-selected]
    C -- General contact page --> E[Form - visitor picks the pole]
    D --> F{Form complete and valid?}
    E --> F
    F -- No --> G[Errors shown in the visitor's language]
    G --> F
    F -- Yes --> H[Confirmation shown]
    H --> I[Lead in the pole's pipeline]
    I --> J[Sales team follows up]
```

The other journeys run straight enough that a diagram would not add anything; they are described in text only.

### 2. Applying for a job

**Trigger:** a candidate wants to work at LIONGATE.

**Steps:**

1. The candidate opens the careers page and browses the vacancies: title, department, location, contract type, requirements.
2. They apply either to a listed vacancy or spontaneously, without one.
3. They fill in the application: their details, the position of interest, a message. Validation behaves as in journey 1.
4. They submit and see a confirmation.

**Outcome:** the application reaches recruitment for follow-up. An application is **not** a sales lead and joins no sales pipeline - see [where business and code disagree](Overview--Business-Domain-Glossary#where-business-and-code-disagree).

**Alternative paths:** named vacancy vs. spontaneous application; the validation loop.

### 3. Subscribing to the newsletter

**Trigger:** a reader wants LIONGATE's articles by email.

**Steps:** they read the blog, filtering between *Tech* and *News* if they wish; they enter their email address in the newsletter block; they see a confirmation.

**Outcome:** they are recorded as a newsletter subscriber and receive future campaigns. Subscribing creates no lead and no sales contact.

### 4. Publishing content *(internal)*

**Trigger:** LIONGATE wants to publish an article or send a newsletter campaign.

**Steps:** an editor writes and manages the piece in the ERP, in every public language; on publication the article appears on the website's blog; a campaign, when sent, reaches the newsletter subscribers.

**Outcome:** the audience reads the article on the website; subscribers receive the campaign by email. This journey is the internal half of journey 3.

### 5. Unsubscribing from the newsletter

**Trigger:** a subscriber no longer wants LIONGATE's newsletter.

**Steps:** they use the unsubscribe mechanism included in a campaign email; they see a confirmation.

**Outcome:** they are removed as a newsletter subscriber and receive no further campaigns. Unsubscribing does not affect any lead or sales relationship they may separately have with LIONGATE.

---

## Feature specifications

### What qualifies as a specification

The specification for a feature **is its ticket**: a GitHub Issue with Type `Feature`, written to the [six-section standard](ProjectManagement--Ticket-Standards), that has passed the [Definition of Ready](ProjectManagement--Ticket-Standards#definition-of-ready). Chat messages, wiki notes, and design files may *inform* a specification; only the issue *is* one. A shipped feature's issue is closed but remains its specification.

### Where they live and how they are labelled

All work lives as GitHub Issues tracked on the **GitHub Projects board** - the [single source of truth](ProjectManagement--Tools-And-Reporting) for delivery. The nature of the work is carried by the board's **Type field** (one per issue), not by labels; area labels (`content`, `i18n`, `seo`, `ui`, …) say which part of the product is touched. The full taxonomy, including the retired labels, is owned by [Tools & Reporting](ProjectManagement--Tools-And-Reporting#labels).

### Finding the specification for a feature

1. Open the GitHub Projects board (or the product repository's Issues tab).
2. Filter the **Type** field to `Feature`.
3. Narrow down with an area label or a free-text search on the feature's name - use the [glossary term](Overview--Business-Domain-Glossary), since tickets follow it.
4. **Include closed issues** - a shipped feature's spec is a closed issue. Its milestone (`Release vX.Y`) tells you which release shipped it.

### Required structure

The six-section format and its copy-paste template are defined once, in [Ticket Standards](ProjectManagement--Ticket-Standards#template). They are deliberately not repeated here.

---

## Open Points

- **Canonical journeys pending confirmation** - the five above are proposed from the platforms' actual behaviour; a product stakeholder must confirm the set is complete and correctly bounded.
- **Revalidation at launch** - journeys were validated against the current build; the ERP hand-offs are designed behaviour until the platforms are live.
- **Journey 1's internal half is undocumented.** Journey 4 documents journey 3's internal half (editor publishes, subscriber reads); journey 1 has no equivalent - nothing documents a lead being worked through the pipeline to a closed outcome. Candidate for the same confirmation pass, once the ERP's CRM behaviour is live to describe accurately.

Resolved during drafting: a specification **template already exists** ([Ticket Standards](ProjectManagement--Ticket-Standards#template); whether per-type variants are needed is tracked as that page's own open point); the **labelling convention** is the one documented in [Tools & Reporting](ProjectManagement--Tools-And-Reporting#labels); journeys and specifications stay **one page** - the specification half is pointers, not content, so splitting would add navigation for no gain; this page **does not enumerate features** as a standing list - a copied list would drift from the board within a sprint, so pointers replace it by design; and the **business rules** shaping the platforms are documented once, on [Product Overview](Overview--Product-Overview), not duplicated here. Revisit the journey count if the set grows.

---

## Definition of Done (for this page)

- [x] Canonical journeys documented with trigger, steps, outcome, and alternative paths
- [x] Specification storage, labelling, and discovery documented
- [x] Specification structure linked, not reproduced
- [x] Confirmed no specification content is duplicated on this page
- [ ] Journeys validated against live product behaviour and the canonical set confirmed by a stakeholder

---

## References

- [Product Overview](Overview--Product-Overview): the platforms these journeys run through
- [Business Domain Glossary](Overview--Business-Domain-Glossary): the terms the journeys use
- [Ticket Standards](ProjectManagement--Ticket-Standards): the six-section format every specification follows
- [Tools & Reporting](ProjectManagement--Tools-And-Reporting): the board, fields, and label taxonomy

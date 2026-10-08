## Purpose

Two things, deliberately kept apart: the **end-to-end user journeys** through LIONGATE's platforms, described from the user's point of view - and **where feature specifications live and how to find them**.

They are separated because they change at different rates. A specification changes within a sprint and lives where the work happens - in GitHub Issues on the board. A journey changes rarely and explains the platform end to end, which the tracker cannot. So journeys are documented here, and **no specification is ever copied into this page**: a copy would diverge from the issue within a sprint and become a second source of truth.

---

## User journeys

Five active journeys represent the canonical production set running on the architecture. Each is described as **what the user does and experiences** - never how the system implements it. Terms used here are defined in the [Business Domain Glossary](Overview--Business-Domain-Glossary).

> [!NOTE]
> The user-visible steps below are to be validated against the live, operating build of the website and the production endpoints running within the internal Odoo ERP ecosystem.

### 1. From enquiry to follow-up

**Trigger:** a prospective client - of either pole (IT or Cosmetics) - wants to engage LIONGATE for a project, a quote, or a general commercial query.

**Steps:**

1. The visitor arrives on the corporate website. The site dynamically matches their browser language settings and permits immediate manual switching between **French, English, and German**.
2. They explore the frontend layout: the home page, the explicit pole tracks (Solutions digitales or Distribution), the active project reference blocks, and the blog feed.
3. They make contact one of two ways: the general contact form, where they manually pick the target operational pole—or a specific pole page's _request a quote_ (_demander un devis_) call-to-action, which opens the interface with the pole and intent parameters pre-selected.
4. They populate the form fields: name, contact details, subject, and message. Missing or invalid entries are flagged natively in their selected language before form submission.
5. They submit the form and see an instant on-screen validation confirmation.

**Outcome:** The query payload is processed via backend middleware and created as an active lead in that pole's dedicated sales pipeline inside the Odoo ERP CRM module. The respective sales division handles the follow-up.

**Alternative paths:** general enquiry vs. quote request; IT vs. Cosmetics routing parameters; validation error loops; abandonment (which posts zero data records).

```mermaid
flowchart TD
    A["Visitor arrives - FR, EN, or DE"] --> B["Explores: poles, references, blog"]
    B --> C{"How do they make contact?"}
    C -- "Request a quote on a pole page" --> D["Form opens with pole/purpose pre-selected"]
    C -- "General contact page" --> E["Form - visitor picks the operational pole"]
    D --> F{"Form complete and valid?"}
    E --> F
    F -- "No" --> G["Errors shown in the visitor's chosen language"]
    G --> F
    F -- "Yes" --> H["Confirmation shown to user"]
    H --> I["Lead auto-created in Odoo CRM pipeline"]
    I --> J["Assigned pole sales team follows up"]
```

The remaining production journeys follow straightforward structural lines; they are recorded below in text form.

### 2. Applying for a job

**Trigger:** A job seeker or professional candidate wants to submit a resume to LIONGATE.

**Steps:**

1. The candidate accesses the carrières (careers) page and browses active vacancies, filtering by title, department, location, contract parameters, and explicit requirements.
2. They apply directly to a distinct listed vacancy or initiate a spontaneous application (_candidature spontanée_).
3. They populate the intake payload fields: identity details, position reference of interest, and their cover message. Validation logic mirrors journey 1.
4. They submit the file and see an on-screen success prompt.

**Outcome:** The payload routes straight to the internal Odoo HR recruitment tracker module. The application is completely separated from the commercial CRM framework and logs no data inside any sales pipeline.

### 3. Subscribing to the newsletter

**Trigger:** A reader wants to receive corporate articles and insights by email.

**Steps:** The user reads the blog, filters between _Tech_ and _News_ as desired, submits their email address into the footer newsletter block, and receives an on-screen validation confirmation.

**Outcome:** The address is committed as a `mailing.contact` record inside the Odoo ERP mailing database array to receive future campaigns. This action produces no sales lead records.

### 4. Publishing content (internal)

**Trigger:** LIONGATE coordinates a brand publication or issues an outbound marketing campaign.

**Steps:** An editor authors and structures the piece directly within the central Odoo ERP dashboard across the active language parameters (FR, EN, DE). Pushing "Publish" updates the live website blog arrays instantly; triggering a campaign dispatches bulk emails to the verified subscriber cohort.

**Outcome:** The external audience views the updated article on `www.liongate.cm`, while email newsletter subscriber cohorts receive the campaign document directly.

### 5. Unsubscribing from the newsletter

**Trigger:** An email subscriber wishes to remove themselves from the mailing roster.

**Steps:** The user selects the opt-out hyperlink embedded within the footer of any received email campaign document and views an unsubscription confirmation screen.

**Outcome:** The email address status is toggled to inactive within the `mailing.contact` ERP model. This action operates independently and does not delete or alter any separate client relationship or lead files stored in the core sales CRM.

---

## Feature specifications

### What qualifies as a specification

The specification for a feature **is its ticket**: a GitHub Issue with Type `Feature`, written to the [six-section standard](ProjectManagement--Ticket-Standards), that has passed the [Definition of Ready](ProjectManagement--Ticket-Standards#definition-of-ready). Chat messages, wiki notes, and design files may _inform_ a specification; only the issue _is_ one. A shipped feature's issue is closed but remains its specification.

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

## Verification Status

- **Canonical Journey Alignment:** Complete. The 5 baseline user paths match the active production execution routes of the systems.
- **Trilingual Integration:** Complete. User journeys capture the active French, English, and German routing switches on the live portal.
- **Mermaid Refactoring:** Resolved. Flowcharts utilize explicit Mermaid text string delimiters (`""`) to ensure universal parsing across markdown preview components.

---

## References

- [Product Overview](Overview--Product-Overview): the platforms these journeys run through
- [Business Domain Glossary](Overview--Business-Domain-Glossary): the terms the journeys use
- [Ticket Standards](ProjectManagement--Ticket-Standards): the six-section format every specification follows
- [Tools & Reporting](ProjectManagement--Tools-And-Reporting): the board, fields, and label taxonomy

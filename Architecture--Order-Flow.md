# Order Flow

## Purpose

This page follows how information moves through Liongate's systems: the content the website reads from Odoo, and the submissions it writes back. It gives developers and operations staff a shared, accurate picture of each flow, the systems involved, and where things can go wrong.

> **Note:** Liongate's website is a content and marketing site, not an online shop. There is no cart, checkout, or payment, so there is no e-commerce order process to document. The closest equivalent to an "order" is a **sales lead** raised from the contact form. The real flows are described below. This page may be worth renaming (for example to "Request and Data Flows"); that is a decision for the section owner.

---

## Overview

There are two kinds of flow:

- **Reads**, where the website shows content that lives in Odoo: blog posts, vacancies, testimonials, and partners.
- **Writes**, where a visitor submits a form and the website records it in Odoo: a contact lead, a newsletter signup, or a job application.

All of it goes through the website's server code (`src/lib/odoo`); the browser never calls Odoo directly.

---

## Prerequisites

- Read the [System Architecture](Architecture--System-Architecture) and [Platform System Landscape](Architecture--Platform-System-Landscape) pages first.

---

## Main Content

### Content Read Flow (for example, the blog)

```mermaid
sequenceDiagram
    actor Visitor
    participant Web as Website (Next.js server)
    participant Odoo as Odoo REST API
    participant DB as PostgreSQL

    Visitor->>Web: Open a page (e.g. /blog)
    Web->>Odoo: GET /api/blog/v1/posts (no credential)
    Odoo->>DB: Read published records
    Odoo-->>Web: JSON DTO, with Cache-Control and ETag
    Web-->>Visitor: Rendered page
    Note over Web: If Odoo fails, the page falls back to bundled fixtures
```

Reads are public and cacheable. Content is cached for a short time (around five minutes), and blog changes are pushed sooner through a webhook (see below). Visibility of drafts and scheduled posts is decided inside Odoo, not by the website.

### Lead Flow (contact form, the closest thing to an "order")

```mermaid
sequenceDiagram
    actor Visitor
    participant Web as Website (Next.js server action)
    participant TS as Cloudflare Turnstile
    participant Odoo as Odoo REST API

    Visitor->>Web: Submit contact form (name, email, message, IT or cosmetics)
    Web->>TS: Verify the Turnstile token
    Web->>Odoo: POST /api/forms/v1/contact (bearer token)
    Odoo->>Odoo: Create crm.lead, route by business line, notify sales
    Odoo-->>Web: Success
    Web-->>Visitor: Confirmation
    Note over Web: If Odoo is unreachable, the visitor's mail client opens, addressed to sales@liongate.cm
```

The lead is created in Odoo as a `crm.lead`, tagged `it` or `cosmetics`, and Odoo decides the sales team and assignment. Odoo emails `sales@liongate.cm` and sends the visitor a confirmation.

### Newsletter Flow (double opt-in)

The newsletter form POSTs to `/api/forms/v1/newsletter`. Odoo creates the contact opted out, then emails a signed confirmation link valid for seven days. The subscription is only enabled when the visitor follows that link. The same response is returned whether or not the address is already known, so the form cannot be used to test who is on the list. There is no fallback: if Odoo is unreachable, the visitor is asked to retry.

> **Open point:** The confirmation link's base URL (`liongate_forms.website_base_url` in Odoo) is seeded to `http://localhost:3000` and must be set per environment. Confirm it is correct on staging and production.

### Job Application Flow

The careers form POSTs to `/api/forms/v1/application` after validating the CV and checking Turnstile. Odoo creates an `hr.applicant` with the CV as an attachment, linked to the vacancy by its Odoo id (so renaming a job cannot misfile an application). A submission with no job selected is filed as a spontaneous application. If Odoo is unreachable, the visitor's mail client opens, addressed to `hr@liongate.cm`.

### Blog Publish Webhook

When blog content changes in Odoo, Odoo POSTs a signed event (HMAC-SHA256 in `X-Liongate-Signature`) to the website's `/api/revalidate` route. The route verifies the signature, rejects anything older than five minutes to prevent replay, and revalidates the affected pages. If the webhook is missed, the content still refreshes within the cache TTL.

### Summary of Flows

| Flow | Direction | Endpoint | Odoo record | Fallback |
| --- | --- | --- | --- | --- |
| Blog, categories | Read | `/api/blog/v1/...` | `blog.post` | Fixtures |
| Vacancies | Read | `/api/careers/v1/list` | `hr.job` | Fixtures |
| Testimonials | Read | `/api/testimonials/v1/list` | `liongate.testimonial` | Fixtures |
| Partners | Read | `/api/partners/v1/list` | `res.partner` | Fixtures |
| Contact lead | Write | `/api/forms/v1/contact` | `crm.lead` | Mail to sales@liongate.cm |
| Newsletter | Write | `/api/forms/v1/newsletter` | `mailing.contact` + `mailing.subscription` | None |
| Job application | Write | `/api/forms/v1/application` | `hr.applicant` + CV | Mail to hr@liongate.cm |

---

## Usage / Workflow

- Use this page to understand where a submission goes and which system owns it.
- When a flow changes, update the relevant diagram and the summary table, and record any significant change in the [Architecture Decision Records](Architecture--Architecture-Decision-Records).

---

## Troubleshooting

| Issue | Possible cause | Solution |
| --- | --- | --- |
| A lead does not appear in Odoo | The write failed or Odoo was unreachable | Check the `[odoo:failure]` logs; the visitor would have been offered the mail fallback |
| Newsletter confirmation link goes nowhere | `website_base_url` not set for the environment | Set it in Odoo's system parameters |
| An application is filed as spontaneous | The job id was not recognised | Check the vacancy is still published and its id matches |
| Blog content not updating quickly | Publish webhook missed | It self-heals within the cache TTL; check the webhook configuration |

---

## References

- [System Architecture](Architecture--System-Architecture)
- [Platform System Landscape](Architecture--Platform-System-Landscape)
- [Architecture Decision Records](Architecture--Architecture-Decision-Records)
- [Third-Party Integrations Directory](Overview--Third-Party-Integrations-Directory)

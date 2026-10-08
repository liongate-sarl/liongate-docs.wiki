# Platform System Landscape

## Purpose

This page shows the real components that make up the Liongate platform and how they connect. Where the [System Architecture](Architecture--System-Architecture) page explains how the systems are built, this one is the map: what exists, what talks to what, and where the boundaries are.

---

## Overview

The landscape has three repositories and a small number of external services. The website is the only thing the public reaches directly. Odoo sits behind it as the content and records backend, with PostgreSQL behind Odoo. Media is served from Cloudinary, forms are protected by Cloudflare Turnstile, and analytics go to Google Analytics.

---

## Prerequisites

- Read the [System Architecture](Architecture--System-Architecture) page first for the high-level model.
- See the [Third-Party Integrations Directory](Overview--Third-Party-Integrations-Directory) for the external services referenced here.

---

## Main Content

### Landscape Diagram

```mermaid
flowchart LR
    subgraph Public
        Browser["Browser (customer)"]
    end

    subgraph Website["liongate-website (Next.js)"]
        Server["Server code\nsrc/lib/odoo"]
    end

    subgraph Backend["odoo-19.0 (Odoo 19 + liongate_* addons)"]
        OdooAPI["REST API\n/api/<domain>/v1"]
        OdooCore["Odoo models\ncrm.lead, hr.applicant,\nmailing.contact, blog.post,\nhr.job, res.partner"]
    end

    DB[("PostgreSQL 16")]
    Cloud["Cloudinary"]
    Turnstile["Cloudflare Turnstile"]
    GA["Google Analytics"]

    Browser --> Server
    Browser -. images .-> Cloud
    Browser -. widget .-> Turnstile
    Browser -. telemetry .-> GA
    Server -->|reads and writes| OdooAPI
    OdooAPI --> OdooCore
    OdooCore --> DB
    OdooCore -. publish webhook .-> Server
    OdooCore -. syncs media .-> Cloud
```

### Components

| Component | What it is | Connects to |
| --- | --- | --- |
| Website (`liongate-website`) | Next.js customer site; server code is the only Odoo caller | Odoo REST, Cloudinary (image URLs), Turnstile, Google Analytics |
| Odoo (`odoo-19.0`) | Odoo 19 with custom `liongate_*` REST addons; content and records backend | PostgreSQL, Cloudinary (media sync), the website (webhook) |
| PostgreSQL 16 | Primary database | Odoo only |
| Cloudinary | Media host for blog media, partner logos, testimonial photos | Odoo (sync on publish), browser (image delivery) |
| Cloudflare Turnstile | Bot protection on the website forms | Browser, website server (verification) |
| Google Analytics | Website analytics | Browser |
| `liongate-infra` | Deployment patterns the website image is based on | Build and deployment |

### What Odoo Serves the Website

| Direction | Content or action | Odoo model | Endpoint |
| --- | --- | --- | --- |
| Read | Blog posts and categories | `blog.post` | `/api/blog/v1` |
| Read | Testimonials | `liongate.testimonial` | `/api/testimonials/v1/list` |
| Read | Partners | `res.partner` | `/api/partners/v1/list` |
| Read | Vacancies | `hr.job` | `/api/careers/v1/list` |
| Write | Contact form | `crm.lead` | `/api/forms/v1/contact` |
| Write | Newsletter signup | `mailing.contact` + `mailing.subscription` | `/api/forms/v1/newsletter` |
| Write | Job application | `hr.applicant` + CV attachment | `/api/forms/v1/application` |

Team members and client references are not served from Odoo; they are local fixtures in the website repository.

### External Integrations

The external services are Odoo, Cloudinary, Cloudflare Turnstile, and Google Analytics. These should also be tracked in the [Third-Party Integrations Directory](Overview--Third-Party-Integrations-Directory) rather than duplicated here.

---

## Usage / Workflow

- Use this map to see the blast radius of a change before you make it: if you touch a component, check what connects to it here.
- When a component is added, removed, or rewired, update the diagram and the component table, and record the decision in the [Architecture Decision Records](Architecture--Architecture-Decision-Records).

---

## Troubleshooting

| Issue | Possible cause | Solution |
| --- | --- | --- |
| Images do not load | Cloudinary URL or Odoo media sync issue | Check the Cloudinary assets and the Odoo media pipeline |
| Forms reject submissions | Turnstile verification failing | Check the Turnstile keys and the server verification step |
| Blog content not updating | Publish webhook missed | Content self-heals within the cache TTL; check the webhook configuration in Odoo |
| A connection on the diagram looks wrong | The landscape changed and the page is behind | Correct the diagram and note the change |

---

## References

- [System Architecture](Architecture--System-Architecture)
- [Order Flow](Architecture--Order-Flow)
- [Third-Party Integrations Directory](Overview--Third-Party-Integrations-Directory)
- [Tech Radar / Approved Stack](Architecture--Tech-Radar-Approved-Stack)
- [DevOps & Infrastructure](DevOps--Infrastructure)

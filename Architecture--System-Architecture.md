# System Architecture

## Purpose

This page describes how Liongate's systems are built and how they fit together. It gives developers a shared and accurate mental model of the main applications, where data lives, and how the website and Odoo communicate, so new work starts from the real design rather than guesswork.

---

## Overview

The platform is made up of two applications that are developed and maintained by the same team, in separate repositories:

- The **website** (`liongate-website`), a Next.js and React application. It is the public, trilingual (French, English, German) marketing site covering Liongate's two business lines, IT and cosmetics, plus blog, careers, references, and contact.
- **Odoo** (`odoo-19.0`), running Odoo 19 with custom `liongate_*` addons. Odoo is not just the ERP; for the website it acts as a **headless content and records backend** behind a small, purpose-built REST surface.

A third repository, `liongate-infra`, holds the deployment patterns the website image is based on.

The important point: **the website never talks to the database, and the browser never talks to Odoo.** All website-to-Odoo traffic is made by Next.js server code and goes through one data layer (`src/lib/odoo`). PostgreSQL is owned by Odoo.

Versions for every technology named here are pinned in the [Tech Radar / Approved Stack](Architecture--Tech-Radar-Approved-Stack).

---

## Prerequisites

- Familiarity with the approved stack (see [Tech Radar / Approved Stack](Architecture--Tech-Radar-Approved-Stack)).
- An understanding of how the two sides talk is covered in detail on the [Order Flow](Architecture--Order-Flow) page and in the website's own ADR on the Odoo integration.

---

## Main Content

### High-Level View

```mermaid
flowchart TD
    Browser["Browser (customer)"]
    Web["Website\nNext.js server (src/lib/odoo)"]
    Odoo["Odoo 19\ncustom liongate_* REST addons"]
    DB[("PostgreSQL 16")]
    Cloud["Cloudinary\n(media, logos, photos)"]
    Turnstile["Cloudflare Turnstile\n(form bot check)"]

    Browser --> Web
    Browser -. images only .-> Cloud
    Browser -. widget .-> Turnstile
    Web -->|REST /api| Odoo
    Odoo --> DB
    Web -. fixtures when Odoo is down .-> Web
```

### Components

| Component | Built with | Responsibility |
| --- | --- | --- |
| Website | Next.js 16, React 19, Node.js 22, pnpm 11 | Public site; server-side rendering; the only caller of Odoo |
| Odoo | Odoo 19, Python 3.12, custom `liongate_*` addons | Content source and records backend; owns business logic and data |
| Database | PostgreSQL 16 | Primary data store, owned and accessed only by Odoo |
| Cloudinary | External service | Hosts blog media, partner logos, and testimonial photos |
| Cloudflare Turnstile | External service | Bot protection on the website forms |
| Google Analytics | External service | Website analytics |

### How the Website and Odoo Communicate

Odoo exposes hand-written REST endpoints under `/api/<domain>/v1/`, served by the custom `liongate_*` modules. The read and write directions have deliberately different trust levels:

- **Reads are public and cacheable.** Blog posts, categories, testimonials, partners, and vacancies are served with no credential, with `Cache-Control` and an `ETag`, so the CDN and Next.js fetch cache can store them. Visibility (drafts, scheduled posts) is enforced inside the Odoo controller, not by the website.
- **Writes use a bearer token.** The contact, newsletter, and careers forms POST to `/api/forms/v1/*` using the key of a dedicated, least-privilege Odoo integration user that can only create a handful of record types and read nothing back.

The full contract is generated from the Odoo modules and served as OpenAPI at `/api/docs` and `/api/openapi.yaml`.

### Data

PostgreSQL is the single primary database, and only Odoo connects to it. The website holds no database client and no schema. Content the website shows is either read from Odoo at request time, or, for a few types (team members, client references), kept as local fixtures in the website repository.

### Resilience

The website is built so that a page never fails because Odoo did. When Odoo cannot be reached, reads fall back to bundled fixtures, and the contact and careers forms fall back to opening the visitor's mail client (addressed to `sales@liongate.cm` and `hr@liongate.cm`). The newsletter form has no fallback and tells the visitor to retry.

### Deployment

The website ships as a multi-stage Docker image based on `node:22-alpine`, using Next.js standalone output and running as a non-root user on port 3000. The image pattern comes from `liongate-infra`. Odoo is self-hosted by Liongate across local, staging, and production. Docker Compose is the default way services are run (see the [Architecture Decision Records](Architecture--Architecture-Decision-Records)); Kubernetes is on hold.

All mail is sent by Odoo. The website has no mail configuration.

> **Open point:** Confirm the hosting target for the website image (the platform used for staging and production) and document it under [DevOps & Infrastructure](DevOps--Infrastructure).

### Environments

Odoo runs in local, staging, and production. The website uses `.env.local` locally and the hosting platform's encrypted environment variables for staging and production.

> **Open point:** Confirm any differences between staging and production beyond configuration. See [Deployment - Production](DevOps--Deployment-Production) and [Deployment - Staging](DevOps--Deployment-Staging).

---

## Usage / Workflow

- Use this page to understand the moving parts before designing a change that crosses the website and Odoo.
- Remember that adding a new Odoo-backed content type needs work on both repositories (the website's `src/lib/odoo` and the Odoo `liongate_*` module), kept honest by the shared OpenAPI contract.
- When the integration or deployment changes, update this page and record the decision in the [Architecture Decision Records](Architecture--Architecture-Decision-Records).

---

## Troubleshooting

| Issue | Possible cause | Solution |
| --- | --- | --- |
| A page shows stale or placeholder content | Odoo was unreachable and the site fell back to fixtures | Check the Odoo endpoint and the `[odoo:failure]` logs |
| Website build fails on environment variables | A required `NEXT_PUBLIC_*` value is missing | Provide the values the build needs (see the website README) |
| Looking for the website's database | There isn't one; Odoo owns PostgreSQL | Access data through Odoo, not a direct connection |
| Version in a repo differs from expected | Drift from the pinned stack | Reconcile against the [Tech Radar / Approved Stack](Architecture--Tech-Radar-Approved-Stack) |

---

## References

- [Platform System Landscape](Architecture--Platform-System-Landscape)
- [Order Flow](Architecture--Order-Flow)
- [Architecture Decision Records](Architecture--Architecture-Decision-Records)
- [Tech Radar / Approved Stack](Architecture--Tech-Radar-Approved-Stack)
- [Third-Party Integrations Directory](Overview--Third-Party-Integrations-Directory)
- [DevOps & Infrastructure](DevOps--Infrastructure)

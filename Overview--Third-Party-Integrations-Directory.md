## Purpose

This document serves as the active, single register of every external service and third-party integration that LIONGATE’s platforms explicitly rely on. It maps what each service is for, its operational environment layout, its system criticality, and what breaks if it suffers an outage. It is used for onboarding engineering access audits, active incident triage, and vendor reviews.

**Strict Security Boundary:** Credentials, private key strings, API tokens, and secret-handling instructions are **deliberately absent** from this document. Refer exclusively to the [Secret Management Guidelines](Security--Secret-Management-Guidelines). Approved architectural specifications are maintained within the [Tech Radar](Architecture--Tech-Radar-Approved-Stack).

---

## Criticality Scale

| Level      | Definition & Operational Impact                                                                           |
| ---------- | --------------------------------------------------------------------------------------------------------- |
| **High**   | A primary, user-facing production function or the automated deployment workflow stops entirely.           |
| **Medium** | An internal workflow or administrative backend capability degrades; external users are mostly unaffected. |
| **Low**    | Cosmetic, analytical, or isolated performance loss; the core business engine continues to run smoothly.   |

---

## Verified Production Integrations

The following external dependencies are verified as actively bound to LIONGATE's production environments:

### Cloudinary

- **Business Role:** Automated cloud storage, dynamic optimization, and Content Delivery Network (CDN) distribution for all graphic assets, portfolio items, and case study media displayed on the corporate website.
- **Used By:** Corporate Website (`www.liongate.cm`)
- **Environment Mapping:** Production asset library buckets.
- **Outage Impact:** **High** — The structural layouts of the website continue to render, but all core images, portfolio case study assets, and corporate visuals fail to load, resulting in severe brand degradation.
- **Support & Escalation Channel:** Cloudinary Help Center via dashboard ticketing; real-time health checks at `://cloudinary.com`.

### GitHub

- **Business Role:** Secure source control repositories, deployment boards, configuration tracking, internal wiki documentation hosting, and automated GitHub Actions CI/CD workflows driving platform testing and deployment.
- **Used By:** LIONGATE ITDev Core Engineering & Product Management teams.
- **Environment Mapping:** Parent corporate organization workspace (`liongate-sarl`).
- **Outage Impact:** **High** — Code assembly, version merges, feature spec review tracks, and automated deployment pipelines completely stall. Active production systems already served on the network keep running independently.
- **Support & Escalation Channel:** GitHub Enterprise Support portal; live server metrics at `githubstatus.com`.

### Outgoing Email Service & SMTP Relay

- **Business Role:** Transactional mail injection and bulk message relay handling customer form responses, HR portal resume receipts, and outbox operations for trilingual newsletter marketing campaigns.
- **Used By:** Internal Odoo ERP Engine (CRM, Marketing, and HR modules).
- **Environment Mapping:** Deployed production SMTP configurations bound to the `liongate.cm` primary domain record.
- **Outage Impact:** **High** — External customers fail to receive submission updates, recruitment alerts stall, and marketing teams are unable to broadcast scheduled campaigns.
- **Support & Escalation Channel:** Core mail delivery console dashboard logs.

### Domain Registrar, DNS & TLS Infrastructure

- **Business Role:** Manages global routing parameters for `liongate.cm` subdomains and enforces strict transport layer encryption (Let's Encrypt / TLS certificates) protecting client payload transmissions.
- **Used By:** Corporate Website and Odoo ERP remote worker entry vectors.
- **Environment Mapping:** Primary network zone apex records.
- **Outage Impact:** **High** — Absolute system failure. Platforms immediately become unreachable, or web browsers throw hazardous security warnings to visitors.
- **Support & Escalation Channel:** Registrar support channels and active server routing diagnostics panels.

### OpenStreetMap & Custom Map Tiles

- **Business Role:** Renders interactive geospatial data maps highlighting the LIONGATE corporate office coordinates on the contact and footer panels.
- **Used By:** Corporate Website (Contact and Location layouts).
- **Environment Mapping:** Open-source map array layer integration.
- **Outage Impact:** **Low** — The interactive map element blanks out or fails to pull graphic grids; the surrounding text information, phone anchors, and contact forms remain perfectly functional.
- **Support & Escalation Channel:** Managed via internal adjustments to alternative tile layers or public vector endpoints.

---

## External Integration Map

The diagram below details how these external services wrap around LIONGATE's core internal infrastructure blocks:

```mermaid
flowchart TD
    subgraph "External Third-Party Ecosystem"
        GitHub["GitHub (liongate-sarl Repository)"]
        Cloudinary["Cloudinary CDN (Media Library)"]
        SMTP["SMTP Mail Relay Engine"]
        DNS["DNS / TLS Certificate Authority"]
        Maps["OpenStreetMap / Map Tiles"]
    end

    subgraph "LIONGATE Core Infrastructure"
        Web["Corporate Website (www.liongate.cm)"]
        ERP["Internal Odoo ERP Ecosystem"]
    end

    GitHub -- "CI/CD Deployment Pipelines" --> Web
    GitHub -- "Version Control & Wiki" --> ERP
    Cloudinary -- "Optimized Images & Media" --> Web
    DNS -- "Secure Domain Routing & HTTPS" --> Web
    DNS -- "MX / TXT Authentication Records" --> ERP
    Maps -- "Location Map Rendering" --> Web
    ERP -- "Transactional & Newsletter Feeds" --> SMTP
    Web -- "Dynamic Form Payloads" --> ERP
```

---

## Adding a New Integration

1.  **Ticket Initiation:** Raise a ticket adhering to standard protocols declaring the business use-case, targeted platform, proposed criticality, and vendor compliance checks.
2.  **Tech Lead Authorization:** The application must be approved against active stack regulations within the core Tech Radar framework.
3.  **Account Provisioning:** Accounts must be generated under dedicated corporate aliases with a designated engineering owner. Shared credentials or generic credentials are strictly forbidden. All access tokens must be placed in secure environment files under vault management.
4.  **Sandbox Isolation:** Define clean sandbox testing scopes prior to shipping data arrays into production systems.
5.  **Documentation Sync:** This directory must be updated in the exact same deployment cycle that hooks up the new API endpoints.

---

## References

- [Product Overview](Overview--Product-Overview): The internal functional platforms wrapped by these integrations.
- [Business Domain Glossary](Overview--Business-Domain-Glossary): Domain vocabulary terms utilized across these external workflows.
- [Security, Compliance & Access Control](Security--Index): Protocols governing active API vault properties and system secret paths.

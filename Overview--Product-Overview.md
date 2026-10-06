
## Purpose

Explain what LIONGATE ITDev builds, who it is for, and what problem it solves - in business terms, readable in one sitting by someone with no prior LIONGATE context.

Read this before looking at any code. The delivery process is documented in [Project Management & Delivery](ProjectManagement--Index); this page covers what that process delivers.

> [!IMPORTANT]
> This page was drafted from the platforms themselves and the material around them, not from an existing product description - none existed in written form. It is **pending confirmation by a product or business stakeholder**; treat statements here as the team's best current understanding until that box is ticked below.

---

## LIONGATE in brief

LIONGATE SARL is a Douala-based company - "Creating Purpose, Shaping Tomorrow" - positioned as a technology and business partner in Central Africa. It operates two business poles:

- **IT & Software Outsourcing** - software development and IT solutions for client teams, spanning the full range of engineering work: DevOps, ERP implementation (Odoo), artificial intelligence, and full-stack development.
- **Cosmetics Distribution** - B2B distribution of a German-manufactured cosmetics brand, leveraging international supply chains to expand its footprint within the Central African market. Not documented further in this wiki beyond how it's routed on the platforms - see [Distribution](Overview--Business-Domain-Glossary#terms) in the glossary.

**LIONGATE ITDev** is the engineering team behind the IT pole. It has two responsibilities: delivering software for clients under the outsourcing pole, and building and running LIONGATE's own digital platforms. Client engagements keep their own documentation and are out of scope for this wiki; the platforms below are what ITDev owns outright, and what this section documents.

---

## The platforms

ITDev currently maintains a portfolio of two LIONGATE-owned platforms:

| Platform | What it is | Users | Status |
| --- | --- | --- | --- |
| **Corporate website** | LIONGATE's public face and lead-generation channel | Prospective clients of both poles, job applicants, readers | In development |
| **Company ERP** | The internal business-management system (built on Odoo, an open-source enterprise resource planning platform) | LIONGATE staff: sales, editorial, management | In development |

### Corporate website

LIONGATE competes for business in two different markets from Douala. Without a credible digital presence, winning clients depends on word of mouth and repeated personal introductions. The website gives both poles one public face: it presents the company and its references, captures enquiries and quote requests, advertises vacancies and receives applications, and publishes the company's blog and newsletter.

Its users are outside the company: prospective clients and partners of either pole, job seekers, and readers of the company's content. Internally, it feeds the sales teams (enquiries), HR (applications), and marketing (audience).

**What it deliberately does not do:** it sells nothing online. There is no checkout, no payment, no product catalogue with prices - cosmetics distribution is a B2B relationship closed by the sales team, and IT engagements start with a conversation, not a cart.

### Company ERP

As the company grows, client relationships, published content, and business administration cannot live in individual inboxes and personal spreadsheets - that makes the company dependent on specific people and their availability. The ERP centralises this: it holds the sales pipelines for both poles, manages the website's editorial content and newsletter audience, and carries the company's back-office administration - human resources (recruitment, attendance, payroll, leave, employee records), finance (invoicing and expenses), and project and maintenance operations, alongside day-to-day internal collaboration tools (calendar, tasks, announcements).

Its users are internal only: the sales teams of both poles, whoever manages published content, and management.

**What it deliberately does not do:** it is not client-facing. Clients and website visitors never log into it; they only feel its effects through the website and through the sales team's follow-up.

---

## How the platforms fit together

The website is the public face; the ERP is the back office behind it. One business flow connects them:

1. A visitor finds LIONGATE through the website and submits an enquiry or quote request, tagged for the relevant pole.
2. The enquiry lands in the ERP as a lead in that pole's sales pipeline, and the sales team follows up.
3. In the other direction, content managed in the ERP - blog articles, newsletter campaigns - is published to the website's audience.

```mermaid
flowchart LR
    A[Corporate website] -- Enquiry or quote request --> B[Company ERP]
    B -- Blog articles, newsletter campaigns --> A
```

Neither platform is complete without the other: the website without the ERP is a brochure that collects enquiries nobody tracks; the ERP without the website has no inbound channel.

---

## Business rules that shape the platforms

- **Two poles, one company.** Every public page serves both business lines, and every enquiry is routed to the correct pole's pipeline from first contact - the two sales processes never mix.
- **Bilingual, French first.** All public content exists in French and English; French leads, matching the primary market. Nothing ships in one language only.
- **Lead generation, not e-commerce.** The website's commercial job ends at a qualified enquiry. Deals are closed by people.
- **One editorial source.** Public content is managed centrally through the ERP, not edited ad hoc on the website.

---

## Open Points

- **Stakeholder confirmation pending** - this page must be reviewed and approved by a product or business stakeholder before the note under Purpose is removed.

Resolved during drafting: ITDev maintains a **portfolio** (two platforms), both **LIONGATE-owned**; client work exists as a service line but is documented with each engagement, never in this wiki; the primary audience is **ITDev engineers**, written to stay readable for wider business readers. The ERP's back-office scope extends beyond sales pipelines, editorial, and newsletter to human resources (recruitment, attendance, payroll, leave, employee records), finance (invoicing and expenses), and project and maintenance operations, alongside day-to-day internal collaboration tools.

---

## Definition of Done (for this page)

- [x] Scope of what ITDev builds and maintains documented
- [x] All platforms listed with problem, users, and lifecycle status
- [x] Relationships between platforms and the business flow described
- [x] Business rules and constraints captured, in business language only
- [ ] Reviewed and approved by a product or business stakeholder

---

## References

- [Business Domain Glossary](Overview--Business-Domain-Glossary): the terms used across LIONGATE's business and delivery
- [Feature Specs & User Journeys](Overview--Feature-Specs-And-User-Journeys): how these platforms behave, journey by journey
- [Third-Party Integrations Directory](Overview--Third-Party-Integrations-Directory): the external services the platforms depend on
- [Technical Architecture & Governance](Architecture--Index): the technical view of everything this page describes in business terms

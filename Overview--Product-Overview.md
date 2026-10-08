## Purpose

This document gives a practical summary of what LIONGATE ITDev has built, deployed, and continues to maintain across the company's business units. It outlines the live functional architecture and production setup so engineers, teams, and stakeholders can understand the current system state quickly and clearly.

---

## LIONGATE at a glance

LIONGATE SARL is a Douala-based technology and business partner in Central Africa. Its operating motto is _"Créer du Sens, Façonner L'avenir"_ (Creating Purpose, Shaping Tomorrow). The company runs two active business lines:

- **IT & Software Outsourcing:** Full-stack custom software development, automated DevOps pipelines, tailored ERP implementations using **Odoo**, and localized AI solutions.
- **Cosmetics Distribution:** B2B logistics and distribution of premium international cosmetics brands, including the German-formulated _Dorothy Roffat_ brand, connecting European supply chains to Central African retail networks.

**LIONGATE ITDev** is the engineering division behind the company's main digital operations. It owns, monitors, and improves the core internal and external web systems described below.

---

## Currently implemented platforms

ITDev operates a production ecosystem made up of two core platforms:

| Platform                                  | Current operational state                           | Intended users                                                      | Primary system function                                                      |
| :---------------------------------------- | :-------------------------------------------------- | :------------------------------------------------------------------ | :--------------------------------------------------------------------------- |
| **Corporate Website** (`www.liongate.cm`) | **Live / fully deployed** with ongoing optimization | Prospects, partners, job applicants, media, and public stakeholders | Public brand presence, lead generation, and corporate information hub        |
| **Company ERP** (internal network)        | **Live / monitored operation**                      | Internal teams across sales, editorial, HR, and administration      | Core back-office system, central database, and operational tracking platform |

### Corporate Website (`www.liongate.cm`)

The public website brings together both business arms into one digital presence. It helps establish credibility with partners and customers while reducing dependence on informal networking alone.

- **Current features:** Public service and capability statements, contact and quote request forms, job listings with resume intake, a corporate blog, and partner/client reference sections.
- **Scope limitation:** The site is designed as an information and lead-generation platform, not an e-commerce storefront. It does not include checkout flows, online payments, or public pricing lists. Sales and service agreements remain consultative and relationship-driven rather than transactional.

### Company ERP (Odoo base)

The internal infrastructure is built on a centralized **Odoo ERP environment**. It acts as the main source of truth for the company and helps prevent key operational knowledge from being scattered across inboxes, spreadsheets, and disconnected tools.

- **Active modules and workflows:**
  - **Commercial:** Unified CRM tracking for both IT and cosmetics sales pipelines.
  - **Marketing & content:** Editorial management for blog publishing and newsletter audience coordination.
  - **Operations & HR:** Employee attendance, recruitment, payroll, leave management, internal task tracking, and internal announcements.
  - **Finance:** Invoice tracking and internal expense monitoring.
- **Scope limitation:** The ERP is strictly internal and not client-facing. Outside users do not have direct access, and all interactions are managed through structured middleware connected to the corporate website.

---

## Active platform interconnectivity

The public website and the back-office ERP are connected through clear data flows:

1. **Inbound lead capture:** A visitor submits a contact or quote request on the site. The information is processed and converted into a qualified lead in the relevant CRM pipeline inside the ERP.
2. **Editorial syndication:** Instead of editing frontend files manually, administrators create and manage content in the ERP, which then updates the website content automatically.

```mermaid
flowchart LR
    A[Corporate website (www.liongate.cm)] -- Dynamic inbound form data --> B[Internal Odoo ERP]
    B -- Automated editorial pipeline and blog sync --> A
```

---

## Business and localization rules in place

- **Dual business routing:** The website supports both business lines, routing inquiries to the correct operational team without mixing data between them.
- **French-led multilingual framework:** The system follows a French-led structure with **French, English, and German** content paths. German support reflects the company's cosmetic manufacturing and logistics relationships.
- **No self-service carts:** Calls to action focus on direct consultation rather than immediate online transactions.
- **Fixed corporate baseline metrics:** The site presents verified indicators that support the business narrative for both poles:
  - **10+** active corporate clients
  - **20+** deployed technical projects
  - **5** strategic partners
  - **4** operational countries in the region
- **Case study sections:** The platform includes validated examples such as:
  - _3NRG (Logistics / Transport):_ Fuel costs reduced by 18% and delivery tracking improved by 35%.
  - _Dorothy Roffat (Cosmetics):_ 100,000 documents digitized, reducing client wait times by 30%.
  - _PALIGO (E-Commerce Solutions):_ Architecture supporting 15,000 monthly transactions with a 40% improvement in operational logistics efficiency.

---

## Document review and verification history

- **Draft scope realignment:** Completed. The document was updated from a future-oriented description to a clear summary of the actual live production environment.
- **Verification status:** This wiki reflects the current operational baseline of ITDev's active deployments.

---

## Technical references

- [Business Domain Glossary](Overview--Business-Domain-Glossary): Definitions of the terms and naming conventions used across IT and cosmetics operations.
- [Feature Specs & User Journeys](Overview--Feature-Specs-And-User-Journeys): User flows and interface details for contact pipelines and content publishing.
- [Third-Party Integrations Directory](Overview--Third-Party-Integrations-Directory): API and integration references connecting the corporate site to LinkedIn tokens and marketing tools.
- [Technical Architecture & Governance](Architecture--Index): System architecture, hosting information, and Odoo model maps behind this business setup.

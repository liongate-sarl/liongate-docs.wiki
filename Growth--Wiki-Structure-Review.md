## Purpose

This page documents the standard naming conventions, structural hierarchies, and maintenance rules governing the LIONGATE documentation wiki space. The goal is to provide developers with a predictable documentation experience, ensuring that navigation arrays, file tracking paths, and module inventories remain completely unified.

---

## 1. Navigation Structure (Sidebar)

The sidebar (`_Sidebar.md`) acts as the absolute **Table of Contents (TOC)** for the entire documentation system. It provides developers with a single entry vector to access all available documentation modules without requiring manual repository file searches.

The sidebar layout systematically tracks:

- Core engineering modules
- Deployed platform overviews
- Cross-linked documentation branches
- A logical reading order for onboarding engineers

Developers use the sidebar as their primary navigation tracker. The standard path dictates starting from the `Home` page, stepping sequentially through the required structural modules, and leveraging internal references for deep technical context.

---

## 2. Page Naming Convention & Capitalization

All files added to the wiki repository must strictly adhere to the following file-naming standard:

```
ModuleName--Page-Name.md
```

### Authoritative Casing Rules

- Use **PascalCase** for module names.
- Use hyphens (`-`) instead of spaces.
- Separate distinct words within a page name section using single hyphens.
- Separate the overarching Module Name from the Page Name using a double-hyphen anchor (`--`).
- Do not use underscores, except for GitHub system layout overrides (`_Sidebar.md`, `_Footer.md`).
- **Capitalization Standard:** Capitalize only the first letter for abbreviations in URL paths to maintain file navigation integrity. **`Seo` is the authoritative capitalization rule** in our system files (e.g., `Growth--Seo-Guidelines.md`) rather than all-caps `SEO`.

### Approved Examples

- ✅ _Correct:_ `Growth--Seo-Guidelines.md`, `ProjectManagement--Ticket-Standards.md`, `Architecture--Tech-Radar-Approved-Stack.md`
- ❌ _Incorrect:_ `SEO--Guidelines.md`, `getting_started.md`, `Development Getting Started.md`, `Dev--Start.md`

---

## 3. Document Standard Structure

Every markdown document in this wiki must follow a consistent layout structure to optimize readability and keep scanning highly accessible for incoming developers. The standard features 7 distinct structural headers:

1.  **Page Title:** Top-level identifier.
2.  **Purpose:** High-level summary of why the file exists and what business problem it solves.
3.  **Overview:** Provide a high-level explanation of the topic.
4.  **Prerequisites:** Dependencies, permissions, background settings, or access keys needed.
5.  **Main Content:** Deep technical procedures, tables, code examples, or workflow charts.
6.  **Usage / Workflow:** Real-world examples of how engineers leverage this information daily.
7.  **Troubleshooting & References:** Known errors, resolution tips, and links to relevant pages.

---

## 4. Creating and Registering a New Page

1.  **Identify Module Scope:** Determine which of the active structural documentation divisions the new file belongs to.
2.  **Apply Naming Constraints:** Construct the file string using the `ModuleName--Page-Name.md` rule.
3.  **Inject the 7-Header Template:** Build out the text fields ensuring Purpose, Overview, Main Content, and references are captured.
4.  **Update Navigation Node:** Edit `_Sidebar.md` to append the new page link immediately under its corresponding module section header. Verify that the routing target opens correctly without breaking relative links.

---

## 5. Local Wiki Repository Cloning

While minor adjustments can be executed via the GitHub web interface, bulk structural modifications or script patches must be performed locally via a repository clone.

```bash
# Clone the LIONGATE documentation wiki repository locally:
git clone https://github.com
cd liongate-docs.wiki
```

---

## 6. Core Module Inventory Summary

- [Home](Home)

---

## Module 1: Overview & Product Domain

- [Product Overview](Overview--Product-Overview)
- [Business Domain Glossary](Overview--Business-Domain-Glossary)
- [Feature Specs & User Journeys](Overview--Feature-Specs-And-User-Journeys)
- [Third-Party Integrations Directory](Overview--Third-Party-Integrations-Directory)

---

## Module 2: Project Management & Delivery

- [Project Overview](ProjectManagement--Project-Overview)
- [Roles & Responsibilities](ProjectManagement--Roles-And-Responsibilities)
- [Work Intake & Prioritization](ProjectManagement--Work-Intake-And-Prioritization)
- [Ticket Standards](ProjectManagement--Ticket-Standards)
- [Sprint Process](ProjectManagement--Sprint-Process)
- [Ticket & Issue Workflow](ProjectManagement--Ticket-And-Issue-Workflow)
- [Tools & Reporting](ProjectManagement--Tools-And-Reporting)

---

## Module 3: Onboarding & People Enablement

- [Hardware & Equipment](Onboarding--Hardware-And-Equipment)
- [Software & Accounts](Onboarding--Software-And-Accounts)
- [Development Tools](Onboarding--Development-Tools)
- [Local Development Setup](Onboarding--Local-Development-Setup)
- [First Week Onboarding Checklist](Onboarding--First-Week-Onboarding-Checklist)
- [Team Structure & RACI Matrix](Onboarding--Team-Structure-And-RACI-Matrix)

---

## Module 4: Development & Engineering Standards

- [Workflow](Development--Workflow)
- [Branching Strategy](Development--Branching-Strategy)
- [Testing Strategy](Development--Testing-Strategy)
- [Code Style & Formatting](Development--Code-Style-And-Formatting)
- [API Design Guidelines](Development--API-Design-Guidelines)
- [Code Review & PR Guidelines](Development--Code-Review-And-PR-Guidelines)
- [Commit Message Guide](Commit-Message-Guide)

---

## Module 5: Technical Architecture & Governance

- [System Architecture](Architecture--System-Architecture)
- [Platform System Landscape](Architecture--Platform-System-Landscape)
- [Order Flow](Architecture--Order-Flow)
- [Architecture Decision Records](Architecture--Architecture-Decision-Records)
- [Tech Radar / Approved Stack](Architecture--Tech-Radar-Approved-Stack)

---

## Module 6: Release, Infrastructure & DevOps

- [Release Management Tools](DevOps--Release-Management-Tools)
- [Release Process - Website Projects](DevOps--Release-Process-Website-Projects)
- [Release Process - Marketplace Projects](DevOps--Release-Process-Marketplace-Projects)
- [Infrastructure](DevOps--Infrastructure)
- [Deployment - Production](DevOps--Deployment-Production)
- [Deployment - Staging](DevOps--Deployment-Staging)
- [Backup & Restore Process](DevOps--Backup-And-Restore-Process)

---

## Module 7: Security, Compliance & Access Control

- [Information Security Policy](Security--Information-Security-Policy)
- [Secret Management Guidelines](Security--Secret-Management-Guidelines)
- [Access Control & IAM Matrix](Security--Access-Control-And-Iam-Matrix)
- [Incident & Vulnerability Management](Security--Incident-And-Vulnerability-Management)

---

## Module 8: Operations, SRE & Observability

- [Observability, Logs & Metrics](Operations--Observability-Logs-And-Metrics)
- [Incident Playbooks & Runbooks](Operations--Incident-Playbooks-And-Runbooks)
- [On-Call Schedule & Escalations](Operations--On-Call-Schedule-And-Escalations)
- [Post-Mortem Incident Reviews](Operations--Post-Mortem-Incident-Reviews)

---

## Module 9: Growth, Content & Meta Administration

- [SEO Guidelines](Growth--Seo-Guidelines)
- [Wiki Structure Review](Growth--Wiki-Structure-Review)

### Foundational Architecture & Configuration Exceptions

- **Architecture Standard:** `Architecture--Tech-Radar-Approved-Stack.md`
- **Engineering Framework Templates:** `Issue-Template.md`, `Pull-Request-Template.md`
- **Structural Repositories Mapping:** `Home.md`, `_Sidebar.md`
- **Legacy Orphan Profiles:** `Commit-Message-Guide.md` (Currently runs outside the standard `Development--*` prefix scope and is targeted for future migration).

---

## 7. Documentation Maintenance Rules

- Every new page must match the explicit naming convention and apply `Seo` over `SEO` casing.
- Every live document must register an active navigation item inside `_Sidebar.md`.
- No inline documents are allowed to re-define terms or schemas managed by the central Glossary or Product Overview.
- Deprecated files must be marked deprecated and cross-linked to their architectural replacements rather than being deleted silently, ensuring legacy ticket logs remain readable.

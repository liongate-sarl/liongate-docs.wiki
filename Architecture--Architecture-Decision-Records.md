# Architecture Decision Records

## Purpose

This page records the important architectural decisions Liongate has made, together with the reasons behind them. The point is to keep the thinking, not just the outcome, so that later work does not quietly undo a choice that was made deliberately, and so new team members can understand why the platform looks the way it does.

---

## Overview

An Architecture Decision Record (ADR) is a short, dated note that captures one decision: the context it was made in, what was decided, and the consequences. Records are kept even when a decision is later changed, because the history is useful. A superseded record is marked as such and points to the one that replaced it.

Each record has a status:

| Status | Meaning |
| --- | --- |
| Proposed | Under discussion, not yet agreed |
| Accepted | Agreed and in effect |
| Superseded | Replaced by a later decision |
| Deprecated | No longer applies, with no direct replacement |

The **Tech Lead** approves new records and status changes, through a ticket in the [standard format](ProjectManagement--Ticket-Standards).

---

## Decision Log

| ID | Decision | Status |
| --- | --- | --- |
| ADR-0001 | Docker Compose as the default deployment, Kubernetes on hold | Accepted |
| ADR-0002 | Odoo as the ERP platform | Accepted |
| ADR-0003 | Next.js and React for the website | Accepted |
| ADR-0004 | PostgreSQL as the primary database | Accepted |
| ADR-0005 | Ansible for provisioning, Terraform for infrastructure | Accepted |
| ADR-0006 | Tech Lead approval governs the stack and integrations | Accepted |
| ADR-0007 | Website talks to Odoo through purpose-built REST endpoints | Accepted |

---

## Records

### ADR-0001: Docker Compose as the default deployment, Kubernetes on hold

**Status:** Accepted

**Context:** The platform needs a consistent way to run services in production and locally, while keeping spend low in the early stage.

**Decision:** Use Docker and Docker Compose as the default for both production and local development. Keep Kubernetes on hold and reassess when scale requires it.

**Consequences:** Deployment stays simple and cheap, and local environments match production closely. Orchestration features that Kubernetes would provide are deferred. The Kubernetes tooling (kubectl, Helm) stays in Trial status on the [Tech Radar](Architecture--Tech-Radar-Approved-Stack) so the option remains open.

---

### ADR-0002: Odoo as the ERP platform

**Status:** Accepted

**Decision:** Use Odoo (version 19) to run business operations, including products, orders, invoicing, and internal processes.

**Consequences:** Business logic is centred in Odoo rather than custom-built, which speeds up delivery of standard operations. Python 3.12 is required for the Odoo runtime.

> **Open point:** Confirm the original reasons for choosing Odoo so the context can be recorded accurately.

---

### ADR-0003: Next.js and React for the website

**Status:** Accepted

**Decision:** Build the customer-facing website on Next.js (16) and React (19), running on Node.js 22 with pnpm as the package manager.

**Consequences:** The frontend uses a widely supported framework with server-side rendering. Versions are pinned on the [Tech Radar](Architecture--Tech-Radar-Approved-Stack) and in the website repository.

---

### ADR-0004: PostgreSQL as the primary database

**Status:** Accepted

**Decision:** Use PostgreSQL (16) as the primary relational database for the platform.

**Consequences:** One database technology to operate, back up, and tune. Both the website and Odoo rely on it.

---

### ADR-0005: Ansible for provisioning, Terraform for infrastructure

**Status:** Accepted

**Decision:** Provision workstations and servers with Ansible through the [`dev-workstation`](https://github.com/liongate-sarl/dev-workstation) system, and describe infrastructure with Terraform.

**Consequences:** Environments are reproducible and version-controlled. The pinned stack and the provisioning roles are kept in step with the [Tech Radar](Architecture--Tech-Radar-Approved-Stack).

---

### ADR-0006: Tech Lead approval governs the stack and integrations

**Status:** Accepted

**Decision:** Any change to the approved stack, or any new third-party integration, goes through a ticket and is approved by the Tech Lead.

**Consequences:** Changes are deliberate and recorded. The same process applies to the [Tech Radar](Architecture--Tech-Radar-Approved-Stack) and the [Third-Party Integrations Directory](Overview--Third-Party-Integrations-Directory).

---

### ADR-0007: Website talks to Odoo through purpose-built REST endpoints

**Status:** Accepted (2026-08-04)

**Context:** The website needed real data from Odoo for content (blog, vacancies, testimonials, partners) and for form submissions (contact, newsletter, careers). Odoo exposes no REST API out of the box, and its native XML-RPC and JSON-RPC surfaces are deprecated in Odoo 19 and scheduled for removal in Odoo 22. Using a generic Odoo API key would place full ORM rights in the website's environment and would not be cacheable.

**Decision:** All traffic between the website and Odoo goes through purpose-built REST endpoints in Liongate-owned Odoo modules (`liongate_*`), namespaced `/api/<domain>/v1/`, and every call is made server-side from `src/lib/odoo`. Reads are public, cacheable, and need no credential; writes use a bearer token belonging to a dedicated, least-privilege integration user that can only create a few record types and read nothing back. The contract is published as OpenAPI.

**Consequences:** No Odoo credential ever reaches the browser, and there is none at all on the read path. Content reads are cacheable, and the website is decoupled from Odoo's ORM shape and from the Odoo 22 RPC removal. The cost is that every new content type needs work in both repositories, kept honest by the shared OpenAPI contract. The full decision is recorded in the website repository at `docs/architecture-decision-records/ODOO_INTEGRATION_APPROACH.md`.

---

## Usage / Workflow

- Before making a significant architectural change, check whether a record already covers it.
- To propose a decision, raise a ticket, add a record here with status Proposed, and get Tech Lead approval to move it to Accepted.
- When a decision replaces an earlier one, mark the old record as Superseded and link to the new one.

### Record Template

```markdown
### ADR-XXXX: Short title

**Status:** Proposed | Accepted | Superseded | Deprecated

**Context:** What situation led to this decision.

**Decision:** What was decided.

**Consequences:** What this makes easier or harder, and any follow-on effects.
```

---

## References

- [Tech Radar / Approved Stack](Architecture--Tech-Radar-Approved-Stack)
- [System Architecture](Architecture--System-Architecture)
- [Third-Party Integrations Directory](Overview--Third-Party-Integrations-Directory)
- [Ticket Standards](ProjectManagement--Ticket-Standards)

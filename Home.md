# LIONGATE Documentation Wiki

Welcome to the internal documentation for the **PALIGO Marketplace platform**, maintained by the LIONGATE engineering team. This page is the starting point — use it to understand what PALIGO is, how it's built, and where to find detailed documentation for your task.

---

## About PALIGO

PALIGO is a multi-service marketplace platform connecting customers and suppliers. It consists of independently deployable services communicating primarily over REST APIs, each with its own database.

**Core components:**

| Service             | Responsibility                                                  |
| ------------------- | --------------------------------------------------------------- |
| **Storefront**      | Customer-facing shop — product search, cart, checkout, orders   |
| **Merchant Module** | Supplier portal — products, delivery, availability, master data |
| **Pricing Service** | Central price calculation                                       |
| **Middleware**      | Integration and business-logic layer connecting all services    |
| **Odoo**            | ERP — orders, purchasing, customer data, operational workflows  |
| **Directus**        | Headless CMS — product content, categories, structured data     |
| **Keycloak**        | Identity & access management — authentication, SSO, permissions |

For the full architecture, data flows, and critical dependencies, see **[PALIGO Platform System Landscape](PALIGO-Platform-System-Landscape)**.

The platform runs in two environments: **Stage** and **Production**.

---

## Technology Stack

| Layer                 | Technology                         |
| --------------------- | ---------------------------------- |
| Frontend / Storefront | Nuxt 3                             |
| Backend services      | 2× Symfony 7 (PHP 8.4)             |
| ERP                   | Odoo 18 EE (customized)            |
| Payment service       | Python FastAPI                     |
| Database              | PostgreSQL                         |
| APIs                  | REST, documented with OpenAPI      |
| CI/CD                 | GitHub Actions, ArgoCD, Kubernetes |
| Local development     | Docker Compose                     |

---

## Documentation

### Engineering

- [Target Branching Strategy](Target-Branching-Strategy) — the branching & deployment model we're moving toward
- [Current Branching Strategy](Current-Branching-Strategy) — how branching actually works today
- [Testing Strategy](Testing-Strategy) — current test coverage state and target testing approach

### DevOps & Infrastructure

- [Deployment Production](Deployment-Production)
- [Deployment Stage](Deployment-Stage)
- [Snapshot & Rollback Process](Snapshot-&-Rollback-Process)
- [Backup & Restore Process](Backup-&-Restore-Process)

### Release Management

- [Release Management Process](Release-Management-Process) — the full release lifecycle, from scoping to post-release follow-up
- [Release Calendar](<Release-Calendar-(TBD)>)
- [Release Risk Assessment](<Release-Risk-Assessment-(TBD)>)
- [Release Management Tools](Tools-‐-Release-Management)

### Architecture

- [PALIGO Platform System Landscape](PALIGO-Platform-System-Landscape) — services, data flows, dependencies
- [Order Flow](Order-Flow) — checkout & payment flow

### Onboarding

- [Hardware, Software & Development Tools](Hardware-Software-Development-Tools)

---

_Something missing or out of date? Documentation updates are tracked under Epic: Complete Project Wiki Documentation — flag gaps to the ticket instead of leaving pages stale._

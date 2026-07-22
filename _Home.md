# Project Documentation Wiki

Welcome to the internal documentation, maintained by the engineering team.

This page is the starting point — use it to understand the platform, its architecture, and where to find the documentation relevant to your work.

> [!NOTE]
> This wiki documents two platforms with different architectures as worked examples: a **Website Platform** (monolithic frontend + headless CMS/CRM backend) and a **Marketplace Platform** (independently deployable microservices). Use whichever section matches your project's shape, or both if your organization runs both types.

---

## Project Management

These pages apply regardless of which platform example below matches your project:

- [Project Overview](Project-Overview) — goals, scope, stakeholders
- [Roles & Responsibilities](Roles-Responsibilities)
- [Meeting Cadence & Communication](Meeting-Cadence)
- [Risk Management](Risk-Management)
- [Roadmap & Planning](Roadmap-Planning)

---

# Example: Website Platform

Welcome to the internal documentation for the **Website Platform**, maintained by the engineering team.

## About the Website Platform

The **Website Platform** is the official digital platform used to present services, capture leads, publish content, and support business growth.

It is built as a **modern web application** powered by a headless backend architecture.

The system focuses on:

- Marketing and brand presence
- Lead generation and CRM integration
- Content publishing (blog, services)
- SEO optimization and structured data

---

## Core System Overview

| Component              | Responsibility                                                 |
| ---------------------- | -------------------------------------------------------------- |
| **Frontend (Next.js)** | UI rendering, routing, SEO, structured data, user interactions |
| **Odoo (Backend)**     | CRM (leads), blog content, newsletter management               |
| **API Layer**          | Handles communication between frontend and backend             |
| **SEO System**         | Meta tags, Open Graph, structured data (JSON-LD)               |
| **i18n System**        | Multi-language support (EN / FR)                               |

---

## Architecture

The platform follows a **headless architecture**:

```bash
Frontend (Next.js 16)
        ↓
Server Actions / API Layer
        ↓
Odoo 18 (Headless Backend)
        ↓
CRM, Blog, Newsletter
```

For a detailed breakdown of services, data flow, and dependencies, see:

- [System Architecture](System-Architecture)
- [SEO Guidelines](SEO-Guidelines)

---

## Technology Stack

| Layer      | Technology                           |
| ---------- | ------------------------------------ |
| Frontend   | Next.js 16 + React 19                |
| Language   | TypeScript                           |
| Styling    | Tailwind CSS v4                      |
| Forms      | React Hook Form + Zod                |
| Backend    | Odoo 18 Enterprise                   |
| Maps       | Leaflet                              |
| Animations | Motion                               |
| Testing    | Vitest, Playwright                   |
| CI/CD      | <TO CONFIRM: GitHub Actions / Other> |

---

## Documentation

### Engineering

- [Getting Started](Getting-Started) — local setup and developer onboarding
- [Development Workflow](Development-Workflow) — branching, commits, PR/review process

### DevOps & Infrastructure

- [Production Deployment](Deployment-Production)
- [Staging Deployment](Staging-Deployment)
- [Backup & Restore Process](Backup-Restore-Process)

### Release Management

- [Release Management Process](Release-Management-Process-Website)

### SEO & Content

- [SEO Guidelines](SEO-Guidelines) — SEO rules, structured data, and validation

### Architecture

- [System Architecture](System-Architecture)

### Onboarding

- [Hardware, Software & Development Tools](Hardware-Software-Development-Tools)
- [Getting Started](Getting-Started)

---

## Environments

The platform runs in:

- **Development** — local environment
- **Stage** — pre-production testing
- **Production** — live system

---

# Example: Marketplace Platform

Welcome to the internal documentation for the **Marketplace Platform**, maintained by the engineering team. This section explains what the Marketplace Platform is, how it's built, and where to find detailed documentation for your task.

## About the Marketplace Platform

The Marketplace Platform is a multi-service marketplace platform connecting customers and suppliers. It consists of independently deployable services communicating primarily over REST APIs, each with its own database.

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

For the full architecture, data flows, and critical dependencies, see **[Platform System Landscape](Platform-System-Landscape)**.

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
- [Deployment Staging](Staging-Deployment)
- [Backup & Restore Process](Backup-Restore-Process)

### Release Management

- [Release Management Process](Release-Management-Process-Marketplace) — the full release lifecycle, from scoping to post-release follow-up
- [Release Management Tools](Tools-‐-Release-Management)

### Architecture

- [Platform System Landscape](Platform-System-Landscape) — services, data flows, dependencies
- [Order Flow](Order-Flow) — checkout & payment flow

### Onboarding

- [Hardware, Software & Development Tools](Hardware-Software-Development-Tools)

---

_Something missing or out of date? Documentation updates are tracked under an Epic — flag gaps to the ticket instead of leaving pages stale._

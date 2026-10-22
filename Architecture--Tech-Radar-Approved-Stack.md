# Tech Radar / Approved Stack

## Purpose

This page is the **single source of truth for the technologies Liongate uses and the versions they are pinned to**. It exists so that workstations, projects, and environments stay consistent: everyone builds on the same runtimes and tools, and version drift is caught against one authoritative reference rather than discovered in production.

It answers two questions the [Third-Party Integrations Directory](Overview--Third-Party-Integrations-Directory) deliberately does not: **what is approved to build with**, and **at which version**. The Integrations Directory records external *services in use*; this page records the *stack we standardize on*.

---

## Overview

A **Tech Radar** classifies each technology by how much confidence we place in it for new work:

| Status | Meaning |
| --- | --- |
| **Adopt** | Proven and standardized. Use it by default; no justification needed. |
| **Trial** | Approved direction, being rolled out. Use with care; not yet fully in production. |
| **Hold** | Do not invest in it for new work right now. Kept here so the decision is explicit, not forgotten. |

The stack is installed and pinned by the [`dev-workstation`](https://github.com/liongate-sarl/dev-workstation) provisioning system: the version numbers below are the source of truth, and the Ansible role variables reference them. When a version here changes, the provisioning roles change with it.

---

## Prerequisites

- Familiarity with the [Development Workflow](Development--Workflow) and [Branching Strategy](Development--Branching-Strategy).
- For proposing a change to the stack, read [Adding a new integration](Overview--Third-Party-Integrations-Directory#adding-a-new-integration) — the same ticket-then-Tech-Lead approval applies.

---

## Main Content

Versions are grounded in the real repositories where a technology is already in use (e.g. the website's `.nvmrc`, `package.json`, and the ERP's `setup.py`). Where a technology is approved but not yet in production, the version reads **Latest stable** and is pinned when it first enters use.

### Data & ERP

| Technology | Version | Role | Status |
| --- | --- | --- | --- |
| PostgreSQL | 16 | Primary relational database | **Adopt** |
| DbGate | 7.3.2 | Database administration UI | **Adopt** |
| pgAdmin | — | PostgreSQL administration UI | **Hold** — replaced by DbGate. No longer installed on new workstations; existing installs are left in place. |
| Odoo | 19.0 | ERP platform | **Adopt** |

### Frontend & Runtimes

| Technology | Version | Role | Status |
| --- | --- | --- | --- |
| Node.js | 22 (LTS, via `nvm`; `.nvmrc` = 22) | JavaScript runtime | **Adopt** |
| pnpm | 11 (pinned `11.18.0` via `packageManager` / Corepack) | Package manager | **Adopt** |
| Next.js | 16 (16.2.x) | React application framework | **Adopt** |
| React | 19 (19.2.x) | UI library | **Adopt** |
| Python | 3.12 (via `pyenv`) — Odoo floor is 3.10 | Backend, scripting, Odoo runtime | **Adopt** |
| Java (JDK) | 21 LTS (via SDKMAN) | JVM runtime | **Trial** (no active JVM service yet) |

### DevOps & Infrastructure

| Technology | Version | Role | Status |
| --- | --- | --- | --- |
| Docker & Docker Compose | Latest stable | Containerization; default deployment for prod & local | **Adopt** |
| Ansible | Latest stable | Workstation & server provisioning | **Adopt** |
| Terraform | Latest stable | Infrastructure as Code | **Adopt** |
| AWS CLI | v2 | Cloud CLI | **Trial** (cloud not yet provisioned) |
| kubectl | Latest stable | Kubernetes CLI | **Trial** |
| Helm | Latest stable | Kubernetes package manager | **Trial** |
| Kubernetes | — | Container orchestration | **Hold** — deferred under the minimal-spend constraint; Docker Compose is the default. Re-assess when scale requires it. |

### Workstation

| Technology | Version | Role | Status |
| --- | --- | --- | --- |
| Ubuntu | 24.04 LTS | Standard OS for workstations and servers | **Adopt** |
| VS Code | Latest stable | Standard IDE (settings/extensions standardized) | **Adopt** |
| Git | Latest stable | Version control | **Adopt** |
| SSH | — | Authentication & remote access | **Adopt** |

---

## Usage / Workflow

- **Default to Adopt.** For new work, pick from the Adopt rows without needing approval.
- **The version numbers are authoritative.** Provisioning roles, `Dockerfile`s, and CI pin to what is written here. If a repo and this page disagree, that is a bug — reconcile them (see Troubleshooting).
- **Changing the stack is a governed decision.** To add a technology, or move one between statuses, raise a ticket to the [standard format](ProjectManagement--Ticket-Standards) and get **Tech Lead** approval, exactly as for [adding an integration](Overview--Third-Party-Integrations-Directory#adding-a-new-integration).
- **Review cadence.** This page is dated and reviewed periodically so pinned versions do not silently fall behind upstream security releases.

---

## Troubleshooting

| Issue | Possible cause | Solution |
| --- | --- | --- |
| A repo builds on a version not listed here | Local drift, or the page is behind | Reconcile: either bump this page (with Tech Lead sign-off) or correct the repo to the pinned version |
| CI fails on a package-manager or runtime version | Pin here differs from the repo's `packageManager` / `.nvmrc` | Align the repo pin to this page, or update this page if the bump was intentional and approved |
| A tool marked **Trial**/**Hold** is proposed for production | Status not respected | Raise the status-change ticket and get Tech Lead approval before adopting |

---

## References

- [`dev-workstation`](https://github.com/liongate-sarl/dev-workstation) — provisioning system that installs and pins this stack
- [Third-Party Integrations Directory](Overview--Third-Party-Integrations-Directory) — external services in use
- [DevOps & Infrastructure](DevOps--Infrastructure) — how the stack is deployed
- [Branching Strategy](Development--Branching-Strategy) · [Development Workflow](Development--Workflow)

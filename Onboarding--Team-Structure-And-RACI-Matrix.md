# Team Structure & RACI Matrix

## Purpose

This page maps the team's structure, service owners, repository maintainers, and subject matter experts.

It helps new and existing team members quickly understand **who is responsible for what**, and **who to contact** for a given service, repository, or topic.

---

## Overview

Without a single source of truth for team structure, new joiners (and existing members) may not know who owns a service, who maintains a repository, or who to ask about a specific area. This leads to delays and unclear accountability.

This page provides an at-a-glance reference for:

- The team structure and reporting lines
- Ownership of services, repositories, and domains
- A RACI matrix for key services and processes
- How to contact the right person

> **Open point:** Names below are placeholders. Confirm the current people for each role, owner, and expert before relying on this page.

---

## Prerequisites

To get the most from this page, you should have:

- Access to the team's communication channels (see [Getting Started](Onboarding--Getting-Started))
- Access to the relevant repositories (see [Development Tools](Onboarding--Development-Tools))

---

## Main Content

### 1. Team Structure

The diagram below shows how the team is organized and the reporting lines.

```mermaid
flowchart TD
    EM["Engineering Manager"]
    TL["Tech Lead"]
    PM["Project Manager"]

    BE["Backend Engineers"]
    FE["Frontend Engineers"]
    DO["DevOps / SRE"]
    QA["QA / Testing"]

    EM --> TL
    EM --> PM
    TL --> BE
    TL --> FE
    TL --> DO
    TL --> QA
```

**Roles overview**

| Role                | Focus                                                        |
| ------------------- | ------------------------------------------------------------ |
| Engineering Manager | People management, hiring, and overall delivery              |
| Tech Lead           | Technical direction, architecture, and code quality          |
| Project Manager     | Planning, delivery coordination, and stakeholder updates     |
| Backend Engineers   | Server-side services and APIs                                |
| Frontend Engineers  | User interfaces and client applications                      |
| DevOps / SRE        | Infrastructure, deployments, and reliability                 |
| QA / Testing        | Test strategy, quality, and release verification             |

> **Open point:** Confirm the actual roles, reporting lines, and people.

---

### 2. Ownership Mapping

**Service owners** (who owns each service):

| Service        | Owner            |
| -------------- | ---------------- |
| _Service A_    | _To be assigned_ |
| _Service B_    | _To be assigned_ |
| _Service C_    | _To be assigned_ |

**Repository maintainers** (who maintains each repository):

| Repository     | Maintainer       |
| -------------- | ---------------- |
| _Repo A_       | _To be assigned_ |
| _Repo B_       | _To be assigned_ |
| _Repo C_       | _To be assigned_ |

**Subject matter experts** (who to ask about a topic/domain):

| Topic / Domain      | Expert           |
| ------------------- | ---------------- |
| Architecture        | _To be assigned_ |
| CI/CD & Deployments | _To be assigned_ |
| Database            | _To be assigned_ |
| Security            | _To be assigned_ |

> **Open points:** Confirm the current service owners, repository maintainers, and subject matter experts per domain.

---

### 3. RACI Matrix

The RACI matrix shows, for each key process, who is **R**esponsible, **A**ccountable, **C**onsulted, and **I**nformed.

**What each RACI role means:**

| Letter | Role        | Meaning                                                      |
| :----: | ----------- | ------------------------------------------------------------ |
| **R**  | Responsible | Does the work to complete the task.                          |
| **A**  | Accountable | Ultimately answerable; approves the work. One per task.      |
| **C**  | Consulted   | Provides input and expertise before/during the work.        |
| **I**  | Informed    | Kept up to date on progress and outcomes.                    |

**RACI for key processes:**

| Process / Service      | Engineering Manager | Tech Lead | Project Manager | Engineers | DevOps / SRE | QA  |
| ---------------------- | :-----------------: | :-------: | :-------------: | :-------: | :----------: | :-: |
| Feature development    |          I          |     A     |        C        |     R     |      C       |  C  |
| Code review            |          I          |     A     |        I        |     R     |      I       |  C  |
| Release / deployment   |          I          |     C     |        I        |     C     |      R/A     |  C  |
| Incident response      |          A          |     C     |        I        |     C     |      R       |  I  |
| Sprint planning        |          C          |     C     |        A        |     R     |      C       |  C  |
| Documentation          |          I          |     A     |        I        |     R     |      C       |  C  |

> **Open point:** Confirm the scope of the RACI matrix (which services/processes to include) and the assignments.

---

### 4. Contacts

**How to reach each owner / maintainer / expert:**

- Use the team's communication channels (see [Getting Started](Onboarding--Getting-Started)).
- For quick questions, message the relevant person or team on Signal.
- For work items, use Odoo.

**Related onboarding pages:**

- [Getting Started](Onboarding--Getting-Started) (communication channels)
- [First Week Onboarding Checklist](Onboarding--First-Week-Onboarding-Checklist)

> **Open point:** Confirm the preferred contact method for each owner/maintainer/expert.

---

## Usage / Workflow

1. Need to know who owns something? Check the **Ownership Mapping** tables.
2. Not sure who approves or does the work for a process? Check the **RACI Matrix**.
3. Need to reach someone? Use the **Contacts** section and the communication channels.
4. Found something out of date? Follow the maintenance note below to update it.

---

## Troubleshooting

| Issue                                   | Possible Solution                                                       |
| --------------------------------------- | ----------------------------------------------------------------------- |
| Not sure who owns a service             | Check the Ownership Mapping tables; if unclear, ask your onboarding buddy. |
| RACI roles unclear for a process        | Review the "What each RACI role means" table.                           |
| Contact details out of date             | Raise it with the page owner so it can be updated.                      |
| Role or reporting line looks wrong      | Confirm with the Engineering Manager and update the diagram.            |

---

## References

- [Getting Started](Onboarding--Getting-Started)
- [First Week Onboarding Checklist](Onboarding--First-Week-Onboarding-Checklist)
- [Hardware & Equipment](Onboarding--Hardware-And-Equipment)
- [Software & Accounts](Onboarding--Software-And-Accounts)
- [Development Tools](Onboarding--Development-Tools)

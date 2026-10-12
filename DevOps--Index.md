# Release, Infrastructure & DevOps

## Overview

This section documents how LIONGATE releases, deploys and operates its projects: the release path, the production host, the staging environment, deployment, and backups.

It describes what is true today. Where the intended design is not running yet, the page says so and names what is missing. Each page links to the detailed runbook for its topic.

> [!NOTE]
> Items marked **To confirm** still need the DevOps operator to confirm them, and are listed on each page.

---

## Scope

| Topic | Where it is documented |
| --- | --- |
| Release planning and lifecycle | [Release Management Tools](DevOps--Release-Management-Tools), [Project Management: Sprint Process](ProjectManagement--Sprint-Process#release) |
| Release procedure | [Release Process - Website Projects](DevOps--Release-Process-Website-Projects) |
| Environments and infrastructure | [DevOps & Infrastructure](DevOps--Infrastructure) |
| Deployment | [Deployment - Staging](DevOps--Deployment-Staging), [Deployment - Production](DevOps--Deployment-Production) |
| Backup and disaster recovery | [Backup & Restore Process](DevOps--Backup-And-Restore-Process) |
| CI/CD | [Release Management Tools](DevOps--Release-Management-Tools#cicd) and the [CI/CD runbook](https://github.com/liongate-sarl/liongate-infra/blob/main/docs/ci-cd.md) |
| Monitoring and alerting | [Observability, Logs & Metrics](Operations--Observability-Logs-And-Metrics) and the [monitoring runbook](https://github.com/liongate-sarl/liongate-infra/blob/main/docs/monitoring.md) |
| Operational practice (incidents, on-call, post-mortems) | The [Operations](Operations--index) section |

There is no separate page for CI/CD, monitoring or operational best practices. CI/CD is a short section on the tools page, monitoring and operational practice already have their own section (Operations), and the detail stays in the runbooks.

---

## Documentation Structure

### Release Management

- [Release Management Tools](DevOps--Release-Management-Tools): the tools in use and the release lifecycle
- [Release Process - Website Projects](DevOps--Release-Process-Website-Projects): how a website release goes from `develop` to production
- [Release Process - Marketplace Projects](DevOps--Release-Process-Marketplace-Projects): not in use today; kept as a checklist

### Infrastructure

- [DevOps & Infrastructure](DevOps--Infrastructure): the production host, the services on it, and staging

### Deployment

- [Deployment - Staging](DevOps--Deployment-Staging)
- [Deployment - Production](DevOps--Deployment-Production)

### Disaster Recovery

- [Backup & Restore Process](DevOps--Backup-And-Restore-Process)

---

## Audience

Software engineers, DevOps, QA, the Tech Lead and the PM. Product owners and system administrators read it for what is deployed where.

---

## Documentation Principles

Every deployment should be repeatable, traceable, automated where possible, documented, tested, reviewable and able to roll back. This table says how each is met today, and where it is not.

| Principle | How it is met | Gap |
| --- | --- | --- |
| **Repeatable** | One Ansible playbook deploys every application, whether it is run by hand or by a pipeline. | Applications deployed through Coolify do not use it. |
| **Traceable** | An Ansible deploy writes a `DEPLOYED` file with the image digest and a deploy-time metric. Releases are tagged in git. | Whether Coolify deploys leave an equivalent record is to confirm. |
| **Automated where possible** | Lint, tests and image scans are scripted (`make lint`, `make test-all`). | GitHub Actions is switched off on the private repositories, so nothing runs automatically on a push or a merge. |
| **Documented** | These pages and the runbooks they link to. | The runbooks have not caught up with Coolify yet. |
| **Tested** | `make test-all` runs integration tests against real PostgreSQL, Traefik, restic and the delivery gates. | They run on a laptop, not on the live host. No production restore has been run. |
| **Reviewable** | Changes reach `main` through a reviewed pull request. | The production approval step is a GitHub setting; whether it is configured is to confirm. |
| **Rollback capable** | Production only accepts an immutable tag, so a rollback is a deploy of the previous tag. | A rollback does not undo a database migration. |

---

## Related Documentation

- [Development Workflow](Development--Workflow): branches, commits and pull requests, and how a card moves with them
- [Branching Strategy](Development--Branching-Strategy)
- [Code Style & Formatting](Development--Code-Style-And-Formatting): the closest page to a coding standard; a broader one is a gap on the [Development Index](Development--Index)
- [Architecture Index](Architecture--Index) and [Tech Radar / Approved Stack](Architecture--Tech-Radar-Approved-Stack)
- [Operations](Operations--index): monitoring, incident playbooks, on-call and post-mortems
- [Project Management](ProjectManagement--Index): who approves and who deploys a release
- Security standards: no wiki page exists yet. See the [security policy](https://github.com/liongate-sarl/liongate-infra/blob/main/SECURITY.md) and the [infrastructure security runbook](https://github.com/liongate-sarl/liongate-infra/blob/main/docs/security.md).

---

## Ownership

The DevOps role maintains this section. The Tech Lead approves changes to it. A change to a release or deployment page is reviewed by whoever performs that task before it is merged. Roles are named, not people, so the section does not need an edit when someone joins or leaves; the roles are defined on [Roles & Responsibilities](ProjectManagement--Roles-And-Responsibilities).

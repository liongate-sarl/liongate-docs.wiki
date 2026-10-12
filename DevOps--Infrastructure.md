## Purpose

Describe the environments LIONGATE runs on and how they are provisioned and changed, so nobody plans around infrastructure that does not exist.

---

## Overview

Production is a single server at OVHcloud. It runs the applications and their database. Staging is a separate free-tier service on Render. There is no cloud account with load balancers, Kubernetes or a second region.

> [!NOTE]
> This wiki is public. It describes the shape of the platform and the rules, not addresses, access paths or the state of individual security controls. Those details are in the private infrastructure runbooks.

```mermaid
flowchart TB
    U[Visitors] --> T[Reverse proxy<br/>web ports only]
    subgraph P1[Production server]
        T --> W[Website]
        T --> O[Odoo]
        T --> A[Other apps]
        O --> DB[(PostgreSQL<br/>private network only)]
    end
    R[Render - staging<br/>website only] -.-> U
```

---

## Environments

| | Production | Staging |
| --- | --- | --- |
| Runs on | One OVHcloud virtual server | Render free tier |
| Managed by | Infrastructure code and the deployment tool | Render's own settings |
| Covers | Website, Odoo, internal apps | The website only. **Odoo has no staging** |
| Same as the other? | No. Production runs containers behind our own reverse proxy with our headers, TLS and limits; staging is a container behind Render's edge | |

The same image can run in both, but the environments differ, so a pass on staging says the image starts and serves, not that it behaves the same in production.

Public addresses are `liongate.cm` (the website; `www` redirects to it) and `erp.liongate.cm` (Odoo). Administration interfaces are not listed here and are restricted.

---

## How it is built and changed

- **Provisioning:** the server was ordered by hand at the provider. Terraform reads existing hosts and DNS; it does not create the server. Do not describe the estate as created by code.
- **Configuration:** Ansible configures and hardens the host and installs the container runtime, the database, the reverse proxy and the monitoring stack. Change the host through the repository and a reviewed pull request, not by editing it over SSH.
- **Applications:** deployed through the deployment tool; see [Deployment - Production](DevOps--Deployment-Production).
- **Secrets:** encrypted in the repository, with the keys held outside it. The rules are in [Secret Management Guidelines](Security--Secret-Management-Guidelines).
- **CI/CD:** switched off; see [Release Management Tools](DevOps--Release-Management-Tools#cicd).
- **Containers:** Docker Compose. Kubernetes is on hold.

---

## Availability

Production is a single host. The loss of that host is an outage, ended by rebuilding it from the repository and restoring from backup, not by traffic moving elsewhere. The platform is reconstructible, not highly available. Backups are covered in [Backup & Restore Process](DevOps--Backup-And-Restore-Process); the rebuild procedure is in the private disaster-recovery runbook.

---

## Troubleshooting

| Issue | Possible cause | Solution |
| --- | --- | --- |
| `terraform plan` wants to create or destroy the server | The server was ordered by hand and is not in Terraform's state | Do not apply; ask DevOps |
| A new application is not monitored | Applications deployed through the deployment tool are not discovered automatically | Add it to the application list in the infrastructure inventory |
| An administration interface is unreachable | Access is restricted | Ask DevOps |

---

## Open Points

- [ ] Update the infrastructure runbooks for the deployment tool: they still describe `make deploy-prod` as the application path.

---

## References

- [Deployment - Staging](DevOps--Deployment-Staging)
- [Deployment - Production](DevOps--Deployment-Production)
- [Backup & Restore Process](DevOps--Backup-And-Restore-Process)
- [Operations: Observability](Operations--Observability-Logs-And-Metrics)
- [Security](Security--Index)

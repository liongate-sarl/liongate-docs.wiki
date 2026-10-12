## Purpose

Describe the servers, services and environments LIONGATE runs on, how they are provisioned and changed, and where they are weak, so nobody plans around infrastructure that does not exist.

---

## Overview

Production is **one server**. It carries the applications, the database and the monitoring that watches them. Staging is a separate free-tier service on Render. There is no cloud account with load balancers, Kubernetes or a second region.

> [!NOTE]
> Detailed runbooks: [infrastructure docs](https://github.com/liongate-sarl/liongate-infra/tree/main/docs).

```mermaid
flowchart TB
    U[Visitors] --> T[Traefik<br/>80 / 443 only]
    subgraph P1[P1 - OVHcloud VPS-4, one host]
        T --> W[Website]
        T --> O[Odoo 19]
        T --> A[Other apps]
        T --> C[Coolify]
        O --> DB[(PostgreSQL 16<br/>private network only)]
        M[Prometheus, Grafana, Loki,<br/>Alertmanager, GlitchTip]
    end
    R[Render - staging<br/>website only] -.-> U
    B[B1 - backup server<br/>not bought yet] -.-> P1
```

---

## Environments

| | Production | Staging |
| --- | --- | --- |
| Runs on | P1, an OVHcloud VPS-4 (8 vCore, 24 GB, 200 GB) in Beauharnois | Render free tier |
| Managed by | Ansible; applications through Coolify | Render's own settings. Ansible has no access |
| Covers | Website, Odoo, graphic-request app, monitoring, error tracking | The website only. **Odoo has no staging** |
| Same as the other? | No. Production is Docker Compose behind Traefik with our headers, TLS and limits; staging is a container behind Render's edge | |

The same image can run in both, but the environments differ, so a pass on staging says the image starts and serves, not that it behaves the same behind Traefik. `odoo-staging.liongate.cm` exists in DNS and points at the production host; the website README tells developers to use it. **To confirm** with DevOps what it is, since the infra docs say Odoo has no staging.

---

## Services on the production host

| Service | Address | Notes |
| --- | --- | --- |
| Website | `liongate.cm` (`www` redirects to it) | Deployed through Coolify |
| Odoo 19 | `erp.liongate.cm` | Our own image |
| Graphic request app | `graphicrequest.liongate.cm` | Deployed through Coolify |
| Coolify | `deploy.liongate.cm` | Application deployment; returns 401 without a login |
| Portal | `portal.liongate.cm` | One page of links, with a health dot on each |
| Grafana, Prometheus, Alertmanager | `grafana.`, `prometheus.`, `alerts.liongate.cm` | Behind admin authentication |
| GlitchTip | `glitchtip.liongate.cm` | Error tracking |
| Traefik dashboard, DbGate | `edge.`, `dbgate.liongate.cm` | Dashboard behind admin authentication; DbGate has its own login |

PostgreSQL is never exposed to the internet. Only ports 80 and 443 are public. The private network is a WireGuard overlay on the one host, because OVHcloud sells no private network for VPS.

---

## How it is built and changed

- **Provisioning:** the VPS was ordered by hand in the OVHcloud panel. Terraform reads existing hosts and DNS; it does not create the server. Do not describe the estate as created by code.
- **Configuration:** Ansible (`make configure`) hardens the host and installs Docker, PostgreSQL, Traefik, WireGuard, the monitoring stack and Coolify. Change the host through the repository and a reviewed pull request, not by editing it over SSH.
- **Applications:** deployed through Coolify; the host's Ansible inventory lists them so they are monitored. See [Deployment - Production](DevOps--Deployment-Production).
- **Secrets:** encrypted with SOPS and age in the repository; the age keys are in Bitwarden. The loss of those keys is the single point of failure of a rebuild.
- **CI/CD:** switched off; see [Release Management Tools](DevOps--Release-Management-Tools#cicd).
- **Containers:** Docker Compose. Kubernetes is on hold.

---

## Known limits

| Limit | Consequence |
| --- | --- |
| One host carries everything | The loss of the host is an outage. There is no failover. Recovery is a rebuild plus a restore |
| Monitoring runs on that same host | When the host goes down, the metrics, logs and alerts go with it. Only an external uptime check covers this, and whether one exists is **to confirm** |
| UFW is the only network filter | OVHcloud sells no edge firewall for VPS |
| Wazuh (intrusion detection) is switched off | No file-integrity monitoring or log-based security alerting; switched off to free memory |
| No application backups run | See [Backup & Restore Process](DevOps--Backup-And-Restore-Process) |
| Staging is not a copy of production | See above |

---

## Troubleshooting

| Issue | Possible cause | Solution |
| --- | --- | --- |
| `terraform plan` wants to create or destroy the VPS | The VPS was ordered by hand and is not in Terraform's state | Do not apply; ask DevOps |
| Coolify reports the server unreachable | fail2ban banned Coolify after failed SSH attempts | Check fail2ban first; its subnet is whitelisted in the inventory |
| A new application is not monitored | Coolify applications are not discovered | Add it to `coolify_apps` in the inventory |
| No alert during an outage of the whole host | The alerting runs on that host | Rely on the external uptime check, or a person noticing |

---

## Open Points

- [ ] **To confirm with DevOps:** whether an external uptime check is running, and who receives its alerts.
- [ ] **To confirm:** what `odoo-staging.liongate.cm` is.
- [ ] Update the infrastructure runbooks for Coolify: they still describe `make deploy-prod` as the application path.

---

## References

- [Deployment - Staging](DevOps--Deployment-Staging)
- [Deployment - Production](DevOps--Deployment-Production)
- [Backup & Restore Process](DevOps--Backup-And-Restore-Process)
- [Operations: Observability](Operations--Observability-Logs-And-Metrics)
- [`infrastructure.md`](https://github.com/liongate-sarl/liongate-infra/blob/main/docs/infrastructure.md), [`monitoring.md`](https://github.com/liongate-sarl/liongate-infra/blob/main/docs/monitoring.md), [`scaling.md`](https://github.com/liongate-sarl/liongate-infra/blob/main/docs/scaling.md)

## Purpose

This page serves as the master entry index and governance hub for the **Operations, SRE & Observability** module. It defines our central site reliability framework, outlines operational boundaries, establishes reading sequences for onboarding developers, and assigns system architecture ownership to ensure the 24/7 uptime of LIONGATE's production systems.

---

## Overview

LIONGATE operates a highly integrated digital ecosystem where our public-facing, trilingual customer web portal (`www.liongate.cm`) directly interfaces with our centralized internal Odoo ERP environment. Maintaining continuous platform stability and performance across these boundaries is critical to prevent business workflow degradation.

This module acts as the definitive operational reference for how our engineering division monitors environment telemetry, responds to active production anomalies, coordinates on-call shifts, and conducts blameless system retrospectives.

---

## Prerequisites

- Successful completion of the [Local Development Setup](Onboarding--Local-Development-Setup) checklist.
- Active system access tokens and provisioned server ingress rights authorized by the DevOps Lead.
- Foundational familiarity with containerized runtime infrastructure and multi-tenant database architectures.

---

## Main Content

### 1. Document Directory & Recommended Reading Order

Onboarding engineers and operational team members must review the core sub-pages within this module in the following sequence to fully understand our site reliability guidelines:

1.  **[Operations Index](Operations--index) (This Page):** General architectural introduction, scope boundaries, and cross-platform ownership logs.
2.  **[Observability, Logs & Metrics](Operations--Observability-Logs-And-Metrics):** Technical configurations for system telemetry, logging vectors, and explicit Service Level Objectives (SLOs) tracking core metrics.
3.  **[Incident Playbooks & Runbooks](Operations--Incident-Playbooks-And-Runbooks):** Step-by-step diagnostic scripts and emergency recovery protocols designed to remediate production data pipeline lockups and server failures.
4.  **[On-Call Schedule & Escalations](Operations--On-Call-Schedule-And-Escalations):** Rotation shift parameters, notification channels, and multi-tier response SLAs matching our primary and secondary team tiers.
5.  **[Post-Mortem Incident Reviews](Operations--Post-Mortem-Incident-Reviews):** Standard workflows and blameless analysis templates utilized to analyze systemic vulnerabilities and log technical debt after an outage is resolved.

### 2. Module Scope Boundaries

| In-Scope Operational Targets                                                    | Out-of-Scope Activities                                                               |
| :------------------------------------------------------------------------------ | :------------------------------------------------------------------------------------ |
| • Production application performance monitoring and platform uptime thresholds. | • Provisioning individual local office workstations or hardware accessories.          |
| • Containerized logging configurations and database connection tracking.        | • Modifying source code formatting standards or application design layouts.           |
| • Emergency server remediation runbooks and automated alerting scripts.         | • Managing marketing campaign copy scheduling or creative content publishing.         |
| • Incident response communication escalation trees and post-mortem logs.        | • Managing user credentials or security keys outside the encrypted vault environment. |

---

## Usage / Workflow

When an engineer takes over an active weekly on-call shift rotation, they must treat this index as their operational home base.

The standard workflow dictates that if a telemetry alarm sounds or a critical server threshold drops beneath its specified safety buffer, the active responder must instantly consult the **Incident Playbooks & Runbooks** to begin structural diagnostics. Once the issue has been successfully resolved, the engineer triggers the post-mortem cycle detailed in this index directory to formally document the incident.

---

## Troubleshooting

- **Symptom: A Sub-Page Link inside the Directory Throws a 404 Error:** Ensure that the destination file has been correctly pushed to the master repository with matching PascalCase characters. Check that no trailing spaces exist within the double-hyphen (`--`) markdown anchors.
- **Symptom: Telemetry Data Disconnects Between the Frontend and the Index Metrics:** Verify that the Odoo web logging daemons are writing clean payloads to stdout without being filtered out by upstream process configurations.

---

## References

- [Product Overview](Overview--Product-Overview): High-level functional specifications of our connected corporate website and central Odoo ERP engine.
- [Third-Party Integrations Directory](Overview--Third-Party-Integrations-Directory): Critical diagnostic routing profiles and support portal targets for Cloudinary, GitHub, and DNS authorities.
- [Sprint Process](ProjectManagement--Sprint-Process): Outlines how preventative action items generated from operational incident reviews are scheduled into active development sprints.

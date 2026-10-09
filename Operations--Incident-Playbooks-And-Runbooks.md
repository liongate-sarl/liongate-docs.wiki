## Purpose

This document provides production-ready, step-by-step diagnostic and remediation runbooks for managing structural system crashes, data loop interruptions, or localized runtime drops across the LIONGATE platform matrix.

---

## Overview

When critical alerts trigger or customer service teams flag platform issues, engineers follow these structured scripts to isolate failures systematically. Triage prioritizes restoring baseline system functions immediately over long-term root-cause debugging, moving problematic modules to isolated fallbacks whenever necessary.

---

## Prerequisites

- Superuser credentials and vault keys managed inside standard secure environments.
- Local command-line tool chains configured with secure deployment access rights.
- Explicit training on containerized cluster tracking mechanics.

---

## Main Content

### 1. Incident Severity Classification Matrix

- **Severity 0 (P0 - Critical):** Complete system failure. `www.liongate.cm` throws structural gateway errors, or web contact forms fail to persist dynamic data inside the Odoo ERP environment, completely stopping business ingestion channels.
- **Severity 1 (P1 - Medium):** Localized operations degrade. Specific language views (e.g., German translations) drop due to rendering crashes, or back-office modules (`hr.attendance`, `hr.expense`) experience transaction timeout flags while public portals remain active.
- **Severity 2 (P2 - Low):** Small structural or visual defects. Static imagery fails to load from the CDN, or isolated blog elements render with layout bugs.

### 2. P0 Emergency Playbook: Lead Ingestion Pipeline Failure

When website contacts or quote requests do not generate live entries inside the internal Odoo CRM pipeline, follow this triage pathway:

```mermaid
flowchart TD
    A["Alert: Lead Ingestion Drop Triggered"] --> B{"Is www.liongate.cm reachable?"}
    B -- "No" --> C["Execute DNS / TLS Validation Playbook"]
    B -- "Yes" --> D{"Inspect Container Ingestion Logs"}
    D --> E{"Are database connection pools full?"}
    E -- "Yes" --> F["Execute PostgreSQL Connection Recycle Script"]
    E -- "No" --> G["Isolate Web Form JSON Middleware Token Match"]
    G --> H["Trigger Graceful Web Container Restart"]
```

---

## Usage / Workflow

### Standard Remediation Terminal Commands

During an active P0 incident regarding data synchronization lockups between frontend systems and backend Odoo relational databases, check application container lifecycles in this order:

```bash
# 1. Audit core container health states and tracking lifetimes
docker ps --filter "name=odoo" --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"

# 2. Extract the last 200 execution entries filtering for system errors
docker logs --tail 200 odoo-app-prod 2>&1 | grep -i "error"

# 3. Execute a graceful container thread reload if memory leaks are detected
docker compose -f docker-compose.prod.yml restart odoo-app
```

---

## Troubleshooting

- **Symptom: Docker Service Restarts Fail with Terminal Lockups:** Force system process isolation by killing un-recycled container runtimes using `kill -9` signals on top-level process mappings before executing fresh deployment scripts.
- **Symptom: SMTP Email Delivery Blocks After Lead Ingestion:** Verify that the primary domain authentication parameters match system keys. Network blocks are tracked inside central mail routing boards.

---

## References

- [Business Domain Glossary](Overview--Business-Domain-Glossary): Definition of structural terminology definitions (`Lead`, `Enquiry`, `Pole`).
- [Feature Specs & User Journeys](Overview--Feature-Specs-And-User-Journeys): Expected customer interaction pathways and user forms logic mapping.

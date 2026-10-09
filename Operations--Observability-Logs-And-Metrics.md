## Purpose

This page documents the central monitoring architecture, logging targets, and Service Level Objectives (SLOs) governing LIONGATE's production systems. It provides on-call engineers with the specific diagnostic vectors needed to assess platform health across infrastructure and business application layers.

---

## Overview

LIONGATE's operational observability framework isolates system behavior into user-facing web parameters and backend back-office transaction streams. Telemetry must track user interactions seamlessly through our trilingual interfaces down to our internal relational tables, ensuring that performance drops or database failures trigger programmatic system alerts before business workflows degrade.

---

## Prerequisites

- Authenticated SSH ingress access to core production clusters.
- Configured programmatic access to cloud metrics collectors and unified dashboard consoles.
- Security authorization clearance matching the DevOps Engineering profile.

---

## Main Content

### 1. Core Service Level Objectives (SLOs) & Indicators (SLIs)

Reliability is monitored using user-centric boundaries rather than isolated hardware statistics.

| System Boundary               | Service Level Indicator (SLI)                                                                   | Production SLO                | Criticality |
| :---------------------------- | :---------------------------------------------------------------------------------------------- | :---------------------------- | :---------- |
| **Inbound Lead Ingestion**    | Success rate of website contact form payloads matching into the Odoo `crm.lead` database table. | >= 99.9% success / 24-hr loop | **High**    |
| **Trilingual Route Delivery** | HTTP 200 response codes on localized web endpoints (`/fr`, `/en`, `/de`).                       | >= 99.5% availability / month | **High**    |
| **Asset Delivery CDN**        | Request latency of static portfolio visual components pulled from the Cloudinary CDN.           | p95 latency < 350ms           | **Medium**  |
| **HR Operations Engine**      | Query execution speeds inside internal ERP modules (`hr.attendance`, `hr.leave`).               | p90 latency < 500ms           | **Medium**  |
| **Financial Processing**      | Transaction persistence rates for billing generation workflows (`account.move`).                | 100% data integrity / audit   | **High**    |

### 2. Log Ingestion & Query Targets

Production application error outputs are written directly to stdout streams within containerized frameworks. Engineers debugging active anomalies must focus queries on these primary error tracking profiles:

- `LeadPayloadError`: Triggered when web client requests fail validation rules or drop during data synchronization loops to the ERP.
- `OdooModuleSyncFailure`: Indicates memory lockups, thread allocation limits, or table update stalls across internal billing, leave registry, or expense pipelines.
- `AssetCDNDeliveryTimeout`: Highlights network route issues or connection interruptions communicating with Cloudinary graphic buckets.

---

## Usage / Workflow

During standard operations, telemetry sweeps execute automatically on a continuous 5-minute scraping cycle. When an SLI drops beneath its specified safety buffer threshold, automated message vectors blast telemetry payloads to standard administrative chat sinks. On-call developers must query live container logs using centralized filtering criteria:

```bash
# Query recent application logs for payload ingestion validation failures
docker logs odoo-web-prod 2>&1 | grep -E "LeadPayloadError|SyncFailure"
```

---

## Troubleshooting

- **Symptom: High Frontend Latency on `/de` Routes:** Check that localized content properties and language dictionary arrays are fully compiled into memory inside the ERP editorial sync view.
- **Symptom: Missing Lead Alerts While Web Containers Report HTTP 200:** Verify database connection pool states. The website front-end caches the submission locally while the internal queue is blocked by open transactional locks.

---

## References

- [Product Overview](Overview--Product-Overview): Deep system definitions of our connected platforms.
- [Third-Party Integrations Directory](Overview--Third-Party-Integrations-Directory): API specs and escalation targets for Cloudinary, GitHub, and DNS authorities.

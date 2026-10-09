## Purpose

This page documents the rotation mechanics, shift handoff procedures, and multi-tier escalation channels for engineers supporting LIONGATE’s live production infrastructure.

---

## Overview

LIONGATE maintains an engineering safety grid to ensure system availability outside standard African operational shifts. On-call tracking is divided cleanly between core frontend web presentation layers and back-office infrastructure setups, providing clear execution paths to handle critical alerts without confusing engineering operational remits.

---

## Prerequisites

- Active registration inside LIONGATE’s central authorization registry.
- Provisioned enterprise communications credentials active on team messaging clients.
- Configured mobile alert channels for emergency notifications.

---

## Main Content

### 1. Shift Rotation Framework

The on-call rotation runs on a weekly cycle, tracking handoffs every Monday at 08:00 WAT (Africa/Douala time zone). Shifts run through two tiers:

- **Primary On-Call (Tier 1):** First-line responder for all production alerts. Responsible for initial confirmation within 10 minutes of alert injection, early technical diagnostics, and executing emergency runbook remedies.
- **Secondary On-Call (Tier 2):** High-level architectural engineering backup. Automatically paged if Tier 1 responders fail to acknowledge an incident within 15 minutes, or when complex cross-system service dependencies break down.

### 2. Escalation Pathways Grid

```
[Production System Alert]
│
▼
┌──────────────────────────────────────┐
│  Tier 1: Primary DevOps / Engineer   │ (10-Minute Response SLA)
└──────────────────┬───────────────────┘
│ Fail to resolve or acknowledge
▼
┌──────────────────────────────────────┐
│    Tier 2: Infrastructure Backup     │ (Escalated at 15 Minutes)
└──────────────────┬───────────────────┘
│ Requires structural business intervention
▼
┌──────────────────────────────────────┐
│  Strategic Technical Lead Oversight  │ (Final Escalation Threshold)
└──────────────────────────────────────┘
```

## Usage / Workflow

### Emergency Escalation Trigger Checklist

When responding to an active alert, Tier 1 engineers execute escalation triggers following these boundary rules:

1.  **Acknowledge Immediately:** Mark the notification alert string as active inside the engineering communication console within 10 minutes.
2.  **Evaluate Runbook Scope:** Execute standard terminal diagnostics for 15 minutes. If application logs show un-documented system blocks, escalate the incident directly to Tier 2.
3.  **Coordinate Team Comms:** For any incident impacting public trilingual operations for longer than 30 minutes, generate a corporate incident status room to keep internal administrative leads informed.

---

## Troubleshooting

- **Symptom: Alert Pings Fail due to Local Network Outages:** On-call engineers must ensure secondary data connections or cellular notification relays are verified active prior to taking over a shift tracking block.
- **Symptom: Secondary Engineer Fails to Respond During Escalation:** Bypass secondary pathways and page the core **Strategic Technical Lead** directly if production stability drops below critical thresholds for over 45 minutes.

---

## References

- [Ticket Standards](ProjectManagement--Ticket-Standards): Format rules for logging incident tracking tickets after emergency remediation.
- [Tools & Reporting](ProjectManagement--Tools-And-Reporting): Project boards and operational monitoring tool suites config paths.

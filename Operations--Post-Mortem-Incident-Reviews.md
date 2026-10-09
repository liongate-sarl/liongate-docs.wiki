## Purpose

This document outlines the standard workflows, evaluation metrics, and blameless analysis templates utilized to evaluate system failures after a production outage has been mitigated.

---

## Overview

LIONGATE runs on a culture of continuous blameless learning. The goal of an incident review is to dissect systemic operational blind spots, improve deployment validation pipelines, and prevent recurring failure modes rather than assigning individual human blame to engineering staff during complex cross-platform breakages.

---

## Prerequisites

- Completed technical mitigation logs and timestamp variables extracted from logging engines.
- Participation of all engineering, QA, and product stakeholders involved during the incident cycle.

---

## Main Content

### 1. Post-Mortem Timeline Mechanics

A formal incident evaluation cycle must be initiated for any Severity 0 (P0) production outage within 48 hours of service mitigation. The operational process steps follow this lifecycle:

- **Data Assembly:** The resolving engineer gathers all log outputs, deployment metrics, and terminal execution timestamps from the event window.
- **Blameless Review Meeting:** A cross-functional engineering review is conducted to walk through the event timeline, evaluate why defensive automation layers failed, and identify hidden single points of failure.
- **Actionable Remediation Logging:** Review findings must generate explicit technical debt tickets on the project board to prevent similar system failures.

### 2. Standard Post-Mortem Document Template

Every incident report file must use this standardized text mapping layout:

```markdown
# LIONGATE Incident Post-Mortem: [Incident Title / Code]

## Executive Summary

- **Date of Incident:** [YYYY-MM-DD]
- **Total Inbound Outage Duration:** [X Hours / Y Minutes]
- **Business Impact Summary:** [e.g., French and German lead form submissions dropped for 45 minutes, affecting approximately Z potential clients].

## Detailed Event Timeline (WAT Timezone)

- **14:05** - Automation framework fires database thread usage spikes.
- **14:12** - Website form begins returning 500 error blocks to foreign visitors.
- **14:15** - Tier 1 engineer acknowledges alert and reviews application log files.
- **14:22** - Identified deadlock inside Odoo `account.move` transaction blocks.
- **14:30** - Execution of connection recycle runbook script restores system processing.

## Core Root-Cause Analysis (The 5 Whys Method)

1. Why did the form fail? Database transaction locks dropped incoming connections.
2. Why did the deadlock occur? Multiple background cron tasks locked the billing table simultaneously.
   [Continue sequence to identify deep architectural root causes]

## Preventive Action Items & Engineering Tickets

- [ ] **Ticket PM-XXX:** Restructure cron execution intervals to isolate bulk resource loops.
- [ ] **Ticket QA-XXX:** Expand continuous testing constraints to evaluate parallel request processing limits.
```

---

## Usage / Workflow

The primary resolving engineer owns the lifecycle of the post-mortem document. Once authored, the file must be stored inside the local wiki directory using standard camel-case configurations (e.g., appending files under an archive node) and cross-linked directly inside the matching closed GitHub support issue. All action item tickets must be assigned active owners before the post-mortem is considered officially closed by management.

---

## Troubleshooting

- **Symptom: Team Members Hesitate to Disclose Configuration Errors:** Enforce blameless review protocols strictly. If discussions shift toward human fault rather than structural systemic defenses, pause the session and re-verify the purpose guidelines of this page.
- **Symptom: Preventative Action Items Stall on the Project Board:** Review backlog priorities with product management weekly to ensure safety debt items are assigned sprint cycles before new product modules are scheduled.

---

## References

- [Sprint Process](ProjectManagement--Sprint-Process): Guidelines explaining how engineering debt tickets are integrated into active development loops.
- [Testing Strategy](Development--Testing-Strategy): Operational validation routines used to build test sets that check preventative system fixes.

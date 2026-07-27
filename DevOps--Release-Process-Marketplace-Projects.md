# Release Process – Marketplace Projects

## Purpose

This document exists to capture the additional considerations needed when releasing marketplace or multi-tenant projects, beyond the standard release process. These projects carry extra risk — data migrations can affect many tenants at once, and external marketplaces impose their own validation requirements — so treating them identically to a standard release can lead to compliance failures, cross-tenant issues, or rejected submissions. This page outlines what's added on top of the standard flow and where to apply judgment when no specific guidance exists.

---

## Overview

Marketplace or multi-tenant projects follow the same core CI/CD steps as any other project — build, test, staging, deploy — but require additional care around two areas: **cross-tenant compatibility** (since a single release affects many customers sharing the same underlying system or codebase) and **external marketplace requirements** (if the product is distributed through an app store or vendor catalog). Where no marketplace-specific process is defined, teams should fall back to general DevOps best practices and adapt as needed.

```mermaid
flowchart LR
    A[Standard CI/CD Flow<br/>Build → Test → Staging] --> B{Multi-Tenant Data Impact?}
    B -->|Yes| C[Data Migration & Compatibility Checks]
    B -->|No| D[Standard Deployment]
    C --> D
    D --> E{Distributed via External Marketplace?}
    E -->|Yes| F[Vendor Validation:<br/>Security Scan, Certification, Metadata]
    E -->|No| G[Controlled Production Rollout]
    F --> G
    G --> H[Phased Rollout by Tenant / Region]
```

---

## Prerequisites

Before releasing a marketplace or multi-tenant project, you should have:

- **Understanding of the standard release process** (build, test, staging, production deployment) as a baseline.
- **Awareness of the tenant/data model** — how tenant data is isolated or shared, and what a migration touches.
- **Access to vendor/marketplace developer accounts**, if the project is distributed externally (app store, vendor catalog).
- **Familiarity with vendor certification requirements** — security scanning, metadata submission, or review processes specific to the marketplace.
- **Ability to configure phased or regional rollouts**, if the deployment tooling supports releasing to a subset of tenants or regions.

---

## Main Content

### 1. Standard Release Flow as the Baseline

Marketplace projects still go through the same fundamental stages as any release: automated builds and tests, staging verification, and controlled production rollout. Nothing about being a marketplace project removes the need for these baseline quality gates — it adds requirements on top of them.

### 2. Data Migrations and Cross-Tenant Compatibility

In multi-tenant systems, a single release can affect data structures shared across many customers. Before release:

- Assess whether the change requires a **data migration**, and whether that migration is safe to apply across all tenants simultaneously or needs to be staged.
- Run **compatibility checks** to confirm the new version doesn't break behavior for tenants still expecting the old data shape or API contract, especially if tenants can be on different versions.

### 3. Vendor-Specific Validation

If the project is distributed via an external marketplace (an app store or vendor catalog), additional steps are typically required before release:

- **Security scanning** — vendor-mandated scans of the package or application for vulnerabilities.
- **Certification** — formal review or approval process required by the marketplace operator.
- **Metadata submission** — listing details, versioning information, or compliance documentation submitted alongside the release artifact.

These steps are external to your own CI/CD pipeline and often have their own timelines, so they need to be planned for separately from internal release scheduling.

### 4. Phased Releases by Tenant or Region

To minimize the impact of any issues, consider rolling out changes gradually by tenant or region rather than to the entire customer base simultaneously. This mirrors the canary deployment concept but applied at the tenant/region level rather than the traffic-percentage level.

### 5. Filling Gaps with General Best Practices

No single source explicitly covers every marketplace-specific scenario. Where project-specific guidance doesn't exist, apply general DevOps best practices (automation, environment parity, monitoring, rollback readiness) and adapt them to the unique requirements of your marketplace — documenting any new patterns you establish for future reference.

### Marketplace Release Flow

```mermaid
flowchart TD
    A[Code Review & CI Build/Test] --> B[Staging Deployment & QA]
    B --> C{Data Migration Needed?}
    C -->|Yes| D[Run Cross-Tenant Compatibility Checks]
    C -->|No| E[Proceed to Release Prep]
    D --> E
    E --> F{External Marketplace Distribution?}
    F -->|Yes| G[Submit for Vendor Security Scan]
    G --> H[Vendor Certification / Review]
    H --> I[Submit Metadata & Listing Updates]
    I --> J[Vendor Approval]
    F -->|No| K[Internal Release Approval]
    J --> L[Phased Rollout by Tenant / Region]
    K --> L
    L --> M[Monitor per Tenant/Region]
    M -->|Issue Found| N[Pause Rollout, Roll Back Affected Tenants]
    M -->|Stable| O[Continue to Full Rollout]
```

---

## Usage / Workflow

In day-to-day work, teams should apply this process as follows:

1. **Start from the standard release pipeline** — build, test, and deploy to staging exactly as with any other project.
2. **Flag data migrations early** — during code review, identify whether a change touches shared or tenant-specific data structures, and plan the migration approach before merging.
3. **Run compatibility checks in staging** — validate the change against realistic multi-tenant scenarios, including tenants that may lag behind on version adoption if applicable.
4. **Plan vendor validation timelines separately** — if distributing through an external marketplace, submit for security scanning and certification with enough lead time, since these steps are outside your team's direct control.
5. **Prepare metadata and listing updates in parallel** — don't leave marketplace listing/metadata submission until the last moment; prepare it alongside the release artifact.
6. **Roll out in phases** — release to a small set of tenants or a single region first, and expand gradually rather than releasing to all tenants at once.
7. **Monitor per tenant/region** — watch for issues that may only affect a subset of tenants, not just aggregate system-wide metrics.
8. **Document new patterns** — if you encounter a marketplace-specific requirement not covered here, add it to this page or a linked reference so future releases benefit.

---

## Troubleshooting

| Issue                                                | Possible Cause                                                                  | Solution                                                                                                 |
| ---------------------------------------------------- | ------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| Data migration breaks functionality for some tenants | Tenants on different schema/API versions weren't accounted for                  | Design migrations to be backward-compatible; stage migrations independently of code deploys              |
| Vendor security scan fails                           | Package includes vulnerable dependencies or flagged code patterns               | Run vendor-equivalent security scans locally before submission; patch flagged issues                     |
| Marketplace certification rejected                   | Metadata incomplete or listing doesn't meet vendor guidelines                   | Review vendor's certification checklist in full before submission; resubmit with corrections             |
| Release delayed waiting on vendor approval           | Vendor review timelines not factored into release schedule                      | Build vendor review lead time into the release plan; submit early relative to target date                |
| Issue affects only some tenants after rollout        | Phased rollout correctly limited exposure, or tenant-specific config difference | Use phased rollout data to isolate the affected tenant/region; investigate tenant-specific configuration |
| Cross-tenant data inconsistency after release        | Migration applied inconsistently across tenants                                 | Verify migration ran successfully for all tenants; reconcile any tenants that failed silently            |

---

## References

- Standard Release Process (CI/CD, Staging, Production Deployment)
- Data Migration & Cross-Tenant Compatibility Guidelines
- Vendor/Marketplace Certification Requirements
- Phased Rollout by Tenant/Region Runbook
- General DevOps Best Practices Reference

# Deployment – Staging

## Purpose

This document exists to define how and why code is deployed to a staging environment before it reaches production. Staging is the last line of defense for catching bugs, performance problems, and configuration issues before real users are affected. This page standardizes how staging is deployed to, isolated, and maintained so that it reliably reflects what will happen in production.

---

## Overview

The staging environment is a close replica of production used for final validation. It is deployed to automatically via the CI/CD pipeline whenever new code is merged (e.g., into the `develop` branch), and it is isolated from production — with its own databases and credentials — so that testing activity can never affect real users or data. On staging, teams run full integration tests, performance tests, and manual QA/user acceptance testing before code is promoted further.

```mermaid
flowchart LR
    A[Code Merged to develop] --> B[CI/CD Pipeline Triggered]
    B --> C[Automated Deploy to Staging]
    C --> D[Integration & Regression Tests]
    D --> E[Performance Tests]
    E --> F[Manual QA / UAT]
    F --> G{Issues Found?}
    G -->|Yes| H[Fix, Merge, Redeploy to Staging]
    G -->|No| I[Ready for Production Promotion]
    H --> C
```

---

## Prerequisites

Before working with the staging environment, you should have:

- **Access to the staging environment**, restricted to development and QA teams as appropriate.
- **Understanding of the CI/CD trigger** that deploys to staging (e.g., merges to `develop`).
- **Familiarity with staging's isolation boundaries** — separate databases, credentials, and services from production.
- **Access to test data** — knowledge of how staging data is refreshed or anonymized from production.
- **Ability to run integration, performance, and regression test suites** against staging.
- **QA/UAT process knowledge**, if you're involved in manual acceptance testing.

---

## Main Content

### 1. Environment Parity

Staging configurations and infrastructure should match production as closely as possible — same service versions, similar scale, equivalent configuration. This is what makes staging results predictive of production behavior; without parity, staging gives false confidence.

### 2. Automated Deployment

Every merge into the designated branch (commonly `develop`) automatically triggers a deployment to staging through the CI/CD pipeline. This keeps staging continuously up to date with the latest integrated code, rather than relying on manual, infrequent deployments.

### 3. Isolation from Production

Staging must be fully isolated from production: separate databases, separate credentials, and separate external service connections where applicable. This prevents test activity — including destructive tests — from ever touching real user data or production systems.

### 4. Automated Testing

On each staging deployment, the pipeline runs:

- **Unit tests** — validate individual components.
- **Integration tests** — validate that services and components work together.
- **Regression tests** — confirm existing functionality hasn't broken.
- **Performance tests** — check load times, throughput, and resource usage under realistic conditions.

### 5. Manual QA and User Acceptance Testing

Beyond automated tests, QA testers perform manual acceptance testing on staging to validate that new features meet business and user requirements — the kind of validation that's difficult to fully automate.

### 6. Access Control

Access to staging should be restricted to development and QA teams only, reducing the risk of accidental changes or exposure of pre-release features.

### 7. Realistic Data

Staging should use a recent copy or anonymized snapshot of production data. This makes testing far more representative of real-world conditions than synthetic or stale test data, while protecting sensitive information through anonymization.

### 8. Regular Refresh

Staging environments should be periodically re-created or refreshed to avoid configuration drift — the gradual accumulation of manual changes or leftover state that causes staging to diverge from a true production replica over time.

### Staging Validation Loop

```mermaid
flowchart TD
    A[New Code Deployed to Staging] --> B[Run Automated Test Suites]
    B --> C{Tests Pass?}
    C -->|No| D[Report Failure, Block Promotion]
    D --> E[Developer Fixes Issue]
    E --> A
    C -->|Yes| F[QA Manual / UAT Testing]
    F --> G{QA Approved?}
    G -->|No| E
    G -->|Yes| H[Promote to Production Deployment]
```

---

## Usage / Workflow

In day-to-day work, developers and QA should apply this process as follows:

1. **Merge to the staging trigger branch** — merge completed, reviewed code into `develop` (or the project's equivalent) to trigger an automated staging deployment.
2. **Wait for automated tests to complete** — confirm integration, regression, and performance tests pass before requesting QA review.
3. **Notify QA when ready** — flag the deployed change for manual acceptance testing once automated checks are green.
4. **Test against realistic data** — validate behavior using the current staging data snapshot, keeping in mind it reflects (anonymized) production conditions.
5. **Report and fix issues found in staging** — any bugs found should be fixed in a feature branch, merged, and automatically redeployed to staging for re-testing.
6. **Confirm QA sign-off before promotion** — do not promote code to production until QA has explicitly approved it on staging.
7. **Flag configuration drift** — if staging behavior seems inconsistent with production without a clear code reason, raise it for a staging refresh.

---

## Troubleshooting

| Issue                                              | Possible Cause                                                     | Solution                                                                                                                    |
| -------------------------------------------------- | ------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------- |
| Staging deployment doesn't trigger after merge     | CI/CD trigger misconfigured or branch protection blocking pipeline | Verify pipeline trigger rules and branch settings for the staging branch                                                    |
| Tests pass in staging but fail in production later | Environment parity gap (config, scale, or version mismatch)        | Audit staging vs. production configuration; update IaC definitions to align them                                            |
| Staging behaves inconsistently over time           | Configuration drift from manual changes or accumulated state       | Refresh/re-create the staging environment on a regular schedule                                                             |
| QA can't reproduce a reported bug                  | Staging data differs from what QA expects, or data is stale        | Refresh staging data snapshot; confirm anonymization didn't remove needed test cases                                        |
| Performance tests show misleading results          | Staging infrastructure sized differently than production           | Align staging compute/scale as closely as feasible with production, or account for the difference when interpreting results |
| Unauthorized users have access to staging          | Access control not enforced or reviewed                            | Audit staging access list; restrict to development and QA teams only                                                        |
| Sensitive production data exposed in staging       | Data copied without proper anonymization                           | Enforce anonymization/masking as a required step before data reaches staging                                                |

---

## References

- CI/CD Pipeline Configuration (project-specific)
- Staging Environment Setup & Isolation Guide
- Data Anonymization / Refresh Procedure
- QA / User Acceptance Testing Checklist
- Environment Parity Checklist
- Production Promotion Criteria

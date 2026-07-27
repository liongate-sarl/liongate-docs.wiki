# Website Release Process

## Purpose

This document exists to give everyone on the team - developers, QA, and operations - a single, shared reference for how code moves from a developer's machine into production on website projects. Without a documented process, releases become inconsistent: some changes skip testing, staging environments drift from production, and rollbacks become guesswork under pressure. This page standardizes the release flow so that every deployment is reliable, repeatable, fast to execute, and easy to reverse if something goes wrong.

---

## Overview

Website releases follow an automated CI/CD pipeline built around three principles: **automation** (pipelines run builds and tests without manual intervention), **environment parity** (staging mirrors production so issues are caught before they reach users), and **safe deployment** (zero-downtime strategies and rollback plans minimize risk).

At a high level, code moves through code review, automated build and test, staging deployment and QA validation, and finally a controlled production rollout with monitoring in place to catch and reverse problems quickly.

```mermaid
flowchart LR
    A[Code Review] --> B[CI Build & Test]
    B --> C[Staging Deployment]
    C --> D[QA Testing]
    D --> E[Production Deployment]
    E --> F[Monitoring & Rollback if Needed]

    style A fill:#e1f0ff,stroke:#3b82f6
    style B fill:#e1f0ff,stroke:#3b82f6
    style C fill:#fff3cd,stroke:#f59e0b
    style D fill:#fff3cd,stroke:#f59e0b
    style E fill:#d1fae5,stroke:#10b981
    style F fill:#fee2e2,stroke:#ef4444
```

---

## Prerequisites

Before following this release process, you should have:

- **Repository access** with permission to open pull requests and, for approvers, permission to merge to the main/release branch.
- **CI/CD pipeline access** (e.g., GitHub Actions, GitLab CI, Jenkins) - familiarity with reading pipeline logs and re-running failed jobs.
- **Staging environment credentials** to view deployed builds and run manual QA checks where needed.
- **Basic understanding of the deployment strategy in use** (blue-green or canary) for this project.
- **CDN / cache management access**, if your role involves invalidating caches for static assets.
- Familiarity with the project's **rollback procedure** and who to contact (on-call engineer, release manager) if a rollback is needed.

---

## Main Content

### 1. Code Review

Developers commit their changes to a feature branch and open a pull request (PR). At least one reviewer evaluates the code for correctness, style, and maintainability before it can proceed. Opening the PR automatically triggers the CI/CD pipeline.

### 2. CI Build & Test

The CI/CD pipeline runs automatically on every PR and includes:

- **Linting** - enforces code style and catches simple errors early.
- **Build** - compiles/bundles the application to confirm it builds successfully.
- **Automated tests** - unit and integration tests validate functionality.

If any step fails, the pipeline blocks merging until the issue is fixed.

### 3. Staging Deployment

Once tests pass and the PR is merged, the build is deployed automatically to a **staging environment**. Environment parity is critical here - staging should mirror production in configuration (infrastructure, environment variables, dependencies, data shape) so that bugs surface before release rather than after.

### 4. QA Testing

In staging, the team performs:

- **Integration testing** - verifying that services and components work together correctly.
- **Performance testing** - checking load times, responsiveness, and resource usage.
- **User acceptance testing (UAT)** - confirming the feature meets business/user requirements.

Only after QA approval does the release move toward production.

### 5. Production Deployment

Approved releases are promoted to production via automated deployment. To avoid downtime, teams typically use:

- **Blue-green deployment** - a new ("green") environment is deployed alongside the current ("blue") one; traffic is switched over only once the green environment is verified healthy.
- **Canary deployment** - the new version is rolled out to a small subset of users/traffic first, then gradually expanded as confidence builds.

Every release is **tagged** (e.g., via Git tags or version numbers) so it can be uniquely identified and referenced later. A **rollback plan** must be defined and ready before deployment begins.

### 6. Static Assets & CDN

For static web assets (JS, CSS, images), releases include a **CDN cache invalidation** step so users receive the latest versions rather than stale cached files.

### 7. Monitoring and Rollback

After deployment, the release is monitored (error rates, latency, logs, alerts) to catch issues early. If a problem is detected, the team executes the predefined rollback plan to restore the previous stable version with minimal disruption.

### Deployment Strategy Detail

```mermaid
flowchart TD
    A[New Version Ready] --> B{Deployment Strategy}
    B -->|Blue-Green| C[Deploy Green Environment]
    C --> D[Run Health Checks on Green]
    D -->|Healthy| E[Switch Traffic: Blue → Green]
    D -->|Unhealthy| F[Abort, Keep Blue Live]
    E --> G[Monitor Green in Production]
    G -->|Issue Found| H[Switch Traffic Back to Blue]
    G -->|Stable| I[Decommission Old Blue]

    B -->|Canary| J[Deploy to Small % of Traffic]
    J --> K[Monitor Canary Metrics]
    K -->|Healthy| L[Gradually Increase Traffic %]
    K -->|Issue Found| M[Roll Back Canary]
    L --> N[100% Traffic on New Version]
```

---

## Usage / Workflow

In day-to-day work, developers should follow this sequence:

1. **Branch and code** - create a feature branch, implement changes, commit locally.
2. **Open a PR** - push the branch and open a pull request against the main/release branch. This automatically triggers linting, build, and test jobs.
3. **Address CI feedback** - if the pipeline fails, fix the issue and push again; do not attempt to bypass failing checks.
4. **Get review approval** - request review from a teammate; incorporate feedback as needed.
5. **Merge and verify staging** - once merged, confirm the change appears correctly in staging and coordinate with QA for integration, performance, and UAT sign-off.
6. **Request release promotion** - after QA approval, follow the team's process to promote the build to production (this may be automatic on merge to a release branch, or may require a manual approval step, depending on the project).
7. **Tag the release** - ensure the deployed version is tagged for traceability.
8. **Watch monitoring dashboards** - after deployment, keep an eye on error rates and performance metrics for a defined window (e.g., 30–60 minutes) to catch regressions early.
9. **Invalidate CDN cache** - if static assets changed, confirm the cache invalidation step ran as part of the pipeline.
10. **Roll back if necessary** - if monitoring reveals a critical issue, trigger the rollback plan immediately rather than attempting a hot fix under pressure.

---

## Troubleshooting

| Issue                                            | Possible Cause                                             | Solution                                                                                     |
| ------------------------------------------------ | ---------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| CI build fails on lint step                      | Code style violations                                      | Run the linter locally before pushing; fix reported issues                                   |
| Tests pass locally but fail in CI                | Environment differences (Node/package versions, env vars)  | Align local dev environment with CI configuration; check pipeline logs for exact error       |
| Staging behaves differently than local dev       | Staging config drift from production/local                 | Verify environment parity - check environment variables, feature flags, and service versions |
| QA finds bugs late in staging                    | Insufficient test coverage earlier in pipeline             | Add missing unit/integration tests; consider adding checks earlier in CI                     |
| Production deployment causes errors post-release | Untested edge case, bad config, or dependency issue        | Trigger rollback plan immediately; investigate root cause in staging before re-attempting    |
| Blue-green switch causes downtime                | Health checks on green environment insufficient or skipped | Strengthen health check criteria before allowing traffic switch                              |
| Canary shows errors for small % of users         | New version has an undetected bug                          | Halt traffic increase, roll back canary, investigate before retrying                         |
| Users see stale content after deploy             | CDN cache not invalidated                                  | Confirm cache invalidation step ran; manually invalidate if needed                           |
| Rollback doesn't fully resolve the issue         | Database/schema changes not reverted alongside code        | Ensure rollback plans account for data migrations, not just code version                     |

---

## References

- CI/CD Pipeline Configuration (link to project-specific pipeline docs)
- Staging Environment Setup Guide
- Blue-Green Deployment Strategy (internal guide)
- Canary Deployment Strategy (internal guide)
- CDN Cache Invalidation Procedure
- Rollback Runbook
- QA / User Acceptance Testing Checklist

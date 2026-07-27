# Deployment – Production

## Purpose

This document exists to define how code is safely and reliably deployed to production. Production deployments carry the highest risk of any step in the release process, since mistakes directly impact users. This page standardizes the deployment strategies, steps, and safety mechanisms — such as blue-green and canary rollouts, health checks, and automated rollback — so that releases can be shipped confidently and reversed quickly if something goes wrong.

---

## Overview

Production deployment should be fully automated and carefully managed through CI/CD pipelines that deploy only fully tested, versioned artifacts. For mission-critical releases, teams use **blue-green** or **canary** deployment strategies to minimize user impact and provide immediate rollback paths. Automated rollback triggers, based on error rate or performance thresholds, add a further layer of safety on top of manual oversight.

```mermaid
flowchart LR
    A[Versioned Release Artifact] --> B[Update Infrastructure<br/>IaC / Migrations]
    B --> C[Deploy via Orchestration<br/>Kubernetes / Load Balancer]
    C --> D[Smoke Tests & Health Checks]
    D --> E[Monitor Logs & Performance]
    E --> F{Critical Errors?}
    F -->|Yes| G[Immediate Rollback]
    F -->|No| H[Release Confirmed Stable]
    G --> I[Communicate Status to Stakeholders]
    H --> I
```

---

## Prerequisites

Before performing or approving a production deployment, you should have:

- **Permission to trigger or approve production releases** in the CI/CD system.
- **Access to the production orchestration platform** (e.g., Kubernetes cluster, load balancer configuration).
- **Familiarity with the deployment strategy in use** for this project — blue-green or canary — and how to operate it.
- **Access to monitoring and logging tools** to observe the deployment in real time.
- **Knowledge of the rollback procedure** and authority (or a clear escalation path) to trigger it.
- **Understanding of any required infrastructure or database migration steps** tied to the release.

---

## Main Content

### 1. Build a Versioned Release Artifact

Code is built and tested in CI, producing a versioned, immutable release artifact. Only artifacts that have passed the full test suite are eligible for production deployment — nothing is built directly against production.

### 2. Update Infrastructure

Any required infrastructure changes — database migrations, configuration updates, new resources — are applied using infrastructure-as-code (IaC) scripts ahead of or alongside the deployment, ensuring these changes are tracked and repeatable rather than manual.

### 3. Deploy via Orchestration

The artifact is deployed to production using an orchestration platform such as Kubernetes, combined with load balancer routing to control traffic. This is where the chosen deployment strategy — blue-green or canary — is executed.

#### Blue-Green Deployment

Two identical environments, **blue** (current) and **green** (new), run in parallel. The new version is deployed to green and verified while blue continues serving all production traffic. Once green passes verification, traffic is switched over. If problems appear, traffic can be switched back to blue almost instantly.

#### Canary Deployment

The new version is released to a small subset of users first (e.g., 2%), then gradually ramped up (e.g., 25%, 75%, 100%) as confidence grows. This limits the blast radius of any issue to a small fraction of users before full rollout.

```mermaid
flowchart TD
    A[New Version Ready] --> B{Strategy}
    B -->|Blue-Green| C[Deploy to Green Environment]
    C --> D[Verify Green]
    D -->|Pass| E[Switch All Traffic to Green]
    D -->|Fail| F[Abort, Blue Stays Live]
    E --> G[Monitor Green in Production]
    G -->|Issue| H[Switch Traffic Back to Blue]
    G -->|Stable| I[Green Becomes New Blue]

    B -->|Canary| J[Release to Small % of Traffic]
    J --> K[Monitor Canary Metrics]
    K -->|Healthy| L[Increase Traffic % Gradually]
    K -->|Issue| M[Roll Back Canary Traffic]
    L --> N[100% Traffic on New Version]
```

### 4. Smoke Tests and Health Checks

Immediately after deployment, automated smoke tests and health checks confirm the new version is functioning correctly before it receives full traffic or before it is declared stable.

### 5. Monitoring

Logs and performance metrics are monitored closely after deployment. This is the primary signal for whether a release is healthy or needs to be rolled back.

### 6. Automated Rollback Triggers

Rollback should not depend solely on a human noticing a problem. Automated triggers — based on error rate thresholds, latency spikes, or failed health checks — can initiate a rollback immediately, reducing the time users are exposed to a bad release.

### 7. Communication

Deployment status — start, success, rollback, or issues — should be communicated to stakeholders so that support teams, product owners, and other engineers are aware of the current state of production.

---

## Usage / Workflow

In day-to-day work, engineers should follow this sequence for a production deployment:

1. **Confirm the artifact is tested and versioned** — verify CI has passed and the release artifact is tagged correctly.
2. **Apply infrastructure changes first, if needed** — run IaC updates or database migrations ahead of the application deployment.
3. **Choose and execute the deployment strategy** — trigger a blue-green switch or begin a canary rollout, depending on the project's configured strategy.
4. **Watch smoke tests and health checks** — do not proceed to full traffic until these pass.
5. **Monitor actively during rollout** — watch dashboards for error rates, latency, and logs throughout the deployment, not just at the end.
6. **Escalate or roll back at the first sign of trouble** — don't wait to see if an issue "resolves itself"; use automated rollback triggers where configured, or trigger a manual rollback immediately.
7. **Confirm stability before declaring the release complete** — hold at each traffic increment (for canary) or in the monitoring window (for blue-green) before marking the release as stable.
8. **Communicate the outcome** — notify the team and stakeholders whether the deployment succeeded, was rolled back, or is still being monitored.

---

## Troubleshooting

| Issue                                                        | Possible Cause                                                  | Solution                                                                                |
| ------------------------------------------------------------ | --------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| Deployment stuck mid-rollout                                 | Orchestration platform resource limits or failed pod scheduling | Check cluster resource availability and orchestration logs; scale resources if needed   |
| Smoke tests fail immediately after deploy                    | Missing configuration or environment variable in production     | Verify production config matches what was validated in staging                          |
| Canary shows elevated errors at low traffic %                | Bug specific to certain user segments or edge cases             | Halt traffic increase, roll back canary, investigate before retrying                    |
| Blue-green switch causes brief downtime                      | Health checks on green environment insufficient before switch   | Strengthen health check criteria and readiness probes before allowing the switch        |
| Automated rollback triggers too frequently (false positives) | Overly sensitive error/performance thresholds                   | Review and tune rollback trigger thresholds based on historical baselines               |
| Database migration fails during deployment                   | Migration not backward-compatible with running old version      | Use backward-compatible migration patterns (expand/contract) for zero-downtime releases |
| Rollback doesn't fully resolve the issue                     | Rollback covered code but not data/schema changes               | Ensure rollback plans account for migrations, not just application version              |

---

## References

- CI/CD Pipeline Configuration (project-specific)
- Blue-Green Deployment Runbook
- Canary Deployment Runbook
- Rollback Procedure & Automated Triggers
- Infrastructure-as-Code Migration Guide
- Monitoring & Alerting Dashboard Links
- Incident Communication Template

# DevOps & Infrastructure

## Purpose

This document exists to explain the systems, tools, and practices that make up our DevOps infrastructure, and why they matter. Without a shared reference, teams risk provisioning resources inconsistently, letting environments drift apart, or shipping changes without adequate monitoring — all of which lead to outages and hard-to-diagnose bugs. This page gives engineers a common understanding of the infrastructure foundation so that deployments stay reproducible, environments stay consistent, and issues are caught early.

---

## Overview

DevOps infrastructure is the combination of systems, tools, and practices that enable continuous delivery and reliable operations. It rests on a few core pillars: **version control** for code and configuration, **CI/CD pipelines** for automated build/test/deploy, **infrastructure-as-code (IaC)** for consistent resource provisioning, **cloud platforms** for scalable compute, **containerization** for consistent deployments, and **monitoring** for visibility into system health.

```mermaid
flowchart LR
    A[Version Control<br/>Git] --> B[CI/CD Pipelines]
    B --> C[Infrastructure as Code<br/>Terraform / CloudFormation]
    C --> D[Cloud Platforms<br/>AWS / Azure / GCP]
    D --> E[Containerization<br/>Docker / Kubernetes]
    E --> F[Monitoring & Observability<br/>Prometheus / Grafana / ELK]

    style A fill:#e1f0ff,stroke:#3b82f6
    style B fill:#e1f0ff,stroke:#3b82f6
    style C fill:#fff3cd,stroke:#f59e0b
    style D fill:#fff3cd,stroke:#f59e0b
    style E fill:#d1fae5,stroke:#10b981
    style F fill:#fee2e2,stroke:#ef4444
```

These components work together as a stack: code and config are versioned, pipelines automate build and test, IaC provisions the environments those pipelines deploy to, cloud platforms supply the underlying resources, containers standardize how workloads run, and monitoring closes the loop by reporting back on system health.

---

## Prerequisites

Before working with this infrastructure, you should have:

- **Git proficiency** — branching, committing, and reviewing changes to code and IaC configuration files.
- **CI/CD pipeline access** — permission to view pipeline runs and logs (e.g., GitHub Actions, GitLab CI, Jenkins).
- **Cloud platform access** — appropriate IAM role/permissions on the relevant provider (AWS, Azure, or GCP) for your responsibilities.
- **Basic IaC knowledge** — familiarity with Terraform or CloudFormation syntax and the plan/apply workflow.
- **Container fundamentals** — understanding of Docker images and, where applicable, Kubernetes concepts (pods, deployments, services).
- **Monitoring dashboard access** — credentials for Prometheus/Grafana or the ELK stack to view metrics, logs, and alerts.
- **Awareness of security policies** — familiarity with the project's secrets management and static analysis requirements.

---

## Main Content

### 1. Version Control

Git is the source of truth for both application code and infrastructure configuration. Storing IaC definitions in version control alongside application code means every infrastructure change is reviewable, auditable, and revertible in the same way as code changes.

### 2. CI/CD Pipelines

Automated pipelines build, test, and deploy code changes continuously. This ensures that every commit is validated automatically and can be released safely, without relying on manual steps that are slow and error-prone.

### 3. Infrastructure as Code (IaC)

Tools like **Terraform** or **CloudFormation** define infrastructure declaratively in code. This is central to the practice of **immutable, code-defined infrastructure**: environments are provisioned and updated by applying code changes, not by logging into servers and making manual edits. This avoids configuration drift and makes environments fully reproducible.

### 4. Cloud Platforms

**AWS**, **Azure**, and **GCP** provide scalable, on-demand infrastructure — compute, storage, networking, and managed services — that IaC tools provision and manage. Cloud platforms allow infrastructure to scale up or down based on demand rather than being fixed to physical hardware.

### 5. Containerization

**Docker** packages applications and their dependencies into consistent, portable units. **Kubernetes** orchestrates those containers across clusters, handling scheduling, scaling, and self-healing. Together they ensure that an application runs the same way in development, staging, and production.

### 6. Monitoring & Observability

**Prometheus**, **Grafana**, and the **ELK stack** (Elasticsearch, Logstash, Kibana) provide metrics collection, visualization, and centralized logging. Automated monitoring and alerting are essential for detecting issues early and enabling a fast response before they impact users.

### 7. Environment Standardization

Development, testing, and production environments should be kept as similar as possible in configuration and scale. This reduces the "it worked in dev but broke in prod" class of bugs by ensuring code behaves consistently as it moves through environments.

### 8. Security as Code

Security checks — static analysis, secrets scanning, dependency vulnerability scanning — are integrated directly into CI/CD pipelines rather than performed as a separate, manual step. **Policy-as-code** tools (e.g., Open Policy Agent, Sentinel) enforce compliance rules automatically as part of the deployment process.

### How the Practices Reinforce Each Other

```mermaid
flowchart TD
    A[Code & IaC Committed to Git] --> B[CI/CD Pipeline Triggered]
    B --> C[Security as Code:<br/>Static Analysis & Secrets Scanning]
    C -->|Pass| D[Automated Build & Test]
    C -->|Fail| Z[Block Pipeline, Notify Developer]
    D --> E[IaC Apply:<br/>Provision/Update Infrastructure]
    E --> F[Deploy Containers<br/>Docker / Kubernetes]
    F --> G[Environment Standardization Check]
    G --> H[Monitoring & Alerting<br/>Prometheus / Grafana / ELK]
    H -->|Issue Detected| I[Alert On-Call / Trigger Rollback]
    H -->|Healthy| J[Stable Release]
```

---

## Usage / Workflow

In day-to-day work, engineers should apply these practices as follows:

1. **Make infrastructure changes through code** — never modify cloud resources manually through the console; update Terraform/CloudFormation files and submit a PR.
2. **Review IaC changes like code** — infrastructure PRs should go through the same review process as application code, including a `plan` output review before `apply`.
3. **Let CI/CD handle build, test, and deploy** — trigger pipelines through commits and merges rather than running manual build or deploy commands.
4. **Rely on security-as-code checks** — do not bypass failing static analysis or secrets-scanning steps; treat them as release blockers.
5. **Containerize new services** — package new applications as Docker images from the start so they behave consistently across environments.
6. **Keep environments aligned** — when adding a new config value, environment variable, or service dependency, apply it consistently across dev, staging, and production definitions.
7. **Monitor after every deploy** — check Grafana dashboards and logs (via ELK) after a deployment to confirm the system is healthy.
8. **Respond to alerts promptly** — when Prometheus/alerting tools fire, investigate immediately rather than deferring, since infrastructure issues can cascade quickly.

---

## Troubleshooting

| Issue                                                      | Possible Cause                                                         | Solution                                                                                       |
| ---------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `terraform apply` fails or shows unexpected changes        | State file drift or manual changes made outside IaC                    | Run `terraform plan` to inspect drift; avoid manual console changes; reconcile state carefully |
| Pipeline fails at secrets-scanning step                    | Hardcoded credentials or API keys in code                              | Remove secrets from code; use a secrets manager (e.g., Vault, AWS Secrets Manager)             |
| Container works locally but fails in cluster               | Missing environment variables/config in Kubernetes manifests           | Compare local Docker config with Kubernetes deployment/config maps for parity                  |
| Environment-specific bug (works in staging, fails in prod) | Environment standardization gap (different scale, config, or versions) | Audit configuration differences between environments; align IaC definitions                    |
| No alert fired despite an outage                           | Missing or misconfigured monitoring/alerting rules                     | Review Prometheus alert rules and Grafana dashboards; add coverage for the affected service    |
| Logs missing or incomplete in ELK                          | Logging agent misconfigured or not deployed to all nodes/pods          | Verify Logstash/Filebeat agents are running on all relevant hosts/containers                   |
| Slow or failed cloud resource provisioning                 | Cloud provider quota limits or IAM permission issues                   | Check provider quotas and IAM roles/policies; request quota increase if needed                 |
| Policy-as-code check blocks a valid deployment             | Overly strict or outdated policy rule                                  | Review the specific policy definition; update it through the same review process as code       |

---

## References

- Git Branching & Review Guidelines
- CI/CD Pipeline Configuration (project-specific)
- Terraform / CloudFormation Style Guide
- Cloud Platform IAM & Access Policy
- Docker & Kubernetes Deployment Standards
- Monitoring & Alerting Setup Guide (Prometheus / Grafana / ELK)
- Security-as-Code & Secrets Management Guide
- Environment Standardization Checklist

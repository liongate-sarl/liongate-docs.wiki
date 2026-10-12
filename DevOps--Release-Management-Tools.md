## Purpose

Say which tools LIONGATE uses to build, release and deploy, which of them are running today, and what the release lifecycle looks like from a merged pull request to a tagged release in production.

---

## Overview

LIONGATE does not run a dedicated release-management product. A release is made from GitHub (pull requests, tags, releases, milestones), a container registry, and a deployment tool on the production host. The tools below are the ones actually configured.

---

## Tools

| Tool | Used for | Status |
| --- | --- | --- |
| **GitHub** (repositories, pull requests, Projects) | Source, review, the board | In use |
| **Git tags and GitHub releases** | Naming a release. `liongate-website` has `v1.0.0` (2026-10-01); `liongate-infra` has `v0.1` to `v0.3` | In use |
| **GitHub milestones** (`Release vX.Y`) | Listing the issues in a release | In use; closed late, see [Tools & Reporting](ProjectManagement--Tools-And-Reporting#milestones) |
| **Docker Hub** | Registry for the application images (`liongateit/liongate-website`) | In use. The free tier allows one private repository |
| **Coolify** (`deploy.liongate.cm`) | Deploys the website and the graphic-request app on the production host | In use; installed through Ansible |
| **Ansible** | Configures the production host. `make deploy-prod` deploys an image tag | In use for the host; see Coolify above for applications |
| **Terraform** | Reads the existing OVHcloud hosts and DNS. It does not create the VPS | In use, read-only |
| **Render** | Website staging (`stag.liongate.cm` points to it) | Free tier; did not answer on 2026-10-12, see [Deployment - Staging](DevOps--Deployment-Staging) |
| **Trivy** | Scans the image before it is pushed | Configured in the delivery workflow, which has not run |
| **SOPS and age**, Bitwarden | Encrypted secrets in git, and the keys to them | In use |
| **Prometheus, Grafana, Loki, Alertmanager, GlitchTip** | Metrics, logs, alerts, error tracking | In use, on the production host |
| **GitHub Actions** | Lint, tests, build, scan, staging, production | **Switched off** on both repositories |

### CI/CD

GitHub Actions cannot run on the private `liongate-sarl` repositories under the current billing plan. Every job in the Website's `ci.yml` is `if: false`, and so are its project-automation, auto-label, release and stale workflows. The reusable delivery workflow (`app-delivery.yml`) is written but has never run.

So today nothing is built, tested or deployed by a push or a merge. The gates are a reviewed pull request, local checks (`make lint` and `make test-all` in `liongate-infra`, `pnpm lint`, `pnpm typecheck` and `pnpm test` in the website), and the approval of the Tech Lead. The runbooks are [`ci-cd.md`](https://github.com/liongate-sarl/liongate-infra/blob/main/docs/ci-cd.md) and [`deployment.md`](https://github.com/liongate-sarl/liongate-infra/blob/main/docs/deployment.md).

### Tools that are not used

Jenkins, GitLab CI, Azure DevOps, Spinnaker, Octopus Deploy and LaunchDarkly are not configured anywhere. There are no feature flags and no canary or blue-green rollouts. Kubernetes is on hold, and the production host runs Docker Compose.

---

## Release lifecycle

```mermaid
flowchart LR
    A[Pull request into develop<br/>reviewed] --> B[develop to stage<br/>pull request]
    B --> C[Staging<br/>QA verifies]
    C --> D[stage to main<br/>pull request]
    D --> E[Tag vX.Y.Z<br/>GitHub release]
    E --> F[Deploy to production<br/>DevOps]
    F --> G[Verify production<br/>close milestone]
```

1. Work is merged into `develop` by pull request ([Development Workflow](Development--Workflow)).
2. At the sprint boundary the release is promoted `develop` → `stage` → `main` by pull requests, as in website PRs #470 and #480.
3. QA verifies on staging. `Done` on the board means exactly this.
4. The Tech Lead approves, a version tag is pushed on `main`, and a GitHub release is published.
5. DevOps deploys it, and the Tech Lead and DevOps verify production.
6. The milestone is closed.

Who does each step is on [Roles & Responsibilities](ProjectManagement--Roles-And-Responsibilities#release-ownership). Branch rules are on [Branching Strategy](Development--Branching-Strategy), which is being revised to a `stage` model ([#91](https://github.com/liongate-sarl/liongate-docs/issues/91)). The step-by-step procedure is on [Release Process - Website Projects](DevOps--Release-Process-Website-Projects).

---

## Troubleshooting

| Issue | Possible cause | Solution |
| --- | --- | --- |
| A merge did not deploy anywhere | Actions is switched off; nothing deploys on merge | Deploy through the steps on [Deployment - Production](DevOps--Deployment-Production) |
| Production refuses an image tag | Production only accepts a version (`1.4.2`, `v1.4.2`) or a git sha; `latest`, `main` and `sha-…` are refused | Tag the release and deploy the tag |
| Milestone shows a different state from production | Milestones are closed by hand and often late | Check the git tag and the live site; close the milestone |

---

## Open Points

- [ ] **To confirm with DevOps:** whether Coolify builds the website from git or pulls an image from Docker Hub, and what triggers it.
- [ ] Decide whether to restore GitHub Actions (a payment method with the spending limit set to zero releases the free minutes) or to keep the manual path.
- [ ] Align the Website milestone names (`v1.1`, `v2.0`, `v2.1`) with its tags (`v1.0.0`).

---

## References

- [Release Process - Website Projects](DevOps--Release-Process-Website-Projects)
- [Deployment - Staging](DevOps--Deployment-Staging)
- [Deployment - Production](DevOps--Deployment-Production)
- [Project Management: Sprint Process](ProjectManagement--Sprint-Process#release)
- [`release.md`](https://github.com/liongate-sarl/liongate-infra/blob/main/docs/release.md), the release guide

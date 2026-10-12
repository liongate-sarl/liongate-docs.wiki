## Purpose

Give the steps and checks for deploying to production, how to roll back, and which parts are confirmed, so a release can be followed without guessing.

---

## Overview

Production is one OVHcloud host (see [DevOps &amp; Infrastructure](DevOps--Infrastructure)). Applications run as Docker containers behind a reverse proxy. There is no Kubernetes, load balancer, blue-green switch or canary: a deploy replaces a container, and a rollback is a deploy of an older tag.

| Path                                                       | What it is                                                         | Status                                                                                          |
| ---------------------------------------------------------- | ------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------- |
| **Deployment tool** (self-hosted)                    | Deploys the website and an internal app on the host                | In use                                                                                          |
| **Ansible** `make deploy-prod APP=… IMAGE_TAG=…` | Pulls an immutable tag onto the host, health-checks it, records it | Documented and integration-tested;`app_deploy_apps` is empty, so no application uses it today |
| **GitHub Actions** `app-delivery.yml`              | Builds, scans, stages and promotes with a reviewer's approval      | Written, never run; Actions is off                                                              |

Who does what is on [Roles &amp; Responsibilities](ProjectManagement--Roles-And-Responsibilities#release-ownership): QA confirms, the Tech Lead approves, DevOps deploys, the Tech Lead and DevOps verify.

---

## Prerequisites

- An approved release: the Tech Lead's approval, with QA's confirmation that every milestone item passed on staging.
- A release tag on `main` ([Release Process - Website Projects](DevOps--Release-Process-Website-Projects)).
- The rollback plan, including the database decision below.
- Access to the deployment tool, or for the Ansible path to the host and the infrastructure decryption key (see [Secret Management Guidelines](Security--Secret-Management-Guidelines)).

---

## Steps

### Through the deployment tool

1. Open the application in the deployment tool and deploy the tagged release. **To confirm:** whether it builds from git or pulls an image, and which branch or tag it follows.
2. Watch the deployment finish and the container become healthy.
3. Verify production (below).

### Through Ansible

```bash
# Production takes an immutable tag, and asks you to retype it
make deploy-prod APP=liongate-web IMAGE_TAG=1.4.2

# What is running now
make deploy-status
```

The role refuses `latest`, `main`, `master` and `HEAD`, and accepts only a version (`1.4.2`, `v1.4.2`) or a git sha. It pulls the image, waits for the container's health check, and writes `/opt/liongate/apps/<app>/DEPLOYED` with the image digest and time, plus a `liongate_deploy_timestamp_seconds` metric. An application must first be declared in `app_deploy_apps`, so it is backed up and monitored.

### Verify production

- `https://liongate.cm` answers 200, `https://www.liongate.cm` redirects to it, and `https://erp.liongate.cm` answers 200.
- The pages that changed render.
- Grafana shows the site probe up and no new alert. A deploy leaves a mark in the deploy metric (Ansible path).
- Watch for a short window after the deploy; no length is set, **to confirm**.

---

## Rolling back

Deploy the previous tag, by either path. The previous image is still in the registry because production tags are immutable.

```bash
make deploy-prod APP=liongate-web IMAGE_TAG=<the previous tag>
```

**A rollback does not undo the database.** A release that migrated the schema is not reversed by redeploying the old image, which may then fail against the new schema. Before any release that migrates, decide whether the migration is backwards-compatible. If it is not, the rollback is a restore, which has not been proven on the live host ([Backup &amp; Restore Process](DevOps--Backup-And-Restore-Process)). Treat such a release as having no rollback until it has.

There are no automated rollback triggers. A person decides.

---

## Gates, and which are real

| Gate                                     | Stops                              | Status                                              |
| ---------------------------------------- | ---------------------------------- | --------------------------------------------------- |
| Reviewed pull request                    | Unreviewed code in`main`         | In use                                              |
| Local lint and tests                     | Broken source                      | In use, by hand; CI is off                          |
| Immutable tag only (Ansible path)        | An unreproducible deploy           | Enforced by the role                                |
| Trivy scan before push                   | A vulnerable image in the registry | In the pipeline, which has not run                  |
| Approval by a reviewer before production | An unattended deploy               | Part of the designed pipeline, which is not running |

---

## Communication

Stakeholder notice is not defined anywhere in the repositories. **To confirm:** who tells stakeholders when a release is live, and where. The PM owns stakeholder communication on [Roles &amp; Responsibilities](ProjectManagement--Roles-And-Responsibilities#raci).

---

## Troubleshooting

| Issue                                              | Possible cause                         | Solution                                                      |
| -------------------------------------------------- | -------------------------------------- | ------------------------------------------------------------- |
| The deployment tool reports the server unreachable | A host-level block after failed logins | Ask DevOps                                                    |
| Site returns 502 after a deploy                    | The proxy cannot reach the container   | Check the container and the proxy's network                   |
| `www.liongate.cm` gives a certificate error      | No`www` DNS record                   | Add the record; Traefik cannot get a certificate without it   |
| Deploy refused with a tag error                    | Not a version or git sha               | Deploy the release tag                                        |
| Old image fails after rollback                     | The schema was migrated                | See above; a restore is the fallback and must be proven first |

---

## Open Points

- [ ] **To confirm with DevOps:** which path deploys each application, and what the deployment tool follows.
- [ ] **To confirm:** the post-deploy watch window and the stakeholder notice.
- [ ] Update the runbooks for the deployment tool: they still describe `make deploy-prod` as the application path.

---

## References

- [Release Process - Website Projects](DevOps--Release-Process-Website-Projects)
- [Deployment - Staging](DevOps--Deployment-Staging)
- [DevOps &amp; Infrastructure](DevOps--Infrastructure)
- [`deployment.md`](https://github.com/liongate-sarl/liongate-infra/blob/main/docs/deployment.md), [`release.md`](https://github.com/liongate-sarl/liongate-infra/blob/main/docs/release.md), [`disaster-recovery.md`](https://github.com/liongate-sarl/liongate-infra/blob/main/docs/disaster-recovery.md)

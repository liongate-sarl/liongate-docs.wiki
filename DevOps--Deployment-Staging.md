## Purpose

Say what the staging environment is, how a release candidate gets onto it, what QA can and cannot conclude from it, and what is not confirmed.

---

## Overview

Staging exists for the website only. It is a **Render** free-tier service reachable at `stag.liongate.cm`. Odoo has no staging and goes straight to production, which was a decision about cost, not a claim that it is safe.

|            | Staging                              | Production                                  |
| ---------- | ------------------------------------ | ------------------------------------------- |
| Platform   | Render, free tier                    | OVHcloud VPS, Docker Compose behind Traefik |
| Data       | None of ours; the website reads Odoo | The live Odoo                               |
| Managed by | Render's own settings                | Infrastructure code and the deployment tool |
| Covers     | Website                              | Website, Odoo, other apps                   |

---

## How code gets there

The release path promotes `develop` → `stage` by a pull request titled "Deploy to Stage" (for example #470 in `liongate-website`). Merging it is what puts the candidate on staging.

**To confirm with DevOps:** how Render picks it up. Two designs exist and the repositories do not say which is live:

- Render deploys from the `stage` branch of the website repository. This fits the "Deploy to Stage" pull requests, but the `stage` branch returned 404 on 2026-10-12.
- Render pulls an image tag from Docker Hub, told to by a pipeline. This is the documented design in [`deployment.md`](https://github.com/liongate-sarl/liongate-infra/blob/main/docs/deployment.md), but that pipeline has never run, because GitHub Actions is off.

[Development Workflow](Development--Workflow) says a change merged into `develop` is deployed to staging. That conflicts with the promotion pull request above, and which one is right depends on the answer to this question.

---

## What QA does there

1. Open `stag.liongate.cm`. The first request after about 15 minutes of idleness takes about a minute while the container wakes ([Render audit](https://github.com/liongate-sarl/liongate-website/blob/main/docs/RENDER_AUDIT_REPORT.md)); wait before reporting it as slow.
2. Check each issue in the milestone against its acceptance criteria.
3. Move the card `To Test` → `Testing` → `Done`, or raise a `Bug`, as on [Ticket &amp; Issue Workflow](ProjectManagement--Ticket-And-Issue-Workflow#workflow-states).
4. Confirm to the Tech Lead that every item in the milestone passed.

No automated integration, regression or performance suite runs against staging. The website's own tests (Vitest and Playwright) run locally against a production build.

---

## What staging proves, and what it does not

**It proves** that the build starts, serves pages and behaves.

**It does not prove** anything about production. Render runs a container behind its own edge; production runs Compose behind Traefik with our security headers, TLS settings and resource limits. The Odoo integration is also different, because there is no staging Odoo. Treat a pass on staging as necessary, not sufficient, and verify production after the deploy ([Release Process - Website Projects](DevOps--Release-Process-Website-Projects#8-verify-production)).

Whether staging data is synthetic or derived from production is **to confirm**; the website holds none of its own.

---

## Access

Staging is a public URL. Access should be limited to development and QA. **To confirm** with DevOps whether the Render service enforces that.

---

## Troubleshooting

| Issue                                   | Possible cause                                    | Solution                                                           |
| --------------------------------------- | ------------------------------------------------- | ------------------------------------------------------------------ |
| Staging does not load                   | Render service stopped or its certificate failed  | Ask DevOps; observed on 2026-10-12                                 |
| First load takes about a minute         | Free-tier cold start                              | Wait, then retry                                                   |
| A merge to`develop` is not on staging | The promotion pull request may not have been made | Open "Deploy to Stage", and ask DevOps if it still does not appear |
| Staging shows old content               | Render serves what it last deployed               | Check which tag or commit Render is running                        |

---

## Open Points

- [ ] **To confirm with DevOps:** whether Render builds from git or pulls an image, and what triggers it.
- [ ] **To confirm:** why `stag.liongate.cm` did not answer on 2026-10-12.
- [ ] **To confirm:** whether the `stage` branch still exists, and the staging data source.
- [ ] Align [Development Workflow](Development--Workflow) with the answer; it currently ties staging to a merge into `develop`.

---

## References

- [Release Process - Website Projects](DevOps--Release-Process-Website-Projects)
- [Deployment - Production](DevOps--Deployment-Production)
- [DevOps &amp; Infrastructure](DevOps--Infrastructure)
- [`deployment.md`](https://github.com/liongate-sarl/liongate-infra/blob/main/docs/deployment.md)

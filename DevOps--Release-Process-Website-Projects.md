## Purpose

Give the steps a website release follows from `develop` to production, who does each one, and how to roll back. It covers `liongate-website`, which is served at `liongate.cm`.

---

## Overview

A release leaves the sprint at the sprint boundary, once per fortnight ([Sprint Process](ProjectManagement--Sprint-Process#release)). It is promoted by pull request through `develop`, `stage` and `main`, verified by QA on staging, tagged, deployed by DevOps and verified in production.

> [!NOTE]
> Nothing in this process is run by a pipeline: GitHub Actions is switched off. Steps marked **To confirm** need the DevOps operator.

| Step | Who | What |
| --- | --- | --- |
| 1. Merge work | Developers, Reviewers | Reviewed pull requests into `develop` |
| 2. Promote to staging | Tech Lead | Pull request `develop` → `stage` |
| 3. Verify on staging | QA | Check each item in the milestone against its acceptance criteria |
| 4. Approve | Tech Lead | Approves, having QA's confirmation that every item passed |
| 5. Promote to production | Tech Lead | Pull request `stage` → `main` |
| 6. Tag and release | Tech Lead | Annotated tag `vX.Y.Z` on `main`, and a GitHub release |
| 7. Deploy | DevOps | Production deploy of the tag |
| 8. Verify production | Tech Lead, DevOps | The checks below |
| 9. Close | PM | Close the milestone; the cards are already in `Done` |

Who owns what is on [Roles & Responsibilities](ProjectManagement--Roles-And-Responsibilities#release-ownership). If a role is absent, the Tech Lead covers first, then another competent team member.

---

## Prerequisites

- Every issue in the milestone is in `Done`, meaning verified on staging ([Ticket & Issue Workflow](ProjectManagement--Ticket-And-Issue-Workflow#workflow-states)).
- Local checks pass on the commit being released: `pnpm typecheck`, `pnpm lint` and `pnpm test`. The CI that would run them is switched off.
- If the release changes the database schema or the Odoo API the site reads, the rollback plan is decided before the deploy. See [Rolling back](#rolling-back).
- Access to the production deploy tool ([Deployment - Production](DevOps--Deployment-Production)).

---

## Steps

### 1 to 3. Staging

Merged work is promoted `develop` → `stage` by a pull request titled "Deploy to Stage", as in #470. Staging is a Render service at `stag.liongate.cm`. QA then verifies each milestone item there. What staging shows, and what it cannot show, is on [Deployment - Staging](DevOps--Deployment-Staging).

### 4 to 6. Approve, promote, tag

Once QA has confirmed the milestone, the Tech Lead approves and opens the `stage` → `main` pull request ("Stage to main", as in #480). After it merges, tag the merge commit and publish the release:

```bash
git switch main && git pull
git tag -a v1.1.0 -m "German language support, careers from Odoo"
git push origin v1.1.0
gh release create v1.1.0 --notes-from-tag
```

Use semantic versions: a fix moves the last number, a feature the middle one, a breaking change the first. The tag message is the release note, so write it for the person reading it during an incident. Branch rules are on [Branching Strategy](Development--Branching-Strategy).

### 7. Deploy

DevOps deploys the tag to production, following [Deployment - Production](DevOps--Deployment-Production). **To confirm:** how the deployment tool is triggered for the website (webhook on `main`, a manual redeploy, or an image tag), since the runbooks still describe `make deploy-prod`.

### 8. Verify production

- `https://liongate.cm` answers 200, and `https://www.liongate.cm` redirects to it.
- The pages that changed in this release render.
- No new alerts, and the site probe is green.

### 9. Close

Close the milestone once the release is live, and name the tag in the closing comment. Several milestones are open well past their due date today, so do this the same day.

### Hotfix

A production fix does not wait for the sprint boundary. It follows the same review and QA path, then ships as soon as QA confirms. Branch rules are on [Branching Strategy](Development--Branching-Strategy).

---

## Rolling back

Deploy the previous tag. The old image stays in the registry, so a rollback takes as long as a container restart.

A rollback does **not** undo a database migration, and the old image may fail against the new schema. Before a release that migrates, decide whether the migration is backwards-compatible or whether the rollback is a restore. Treat such a release as having no rollback until a restore has been proven; see [Backup & Restore Process](DevOps--Backup-And-Restore-Process).

---

## Troubleshooting

| Issue | Possible cause | Solution |
| --- | --- | --- |
| Staging shows nothing, or the first request is very slow | The Render free tier idles after about 15 minutes and takes about a minute to wake | Wait and retry; see the [Render audit](https://github.com/liongate-sarl/liongate-website/blob/main/docs/RENDER_AUDIT_REPORT.md) |
| Staging does not answer at all | Observed on 2026-10-12: the name resolves to Render but the TLS handshake fails | Ask DevOps whether the service is running |
| `liongate.cm` is up but `www` gives a certificate error | The `www` DNS record is missing, so Traefik cannot get a certificate | Add the `www` record |
| Tag refused at deploy | Not a version or git sha | Tag the release |

---

## Open Points

- [ ] **To confirm with DevOps:** how a production deploy of the website is actually triggered today.
- [ ] **To confirm:** whether the `stage` branch still exists. It returned 404 on 2026-10-12, although PR #480 merged it into `main` on 2026-09-30.
- [ ] Confirm who opens the promotion pull requests and who closes the milestone. The table assumes the Tech Lead and the PM.

---

## References

- [Release Management Tools](DevOps--Release-Management-Tools)
- [Deployment - Staging](DevOps--Deployment-Staging)
- [Deployment - Production](DevOps--Deployment-Production)
- [Sprint Process: Release](ProjectManagement--Sprint-Process#release)
- [Development Workflow](Development--Workflow)
- [`release.md`](https://github.com/liongate-sarl/liongate-infra/blob/main/docs/release.md), the release guide

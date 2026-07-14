# Branching & Deployment Strategy

## Overview

<img height="300" src="https://github.com/user-attachments/assets/15c34516-ff09-4836-908e-849b6566cd51" />


We use three long-lived branches, each tied to one environment:

| Branch | Environment | Deploys | Who uses it |
|--------|-------------|---------|-------------|
| `develop` | Develop | Automatically on every merge | Developers |
| `stage` | Staging | Automatically on every merge | QA / E2E tests |
| `main` | Production | Manually via GitHub Actions | End users |

**Important: There must be no work-in-progress code beeing pushed/merged to any environment! If you feel the need to validate anything on develop, staging or - even worse - production, we need to question our current local setup.**

---

## Branch Types

| Branch | Purpose | Created from | Merges into | Deleted after merge? |
|--------|---------|--------------|-------------|---------------------|
| `develop` | Integration branch for all feature work | — | `stage` | No (permanent) |
| `stage` | QA validation before production | — | `main` | No (permanent) |
| `main` | Production-ready code | — | — | No (permanent) |
| `feature/[ticketNumber]` | New functionality | `develop` | `develop` | Yes |
| `bugfix/[ticketNumber]` | Non-urgent fixes | `develop` | `develop` | Yes |
| `hotfix/[ticketNumber]` | Urgent production fixes | `main` | `main` | Yes |

---

## Workflow A: Normal Feature

<img height="550" src="https://github.com/user-attachments/assets/a91ba725-3777-4ca3-823b-2a2fa1a09f25" />

1. Create `feature/123` from `develop`
2. Work, commit, push
3. Open PR to `develop` — needs 1 approval + CI green
4. Merge → Dev env updates automatically
5. When ready to release: merge `develop` → `stage`
6. Staging updates, QA validates
7. PR from `stage` → `main` — needs 1 approval (align with Release Manager)
8. Anyone (aligned with RM) triggers production deploy via GitHub Actions
9. Tag `vX.Y.Z` is created on `main`

---

## Workflow B: Hotfix (Production is Broken) - same applies for Staging

<img height="500" alt="image" src="https://github.com/user-attachments/assets/20b2692f-bf1b-44a5-964b-23d21b51f5bc" />

1. Create `hotfix/PAL-123` from `main`
2. Fix the issue
3. Hotfix branch auto-deploys to staging — QA validates the fix there
4. PR to `main` — needs 1 approval + CI green
5. PR gets merged
6. Tag `v1.1.1`, deploy to production
7. Back-merge `main` → `stage` → `develop`
8. `stage` branch redeploys to staging (restoring normal state)

> **Note:** Hotfixes **may** skip staging if the Release Manager deems it too urgent to wait. In that case, CI tests must pass and the fix goes directly to `main`.

---

## Workflow C: Hotfix While a Release is in Progress

**Basically same as Workflow B - but with a new release already on `stageing`**

1. QA is validating v1.2.0 on staging (from `stage` branch)
2. Production bug hits — `hotfix/PAL-999` created from `main`
3. Hotfix branch auto-deploys to staging — **temporarily replaces** the v1.2.0 QA
4. QA validates the hotfix on staging
5. PR to `main`, gets merges
6. Tag `v1.1.1`, deploy to production — fire is out
7. Back-merge `main` into `stage` (stage now has v1.2.0 features + the hotfix)
8. `stage` redeploys to staging — QA resumes validating v1.2.0 (now including the hotfix)

> **Key point:** The hotfix temporarily interrupts release QA. This is acceptable because hotfixes are (should be) rare and production stability takes priority. After the hotfix ships, QA picks up where they left off with no lost work.

---

## Naming Conventions

```
feature/123
bugfix/456
hotfix/789
```

A short description **may optionally** be appended after the ticket number:

```
feature/123-header-image-fix
bugfix/456-cart-total-rounding
hotfix/789-checkout-crash
```

**Always include the ticket number in the branch name and in *all* commit messages — this is mandatory.**

The trailing description is **optional** and purely for convenience: it makes a branch recognizable in the CLI (e.g. when stashing and switching between branches) without having to look up the ticket ID first.

---

## Deployment

| Environment | Trigger | Who can trigger |
|-------------|---------|-----------------|
| Dev | Automatic on merge to `develop` | Anyone (via PR merge) |
| Staging | Automatic on merge to `stage` OR push to `hotfix/*` | Anyone (via PR merge) |
| Production | Manual via GitHub Actions UI | Anyone |

### Release Validation (PR from `stage` → `main`)

When a PR from `stage` to `main` is opened, a CI check automatically validates the release contents against GitHub Issues:

**How it works:**

1. Issues (tickets) are tagged with a label matching the release version (e.g. `v1.5.0`)
2. The PR pipeline compares:
   - Which tickets are **tagged for this release** (expected)
   - Which tickets are **included in the PR** (actual, based on commit messages / PR references)
3. The check **blocks the merge** and reports a warning if:
   - A ticket tagged for `v1.5.0` is **missing** from the PR (incomplete release)
   - A ticket **not tagged** for `v1.5.0` is **included** (unexpected scope creep)

**Result:**

```
Release v1.5.0 — all 12 tickets accounted for
```

OR

```
Release v1.5.0 — mismatch detected:
   Missing (tagged v1.5.0 but not in PR):
     - PAL-234: User profile image upload
     - PAL-267: Cart discount calculation
   Unexpected (in PR but not tagged v1.5.0):
     - PAL-301: Admin dashboard redesign
```

**Rules:**
- Merge is **blocked** until the mismatch is resolved
- Resolution: either add missing work to `stage` or update the ticket tags
- Release Manager makes the final call on whether to adjust scope or delay



### Rollback

Production rollback = deploy a previous image tag. No branch gymnastics needed.

```
# Example: roll back from v1.2.0 to v1.1.1
# → Select v1.1.1 tag in GitHub Actions deploy workflow
```

All releases and container images are tagged (`v1.0.0`, `v1.1.0`, etc.). Images are stored in the registry permanently.

---

## Rules

### Pull Requests

- All merges to `develop`, `stage`, and `main` require a PR
- `develop`: minimum 1 approval
- `main`: minimum 2 approvals (including Release Manager) - **TBD**
- CI must pass on all PRs
- Feature/bugfix branches are deleted after merge

### Who Can Do What

| Action | Who |
|--------|-----|
| Create `feature/*` or `bugfix/*` | Any developer |
| Merge to `develop` | Any developer (with approval) |
| Merge `develop` → `stage` | Any developer (with approval) |
| Merge `stage` → `main` | Any developer |
| Create `hotfix/*` | Any developer |
| Trigger production deploy | Any developer (with RM approval/informed) |
| Delete hotfix branches | On merge |

### What's Not Allowed

- Direct pushes to `develop`, `stage`, or `main`
- Force-pushing to `develop`, `stage`, or `main`
- Deploying to production without Release Manager sign-off - **TBD**

---

## Quick Reference

```
I want to...                          → Do this
─────────────────────────────────────────────────────────────────
Start a new feature                   → branch from develop
Fix a non-urgent bug                  → branch from develop (bugfix/*)
Fix a production emergency            → branch from main (hotfix/*)
Get my code to Dev env                → merge PR to develop
Get my code to Staging                → merge develop into stage
Get code to Production                → merge stage to main (Release Manager)
Roll back production                  → deploy previous tag via GitHub Actions
```

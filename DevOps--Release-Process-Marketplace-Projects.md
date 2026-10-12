## Purpose

Record the extra checks a marketplace or multi-tenant release would need on top of the standard release, so they are not forgotten if LIONGATE ever ships one.

---

## Status

**LIONGATE does not release a marketplace or multi-tenant product today.** No repository, issue or board in the organisation mentions one, and the production host serves a website, an Odoo instance and an internal tool. Nothing below has been run.

If a marketplace product exists, the PM or product owner should say so, and this page should then be replaced by its real vendor, owner, gates and deployment path. Until then the [Website release process](DevOps--Release-Process-Website-Projects) is the one in use.

---

## Checklist for a future marketplace release

Apply these in addition to the standard release.

#### Data and tenants

- [ ] The migration is backwards-compatible, or a restore plan exists and its recovery time is known ([Backup & Restore Process](DevOps--Backup-And-Restore-Process)).
- [ ] The release was tested against more than one tenant's data shape.
- [ ] A rollback of the code alone is safe for tenants that already migrated.

#### External marketplace

- [ ] The vendor's validation, security scan and metadata requirements are met before submission.
- [ ] The vendor's review time is in the release plan; the sprint boundary is not a deadline the vendor honours.

#### Rollout

- [ ] The rollout is phased by tenant or region if the change is risky. The current platform has no feature-flag or canary tooling ([Release Management Tools](DevOps--Release-Management-Tools)), so this needs to be built or bought first.

---

## Open Points

- [ ] Ask the PM or product owner whether a marketplace product is planned. If not, remove this page from the [DevOps Index](DevOps--Index).

---

## References

- [Release Process - Website Projects](DevOps--Release-Process-Website-Projects)
- [Release Management Tools](DevOps--Release-Management-Tools)

## Purpose

Show which roles may have which kind of access to which systems, and how access is granted, reviewed and removed, so access follows the role and nothing more.

---

## Overview

Access is granted by role, not by person, and follows least privilege. This page gives the target model. It names no individuals and no accounts: who currently holds a role is recorded in the private access register, not in this public wiki.

> [!NOTE]
> The matrix below is the proposed baseline. The team has not yet ratified it, and the real assignments have not been compared with it. See Open Points.

---

## Roles

The roles are those on [Team Structure & RACI Matrix](Onboarding--Team-Structure-And-RACI-Matrix) and [Roles & Responsibilities](ProjectManagement--Roles-And-Responsibilities). The Tech Lead is called the Team Lead on the Team Structure page; it is the same role.

---

## Matrix

**Admin** = full control, including users and settings. **Write** = change content or configuration. **Read** = view only. **None** = no access. **Ops** = the operational access the role needs and no more.

| System | Engineer Manager | Tech Lead | PM | Developers | DevOps | QA |
| --- | --- | --- | --- | --- | --- | --- |
| GitHub organisation | Admin | Admin | Write (Projects) | Write (own repositories) | Admin | Write (Projects, issues) |
| GitHub Projects and issues | Read | Write | Admin | Write | Write | Write |
| Password manager | Admin | Collections for the role | Collections for the role | Collections for the role | Admin | Collections for the role |
| Company email | Own mailbox | Own mailbox | Own mailbox | Own mailbox | Own mailbox, plus the shared IT mailbox | Own mailbox |
| Odoo (ERP) | Per Odoo role | Per Odoo role | Per Odoo role | Per Odoo role, no production admin | Admin | Per Odoo role |
| Infrastructure secrets (decryption keys) | None | None | None | None | Ops (operators only) | None |
| Production hosts and the deployment tool | None | Read | None | None | Admin | None |
| Staging platform | None | Read | None | None | Admin | Read |
| Registry and cloud provider consoles | None | None | None | None | Admin | None |
| Domain registrar and DNS | Admin | None | None | None | Admin | None |
| Monitoring and error tracking | None | Read | None | Read | Admin | Read |

Where a cell says "for the role", the collections or roles are listed in the private register.

---

## Rules

- **Role-based.** Grant access through a role or a collection, not as a one-off for a person.
- **Joiner.** The onboarding coordinator requests accounts in advance ([Software & Accounts](Onboarding--Software-And-Accounts)), and the system owner grants the access for the role. Two-factor authentication is switched on before first use.
- **Mover.** When a role changes, add the new access and remove the old access in the same change.
- **Leaver.** On the last day: disable accounts, remove organisation and collection membership, revoke personal tokens and keys, and rotate every shared secret the person could read ([Secret Management Guidelines](Security--Secret-Management-Guidelines#rotation-and-revocation)).
- **No shared personal accounts.** Shared access goes through a collection. A service account belongs to a service, not a person.
- **Owners are few.** The organisation owner role is held by a small number of people, and a break-glass route exists that does not depend on one person.
- **Review.** DevOps and the Tech Lead review the access register against this matrix on a schedule, and after any departure.

---

## Consistency with other pages

- **Team Structure & RACI Matrix** records the shared IT account as the owner of all services, and the Team Lead as maintainer of all repositories. A shared owner account has no individual accountability, so this page expects each service to have a named role as owner, with the shared account used for notifications only.
- The release roles on [Roles & Responsibilities](ProjectManagement--Roles-And-Responsibilities#release-ownership) agree with the matrix: only DevOps deploys, and the Tech Lead and QA cannot change production.
- [Deployment - Production](DevOps--Deployment-Production) assumes the production decryption keys sit only with the DevOps operators.

---

## Open Points

- [ ] Ratify the matrix, and compare it with the real access in each system. Record the result in the private register.
- [ ] Confirm whether two-factor authentication is enforced for the whole GitHub organisation, not just recommended.
- [ ] Decide the review schedule.
- [ ] Replace the shared IT owner on the Team Structure page with a role per service.
- [ ] Confirm the Odoo roles, which are defined inside Odoo and not on this page.

---

## References

- [Information Security Policy](Security--Information-Security-Policy)
- [Secret Management Guidelines](Security--Secret-Management-Guidelines)
- [Team Structure & RACI Matrix](Onboarding--Team-Structure-And-RACI-Matrix)
- [Software & Accounts](Onboarding--Software-And-Accounts)

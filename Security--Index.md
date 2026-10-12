## Purpose

This section sets out how LIONGATE protects its systems, secrets and data: the rules that apply, who may access what, and what to do when something goes wrong.

---

## Overview

> [!NOTE]
> This wiki is public. The pages here state rules and processes. They never contain credentials, keys, tokens, server addresses, account names, personal data or the exact state of individual security controls. That detail lives in private places: the password manager, the private infrastructure repository and the PM. If you find sensitive information in the wiki, report it to the PM privately and do not comment on it in a ticket.

The pages are drafts written from what the team does today. Anything not yet confirmed is listed under Open Points on the page that owns it.

---

## Pages

Read them in this order. Each page assumes the one before it.

| # | Page                                                                                      | Covers                                                                        |
| - | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| 1 | [Information Security Policy](Security--Information-Security-Policy)                       | The rules everyone follows, including secure development                      |
| 2 | [Secret Management Guidelines](Security--Secret-Management-Guidelines)                     | How secrets and environment variables are stored, shared, rotated and revoked |
| 3 | [Access Control &amp; IAM Matrix](Security--Access-Control-And-IAM-Matrix)                 | Who may have which kind of access, and how access is granted and removed      |
| 4 | [Incident &amp; Vulnerability Management](Security--Incident-And-Vulnerability-Management) | How a security incident or a vulnerability is reported and handled            |

---

## Boundary with other sections

| Topic                                                                | Owned by                                                                      | Not here                                                                                                                                                       |
| -------------------------------------------------------------------- | ----------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Rules for secrets, access, secure coding and security incidents      | This section                                                                  |                                                                                                                                                                |
| Outages, alerting, on-call, escalation, and the post-mortem template | [Operations](Operations--index)                                                | A security incident uses the Operations on-call and post-mortem pages; it is classified and handled here                                                       |
| Branches, commits, pull requests and code review                     | [Development](Development--Index)                                              | Secure coding rules sit in the[Information Security Policy](Security--Information-Security-Policy#secure-development) and are linked from the Development Index |
| Hosts, deployment, backups                                           | [DevOps](DevOps--Index)                                                        | The rules those pages must meet are set here                                                                                                                   |
| Service and repository ownership                                     | [Team Structure &amp; RACI Matrix](Onboarding--Team-Structure-And-RACI-Matrix) | Access is covered by the IAM Matrix                                                                                                                            |

---

## Ownership

Proposed, for the PM to confirm. Roles are named, not people, so the section does not need an edit when someone joins or leaves.

- **Owner:** the Tech Lead.
- **Maintainer:** the DevOps role keeps the secret, access and incident pages current.
- **Approver:** the Engineer Manager approves the Information Security Policy. The Tech Lead approves changes to the other pages.

---

## Open Points

- [ ] The PM confirms the owner and approvers above.
- [ ] The team ratifies the four pages. Until then they are drafts.

---

## References

- [Operations](Operations--index)
- [DevOps](DevOps--Index)
- [Development](Development--Index)
- [Team Structure &amp; RACI Matrix](Onboarding--Team-Structure-And-RACI-Matrix)

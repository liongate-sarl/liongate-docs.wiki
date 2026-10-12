## Purpose

State the security rules every LIONGATE team member follows, so systems, secrets and data are protected the same way across projects.

---

## Overview

The policy rests on a few rules. Each later page applies them to a specific area.

> [!NOTE]
> This is a draft written from current practice. It has not yet been ratified. See Open Points.

---

## Principles

- **Least privilege.** A person or service gets the access its role needs and nothing more. Access is reviewed when a role changes and removed when someone leaves.
- **Default deny.** Nothing is reachable from the internet unless it has to be. The database is never exposed publicly.
- **No secrets in the wrong place.** Credentials never go into git, the wiki, tickets, chat or screenshots. See [Secret Management Guidelines](Security--Secret-Management-Guidelines).
- **Two-factor authentication** on every account that supports it, starting with GitHub and the password manager.
- **Reviewed change.** Code and infrastructure reach production through a reviewed pull request, staging first.
- **Immutable releases.** Production runs a named version, never a moving tag, so a release can be identified and rolled back.
- **Report fast, privately.** A suspected leak or vulnerability is reported at once and privately, never in a public issue.

---

## Secure development

These apply to every project and every developer.

- **Secure coding.** Validate input on the server, never trust the client, escape output, and keep authorisation checks on the server. Do not log secrets or personal data. API rules are on [API Design Guidelines](Development--API-Design-Guidelines).
- **Dependencies.** Add a dependency only if it is on the [Tech Radar / Approved Stack](Architecture--Tech-Radar-Approved-Stack) or has been agreed with the Tech Lead. Audit dependencies for known vulnerabilities and fix findings of moderate severity or above. Pin versions and commit the lockfile.
- **Environment variables.** Keep real values out of git. Commit an example file that lists the names only. Anything exposed to the browser is public by definition and must never hold a secret. See [Secret Management Guidelines](Security--Secret-Management-Guidelines#environment-variables).
- **Secret scanning.** Every repository must scan for secrets before a commit and a push. Do not bypass the hook. If it flags something, treat it as a real leak until proven otherwise.
- **Images.** Container images are scanned for vulnerabilities before they are published, and critical findings stop the release.
- **Review.** A reviewer looks for security problems as part of [code review](Development--Code-Review-And-PR-Guidelines). A security fix uses the Security issue type and is verified by a re-test.

Quality and performance checks are covered by [Testing Strategy](Development--Testing-Strategy) and [Code Style & Formatting](Development--Code-Style-And-Formatting).

---

## Responsibilities

| Role | Responsible for |
| --- | --- |
| Everyone | Following these rules, enabling two-factor authentication, reporting incidents and suspected leaks |
| Developers | Secure coding, dependency hygiene, keeping secrets out of code |
| Reviewers | Checking changes for security problems |
| Tech Lead | The policy itself, secure design decisions, approving exceptions |
| DevOps | Hosts, network exposure, secret storage and rotation, access removal, vulnerability fixes in the platform |
| QA | Verifying security fixes by re-test |
| PM | Receiving private reports of sensitive information found in the wiki or tickets |
| Engineer Manager | Approving this policy |

---

## Exceptions

An exception to a rule needs the Tech Lead's written approval on the ticket, a reason, and an end date. Do not describe the weakened control in a public ticket; name the rule and refer to the private record.

---

## Open Points

- [ ] Ratify this policy. The Engineer Manager approves it.
- [ ] Confirm the recommended two-factor method; it is also open on [Software & Accounts](Onboarding--Software-And-Accounts#6-two-factor-authentication-2fa).
- [ ] Decide whether data needs classification levels, and define them if so.
- [ ] Decide how often dependency audits run and who triages the findings.
- [ ] Decide whether to publish a security contact for outside reporters.
- [ ] Confirm the dependency approval rule above; it is proposed, not yet practice.

---

## References

- [Secret Management Guidelines](Security--Secret-Management-Guidelines)
- [Access Control & IAM Matrix](Security--Access-Control-And-IAM-Matrix)
- [Incident & Vulnerability Management](Security--Incident-And-Vulnerability-Management)
- [Code Review & PR Guidelines](Development--Code-Review-And-PR-Guidelines)

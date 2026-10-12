## Purpose

Set the rules for how secrets and environment variables are stored, shared, rotated and revoked, so a credential is never in a place where it can leak.

---

## Overview

A secret is anything that grants access or proves identity: passwords, API keys, tokens, private keys, signing and webhook secrets, database credentials, recovery codes. Treat anything you are unsure about as a secret.

> [!NOTE]
> This page states the rules, not the values, locations or names of any secret. Real values never appear in this wiki.

---

## Where secrets live

| Kind | Where | Rule |
| --- | --- | --- |
| Personal and shared credentials (accounts, API keys, recovery codes) | The company password manager, in collections scoped per department | Least privilege: you see only the collections your role needs |
| Infrastructure and application secrets | Encrypted in the private infrastructure repository | Only the encrypted file is committed. The decryption keys are never in git and never on the hosts |
| Staging environment variables | The staging platform's own settings | Set by DevOps, not committed |
| Local development values | A git-ignored local file | Never committed, never shared as a file |

Nothing else is an approved place. Do not keep secrets in chat messages, email, tickets, wiki pages, screenshots, spreadsheets, shell history or documents.

---

## Environment variables

- Commit an example file that lists the variable **names** with no real values. Keep the real file out of git.
- A variable exposed to the browser (in the Next.js website, those with the public prefix) is public: it is inlined into the page for every visitor. Never put a secret in one.
- Server-only variables are read at runtime and must not be written into logs, error messages or client bundles.
- Production values come from the encrypted infrastructure secrets, never from a developer's machine. Staging has its own values; staging and production credentials are always different, and developers use staging credentials locally, never production ones.
- Adding a variable means adding its name to the example file and to the secrets list in the infrastructure repository in the same change.

---

## Sharing

- Share a secret only through the password manager, by granting access to the collection. Do not paste it into chat or email.
- Never share a personal account. A shared credential belongs in a collection, and a service credential belongs to the service.
- Give the minimum scope: a read-only token where read-only is enough, and a separate credential per service.

---

## Detecting leaks

- A secret scanner runs before a commit and before a push in the website repository, and as part of the lint checks in the infrastructure repository. Do not bypass the hooks.
- If the scanner flags something, treat it as a real leak until proven otherwise.
- Do not paste a suspected secret into a ticket or message while reporting it. Describe what and where, and send the details privately.

---

## Rotation and revocation

Rotate a secret when:

- it may have leaked, even without proof
- a person who knew it leaves, or changes to a role that no longer needs it
- a decryption or signing key is lost or exposed

How:

1. **Rotate the value first**, then clean up the place it leaked. Removing it from git history does not help, because it has been copied.
2. Deploy the new value, so running services stop accepting the old one. A rotated secret that has not been deployed has not been rotated.
3. Revoke the old credential at the provider. Removing it from our files does not invalidate it.
4. Record the rotation on the private ticket.

Removing a person's access to the encrypted infrastructure secrets is not enough on its own. They may already hold copies of what they could read, so rotate the values as well.

Keep a recovery path for the decryption keys that does not depend on one person or one laptop, and store it separately from the operator keys.

---

## Responsibilities

- **Everyone:** keep secrets in the approved places, report a suspected leak at once.
- **DevOps:** operate the encrypted secrets, rotate values, grant and remove collection access.
- **Tech Lead:** approve new places or tools for secrets.

---

## Open Points

- [ ] Decide a rotation schedule for long-lived credentials; today rotation happens on an event only.
- [ ] List which collections exist and which roles can reach each one, in the private register.
- [ ] Confirm which repositories besides the website and infrastructure run a secret scanner, and add it where missing.
- [ ] Confirm the recommended two-factor method for the password manager.

---

## References

- [Information Security Policy](Security--Information-Security-Policy)
- [Access Control & IAM Matrix](Security--Access-Control-And-IAM-Matrix)
- [Incident & Vulnerability Management](Security--Incident-And-Vulnerability-Management)
- [DevOps & Infrastructure](DevOps--Infrastructure)
- [Deployment - Production](DevOps--Deployment-Production)
- [Local Development Setup](Onboarding--Local-Development-Setup)

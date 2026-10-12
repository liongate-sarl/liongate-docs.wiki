## Purpose

State what is meant to be backed up, the recovery objectives, and how a restore is proven, so nobody relies on a backup that has not been tested.

---

## Overview

> [!WARNING]
> **Treat the objectives below as targets, not guarantees.** The backup service is not yet confirmed live, and a restore has not been proven on the production host. Until DevOps confirms both, do not promise a recovery time or point to a customer or stakeholder. Current status and open items are tracked in the private infrastructure repository.

This wiki is public, so it states the policy and the objectives and leaves configuration, locations and the state of individual controls to the private runbooks.

| | Policy |
| --- | --- |
| PostgreSQL databases | Backed up daily, one dump per database |
| Odoo attachments | Backed up weekly |
| Retention | 14 daily, 8 weekly and 6 monthly copies |
| Destination | A separate backup server, reached over the private network, never the production disk alone |
| Recovery point objective (RPO) | About 24 hours |
| Recovery time objective (RTO) | Under 1 hour for the restore itself |
| Proof | A monthly restore drill into an isolated, throwaway database |

The rebuild around a restore (provisioning, configuration, DNS, certificates) is not inside that hour and has never been timed.

---

## Prerequisites

- DevOps access to the production host and the infrastructure code.
- The keys that decrypt the infrastructure secrets, held outside the repository and outside the host. Without them nothing can be reconfigured. See [Secret Management Guidelines](Security--Secret-Management-Guidelines).

---

## Rules

- **A backup that has never been restored is a hypothesis.** The restore drill is what proves a backup, not the backup job reporting success.
- **A second copy must live somewhere that does not share the production failure.** A backup on the same account and provider survives a lost server, not a lost account.
- **Backups must be protected.** Only DevOps can read, change or delete them, and the production host must not be able to delete its own backups once that control is available.
- **Backups are checked before they are trusted.** Each dump is verified before it is shipped, the repository is checked on a schedule, and a stale backup raises an alert.
- **Restores never target production directly.** Restore into an isolated database, inspect it, then promote it deliberately.

---

## Restore

The restore drill loads the dumps into an isolated, network-less database and reads rows back to validate them:

```bash
make restore                    # the database, into a throwaway
make restore TARGET=filestore   # the attachments
make restore TARGET=all         # both
```

Bringing a database back for real is a separate, manual step described in the private disaster-recovery runbook. If the whole host is lost, rebuild it from the repository under the same inventory name and then restore.

Record each real drill here: date, what was restored, rows or files recovered, and the measured time against the one-hour objective.

---

## Troubleshooting

| Issue | Possible cause | Solution |
| --- | --- | --- |
| A backup alert fires | A job failed or a backup is stale | Tell DevOps; do not silence it |
| A restore refuses to run | The repository path does not match the host name | Keep the same inventory host name when rebuilding |
| Secrets cannot be decrypted | The decryption key is missing | Retrieve it from the password manager |

---

## Open Points

- [ ] DevOps confirms the backup service is live, and records the first restore drill on the production host.
- [ ] Decide on a second copy outside the hosting provider account.

---

## References

- [DevOps & Infrastructure](DevOps--Infrastructure)
- [Deployment - Production](DevOps--Deployment-Production#rolling-back)
- [Operations: Incident Playbooks](Operations--Incident-Playbooks-And-Runbooks)
- [Security: Incident & Vulnerability Management](Security--Incident-And-Vulnerability-Management)

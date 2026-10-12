## Purpose

State what is backed up today, what is designed but not running, how a restore works, and what has been tested, so nobody relies on a backup that does not exist.

---

## Overview

> [!WARNING]
> **No application backups run today.** The backup job (restic) has been switched off since 2026-09-24 because the backup server, B1, has not been bought. Nothing copies the PostgreSQL databases or the Odoo attachments off the production host. The only protection that may exist is OVHcloud's automated VPS backup, which restores a whole server to a point in time and cannot bring back one dropped table. **To confirm** with DevOps whether that backup is enabled and how far back it goes.

The sections below describe the design that will run once B1 exists. A restore has not been run on the live host.

| | Today | Designed |
| --- | --- | --- |
| PostgreSQL | Not backed up | Daily and weekly dumps, one per database |
| Odoo attachments (filestore) | Not backed up | Weekly |
| Destination | None | Restic REST server on B1, over the WireGuard overlay |
| Retention | n/a | 14 daily, 8 weekly, 6 monthly |
| Restore tested | No | Monthly drill into a throwaway container |
| RPO | Unknown | About 24 hours (the last daily dump) |
| RTO | Unknown | Under 1 hour for the restore alone |

The rebuild around a restore (provisioning, configuration, DNS, certificates) is not inside that hour and has never been timed.

---

## Prerequisites

- DevOps access to the production host and the infrastructure code.
- The age private keys, kept in Bitwarden and offline. Without them the encrypted secrets are unreadable and nothing can be reconfigured.
- For the designed backups: B1 provisioned and `restic_enabled` set to `true`.

---

## The design, and its limits

- **Where backups land.** B1 is a second machine in the same datacenter, with the same provider and the same account. It survives a lost host. It does not survive a lost account, a lost region or a billing dispute, so it is not an off-site copy.
- **Encryption.** Restic repositories are always encrypted, but the estate uses an empty password so that no secret has to be escrowed. The bytes are ciphertext and the key is one anyone can supply. Access control is the REST server's per-host login, not encryption. Do not describe the backups as protected against someone who can read B1.
- **Append-only.** Off. A compromised production host could delete its own backups. Turning it on is the cheapest improvement once the backups run.
- **Space.** B1 has 40 GB. The monthly retention is the first thing to lower if it fills.
- **Checks.** A weekly repository check, a check of each dump before it is shipped, and freshness alerts.

The full design is in [`backup-restore.md`](https://github.com/liongate-sarl/liongate-infra/blob/main/docs/backup-restore.md).

---

## Restore

The restore drill loads the dumps into a throwaway PostgreSQL container with no network, so it cannot touch production. It reads rows back to validate them.

```bash
make restore                    # the database, into a throwaway
make restore TARGET=filestore   # the attachments
make restore TARGET=all         # both
```

These commands need the backups to exist, so they cannot run until restic is enabled. Bringing a database back for real is deliberately a separate, manual promotion, described in the disaster-recovery runbook: restore into the throwaway, look at what came back, then promote it.

If the whole host is lost, follow [`disaster-recovery.md`](https://github.com/liongate-sarl/liongate-infra/blob/main/docs/disaster-recovery.md). The host must be rebuilt with the same inventory hostname (`p1-prod`), because the backup repository is named after it.

---

## What has been tested

| Test | Result |
| --- | --- |
| Backup, check, prune and restore against a real PostgreSQL and Docker volume (`make test-restic`) | Passes; a small test database restores in seconds. This says the mechanism works, not how long a real restore takes |
| Restore on the production host with production data | **Not done** |
| Rebuild of a lost host from the repository | **Not done** |

Record the first real drill here: date, host, rows restored, measured time against the one-hour objective.

---

## Troubleshooting

| Issue | Possible cause | Solution |
| --- | --- | --- |
| No backup alert, and no backup | Backups are switched off, so no job runs and no freshness alert can fire | Silence is not health here; tell DevOps if anyone relies on a backup |
| `restic_repository … does not name this host` | A replacement host got a different inventory name | Keep the name `p1-prod` |
| Secrets cannot be decrypted | The age key is missing | Fetch it from Bitwarden |
| Repository fills up | 40 GB on B1 | Lower `restic_keep_monthly`, then check `liongate_backup_repository_bytes` |

---

## Open Points

- [ ] **To confirm with DevOps:** whether OVHcloud's automated VPS backup is on, its retention, and who can restore from it.
- [ ] Buy B1, enable restic, and run the first restore drill on the live host. This is the largest gap in the estate.
- [ ] Decide on a second copy outside the OVHcloud account.
- [ ] Decide whether to keep the empty restic password or set one and escrow it.

---

## References

- [DevOps & Infrastructure](DevOps--Infrastructure)
- [Deployment - Production](DevOps--Deployment-Production#rolling-back)
- [Operations: Incident Playbooks](Operations--Incident-Playbooks-And-Runbooks)
- [`backup-restore.md`](https://github.com/liongate-sarl/liongate-infra/blob/main/docs/backup-restore.md), [`disaster-recovery.md`](https://github.com/liongate-sarl/liongate-infra/blob/main/docs/disaster-recovery.md)

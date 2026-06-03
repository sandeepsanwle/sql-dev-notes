# Backup & Recovery

## Difficulty Level

* Advanced

## 1. Basic Definition

**Backup** is creating copies of database data to restore after loss; **recovery** is restoring the database to a correct state after failure. Key metrics are **RPO** (Recovery Point Objective — max acceptable data loss) and **RTO** (Recovery Time Objective — max acceptable downtime).

## 2. Simple Explanation

Backups are your safety net. If a server dies, data is corrupted, or someone runs a bad `DELETE`, backups let you restore. Good strategy answers: "How much data can we lose?" (RPO) and "How fast must we be back?" (RTO).

## 3. Why It Is Used

* To recover from **hardware failure, corruption, human error, ransomware**.
* To meet **compliance/retention** requirements.
* To enable safe migrations and environment cloning.

## 4. Key Points

| Backup type | Description |
|-------------|-------------|
| **Full** | Complete copy of the database |
| **Incremental** | Only changes since the last backup |
| **Differential** | Changes since the last full backup |
| **Logical** | SQL dump (`pg_dump`, `mysqldump`) — portable, slower |
| **Physical** | File/block-level copy — fast, version-specific |

* **PITR (Point-In-Time Recovery)**: full backup + WAL/binlog replay to any moment.
* **3-2-1 rule**: 3 copies, 2 media types, 1 offsite.
* **Test restores** — an untested backup is not a backup.

## 5. Syntax

```bash
# PostgreSQL logical
pg_dump -Fc app > app.dump
pg_restore -d app app.dump

# MySQL logical
mysqldump app > app.sql
mysql app < app.sql

# Physical base backup (PITR foundation)
pg_basebackup -D /backup -Fp -Xs -P
```

## 6. Example

```text
Strategy for a critical OLTP DB:
  - Nightly full physical backup
  - Continuous WAL archiving (enables PITR, RPO ~ seconds)
  - Replica for fast failover (low RTO)
  - Weekly tested restore into staging
  - Offsite/object-storage copies (3-2-1)
```

## 7. Real World Use Case

* Recovering to 2 minutes before an accidental `DELETE` via PITR.
* Restoring a corrupted database from last night's full + WAL replay.
* Spinning up a staging clone from production backups.

## 8. Interview Questions

1. **Q:** What are RPO and RTO?
   **A:** RPO = maximum acceptable data loss (how far back); RTO = maximum acceptable downtime (how fast to recover).
2. **Q:** Full vs incremental vs differential?
   **A:** Full = everything; incremental = changes since last backup (any type); differential = changes since last full.
3. **Q:** What is point-in-time recovery?
   **A:** Restoring a base backup then replaying transaction logs (WAL/binlog) to a precise moment.
4. **Q:** Is replication a substitute for backups?
   **A:** No — replication copies mistakes instantly; backups protect against logical errors and corruption.
5. **Q:** Why test restores?
   **A:** Backups can be silently broken; only a successful restore proves recoverability and measures RTO.

## 9. Common Mistakes

* ❌ Never testing restores.
* ❌ Relying on replication alone as "backup."
* ❌ Storing backups only on the same machine/region.
* ❌ No retention policy or offsite copy.

## 10. Advanced Notes

* Continuous WAL archiving + base backups (tools: pgBackRest, Barman, WAL-G, Percona XtraBackup) give low RPO with PITR.
* Snapshot-based backups (cloud volume snapshots) are fast but ensure they're crash-consistent / quiesced.
* Encrypt and integrity-check backups; ransomware-resistant immutable/offline copies are increasingly standard.
* Document and rehearse the **disaster recovery runbook** — recovery is a process, not just a file.

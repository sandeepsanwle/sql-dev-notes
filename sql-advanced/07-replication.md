# Replication

## Difficulty Level

* Advanced

## 1. Basic Definition

**Replication** is the process of copying data from a **primary (master)** database to one or more **replica (standby/secondary)** databases, providing high availability, read scaling, and disaster recovery.

## 2. Simple Explanation

Replication keeps extra synchronized copies of your database. If the main server dies, a replica takes over (failover). Replicas can also serve read queries, spreading the load.

## 3. Why It Is Used

* **High availability**: failover if the primary fails.
* **Read scaling**: offload reads to replicas.
* **Disaster recovery / backups** from a replica without loading the primary.
* **Geo-distribution**: replicas close to users.

## 4. Key Points

| Mode | Behavior |
|------|----------|
| **Synchronous** | Primary waits for replica to confirm — no data loss, higher latency |
| **Asynchronous** | Primary doesn't wait — fast, but replicas may lag (possible data loss on failover) |

| Topology | Description |
|----------|-------------|
| **Primary–Replica** | One writer, many readers |
| **Multi-Primary** | Multiple writers (conflict resolution needed) |

* **Replication lag**: replicas can be slightly behind → **stale reads**.
* Writes go to the primary; reads can go to replicas (read/write splitting).
* Methods: statement-based, row-based, or **WAL/log shipping** (physical/logical).

## 5. Syntax

```sql
-- PostgreSQL logical replication (publisher side)
CREATE PUBLICATION my_pub FOR ALL TABLES;
-- Subscriber side
CREATE SUBSCRIPTION my_sub
    CONNECTION 'host=primary dbname=app user=rep'
    PUBLICATION my_pub;
```

## 6. Example

```text
            writes
 App ─────────────────► Primary (writer)
   │                       │  async/sync replication
   │ reads                 ▼
   └──────────────► Replica 1, Replica 2 (readers)
```

## 7. Real World Use Case

* Read-heavy web apps serving reads from replicas.
* Cross-region replicas for low-latency global reads.
* Automatic failover (Patroni, Aurora, RDS Multi-AZ) for uptime.

## 8. Interview Questions

1. **Q:** Synchronous vs asynchronous replication?
   **A:** Synchronous waits for replica acknowledgment (no data loss, slower writes); asynchronous doesn't (faster, risk of losing recent writes on failover).
2. **Q:** What is replication lag and why does it matter?
   **A:** The delay before a replica reflects the primary's writes; it causes stale reads (a user may not see their own recent write).
3. **Q:** How do you handle read-your-own-writes with replicas?
   **A:** Route that user's reads to the primary temporarily, use sticky sessions, or wait for replica catch-up (LSN tracking).
4. **Q:** Primary–replica vs multi-primary?
   **A:** Single writer (simpler, no write conflicts) vs multiple writers (higher write availability but needs conflict resolution).
5. **Q:** Replication vs backup?
   **A:** Replication is live redundancy (a dropped table replicates too!); backups are point-in-time copies for recovery from logical errors.

## 9. Common Mistakes

* ❌ Treating replicas as backups (a bad `DELETE` propagates instantly).
* ❌ Ignoring lag and serving stale data where freshness matters.
* ❌ Sending writes to a read replica.

## 10. Advanced Notes

* **Failover** requires promoting a replica and redirecting traffic; automate it and fence the old primary to avoid split-brain.
* **Quorum/consensus** (Raft/Paxos) underpins HA in distributed databases for consistent leader election.
* Logical replication enables selective tables, cross-version upgrades, and CDC pipelines; physical replication is byte-for-byte and lower overhead.
* Cascading replicas and delayed replicas (intentional lag) help scale and protect against fat-finger deletes.

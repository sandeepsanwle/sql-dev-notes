# Isolation Levels

## Difficulty Level

* Advanced

## 1. Basic Definition

**Isolation levels** define how/when changes made by one transaction become visible to others, balancing **consistency** against **concurrency**. The SQL standard defines four: **Read Uncommitted, Read Committed, Repeatable Read, Serializable**.

## 2. Simple Explanation

Isolation levels are a dial: turn it up for more correctness (transactions act like they ran one at a time) but less concurrency; turn it down for more speed but risk of anomalies like reading half-finished data.

## 3. Why It Is Used

* To choose the right trade-off between **data correctness** and **performance**.
* To prevent specific concurrency anomalies as the workload requires.

## 4. Key Points — Read Phenomena & Levels

**Anomalies:**

| Phenomenon | Meaning |
|------------|---------|
| **Dirty read** | Reading another transaction's uncommitted changes |
| **Non-repeatable read** | Re-reading a row returns different values (someone updated it) |
| **Phantom read** | Re-running a query returns new/removed rows (someone inserted/deleted) |

**Levels (what they prevent):**

| Isolation Level | Dirty | Non-repeatable | Phantom |
|-----------------|:-----:|:--------------:|:-------:|
| Read Uncommitted | ❌ allowed | ❌ | ❌ |
| Read Committed | ✅ prevented | ❌ | ❌ |
| Repeatable Read | ✅ | ✅ prevented | ❌ (standard) |
| Serializable | ✅ | ✅ | ✅ prevented |

* **Defaults:** PostgreSQL & Oracle = Read Committed; MySQL InnoDB = Repeatable Read.
* InnoDB's Repeatable Read also blocks phantoms via **next-key locks**.

## 5. Syntax

```sql
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;
-- or per transaction:
BEGIN TRANSACTION ISOLATION LEVEL SERIALIZABLE;
  -- ... statements ...
COMMIT;
```

## 6. Example

```sql
-- Read Committed: each statement sees only committed data at statement start
BEGIN TRANSACTION ISOLATION LEVEL READ COMMITTED;
SELECT balance FROM accounts WHERE id = 1;   -- 100
-- (another transaction commits a change to id=1)
SELECT balance FROM accounts WHERE id = 1;   -- may now be 150 (non-repeatable read)
COMMIT;
```

## 7. Real World Use Case

* Most OLTP apps: **Read Committed** (good default balance).
* Financial reconciliation / inventory invariants: **Serializable** for strict correctness.
* Reports needing a stable snapshot: **Repeatable Read**.

## 8. Interview Questions

1. **Q:** Name the four isolation levels.
   **A:** Read Uncommitted, Read Committed, Repeatable Read, Serializable.
2. **Q:** Dirty vs non-repeatable vs phantom read?
   **A:** Dirty = reading uncommitted data; non-repeatable = same row changes on re-read; phantom = result set gains/loses rows on re-read.
3. **Q:** Default isolation in PostgreSQL and MySQL?
   **A:** PostgreSQL = Read Committed; MySQL InnoDB = Repeatable Read.
4. **Q:** What does Serializable guarantee?
   **A:** Transactions behave as if executed one at a time (some serial order), preventing all three anomalies.
5. **Q:** Cost of higher isolation?
   **A:** More locking/aborts (serialization failures), reduced concurrency and throughput.

## 9. Common Mistakes

* ❌ Assuming the default level prevents all anomalies.
* ❌ Using Serializable everywhere and suffering throughput/abort issues.
* ❌ Not handling **serialization failure** errors (must retry) under Serializable/SSI.

## 10. Advanced Notes

* PostgreSQL implements Serializable via **SSI (Serializable Snapshot Isolation)** — optimistic, may abort transactions with a serialization error to retry.
* "Repeatable Read" in PostgreSQL = snapshot isolation (prevents phantoms differently than the standard via MVCC snapshots).
* **Write skew** is a subtle anomaly allowed under snapshot isolation but prevented by Serializable — relevant for invariant-protecting business rules.

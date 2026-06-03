# ACID Properties

## Difficulty Level

* Intermediate → Advanced

## 1. Basic Definition

**ACID** is the set of four properties guaranteeing reliable database transactions: **Atomicity**, **Consistency**, **Isolation**, and **Durability**.

## 2. Simple Explanation

ACID is the database's promise that your data stays correct even during crashes, concurrent access, and partial failures. A money transfer either fully happens or not at all (atomic), never leaves the system in an invalid state (consistent), isn't corrupted by other concurrent transactions (isolated), and survives a power cut once committed (durable).

## 3. Why It Is Used

* To protect **critical data** (money, orders, inventory).
* To prevent **partial updates** and **corruption**.
* To make concurrent access **safe**.

## 4. Key Points

| Property | Guarantee |
|----------|-----------|
| **Atomicity** | All operations in a transaction succeed, or none do (all-or-nothing). |
| **Consistency** | A transaction moves the DB from one valid state to another (constraints hold). |
| **Isolation** | Concurrent transactions don't interfere; results equal some serial order. |
| **Durability** | Once committed, changes survive crashes (persisted to disk/WAL). |

* Implemented via **write-ahead logging (WAL)**, **locks/MVCC**, and **constraints**.
* NoSQL systems often relax these (BASE: Basically Available, Soft state, Eventual consistency).

## 5. Syntax

```sql
BEGIN;                                  -- start transaction
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT;                                 -- atomic + durable; ROLLBACK to undo
```

## 6. Example

```sql
-- Atomicity in action: if the second update fails, the first is undone
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
-- crash / error here
UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT;   -- both apply together, or ROLLBACK leaves balances unchanged
```

## 7. Real World Use Case

* Bank transfers (debit + credit must both happen).
* Order placement (create order + decrement stock + charge payment).
* Any multi-step operation that must be all-or-nothing.

## 8. Interview Questions

1. **Q:** What does ACID stand for?
   **A:** Atomicity, Consistency, Isolation, Durability.
2. **Q:** Explain atomicity with an example.
   **A:** A transfer debits one account and credits another; atomicity ensures both happen or neither — no money lost or created.
3. **Q:** How is durability achieved?
   **A:** Committed changes are written to a durable write-ahead log/disk so they survive crashes.
4. **Q:** What does isolation prevent?
   **A:** Concurrency anomalies (dirty/non-repeatable/phantom reads) so transactions don't corrupt each other.
5. **Q:** ACID vs BASE?
   **A:** ACID prioritizes strong consistency (relational DBs); BASE prioritizes availability and eventual consistency (many NoSQL/distributed systems).

## 9. Common Mistakes

* ❌ Assuming individual statements are enough — multi-step logic needs an explicit transaction.
* ❌ Confusing "Consistency" (ACID, constraint validity) with the CAP theorem's consistency (replica agreement) — they're different.
* ❌ Long-running transactions holding locks and hurting concurrency.

## 10. Advanced Notes

* Atomicity & durability rely on **WAL/redo logs** and `fsync`; durability can be tuned (e.g., `synchronous_commit`, group commit) trading safety for throughput.
* Isolation is enforced via **locking** or **MVCC** (PostgreSQL/InnoDB use MVCC so readers don't block writers).
* In distributed systems, full ACID across nodes requires protocols like **2PC**/consensus (Paxos/Raft); many systems choose weaker models for availability (CAP trade-off).

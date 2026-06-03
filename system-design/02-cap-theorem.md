# CAP Theorem & Consistency Models

## Difficulty Level

* Advanced

## 1. Basic Definition

The **CAP theorem** states that a distributed data store can provide at most **two** of three guarantees simultaneously during a network partition: **Consistency**, **Availability**, and **Partition tolerance**. Since partitions are unavoidable, real systems choose between **C** and **A** when one occurs.

## 2. Simple Explanation

When network links between servers break (a partition), you must choose: either refuse some requests to keep all nodes in agreement (consistency) or keep serving requests that might return stale data (availability). You can't have both during the partition.

## 3. Why It Is Used

To reason about trade-offs in distributed databases and set correct expectations for consistency and uptime.

## 4. Key Points

| Letter | Meaning |
|--------|---------|
| **C** | Consistency — every read sees the latest write (all nodes agree) |
| **A** | Availability — every request gets a (non-error) response |
| **P** | Partition tolerance — system keeps working despite dropped network messages |

* **P is mandatory** in distributed systems → the real choice is **CP vs AP**.
* **CP** (consistency over availability): e.g., HBase, MongoDB (default-ish), traditional RDBMS clusters — may reject requests during partition.
* **AP** (availability over consistency): e.g., Cassandra, DynamoDB — stay up, may serve stale data, reconcile later.
* **PACELC** extends CAP: *else* (no partition) trade **L**atency vs **C**onsistency.

## 5. Syntax

Conceptual. Tunable consistency example (Cassandra/Dynamo-style):

```text
Quorum: R + W > N  -> strong consistency
  N = replicas, W = write acks required, R = read acks required
e.g., N=3, W=2, R=2 -> strongly consistent reads
      N=3, W=1, R=1 -> highly available, eventually consistent
```

## 6. Example

```text
Bank balance (CP): during a partition, better to reject a transfer than risk
double-spend -> choose consistency.

Social media likes (AP): during a partition, keep accepting likes; a slightly
stale count is fine -> choose availability.
```

## 7. Real World Use Case

* Payments/inventory → lean CP (correctness critical).
* Shopping carts, feeds, metrics → lean AP (uptime critical, eventual consistency ok).

## 8. Interview Questions

1. **Q:** State the CAP theorem.
   **A:** During a network partition, a distributed store can guarantee at most two of Consistency, Availability, and Partition tolerance — so it picks CP or AP.
2. **Q:** Why is P not really optional?
   **A:** Networks inevitably partition; a distributed system must tolerate it, so the real trade-off is C vs A.
3. **Q:** Give a CP and an AP example.
   **A:** CP: HBase / a strongly-consistent RDBMS cluster. AP: Cassandra / DynamoDB.
4. **Q:** What is eventual consistency?
   **A:** Replicas converge to the same value over time; reads may be temporarily stale.
5. **Q:** What does PACELC add?
   **A:** Even without partitions (Else), there's a Latency vs Consistency trade-off.

## 9. Common Mistakes

* ❌ Thinking you must permanently pick two of three (the trade-off is *during partitions*).
* ❌ Confusing CAP's "Consistency" (linearizability) with ACID's "Consistency" (constraint validity).
* ❌ Assuming AP systems are "broken" — eventual consistency is a deliberate, valid choice.

## 10. Advanced Notes

* Quorum tuning (`R + W > N`) lets Dynamo-style systems dial consistency per operation.
* Consistency models form a spectrum: strong/linearizable → sequential → causal → eventual.
* Conflict resolution in AP systems uses vector clocks, last-write-wins, or CRDTs.
* Spanner achieves global strong consistency using synchronized clocks (TrueTime) — engineering around CAP's practical limits.

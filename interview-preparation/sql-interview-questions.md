# SQL Interview Questions (with Answers)

> 50+ questions from beginner to advanced. Try answering before reading the answer.

## 🟢 Beginner

1. **What is SQL?**
   A standardized declarative language to define, manipulate, and query data in relational databases.

2. **DBMS vs RDBMS?**
   RDBMS stores data in related tables with keys and supports the relational model, JOINs, and ACID; a plain DBMS may not.

3. **What is a primary key?**
   A column (or set) uniquely identifying each row; unique and NOT NULL; one per table.

4. **Primary key vs unique key?**
   One primary key per table (NOT NULL); many unique keys allowed (may permit one NULL).

5. **What is a foreign key?**
   A column referencing another table's primary key, enforcing referential integrity.

6. **DELETE vs TRUNCATE vs DROP?**
   `DELETE` removes rows (DML, filterable, rollback-able); `TRUNCATE` removes all rows fast (DDL, resets identity); `DROP` removes the table entirely.

7. **WHERE vs HAVING?**
   `WHERE` filters rows before grouping; `HAVING` filters groups after aggregation.

8. **What does GROUP BY do?**
   Groups rows sharing values and produces one summary row per group (with aggregates).

9. **What is a NULL?**
   An unknown/missing value; use `IS NULL`/`IS NOT NULL` to test it (not `=`).

10. **DISTINCT — what does it apply to?**
    The entire select list (dedupes on the full row combination).

11. **What are aggregate functions?**
    `COUNT`, `SUM`, `AVG`, `MIN`, `MAX` — they summarize multiple rows into one value.

12. **COUNT(*) vs COUNT(column)?**
    `COUNT(*)` counts all rows; `COUNT(column)` counts non-NULL values.

13. **What is the logical order of SQL execution?**
    FROM → WHERE → GROUP BY → HAVING → SELECT → DISTINCT → ORDER BY → LIMIT.

14. **Why can't you use a SELECT alias in WHERE?**
    `WHERE` executes before `SELECT`, so the alias doesn't exist yet (use it in ORDER BY).

15. **What is a constraint? Name a few.**
    A rule enforcing data validity: NOT NULL, UNIQUE, PRIMARY KEY, FOREIGN KEY, CHECK, DEFAULT.

## 🟡 Intermediate

16. **Explain all JOIN types.**
    INNER (matches in both), LEFT (all left + matches), RIGHT (all right + matches), FULL (all from both), CROSS (Cartesian), SELF (table to itself).

17. **How do you find rows in A with no match in B?**
    `A LEFT JOIN B ... WHERE B.key IS NULL`, or `NOT EXISTS`.

18. **Subquery vs CTE?**
    Both nest queries; CTEs (`WITH`) are more readable, reusable in one statement, and support recursion.

19. **What is a correlated subquery?**
    A subquery referencing the outer query, logically evaluated per outer row.

20. **IN vs EXISTS?**
    `IN` compares against a value list; `EXISTS` checks existence and short-circuits — often better for correlated checks.

21. **NOT IN pitfall?**
    If the subquery returns a NULL, `NOT IN` returns no rows; use `NOT EXISTS`.

22. **UNION vs UNION ALL?**
    `UNION` removes duplicates (sort/hash cost); `UNION ALL` keeps all rows and is faster.

23. **What is a window function? Example?**
    A per-row calculation over a window without collapsing rows, e.g., `ROW_NUMBER() OVER (PARTITION BY dept ORDER BY salary DESC)`.

24. **ROW_NUMBER vs RANK vs DENSE_RANK?**
    ROW_NUMBER always unique; RANK leaves gaps after ties (1,1,3); DENSE_RANK no gaps (1,1,2).

25. **What is a view? Materialized view?**
    A view is a stored query (no data, always fresh); a materialized view stores results (fast reads, needs refreshing).

26. **How do you get "top N per group"?**
    `ROW_NUMBER() OVER (PARTITION BY g ORDER BY x DESC)` in a CTE, then filter `rn <= N`.

27. **What is normalization? Why?**
    Structuring tables to remove redundancy and anomalies (1NF→BCNF); improves integrity.

28. **2NF vs 3NF?**
    2NF removes partial dependencies on a composite key; 3NF removes transitive (non-key→non-key) dependencies.

29. **When denormalize?**
    Read-heavy workloads where joins are the bottleneck; accept redundancy + sync cost for speed.

30. **How to model many-to-many?**
    A junction table with foreign keys to both entities.

## 🔴 Advanced

31. **What is an index and its trade-off?**
    A structure for fast lookups; speeds reads but slows writes and uses storage.

32. **B-Tree vs Hash index?**
    B-Tree: equality, ranges, sorting (default); Hash: equality only, ~O(1).

33. **Clustered vs non-clustered index?**
    Clustered defines physical row order (one per table); non-clustered is a separate structure with pointers (many).

34. **What is a covering index?**
    An index containing all columns a query needs → index-only scan, no table access.

35. **Leftmost prefix rule?**
    A composite index `(a,b,c)` serves queries on prefixes `a`, `(a,b)`, `(a,b,c)` — not `b` alone.

36. **What makes a query non-sargable?**
    Wrapping an indexed column in a function or leading wildcard `LIKE '%x'` — prevents index use.

37. **Explain ACID.**
    Atomicity (all-or-nothing), Consistency (valid states), Isolation (no interference), Durability (survives crashes).

38. **Name the isolation levels and anomalies.**
    Read Uncommitted, Read Committed, Repeatable Read, Serializable; anomalies: dirty, non-repeatable, phantom reads.

39. **What is a deadlock and how to prevent it?**
    A cyclic lock wait; prevent via consistent lock ordering, short transactions, indexing, and retry logic.

40. **Optimistic vs pessimistic locking?**
    Pessimistic locks rows up front (`FOR UPDATE`); optimistic checks a version at write time and retries on conflict.

41. **Partitioning vs sharding?**
    Partitioning splits a table within one server; sharding distributes data across servers.

42. **What is replication lag and how to handle stale reads?**
    Delay before replicas reflect the primary; handle via read-from-primary for own writes, sticky sessions, or LSN waits.

43. **How do you optimize a slow query?**
    `EXPLAIN ANALYZE` → add/adjust indexes, make predicates sargable, avoid `SELECT *`, filter early, fix join order/stats.

44. **Why is OFFSET pagination slow and what's better?**
    It scans/discards skipped rows; use keyset pagination (`WHERE id > last ORDER BY id LIMIT n`).

45. **How do you prevent SQL injection?**
    Parameterized/prepared statements, least privilege, input validation — never string concatenation.

46. **What is MVCC?**
    Multi-Version Concurrency Control — readers see a consistent snapshot without blocking writers (PostgreSQL/InnoDB).

47. **Difference between OLTP and OLAP?**
    OLTP = many small transactions (normalized); OLAP = analytical queries on large data (denormalized/star schema).

48. **Star vs snowflake schema?**
    Star = denormalized dimensions (fewer joins); snowflake = normalized dimensions (less redundancy, more joins).

49. **What is a CTE used for besides readability?**
    Recursion (`WITH RECURSIVE`) for hierarchies/graph traversal.

50. **How do you find duplicate rows?**
    `GROUP BY cols HAVING COUNT(*) > 1`.

51. **Difference between scalar and table-valued function?**
    Scalar returns one value; table-valued returns a result set usable in FROM.

52. **What is write skew?**
    An anomaly allowed under snapshot isolation but prevented by Serializable — two transactions read overlapping data and make conflicting writes.

## 💻 Practical Query Challenges

- **2nd highest salary:** `SELECT MAX(salary) FROM emp WHERE salary < (SELECT MAX(salary) FROM emp);` or `DENSE_RANK`.
- **Nth highest:** `... WHERE rnk = N` using `DENSE_RANK() OVER (ORDER BY salary DESC)`.
- **Running total:** `SUM(amount) OVER (ORDER BY date)`.
- **Department-wise top earner:** `ROW_NUMBER() OVER (PARTITION BY dept ORDER BY salary DESC) = 1`.
- **Delete duplicates keeping one:** use `ROW_NUMBER()` in a CTE and delete rows where `rn > 1`.

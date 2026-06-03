# Clustered vs Non-clustered Index

## Difficulty Level

* Advanced

## 1. Basic Definition

A **clustered index** determines the **physical order** of rows in the table — the table data *is* the index leaf. A **non-clustered (secondary) index** is a separate structure that stores indexed keys plus a **pointer** to the actual row.

## 2. Simple Explanation

A clustered index is like a dictionary where the words themselves are arranged in order — the data and the index are one. A non-clustered index is like a book's back-of-book index: a separate list pointing to page numbers. A table can have only **one** clustered index (one physical order) but many non-clustered ones.

## 3. Why It Is Used

* Clustered: fast range scans and primary-key lookups (data is co-located).
* Non-clustered: fast lookups on other columns without reordering the table.

## 4. Key Points

| Aspect | Clustered | Non-clustered |
|--------|-----------|----------------|
| Count per table | One | Many |
| Stores | Actual rows (sorted) | Key + row pointer |
| Lookup | Direct (data in leaf) | Extra step to fetch row |
| Order | Defines physical order | Independent |

* **InnoDB (MySQL):** the **primary key is the clustered index**; secondary indexes store the PK as the pointer.
* **PostgreSQL:** heap-organized — no clustered index by default; `CLUSTER` reorders once (not maintained). All PG indexes are effectively secondary.
* **SQL Server:** a table with a clustered index is "clustered"; otherwise a "heap."

## 5. Syntax

```sql
-- SQL Server
CREATE CLUSTERED INDEX ix_orders_id ON orders(order_id);
CREATE NONCLUSTERED INDEX ix_orders_customer ON orders(customer_id);

-- PostgreSQL one-time physical reorder by an index
CLUSTER orders USING idx_orders_date;
```

## 6. Example

```sql
-- InnoDB: choosing an auto-increment PK keeps inserts append-only (clustered order)
CREATE TABLE orders (
    order_id BIGINT AUTO_INCREMENT PRIMARY KEY,   -- clustered index
    customer_id INT,
    INDEX idx_customer (customer_id)              -- secondary (stores PK as pointer)
);
```

## 7. Real World Use Case

* Time-series tables clustered on a timestamp/id for fast range reads.
* Secondary indexes on email/status for lookups that don't need physical reordering.

## 8. Interview Questions

1. **Q:** How many clustered indexes can a table have?
   **A:** One — it defines the single physical row order.
2. **Q:** In InnoDB, what is the clustered index?
   **A:** The primary key; the table rows are stored in PK order.
3. **Q:** Why are InnoDB secondary index lookups potentially two-step?
   **A:** They store the PK, so a lookup finds the PK then fetches the row via the clustered index (unless covered).
4. **Q:** Does PostgreSQL have clustered indexes?
   **A:** Not maintained ones — it's heap-organized; `CLUSTER` reorders once but isn't kept up to date.
5. **Q:** Why does a random (UUIDv4) clustered key hurt inserts?
   **A:** Random insertion points cause page splits/fragmentation; sequential keys append cleanly.

## 9. Common Mistakes

* ❌ Assuming PostgreSQL maintains clustered order after `CLUSTER` (it doesn't).
* ❌ Using a wide or random clustered key in InnoDB, bloating every secondary index and fragmenting pages.
* ❌ Expecting multiple clustered indexes.

## 10. Advanced Notes

* In InnoDB, the clustered key is appended to every secondary index entry — keep the PK **narrow** (e.g., BIGINT, not a long string/UUID) to shrink all indexes.
* Index-organized tables (Oracle IOT) are the clustered-index concept generalized.
* Choosing the clustered key shapes IO patterns: cluster on the column you most often range-scan.

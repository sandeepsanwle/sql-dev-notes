# Stored Procedures

## Difficulty Level

* Intermediate

## 1. Basic Definition

A **stored procedure** is a precompiled, named set of SQL statements (and procedural logic) stored in the database and executed on demand via `CALL`/`EXEC`. It can accept `IN`, `OUT`, and `INOUT` parameters.

## 2. Simple Explanation

A stored procedure is like a function that lives inside the database. You write a block of SQL once, give it a name, and run it whenever you need — passing in parameters like you would to any function.

## 3. Why It Is Used

* To **encapsulate** business logic close to the data (fewer round trips).
* To **reuse** complex multi-step operations.
* To enforce **consistent** operations and improve security (grant execute, not table access).

## 4. Key Points

* Can contain control flow (`IF`, `LOOP`, `WHILE`), variables, and multiple statements.
* Parameters: `IN` (input), `OUT` (output), `INOUT` (both).
* Can perform DML and manage transactions.
* Called via `CALL proc(...)` (MySQL/PostgreSQL) or `EXEC` (SQL Server).
* Reduces network round trips vs sending many statements.

## 5. Syntax

```sql
-- MySQL
DELIMITER //
CREATE PROCEDURE add_order(IN cust_id INT, IN amt DECIMAL(10,2), OUT new_id INT)
BEGIN
    INSERT INTO orders (customer_id, amount, status, order_date)
    VALUES (cust_id, amt, 'pending', CURDATE());
    SET new_id = LAST_INSERT_ID();
END //
DELIMITER ;

CALL add_order(1, 250.00, @oid);
SELECT @oid;
```

## 6. Example

```sql
-- PostgreSQL procedure (transaction-capable)
CREATE PROCEDURE transfer_funds(from_acct INT, to_acct INT, amt NUMERIC)
LANGUAGE plpgsql AS $$
BEGIN
    UPDATE accounts SET balance = balance - amt WHERE id = from_acct;
    UPDATE accounts SET balance = balance + amt WHERE id = to_acct;
    COMMIT;
END; $$;

CALL transfer_funds(1, 2, 500);
```

## 7. Real World Use Case

* Money transfer (debit + credit atomically).
* Nightly batch jobs (archiving, recalculating balances).
* Complex order placement with validation and inventory updates.

## 8. Interview Questions

1. **Q:** Procedure vs function?
   **A:** Procedures perform actions (can do DML, manage transactions, return via OUT params) and are `CALL`ed; functions return a value and can be used inside queries.
2. **Q:** What are IN/OUT/INOUT parameters?
   **A:** IN passes a value in; OUT returns a value out; INOUT does both.
3. **Q:** Benefits of stored procedures?
   **A:** Fewer round trips, reusability, centralized logic, and security via execute permissions.
4. **Q:** Drawbacks?
   **A:** Business logic in the DB can be harder to version/test, less portable across engines, and can complicate scaling.
5. **Q:** Are stored procedures precompiled?
   **A:** Many engines cache/compile execution plans, improving repeated-call performance.

## 9. Common Mistakes

* ❌ Forgetting `DELIMITER` changes in MySQL clients, breaking multi-statement bodies.
* ❌ Putting too much business logic in the DB, hurting maintainability.
* ❌ Not handling errors/transactions, leaving partial updates.

## 10. Advanced Notes

* Each DB has its own procedural language: **PL/pgSQL** (PostgreSQL), **T-SQL** (SQL Server), **PL/SQL** (Oracle), MySQL's stored-program syntax.
* Procedures can cause **plan caching** issues ("parameter sniffing") in some engines.
* In microservice architectures, heavy use of stored procedures can couple services to the DB; weigh portability vs performance.

# Triggers

## Difficulty Level

* Intermediate → Advanced

## 1. Basic Definition

A **trigger** is a stored block of code that **automatically executes** in response to a data-modification event (`INSERT`, `UPDATE`, `DELETE`) on a table, either `BEFORE`, `AFTER`, or `INSTEAD OF` the event.

## 2. Simple Explanation

A trigger is a "when this happens, automatically do that" rule. For example: "whenever a row is updated, automatically record the old values in an audit table." You don't call it — the database fires it for you.

## 3. Why It Is Used

* **Auditing/logging** changes automatically.
* **Enforcing complex rules** that constraints can't express.
* **Maintaining derived data** (denormalized counts, timestamps).
* **Validation** before writes.

## 4. Key Points

* Timing: `BEFORE`, `AFTER`, (`INSTEAD OF` for views).
* Event: `INSERT`, `UPDATE`, `DELETE`.
* Access old/new values: `OLD.*` and `NEW.*` (MySQL/PostgreSQL); `inserted`/`deleted` tables (SQL Server).
* `FOR EACH ROW` (row-level) vs statement-level.
* Triggers run within the **same transaction** as the triggering statement.

## 5. Syntax

```sql
-- MySQL
CREATE TRIGGER trg_audit_update
AFTER UPDATE ON accounts
FOR EACH ROW
INSERT INTO accounts_audit (acct_id, old_balance, new_balance, changed_at)
VALUES (OLD.id, OLD.balance, NEW.balance, NOW());
```

## 6. Example

```sql
-- PostgreSQL: auto-update an updated_at column
CREATE FUNCTION set_updated_at() RETURNS TRIGGER
LANGUAGE plpgsql AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END; $$;

CREATE TRIGGER trg_set_updated
BEFORE UPDATE ON products
FOR EACH ROW EXECUTE FUNCTION set_updated_at();
```

## 7. Real World Use Case

* Audit trails for sensitive tables (who changed what, when).
* Maintain a denormalized `comment_count` on posts.
* Prevent invalid state transitions (e.g., can't ship a cancelled order).

## 8. Interview Questions

1. **Q:** BEFORE vs AFTER trigger?
   **A:** `BEFORE` runs before the row change (can modify `NEW` values / validate); `AFTER` runs after (good for auditing/cascading actions).
2. **Q:** What are OLD and NEW?
   **A:** Pseudo-records holding the row's values before (`OLD`) and after (`NEW`) the change.
3. **Q:** Row-level vs statement-level trigger?
   **A:** Row-level fires once per affected row; statement-level fires once per statement.
4. **Q:** Downsides of triggers?
   **A:** Hidden side effects, harder debugging, performance overhead, and potential cascading/recursive triggers.
5. **Q:** Do triggers run in the same transaction?
   **A:** Yes — if the trigger fails, the whole statement/transaction rolls back.

## 9. Common Mistakes

* ❌ Hidden business logic in triggers that surprises developers.
* ❌ Heavy logic in row-level triggers on bulk operations (slow).
* ❌ Recursive/cascading triggers causing loops.

## 10. Advanced Notes

* Triggers can call functions, fire other triggers (cascade), and even recurse — guard against infinite loops.
* `INSTEAD OF` triggers make non-updatable views updatable.
* For high-throughput auditing, change data capture (**CDC**, e.g., logical replication, Debezium) often scales better than triggers.
* Triggers are invisible to ORMs/app code — document them well to avoid "magic" behavior.

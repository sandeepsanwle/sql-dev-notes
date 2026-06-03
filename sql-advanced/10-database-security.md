# Database Security

## Difficulty Level

* Advanced

## 1. Basic Definition

**Database security** is the set of controls protecting data confidentiality, integrity, and availability — covering authentication, authorization, encryption, auditing, and protection against attacks like **SQL injection**.

## 2. Simple Explanation

It's everything that keeps your data safe: who can connect (authentication), what they can do (authorization/permissions), keeping data encrypted, logging access, and writing queries that hackers can't exploit.

## 3. Why It Is Used

* To prevent **data breaches** and unauthorized access.
* To meet **compliance** (GDPR, HIPAA, PCI-DSS).
* To protect **integrity** and maintain trust.

## 4. Key Points

| Control | Practice |
|---------|----------|
| **Authentication** | Strong credentials, SSO, certificate auth |
| **Authorization** | Least privilege via `GRANT`/`REVOKE`, roles |
| **SQL injection defense** | Parameterized queries / prepared statements |
| **Encryption in transit** | TLS/SSL connections |
| **Encryption at rest** | TDE / disk/column encryption |
| **Auditing** | Log access & changes |
| **Row/Column-level security** | Restrict visible rows/columns |
| **Network** | Firewalls, private subnets, no public exposure |

* **Principle of least privilege**: grant only what's needed.
* **Never** build SQL via string concatenation of user input.

## 5. Syntax

```sql
-- Least privilege: a read-only reporting role
CREATE ROLE reporting LOGIN PASSWORD '***';
GRANT SELECT ON ALL TABLES IN SCHEMA public TO reporting;
REVOKE INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public FROM reporting;

-- Row-level security (PostgreSQL)
ALTER TABLE orders ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON orders
    USING (tenant_id = current_setting('app.tenant_id')::int);
```

## 6. Example — SQL Injection

```python
# ❌ VULNERABLE: string concatenation
query = "SELECT * FROM users WHERE email = '" + user_input + "'"
# input: ' OR '1'='1  -> returns all users!

# ✅ SAFE: parameterized query
cursor.execute("SELECT * FROM users WHERE email = %s", (user_input,))
```

## 7. Real World Use Case

* Multi-tenant SaaS using row-level security so tenants only see their data.
* Read-only analyst roles with no write access.
* Encrypting PII columns and enforcing TLS for all connections.

## 8. Interview Questions

1. **Q:** What is SQL injection and how do you prevent it?
   **A:** Injecting malicious SQL via unsanitized input; prevent with parameterized queries/prepared statements (never string concatenation), plus least privilege and input validation.
2. **Q:** What is the principle of least privilege?
   **A:** Grant each user/role only the minimum permissions needed for its task.
3. **Q:** Encryption in transit vs at rest?
   **A:** In transit = TLS/SSL protects data over the network; at rest = encrypting stored data on disk.
4. **Q:** What is row-level security?
   **A:** Policies that restrict which rows a user can see/modify — key for multi-tenancy.
5. **Q:** How do GRANT and REVOKE work?
   **A:** `GRANT` gives privileges to roles/users; `REVOKE` removes them — the core of authorization.

## 9. Common Mistakes

* ❌ Building queries with string concatenation (injection risk).
* ❌ Using a superuser/root account for the application.
* ❌ Exposing the database to the public internet.
* ❌ Storing passwords in plaintext (always hash with bcrypt/argon2 — in the app, not the DB).

## 10. Advanced Notes

* Defense in depth: combine network isolation, IAM, encryption, RLS, auditing, and secrets management (Vault).
* Use **prepared statements** everywhere; ORMs help but raw query builders can still be vulnerable.
* **Dynamic data masking** and column-level encryption protect sensitive fields even from privileged users.
* Rotate credentials, monitor for anomalous access, and keep the database patched against CVEs.

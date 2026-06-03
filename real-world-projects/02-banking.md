# 🏦 Banking System Database

**Level:** Intermediate → Advanced
**Concepts:** ACID transactions, double-entry ledger, constraints, concurrency.

## ER Diagram

```mermaid
erDiagram
    CUSTOMER ||--o{ ACCOUNT : owns
    ACCOUNT ||--o{ LEDGER_ENTRY : has
    TRANSACTION ||--|{ LEDGER_ENTRY : "balances to zero"

    CUSTOMER { int customer_id PK }
    ACCOUNT  { int account_id PK
               int customer_id FK
               decimal balance
               string status }
    TRANSACTION { bigint txn_id PK
                  string type
                  timestamp created_at }
    LEDGER_ENTRY { bigint entry_id PK
                   bigint txn_id FK
                   int account_id FK
                   decimal amount }
```

## Schema (DDL)

```sql
CREATE TABLE customers (
    customer_id INT PRIMARY KEY,
    name        VARCHAR(120) NOT NULL,
    kyc_verified BOOLEAN DEFAULT FALSE
);

CREATE TABLE accounts (
    account_id  INT PRIMARY KEY,
    customer_id INT NOT NULL REFERENCES customers(customer_id),
    type        VARCHAR(20) CHECK (type IN ('checking','savings')),
    balance     DECIMAL(15,2) NOT NULL DEFAULT 0 CHECK (balance >= 0),
    status      VARCHAR(20) NOT NULL DEFAULT 'active',
    opened_at   TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE transactions (
    txn_id      BIGINT PRIMARY KEY,
    type        VARCHAR(20) NOT NULL,          -- transfer, deposit, withdrawal
    reference   VARCHAR(100),
    created_at  TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Double-entry: every transaction's entries must sum to zero
CREATE TABLE ledger_entries (
    entry_id    BIGINT PRIMARY KEY,
    txn_id      BIGINT NOT NULL REFERENCES transactions(txn_id),
    account_id  INT NOT NULL REFERENCES accounts(account_id),
    amount      DECIMAL(15,2) NOT NULL,         -- negative=debit, positive=credit
    created_at  TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_ledger_account ON ledger_entries(account_id, created_at);
CREATE INDEX idx_accounts_customer ON accounts(customer_id);
```

## Atomic Transfer (the core operation)

```sql
-- Move 500 from account 1 to account 2 — all-or-nothing
BEGIN;
  -- Lock both rows in a CONSISTENT ORDER (lowest id first) to avoid deadlocks
  SELECT balance FROM accounts WHERE account_id IN (1,2) ORDER BY account_id FOR UPDATE;

  UPDATE accounts SET balance = balance - 500 WHERE account_id = 1 AND balance >= 500;
  -- (app checks 1 row affected; else ROLLBACK: insufficient funds)
  UPDATE accounts SET balance = balance + 500 WHERE account_id = 2;

  INSERT INTO transactions (txn_id, type, reference) VALUES (9001, 'transfer', 'INV-1');
  INSERT INTO ledger_entries (entry_id, txn_id, account_id, amount) VALUES
    (1, 9001, 1, -500),
    (2, 9001, 2,  500);   -- sums to zero (double-entry)
COMMIT;
```

## Sample Queries

```sql
-- Account statement
SELECT le.created_at, t.type, le.amount
FROM ledger_entries le JOIN transactions t ON t.txn_id = le.txn_id
WHERE le.account_id = 1 ORDER BY le.created_at DESC;

-- Verify ledger integrity (every txn nets to zero)
SELECT txn_id, SUM(amount) AS net
FROM ledger_entries GROUP BY txn_id HAVING SUM(amount) <> 0;  -- should return 0 rows

-- Reconstruct balance from ledger (audit)
SELECT account_id, SUM(amount) AS computed_balance
FROM ledger_entries GROUP BY account_id;
```

## Optimization & Correctness Tips

- **ACID is non-negotiable** here — always wrap transfers in a transaction.
- **Lock in consistent order** (by account_id) to prevent deadlocks.
- Use a `CHECK (balance >= 0)` plus the conditional `UPDATE ... WHERE balance >= amount` to prevent overdrafts.
- **Double-entry ledger**: the balance is derivable from immutable ledger entries (auditability); never just overwrite balances without a corresponding ledger record.
- Consider `SERIALIZABLE` isolation (or careful locking) to prevent write skew on multi-account invariants.
- Never store money as `FLOAT` — always `DECIMAL`.

## Extend It

- Add `interest`, `loans`, `cards`, fraud flags, and daily limits.
- Add a `holds`/`authorizations` table for pending card transactions.

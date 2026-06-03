# 📦 Inventory Management Database

**Level:** Intermediate
**Concepts:** Stock movements ledger, suppliers, warehouses, reorder logic.

## ER Diagram

```mermaid
erDiagram
    SUPPLIER ||--o{ PURCHASE_ORDER : supplies
    PURCHASE_ORDER ||--|{ PO_ITEM : contains
    PRODUCT ||--o{ PO_ITEM : "ordered as"
    PRODUCT ||--o{ STOCK_MOVEMENT : moves
    WAREHOUSE ||--o{ STOCK_MOVEMENT : at

    PRODUCT { int product_id PK
              int reorder_level }
    STOCK_MOVEMENT { bigint movement_id PK
                     int product_id FK
                     int warehouse_id FK
                     int qty_change
                     string reason }
```

## Schema (DDL)

```sql
CREATE TABLE suppliers (
    supplier_id INT PRIMARY KEY,
    name        VARCHAR(120) NOT NULL,
    email       VARCHAR(255)
);

CREATE TABLE warehouses (
    warehouse_id INT PRIMARY KEY,
    name         VARCHAR(100),
    location     VARCHAR(120)
);

CREATE TABLE products (
    product_id    INT PRIMARY KEY,
    sku           VARCHAR(50) UNIQUE NOT NULL,
    name          VARCHAR(150) NOT NULL,
    reorder_level INT NOT NULL DEFAULT 10
);

-- Append-only ledger of stock changes (source of truth)
CREATE TABLE stock_movements (
    movement_id  BIGINT PRIMARY KEY,
    product_id   INT NOT NULL REFERENCES products(product_id),
    warehouse_id INT NOT NULL REFERENCES warehouses(warehouse_id),
    qty_change   INT NOT NULL,             -- + receipt, - shipment
    reason       VARCHAR(40) NOT NULL,     -- purchase, sale, adjustment, transfer
    created_at   TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE purchase_orders (
    po_id        INT PRIMARY KEY,
    supplier_id  INT REFERENCES suppliers(supplier_id),
    status       VARCHAR(20) DEFAULT 'open',
    created_at   TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE po_items (
    po_id        INT REFERENCES purchase_orders(po_id),
    product_id   INT REFERENCES products(product_id),
    qty          INT CHECK (qty > 0),
    unit_cost    DECIMAL(10,2),
    PRIMARY KEY (po_id, product_id)
);

CREATE INDEX idx_movements_product ON stock_movements(product_id, warehouse_id, created_at);
```

## Sample Queries

```sql
-- 1. Current stock per product per warehouse (derived from ledger)
SELECT product_id, warehouse_id, SUM(qty_change) AS on_hand
FROM stock_movements
GROUP BY product_id, warehouse_id;

-- 2. Products at or below reorder level
SELECT p.sku, p.name, COALESCE(s.on_hand,0) AS on_hand, p.reorder_level
FROM products p
LEFT JOIN (
    SELECT product_id, SUM(qty_change) AS on_hand
    FROM stock_movements GROUP BY product_id
) s ON s.product_id = p.product_id
WHERE COALESCE(s.on_hand,0) <= p.reorder_level;

-- 3. Stock movement history for a product
SELECT created_at, warehouse_id, qty_change, reason
FROM stock_movements WHERE product_id = 5 ORDER BY created_at DESC;

-- 4. Top suppliers by purchase value
SELECT s.name, SUM(pi.qty * pi.unit_cost) AS total_spent
FROM po_items pi
JOIN purchase_orders po ON po.po_id = pi.po_id
JOIN suppliers s ON s.supplier_id = po.supplier_id
GROUP BY s.name ORDER BY total_spent DESC;
```

## Optimization Tips

- Model stock as an **append-only ledger** (`stock_movements`) — auditable and concurrency-friendly; derive on-hand via `SUM`.
- For hot reads, maintain a denormalized `stock_levels` summary table updated by trigger/job.
- Index `(product_id, warehouse_id, created_at)` for history and current-stock queries.
- Use transactions when a sale both records a movement and updates any cached level.

## Extend It

- Add `stock_levels` materialized summary, batch/lot tracking, expiry dates, and transfer orders between warehouses.

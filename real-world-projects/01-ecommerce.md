# 🛒 E-commerce Database

**Level:** Beginner → Intermediate
**Concepts:** 1:N & M:N relationships, junction tables, inventory, order snapshots.

## ER Diagram

```mermaid
erDiagram
    CUSTOMER ||--o{ ORDERS : places
    ORDERS ||--|{ ORDER_ITEMS : contains
    PRODUCT ||--o{ ORDER_ITEMS : "appears in"
    CATEGORY ||--o{ PRODUCT : groups
    ORDERS ||--o| PAYMENT : "paid by"
    CUSTOMER ||--o{ ADDRESS : has

    CUSTOMER { int customer_id PK
               string email
               string name }
    ORDERS   { int order_id PK
               int customer_id FK
               string status
               decimal total }
    ORDER_ITEMS { int order_id FK
                  int product_id FK
                  int quantity
                  decimal unit_price }
    PRODUCT  { int product_id PK
               int category_id FK
               decimal price
               int stock }
```

## Schema (DDL)

```sql
CREATE TABLE categories (
    category_id  INT PRIMARY KEY,
    name         VARCHAR(100) NOT NULL
);

CREATE TABLE customers (
    customer_id  INT PRIMARY KEY,
    name         VARCHAR(100) NOT NULL,
    email        VARCHAR(255) UNIQUE NOT NULL,
    created_at   TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE addresses (
    address_id   INT PRIMARY KEY,
    customer_id  INT NOT NULL REFERENCES customers(customer_id),
    line1        VARCHAR(200),
    city         VARCHAR(80),
    country      VARCHAR(60),
    is_default   BOOLEAN DEFAULT FALSE
);

CREATE TABLE products (
    product_id   INT PRIMARY KEY,
    category_id  INT REFERENCES categories(category_id),
    name         VARCHAR(150) NOT NULL,
    price        DECIMAL(10,2) NOT NULL CHECK (price >= 0),
    stock        INT NOT NULL DEFAULT 0 CHECK (stock >= 0)
);

CREATE TABLE orders (
    order_id     INT PRIMARY KEY,
    customer_id  INT NOT NULL REFERENCES customers(customer_id),
    status       VARCHAR(20) NOT NULL DEFAULT 'pending'
                  CHECK (status IN ('pending','paid','shipped','delivered','cancelled')),
    total        DECIMAL(12,2) NOT NULL DEFAULT 0,
    order_date   TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE order_items (
    order_id     INT NOT NULL REFERENCES orders(order_id) ON DELETE CASCADE,
    product_id   INT NOT NULL REFERENCES products(product_id),
    quantity     INT NOT NULL CHECK (quantity > 0),
    unit_price   DECIMAL(10,2) NOT NULL,         -- price snapshot at purchase time
    PRIMARY KEY (order_id, product_id)
);

CREATE TABLE payments (
    payment_id   INT PRIMARY KEY,
    order_id     INT NOT NULL UNIQUE REFERENCES orders(order_id),
    amount       DECIMAL(12,2) NOT NULL,
    method       VARCHAR(30),
    paid_at      TIMESTAMP
);

CREATE INDEX idx_orders_customer ON orders(customer_id, order_date);
CREATE INDEX idx_products_category ON products(category_id);
CREATE INDEX idx_order_items_product ON order_items(product_id);
```

## Sample Queries

```sql
-- 1. Top 5 best-selling products by quantity
SELECT p.name, SUM(oi.quantity) AS units_sold
FROM order_items oi JOIN products p ON p.product_id = oi.product_id
GROUP BY p.name ORDER BY units_sold DESC LIMIT 5;

-- 2. Revenue per category (paid orders)
SELECT c.name, SUM(oi.quantity * oi.unit_price) AS revenue
FROM order_items oi
JOIN products p ON p.product_id = oi.product_id
JOIN categories c ON c.category_id = p.category_id
JOIN orders o ON o.order_id = oi.order_id
WHERE o.status IN ('paid','shipped','delivered')
GROUP BY c.name ORDER BY revenue DESC;

-- 3. Customers who never ordered (re-engagement)
SELECT cu.name FROM customers cu
LEFT JOIN orders o ON o.customer_id = cu.customer_id
WHERE o.order_id IS NULL;

-- 4. Customer lifetime value
SELECT customer_id, COUNT(*) AS orders, SUM(total) AS ltv
FROM orders WHERE status <> 'cancelled'
GROUP BY customer_id ORDER BY ltv DESC;

-- 5. Low-stock products
SELECT name, stock FROM products WHERE stock < 10 ORDER BY stock;
```

## Atomic "place order" (transaction)

```sql
BEGIN;
INSERT INTO orders (order_id, customer_id, status, total) VALUES (1001, 1, 'pending', 0);
INSERT INTO order_items VALUES (1001, 5, 2, (SELECT price FROM products WHERE product_id=5));
UPDATE products SET stock = stock - 2 WHERE product_id = 5 AND stock >= 2;
UPDATE orders SET total = (SELECT SUM(quantity*unit_price) FROM order_items WHERE order_id=1001)
WHERE order_id = 1001;
COMMIT;
```

## Optimization Tips

- Store **`unit_price` snapshot** in `order_items` (prices change; orders shouldn't).
- Index `orders(customer_id, order_date)` for customer history + sorting.
- Use `FOR UPDATE` on the product row when decrementing stock to avoid overselling.
- Denormalize `orders.total` (maintained on write) to avoid summing items on every read.
- For huge order volumes, partition `orders` by month and consider keyset pagination.

## Extend It

- Add `reviews`, `coupons`, `wishlists`, `shipments`.
- Add a `product_variants` table (size/color) and an inventory ledger.

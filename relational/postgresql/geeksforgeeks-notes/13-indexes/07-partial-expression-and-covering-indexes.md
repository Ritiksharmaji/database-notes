# Partial, expression and covering indexes (my addition)
> Part of **Indexes** (GeeksforGeeks PostgreSQL tutorial, section 13). Notes are in my own words.


## Partial index (`WHERE`)
Indexes **only the rows that match a condition**. Smaller and faster when queries always ask for that slice (e.g. only `pending` orders, 1% of the table).

## Expression index
Indexes the **result of an expression**, e.g. `lower(email)`. The query must use the **same expression** to benefit.

## Covering index (`INCLUDE`)
Adds extra **non-key** columns to the index leaf entries, so a query that needs only those columns can do an **Index Only Scan** and skip the table.

```sql
DROP TABLE IF EXISTS orders CASCADE;
CREATE TABLE orders (
  order_id    int PRIMARY KEY,
  customer_id int NOT NULL,
  status      text NOT NULL,
  email       text NOT NULL,
  amount      numeric(10,2) NOT NULL
);
INSERT INTO orders
SELECT g, 1 + g % 5000,
       CASE WHEN g % 100 = 0 THEN 'pending' ELSE 'delivered' END,
       CASE WHEN g % 2 = 0 THEN 'User' || g || '@Mail.com' ELSE 'user' || g || '@mail.com' END,
       (g % 900) + 100
FROM generate_series(1, 200000) AS g;

CREATE INDEX idx_orders_pending     ON orders (customer_id) WHERE status = 'pending';  -- partial
CREATE INDEX idx_orders_lower_email ON orders (lower(email));                          -- expression
CREATE INDEX idx_orders_cust_incl   ON orders (customer_id) INCLUDE (amount);          -- covering
VACUUM ANALYZE orders;      -- VACUUM sets the visibility map, needed for Index Only Scan

-- 1) Partial index: query repeats the WHERE condition
EXPLAIN (COSTS OFF)
SELECT order_id FROM orders WHERE status = 'pending' AND customer_id = 100;
--  Index Scan using idx_orders_pending on orders
--    Index Cond: (customer_id = 100)

-- other statuses cannot use the partial index (another index is used instead)
EXPLAIN (COSTS OFF)
SELECT order_id FROM orders WHERE status = 'delivered' AND customer_id = 100;
--  Bitmap Heap Scan on orders
--    Recheck Cond: (customer_id = 100)
--    Filter: (status = 'delivered'::text)
--    ->  Bitmap Index Scan on idx_orders_cust_incl
--          Index Cond: (customer_id = 100)

-- 2) Expression index: case-insensitive email lookup
EXPLAIN (COSTS OFF) SELECT order_id FROM orders WHERE lower(email) = 'user42@mail.com';
--  Index Scan using idx_orders_lower_email on orders
--    Index Cond: (lower(email) = 'user42@mail.com'::text)
SELECT order_id, email FROM orders WHERE lower(email) = 'user42@mail.com';
--  order_id |      email
-- ----------+-----------------
--        42 | User42@Mail.com

-- without lower() the expression index does not match
EXPLAIN (COSTS OFF) SELECT order_id FROM orders WHERE email = 'user42@mail.com';
--  Seq Scan on orders
--    Filter: (email = 'user42@mail.com'::text)

-- 3) Covering index: everything comes from the index
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF)
SELECT customer_id, amount FROM orders WHERE customer_id = 100;
--  Index Only Scan using idx_orders_cust_incl on orders (actual rows=40 loops=1)
--    Index Cond: (customer_id = 100)
--    Heap Fetches: 0

SELECT pg_size_pretty(pg_relation_size('idx_orders_pending'))   AS partial_size,
       pg_size_pretty(pg_relation_size('idx_orders_cust_incl')) AS full_size;
--  partial_size | full_size
-- --------------+-----------
--  32 kB        | 6184 kB
```
Plan notes:
- Partial: the `status = 'pending'` part disappears from the plan because the index **only contains** pending rows. It is ~200 times smaller than a full index.
- Expression: `Index Cond: (lower(email) = ...)` — the condition matches the indexed expression exactly.
- Covering: `Heap Fetches: 0` (checked with a real `EXPLAIN ANALYZE` run) proves the table was never read.

| Kind | Syntax | Use when |
|---|---|---|
| Partial | `CREATE INDEX ... (col) WHERE cond` | Queries always target a small subset |
| Expression | `CREATE INDEX ... (lower(col))` | Queries filter on a function of a column |
| Covering | `CREATE INDEX ... (key) INCLUDE (other)` | A hot query needs only a few extra columns |
| Unique partial (bonus) | `CREATE UNIQUE INDEX ... (email) WHERE deleted_at IS NULL` | "Unique among active rows only" |

---
← [Index types: B-tree, Hash, GIN, GiST, BRIN (my addition)](06-index-types-b-tree-hash-gin-gist-brin.md) | [Section overview](README.md) · [Quick view](notes.md) | [CREATE INDEX CONCURRENTLY (my addition)](08-create-index-concurrently.md) →

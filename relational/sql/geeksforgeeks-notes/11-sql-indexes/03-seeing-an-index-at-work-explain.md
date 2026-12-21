# Seeing an index at work: EXPLAIN
> Part of **SQL Indexes** (GeeksforGeeks SQL tutorial, section 11). Notes are in my own words.

`EXPLAIN` shows the **plan**: how PostgreSQL will read the data. `(COSTS OFF)` hides the cost numbers so the output is short and stable. We need many rows, because on a tiny table PostgreSQL just reads everything (that is faster than using an index).

```sql
DROP TABLE IF EXISTS big_orders CASCADE;
CREATE TABLE big_orders (
    order_id    INT PRIMARY KEY,
    customer_id INT,
    amount      INT,
    city        TEXT
);
-- 100,000 rows; customer_id repeats every 5000 rows
INSERT INTO big_orders
SELECT g, g % 5000, (g * 7) % 1000,
       (ARRAY['Pune', 'Delhi', 'Mumbai', 'Chennai'])[1 + g % 4]
FROM generate_series(1, 100000) AS g;
ANALYZE big_orders;   -- refresh statistics for the planner

-- 1) no index on customer_id yet
EXPLAIN (COSTS OFF) SELECT * FROM big_orders WHERE customer_id = 42;
--           QUERY PLAN
-- ------------------------------
--  Seq Scan on big_orders
--    Filter: (customer_id = 42)

CREATE INDEX idx_big_orders_customer ON big_orders (customer_id);
ANALYZE big_orders;

-- 2) same query, index now exists
EXPLAIN (COSTS OFF) SELECT * FROM big_orders WHERE customer_id = 42;
--                      QUERY PLAN
-- ----------------------------------------------------
--  Bitmap Heap Scan on big_orders
--    Recheck Cond: (customer_id = 42)
--    ->  Bitmap Index Scan on idx_big_orders_customer
--          Index Cond: (customer_id = 42)

-- 3) lookup by primary key (its automatic index)
EXPLAIN (COSTS OFF) SELECT * FROM big_orders WHERE order_id = 500;
--                    QUERY PLAN
-- ------------------------------------------------
--  Index Scan using big_orders_pkey on big_orders
--    Index Cond: (order_id = 500)

-- 4) a column with no index -> still a full scan
EXPLAIN (COSTS OFF) SELECT * FROM big_orders WHERE city = 'Pune';
--            QUERY PLAN
-- ---------------------------------
--  Seq Scan on big_orders
--    Filter: (city = 'Pune'::text)
```

How to read the plan shapes:

| Plan node | Meaning |
|---|---|
| **Seq Scan** + `Filter` | reads **every row** and throws away the ones that do not match |
| **Index Scan** + `Index Cond` | walks the B-tree to the matching key, then fetches each row |
| **Bitmap Index Scan** → **Bitmap Heap Scan** | first collects **all** matching row locations from the index (a "bitmap"), then reads the table pages in **physical order**. Chosen when there are a few dozen or more matches (here 20 rows). `Recheck Cond` is a safety re-check on the page. |
| **Index Only Scan** (my addition) | all needed columns are in the index, so the table is not read at all |

(my addition) `EXPLAIN ANALYZE` actually runs the query and shows real times and row counts. It is the main tool for checking whether an index helps.

---
← [Creating an Index (CREATE INDEX)](02-creating-an-index.md) | [Section overview](README.md) · [Quick view](notes.md) | [Viewing / Showing Indexes](04-viewing-showing-indexes.md) →

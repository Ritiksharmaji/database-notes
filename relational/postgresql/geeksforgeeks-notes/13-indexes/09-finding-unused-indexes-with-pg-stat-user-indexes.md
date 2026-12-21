# Finding unused indexes with pg_stat_user_indexes (my addition)
> Part of **Indexes** (GeeksforGeeks PostgreSQL tutorial, section 13). Notes are in my own words.

Postgres counts how often each index is used. The view **`pg_stat_user_indexes`** has one row per index:

| Column | Meaning |
|---|---|
| `relname` / `indexrelname` | Table name / index name |
| `idx_scan` | How many times the index was **scanned** since stats were last reset |
| `last_idx_scan` | Time of the last scan (PG 16+) |
| `idx_tup_read` / `idx_tup_fetch` | Index entries read / table rows fetched through it |

Notes:
- Only **real runs** count. Plain `EXPLAIN` does not.
- Stats are sent to the shared stats system a little later; `pg_stat_force_next_flush()` (PG 15+) pushes the current session's counts right away (handy for a demo).
- Counters are kept **per server** and since the last `pg_stat_reset()`. Check on the **primary and on replicas** before dropping anything.

```sql
DROP TABLE IF EXISTS orders CASCADE;
CREATE TABLE orders (
  order_id    int PRIMARY KEY,
  customer_id int NOT NULL,
  status      text NOT NULL,
  amount      numeric(10,2) NOT NULL
);
INSERT INTO orders
SELECT g, 1 + g % 5000,
       CASE WHEN g % 100 = 0 THEN 'pending' ELSE 'delivered' END,
       (g % 900) + 100
FROM generate_series(1, 200000) AS g;
CREATE INDEX idx_orders_customer ON orders (customer_id);
CREATE INDEX idx_orders_status   ON orders (status);      -- nobody will use this one
VACUUM ANALYZE orders;

-- run some real queries
SELECT count(*) FROM orders WHERE customer_id = 100;
--  count
-- -------
--     40
SELECT sum(amount) FROM orders WHERE customer_id = 200;
--    sum
-- ----------
--  23960.00

SELECT pg_stat_force_next_flush();

SELECT indexrelname, idx_scan,
       pg_size_pretty(pg_relation_size(indexrelid)) AS size
FROM pg_stat_user_indexes
WHERE relname = 'orders'
ORDER BY indexrelname;
--     indexrelname     | idx_scan |  size
-- ---------------------+----------+---------
--  idx_orders_customer |        2 | 1400 kB
--  idx_orders_status   |        0 | 1400 kB
--  orders_pkey         |        0 | 4408 kB
```
A query to list **drop candidates** across the whole database (never used, and not backing a constraint):
```sql
DROP TABLE IF EXISTS orders CASCADE;
CREATE TABLE orders (order_id int PRIMARY KEY, status text);
CREATE INDEX idx_orders_status ON orders (status);

SELECT s.relname   AS table_name,
       s.indexrelname AS index_name,
       s.idx_scan
FROM pg_stat_user_indexes s
JOIN pg_index i ON i.indexrelid = s.indexrelid
WHERE s.idx_scan = 0
  AND NOT i.indisunique          -- keep PK / UNIQUE indexes, they enforce rules
  AND NOT i.indisprimary
  AND s.relname = 'orders'       -- remove this line to check every table
ORDER BY pg_relation_size(s.indexrelid) DESC;
--  table_name |    index_name     | idx_scan
-- ------------+-------------------+----------
--  orders     | idx_orders_status |        0
```
Before dropping an "unused" index, check: has the server been running long enough to cover monthly/yearly reports? Is it used on a replica? Then drop with `DROP INDEX CONCURRENTLY`.

**One line to remember:** `idx_scan = 0` over a long period (and not a PK/UNIQUE index) = candidate to drop.

---
← [CREATE INDEX CONCURRENTLY (my addition)](08-create-index-concurrently.md) | [Section overview](README.md) · [Quick view](notes.md) | [Mini project: indexing a food-delivery orders table](10-mini-project-indexing-a-food-delivery-orders-table.md) →

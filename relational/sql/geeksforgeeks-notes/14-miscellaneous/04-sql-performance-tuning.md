# SQL Performance Tuning
> Part of **Miscellaneous SQL Topics** (GeeksforGeeks SQL tutorial, section 14). Notes are in my own words.


**Performance tuning** = making queries run **faster** and use **fewer resources**, so response time and server load go down.

What makes a query slow:
- **Table size** — more rows to read.
- **Joins** — especially large joins without indexes.
- **Aggregations** — `GROUP BY`, `COUNT`, `SUM` over many rows.
- **Concurrency** — many users at once, waiting on locks.

## Finding slow queries

The page explains this for SQL Server:

| SQL Server tool | Postgres equivalent (my addition) |
|---|---|
| **Execution plan** in SSMS — shows missing indexes, table scans | `EXPLAIN` / `EXPLAIN ANALYZE` |
| **Monitor resource usage** — CPU, memory, disk over time (Windows Performance Monitor) | OS tools (`top`, `iostat`), cloud metrics |
| **DMVs** (dynamic management views) — slow queries, plans, CPU/IO | `pg_stat_statements`, `pg_stat_activity`, `pg_stat_user_tables` |

```sql
DROP TABLE IF EXISTS big_orders CASCADE;
CREATE TABLE big_orders (id int, customer_id int, amount int);
INSERT INTO big_orders
SELECT g, g % 1000, (g * 7) % 500 FROM generate_series(1, 100000) g;
ANALYZE big_orders;

-- Without an index: the planner must read the whole table
EXPLAIN (COSTS OFF) SELECT * FROM big_orders WHERE customer_id = 42;
--           QUERY PLAN
-- ------------------------------
--  Seq Scan on big_orders
--    Filter: (customer_id = 42)

CREATE INDEX idx_big_orders_customer ON big_orders (customer_id);
ANALYZE big_orders;

-- With an index: only the matching rows are read
EXPLAIN (COSTS OFF) SELECT * FROM big_orders WHERE customer_id = 42;
--                       QUERY PLAN
-- -------------------------------------------------------
--  Bitmap Heap Scan on big_orders
--    Recheck Cond: (customer_id = 42)
--    ->  Bitmap Index Scan on idx_big_orders_customer
--          Index Cond: (customer_id = 42)
```

(The exact plan can differ a little between machines; the point is **Seq Scan → Index scan**.)

## Query optimization techniques

### 1. Select only the columns you need, not `SELECT *`
Fewer columns = less data read, sent and held in memory. It can also let Postgres answer from the index alone (index-only scan).

### 2. Avoid `SELECT DISTINCT` when you don't need it
`DISTINCT` must sort or hash every row to remove duplicates. Use it only when duplicates really can appear — and be careful, removing it **can change the result** if duplicates do exist. Often a better fix is a more precise `WHERE` or `EXISTS`.

### 3. Use explicit `INNER JOIN` instead of joining in `WHERE`
The old comma style `FROM a, b WHERE a.id = b.id` makes it easy to forget the condition and produce a huge **cartesian product**. `JOIN ... ON` is clearer. (In Postgres both usually give the same plan — the gain is mainly safety and readability, my addition.)

### 4. Filter with `WHERE`, not `HAVING`
`WHERE` removes rows **before** grouping; `HAVING` filters **after** grouping. Put row conditions in `WHERE` so fewer rows are grouped. Keep `HAVING` for conditions on aggregates.

```sql
DROP TABLE IF EXISTS sales CASCADE;
CREATE TABLE sales (customer text, sale_date date, amount int);
INSERT INTO sales VALUES
  ('Asha',  '2025-03-01', 200), ('Asha',  '2026-02-10', 300),
  ('Ravi',  '2026-05-05', 150), ('Ravi',  '2026-06-01', 250),
  ('Karan', '2025-12-31', 900);

-- Slower style: groups every year, then throws most groups away
--   ... GROUP BY customer, EXTRACT(YEAR FROM sale_date) HAVING EXTRACT(YEAR FROM sale_date) = 2026

-- Better: filter rows first, then group
SELECT customer, SUM(amount) AS total_2026
FROM sales
WHERE sale_date >= '2026-01-01' AND sale_date < '2027-01-01'
GROUP BY customer
ORDER BY customer;
--  customer | total_2026
-- ----------+------------
--  Asha     |        300
--  Ravi     |        400
```

### 5. Run heavy jobs in off-peak hours
Reports, bulk loads and big batch updates should run when traffic is low (e.g. at night), so they don't slow down users.

## Index tuning

- Keep indexes **short** (few, small columns) — less space, faster to search.
- Index columns with **many distinct values** (high selectivity) — they filter well.
- Use a **clustered index** for data that is read often in key order.
- Avoid a clustered index on columns that **change often** — every change moves the row.

Note (my addition): Postgres has no permanent clustered index. `CLUSTER table USING index` reorders the table **once**; new rows are not kept in order.

**One line to remember:** Measure first (`EXPLAIN ANALYZE`), then fix: fewer columns, filter early, explicit joins, the right indexes.

---
← [SQL Hosting](03-sql-hosting.md) | [Section overview](README.md) · [Quick view](notes.md) | [Stored Procedures (and Functions)](05-stored-procedures.md) →

# Mini project: indexing a food-delivery orders table
> Part of **Indexes** (GeeksforGeeks PostgreSQL tutorial, section 13). Notes are in my own words.

Goal: a 200,000-row `deliveries` table and four real queries. For each query, check the plan **before** and **after** adding the right index.

```sql
DROP TABLE IF EXISTS deliveries CASCADE;
CREATE TABLE deliveries (
  delivery_id  int PRIMARY KEY,
  rider_name   text NOT NULL,
  city         text NOT NULL,
  status       text NOT NULL,
  placed_at    timestamp NOT NULL,
  amount       numeric(8,2) NOT NULL,
  customer_ph  text NOT NULL
);
INSERT INTO deliveries
SELECT g,
       (ARRAY['Asha','Ravi','Neha','Karan','Divya','Arjun'])[1 + g % 6],
       (ARRAY['Pune','Delhi','Mumbai','Jaipur'])[1 + g % 4],
       CASE WHEN g % 200 = 0 THEN 'cancelled' WHEN g % 50 = 0 THEN 'on_the_way' ELSE 'delivered' END,
       timestamp '2026-01-01 08:00' + g * interval '2 minutes',
       (g % 500) + 50,
       '98' || lpad((g * 7919 % 100000000)::text, 8, '0')
FROM generate_series(1, 200000) AS g;
VACUUM ANALYZE deliveries;

-- Q1 (support desk): find by phone number -> before: full scan
EXPLAIN (COSTS OFF) SELECT delivery_id FROM deliveries WHERE customer_ph = '9800079190';
--  Seq Scan on deliveries
--    Filter: (customer_ph = '9800079190'::text)

-- Q2 (rider app): a rider's latest 5 deliveries in a city -> before: scan + sort
EXPLAIN (COSTS OFF)
SELECT delivery_id, placed_at FROM deliveries
WHERE city = 'Pune' AND rider_name = 'Ravi' ORDER BY placed_at DESC LIMIT 5;
--  Limit
--    ->  Gather Merge
--          Workers Planned: 1
--          ->  Sort
--                Sort Key: placed_at DESC
--                ->  Parallel Seq Scan on deliveries
--                      Filter: ((city = 'Pune'::text) AND (rider_name = 'Ravi'::text))

-- Add the indexes
CREATE INDEX idx_deliv_phone      ON deliveries (customer_ph);                          -- Q1
CREATE INDEX idx_deliv_city_rider ON deliveries (city, rider_name, placed_at DESC);     -- Q2
CREATE INDEX idx_deliv_open       ON deliveries (placed_at) WHERE status = 'on_the_way';-- Q3
CREATE INDEX idx_deliv_day        ON deliveries USING brin (placed_at);                 -- Q4
VACUUM ANALYZE deliveries;

-- Q1 after
EXPLAIN (COSTS OFF) SELECT delivery_id FROM deliveries WHERE customer_ph = '9800079190';
--  Index Scan using idx_deliv_phone on deliveries
--    Index Cond: (customer_ph = '9800079190'::text)
SELECT delivery_id, rider_name, city FROM deliveries WHERE customer_ph = '9800079190';
--  delivery_id | rider_name | city
-- -------------+------------+--------
--           10 | Divya      | Mumbai

-- Q2 after: no Sort node any more, the index gives the order
EXPLAIN (COSTS OFF)
SELECT delivery_id, placed_at FROM deliveries
WHERE city = 'Pune' AND rider_name = 'Ravi' ORDER BY placed_at DESC LIMIT 5;
--  Limit
--    ->  Index Scan using idx_deliv_city_rider on deliveries
--          Index Cond: ((city = 'Pune'::text) AND (rider_name = 'Ravi'::text))

-- Q3 (dispatcher): orders still on the way, oldest first
EXPLAIN (COSTS OFF)
SELECT delivery_id FROM deliveries WHERE status = 'on_the_way' ORDER BY placed_at LIMIT 10;
--  Limit
--    ->  Index Scan using idx_deliv_open on deliveries
SELECT count(*) AS open_orders FROM deliveries WHERE status = 'on_the_way';
--  open_orders
-- -------------
--         3000

-- Q4 (finance): revenue for one day
EXPLAIN (COSTS OFF)
SELECT sum(amount) AS revenue, count(*) AS orders
FROM deliveries
WHERE placed_at >= '2026-01-02' AND placed_at < '2026-01-03';
--  Aggregate
--    ->  Bitmap Heap Scan on deliveries
--          Recheck Cond: ((placed_at >= '2026-01-02 00:00:00'::timestamp without time zone) AND (placed_at < '2026-01-03 00:00:00'::timestamp without time zone))
--          ->  Bitmap Index Scan on idx_deliv_day
--                Index Cond: ((placed_at >= '2026-01-02 00:00:00'::timestamp without time zone) AND (placed_at < '2026-01-03 00:00:00'::timestamp without time zone))

SELECT sum(amount) AS revenue, count(*) AS orders
FROM deliveries
WHERE placed_at >= '2026-01-02' AND placed_at < '2026-01-03';
--   revenue  | orders
-- -----------+--------
--  190440.00 |    720

-- Index sizes
SELECT indexrelname, pg_size_pretty(pg_relation_size(indexrelid)) AS size
FROM pg_stat_user_indexes WHERE relname = 'deliveries' ORDER BY indexrelname;
--      indexrelname     |  size
-- ----------------------+---------
--  deliveries_pkey      | 4408 kB
--  idx_deliv_city_rider | 7960 kB
--  idx_deliv_day        | 24 kB
--  idx_deliv_open       | 88 kB
--  idx_deliv_phone      | 6184 kB
```
What to notice:
1. **Q1**: Seq Scan becomes Index Scan. Simple single-column B-tree.
2. **Q2**: before, Postgres scanned the whole table (in parallel, `Gather Merge` joins the workers' sorted output) and sorted it. After, the composite index matches the two `=` columns, then `placed_at DESC` gives rows already sorted, so the **Sort node is gone** and `LIMIT 5` stops after 5 index entries.
3. **Q3**: the partial index holds only 3,000 of 200,000 rows and is already in `placed_at` order.
4. **Q4**: `placed_at` grows with `delivery_id`, so a tiny BRIN index (24 kB, compare 6 MB for the phone B-tree) is enough for date-range reports. The plan shows a bitmap scan on `idx_deliv_day`.

---
← [Finding unused indexes with pg_stat_user_indexes (my addition)](09-finding-unused-indexes-with-pg-stat-user-indexes.md) | [Section overview](README.md) · [Quick view](notes.md)

# CREATE INDEX
> Part of **Indexes** (GeeksforGeeks PostgreSQL tutorial, section 13). Notes are in my own words.

**`CREATE INDEX`** builds an index on one or more columns of a table. Use it on columns that appear often in **`WHERE`**, **`JOIN ... ON`** and **`ORDER BY`**.

Why we create indexes:
- Queries run faster, because rows are found without scanning the whole table.
- Searches on **frequently filtered columns** become cheap.
- **Sorting** and **joins** on the indexed columns get faster too.

## Syntax
```sql
-- no-run
CREATE INDEX index_name ON table_name (column_name);
```
- `index_name` – your name for the index (a common habit: `idx_<table>_<column>`).
- `table_name` – the table to index.
- `column_name` – the column (or a comma-separated list of columns) to index.

Full syntax with the common options (my addition):
```sql
-- no-run
CREATE [UNIQUE] INDEX [CONCURRENTLY] [IF NOT EXISTS] index_name
    ON table_name [USING method]                 -- btree (default), hash, gin, gist, brin, spgist
    (column_or_expression [ASC | DESC] [NULLS FIRST | NULLS LAST], ...)
    [INCLUDE (extra_column, ...)]                -- covering index
    [WHERE condition];                           -- partial index
```

## Working: sample table
My own `customers` table with 100,000 rows made by `generate_series`.

### Example 1: index on a single column
```sql
DROP TABLE IF EXISTS customers CASCADE;
CREATE TABLE customers (
  customer_id   int PRIMARY KEY,
  customer_name text NOT NULL,
  city          text NOT NULL,
  email         text NOT NULL
);
INSERT INTO customers
SELECT g,
       'cust_' || g,
       (ARRAY['Pune','Delhi','Mumbai','Jaipur','Indore'])[1 + g % 5],
       'cust_' || g || '@mail.com'
FROM generate_series(1, 100000) AS g;
ANALYZE customers;

-- Before the index:
EXPLAIN (COSTS OFF) SELECT * FROM customers WHERE customer_name = 'cust_4242';
--  Seq Scan on customers
--    Filter: (customer_name = 'cust_4242'::text)

CREATE INDEX idx_customer_name ON customers (customer_name);
ANALYZE customers;

-- After the index:
EXPLAIN (COSTS OFF) SELECT * FROM customers WHERE customer_name = 'cust_4242';
--  Index Scan using idx_customer_name on customers
--    Index Cond: (customer_name = 'cust_4242'::text)

SELECT * FROM customers WHERE customer_name = 'cust_4242';
--  customer_id | customer_name |  city  |       email
-- -------------+---------------+--------+--------------------
--         4242 | cust_4242     | Mumbai | cust_4242@mail.com
```
Plan shape: before = **Seq Scan** with a `Filter` (reads all 100,000 rows). After = **Index Scan** with an `Index Cond` (goes straight to the one row).

### Example 2: index on multiple columns
```sql
DROP TABLE IF EXISTS customers CASCADE;
CREATE TABLE customers (
  customer_id   int PRIMARY KEY,
  customer_name text NOT NULL,
  city          text NOT NULL,
  email         text NOT NULL
);
INSERT INTO customers
SELECT g, 'cust_' || g,
       (ARRAY['Pune','Delhi','Mumbai','Jaipur','Indore'])[1 + g % 5],
       'cust_' || g || '@mail.com'
FROM generate_series(1, 100000) AS g;

CREATE INDEX idx_city_email ON customers (city, email);
ANALYZE customers;

EXPLAIN (COSTS OFF)
SELECT * FROM customers WHERE city = 'Pune' AND email = 'cust_5@mail.com';
--  Index Scan using idx_city_email on customers
--    Index Cond: ((city = 'Pune'::text) AND (email = 'cust_5@mail.com'::text))

SELECT indexname, indexdef FROM pg_indexes
WHERE tablename = 'customers' ORDER BY indexname;
--    indexname    |                                 indexdef
-- ----------------+---------------------------------------------------------------------------
--  customers_pkey | CREATE UNIQUE INDEX customers_pkey ON public.customers USING btree (customer_id)
--  idx_city_email | CREATE INDEX idx_city_email ON public.customers USING btree (city, email)
```
Notice two things:
- `customers_pkey` exists even though we never created it. **A `PRIMARY KEY` or `UNIQUE` constraint automatically creates a unique B-tree index** (my addition).
- The default method is **`btree`** (`USING btree` is added for you).

More on multi-column indexes in the "Multicolumn indexes" topic below.

## Options you will use (my addition)
```sql
DROP TABLE IF EXISTS tickets CASCADE;
CREATE TABLE tickets (ticket_id int PRIMARY KEY, raised_on date, priority int);
INSERT INTO tickets
SELECT g, date '2026-01-01' + (g % 365), CASE WHEN g % 10 = 0 THEN NULL ELSE g % 5 END
FROM generate_series(1, 50000) AS g;

-- IF NOT EXISTS: no error if the name is already taken (just a NOTICE)
CREATE INDEX IF NOT EXISTS idx_tickets_raised ON tickets (raised_on DESC);
CREATE INDEX IF NOT EXISTS idx_tickets_raised ON tickets (raised_on DESC);
-- NOTICE:  relation "idx_tickets_raised" already exists, skipping

-- DESC + NULLS LAST: matches "newest first, unknown priority at the end"
CREATE INDEX idx_tickets_prio ON tickets (priority DESC NULLS LAST);
VACUUM ANALYZE tickets;

EXPLAIN (COSTS OFF) SELECT ticket_id FROM tickets ORDER BY raised_on DESC LIMIT 5;
--  Limit
--    ->  Index Scan using idx_tickets_raised on tickets

EXPLAIN (COSTS OFF) SELECT ticket_id FROM tickets ORDER BY priority DESC NULLS LAST LIMIT 5;
--  Limit
--    ->  Index Scan using idx_tickets_prio on tickets
```
A plain ascending B-tree can also be read **backward**, so `DESC` in the index matters mostly when you mix directions (`ORDER BY a ASC, b DESC`) or want a non-default NULL position.

**One line to remember:** `CREATE INDEX name ON table (cols)` — B-tree by default; check with `EXPLAIN` that the planner actually uses it.

See also: [SQL indexes notes](../../../sql/geeksforgeeks-notes/11-sql-indexes/notes.md)

---
← [What an index is (quick start)](01-what-an-index-is.md) | [Section overview](README.md) · [Quick view](notes.md) | [DROP INDEX](03-drop-index.md) →

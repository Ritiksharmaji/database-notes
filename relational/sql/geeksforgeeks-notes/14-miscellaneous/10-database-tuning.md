# Database Tuning
> Part of **Miscellaneous SQL Topics** (GeeksforGeeks SQL tutorial, section 14). Notes are in my own words.


**Database tuning** is the wider job of making the whole database fast: better **queries**, the right **indexes**, good **design** (normalization) and enough **system resources** (memory, CPU, disk). Benefits: less **redundant data** and better overall performance.

## 1. Normalization

Split one big table full of repeated data into smaller **related** tables.

```
Before (repeated customer data)                    After
orders_flat                                         customers              orders
order_id customer  city    item                     cust_id name  city     order_id cust_id item
1        Asha      Pune    pen          -->         1       Asha  Pune     1        1       pen
2        Asha      Pune    book                     2       Ravi  Delhi    2        1       book
3        Ravi      Delhi   bag                                             3        2       bag
```

Gains: **consistent** data (Asha's city stored once), **less redundancy**, **clear relationships** through the `cust_id` foreign key. (Full theory: my DBMS normalization notes.)

## 2. Proper indexing

An **index** is a separate sorted structure that points to rows, so the database can find matches **without scanning the whole table**.

```sql
DROP TABLE IF EXISTS clients CASCADE;
CREATE TABLE clients (id int, name text, city text);
INSERT INTO clients
SELECT g, 'client_' || g, CASE WHEN g % 2 = 0 THEN 'Pune' ELSE 'Delhi' END
FROM generate_series(1, 50000) g;
CREATE INDEX idx_clients_name ON clients (name);
ANALYZE clients;

EXPLAIN (COSTS OFF) SELECT * FROM clients WHERE name = 'client_777';
--                    QUERY PLAN
-- ------------------------------------------------
--  Index Scan using idx_clients_name on clients
--    Index Cond: (name = 'client_777'::text)
```

## 3. Avoid bad query habits

1. **Select only needed columns** — not `SELECT *`.
2. **Wildcards on indexed columns** — a **prefix** search `LIKE 'Asha%'` can use a B-tree index; a **leading** wildcard `LIKE '%sha'` cannot. In Postgres the index needs `text_pattern_ops` (or the C collation) for `LIKE` prefix search (my addition). Watch out: `_` is also a wildcard in `LIKE` (one character), so `LIKE 'emp_1%'` has the fixed prefix `emp` only (my addition).
3. **Explicit JOINs** — `JOIN ... ON` instead of comma lists + `WHERE` (clearer, no accidental cartesian product).
4. **Avoid `SELECT DISTINCT`** — `GROUP BY` or `EXISTS` often express the intent better; `DISTINCT` hides duplicate rows created by a bad join.
5. **Replace many `OR`s with `UNION`** — each part can use its own index. (Postgres can also do this by itself with a **BitmapOr** plan, my addition.)
6. **`WHERE` instead of `HAVING`** for row filters — filter before grouping.

```sql
DROP TABLE IF EXISTS clients CASCADE;
CREATE TABLE clients (id int, name text, city text);
INSERT INTO clients
SELECT g, 'cust' || g, CASE WHEN g % 2 = 0 THEN 'Pune' ELSE 'Delhi' END
FROM generate_series(1, 50000) g;
CREATE INDEX idx_clients_name_pattern ON clients (name text_pattern_ops);
CREATE INDEX idx_clients_id ON clients (id);
ANALYZE clients;

-- prefix LIKE can use the index
EXPLAIN (COSTS OFF) SELECT id FROM clients WHERE name LIKE 'cust4999%';
--                                   QUERY PLAN
-- ------------------------------------------------------------------------------
--  Index Scan using idx_clients_name_pattern on clients
--    Index Cond: ((name ~>=~ 'cust4999'::text) AND (name ~<~ 'cust499:'::text))
--    Filter: (name ~~ 'cust4999%'::text)

-- leading wildcard cannot use it
EXPLAIN (COSTS OFF) SELECT id FROM clients WHERE name LIKE '%4999';
--             QUERY PLAN
-- -----------------------------------
--  Seq Scan on clients
--    Filter: (name ~~ '%4999'::text)

-- OR written as UNION: each branch uses its own index
SELECT id, name FROM clients WHERE name = 'cust10'
UNION
SELECT id, name FROM clients WHERE id = 20
ORDER BY id;
--  id |  name
-- ----+--------
--  10 | cust10
--  20 | cust20
```

**One line to remember:** Tune the design (normalize), the access paths (indexes) and the queries (narrow, early filters, explicit joins) — and always check with `EXPLAIN`.

---
← [CTE (Common Table Expression)](09-cte.md) | [Section overview](README.md) · [Quick view](notes.md)

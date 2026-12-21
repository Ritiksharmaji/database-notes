# Indexes — quick view
> Source topics: GeeksforGeeks PostgreSQL tutorial, section 13. Notes are in my own words.

A one-page summary of this section for revision. The full notes, with runnable PostgreSQL examples and real `EXPLAIN` plans, are in the topic files listed in [README.md](README.md).

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [What an index is](01-what-an-index-is.md) | A sorted shortcut to rows: faster reads, but extra disk space and slower writes. |
| 02 | [CREATE INDEX](02-create-index.md) | `CREATE INDEX name ON table (cols)` builds a B-tree by default; PK/UNIQUE make one for you. |
| 03 | [DROP INDEX](03-drop-index.md) | Removes only the index; a constraint's index goes with `ALTER TABLE ... DROP CONSTRAINT`. |
| 04 | [UNIQUE index](04-unique-index.md) | Rejects duplicate values or combinations, but allows many NULLs by default. |
| 05 | [Multicolumn indexes](05-multicolumn-indexes.md) | Sorted by column 1, then column 2 — helps queries that use the **leftmost** columns. |
| 06 | [Index types](06-index-types-b-tree-hash-gin-gist-brin.md) | B-tree for almost everything; Hash, GIN, GiST, BRIN for special data. |
| 07 | [Partial, expression and covering indexes](07-partial-expression-and-covering-indexes.md) | Index a subset (`WHERE`), a function (`lower(col)`) or carry extra columns (`INCLUDE`). |
| 08 | [CREATE INDEX CONCURRENTLY](08-create-index-concurrently.md) | Build on a live table without blocking writes; slower, and not inside a transaction. |
| 09 | [Finding unused indexes](09-finding-unused-indexes-with-pg-stat-user-indexes.md) | `pg_stat_user_indexes.idx_scan = 0` for a long time = candidate to drop. |
| 10 | [Mini project: food-delivery orders](10-mini-project-indexing-a-food-delivery-orders-table.md) | 200,000 rows, four real queries, plan before and after the right index. |

## The trade-off

| Good | Bad |
|---|---|
| Fast `WHERE`, `JOIN`, `ORDER BY` on the indexed columns | Takes **disk space** |
| Can enforce **uniqueness** | Every `INSERT`/`UPDATE`/`DELETE` must also update the index |
| Some queries are answered from the index alone | Unused indexes are pure cost |

## Syntax cheat sheet (PostgreSQL)

```sql
-- no-run  (templates)
CREATE INDEX idx_t_c ON t (c);                              -- B-tree (default)
CREATE INDEX idx_t_ab ON t (a, b);                          -- composite
CREATE UNIQUE INDEX idx_t_email ON t (email);               -- no duplicates
CREATE UNIQUE INDEX ... ON t (c) NULLS NOT DISTINCT;        -- PG 15+: only one NULL
CREATE INDEX ... ON t USING gin (tags);                     -- hash / gin / gist / brin
CREATE INDEX ... ON t (created_at) WHERE status = 'pending';  -- partial
CREATE INDEX ... ON t (lower(email));                       -- expression
CREATE INDEX ... ON t (customer_id) INCLUDE (total);        -- covering
CREATE INDEX CONCURRENTLY idx ON t (c);                     -- no write lock
DROP INDEX [CONCURRENTLY] [IF EXISTS] idx_t_c;

EXPLAIN (COSTS OFF) SELECT ...;                             -- show the plan
EXPLAIN ANALYZE SELECT ...;                                 -- run it and show real times

SELECT relname, indexrelname, idx_scan
FROM pg_stat_user_indexes ORDER BY idx_scan;                -- unused indexes
```

## Which index type when

| Type | Good for | Typical use |
|---|---|---|
| **B-tree** (default) | equality, ranges, `ORDER BY`, `LIKE 'abc%'` (with the right opclass/collation) | ids, names, dates, prices |
| **Hash** | equality (`=`) only | long tokens or hashes |
| **GIN** | values containing many items (`@>`, `&&`, `?`, `@@`) | arrays, `jsonb`, full-text search |
| **GiST** | geometry, ranges, nearest (`<->`) | points, range types, PostGIS |
| **BRIN** | huge tables whose value grows with insert order | log/event timestamps |
| **SP-GiST** | unbalanced trees | phone prefixes, IP ranges |

## Reading a plan

| Plan node | Meaning |
|---|---|
| **Seq Scan** | reads every row, no index |
| **Index Scan** | walks the index, then fetches each row — best for **few** rows |
| **Index Only Scan** | answers from the index alone, table not touched (needs an up-to-date visibility map) |
| **Bitmap Index + Heap Scan** | collects row addresses, then reads pages in order — for a **medium** number of rows |
| **Index Scan Backward** | same index read from the end, for `ORDER BY ... DESC` |

## Traps to remember

- **Leftmost prefix:** an index on `(department, salary)` helps `department` alone, but usually not `salary` alone.
- **Column order:** `=` columns first, range / `ORDER BY` columns after; don't also build `(a)` when `(a, b)` exists.
- **Unique allows many NULLs** (NULL is not equal to NULL) unless `NULLS NOT DISTINCT` (PG 15+).
- **Expression index must match exactly:** an index on `lower(email)` helps only `WHERE lower(email) = ...`.
- **`CONCURRENTLY` can't run inside `BEGIN ... COMMIT`**; if it fails it leaves an **INVALID** index you must drop.
- **You can't `DROP INDEX` a PK/UNIQUE constraint's index** — drop the constraint.
- **`idx_scan` counts only real runs**, per server, since the last reset — check the primary **and** replicas before dropping.
- **Prove it with `EXPLAIN`:** an index the planner never uses only slows writes.

## Section summary (my addition)
| Command / feature | Purpose |
|---|---|
| `CREATE INDEX i ON t (c)` | Speed up lookups/sorts on `c` |
| `CREATE INDEX i ON t (a, b)` | Composite; follows the leftmost-prefix rule |
| `CREATE UNIQUE INDEX` | Block duplicates (NULLs allowed unless `NULLS NOT DISTINCT`) |
| `DROP INDEX [CONCURRENTLY] [IF EXISTS]` | Remove an index |
| `USING hash / gin / gist / brin` | Other index methods |
| `... WHERE cond` | Partial index |
| `... (lower(c))` | Expression index |
| `... INCLUDE (x)` | Covering index -> Index Only Scan |
| `CREATE INDEX CONCURRENTLY` | Build without blocking writes |
| `pg_stat_user_indexes.idx_scan` | Find unused indexes |
| `EXPLAIN (COSTS OFF)` / `EXPLAIN ANALYZE` | See / verify the plan |

### One line to remember
An index is a sorted shortcut to rows: pick the right type and column order for your `WHERE`/`ORDER BY`, build it `CONCURRENTLY` on live tables, prove it with `EXPLAIN`, and drop the ones `pg_stat_user_indexes` says nobody uses.

## Practice questions

**1.** A table has an index on `(city, signup_date)`. Which of these can use it well: (a) `WHERE city = 'Pune'` (b) `WHERE signup_date > '2026-01-01'` (c) `WHERE city = 'Pune' ORDER BY signup_date DESC LIMIT 10`?

<details><summary>Answer</summary>

(a) yes — `city` is the leading column. (b) usually no on PostgreSQL 17 — `signup_date` is the second column, so matching dates are scattered across all cities; expect a Seq Scan (or add an index on `signup_date`). (c) yes, and very well — the index finds the `Pune` part and reads it backward, already sorted by date, so no Sort node is needed and it stops after 10 rows.
</details>

**2.** You created `CREATE INDEX idx_u_email ON users (lower(email));` but `EXPLAIN SELECT * FROM users WHERE email = 'a@b.com'` still shows a Seq Scan. Why, and how do you fix the query?

<details><summary>Answer</summary>

An expression index is used only when the query uses the **same expression**. Write `WHERE lower(email) = lower('a@b.com')` (or `= 'a@b.com'` if the literal is already lowercase).
</details>

**3.** Which index type would you choose for: (a) `jsonb` column searched with `@>` (b) a 2-billion-row append-only sensor table filtered by time range (c) "5 nearest shops to me" on a `point` column (d) normal `customer_id` lookups?

<details><summary>Answer</summary>

(a) **GIN**, (b) **BRIN** (tiny and fits time-ordered data), (c) **GiST** with `ORDER BY pos <-> point(...) LIMIT 5`, (d) **B-tree** (the default).
</details>

**4.** Write SQL to build an index on `payments(created_at)` on a busy production table without blocking writes, and to check that it finished correctly.

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS payments CASCADE;
CREATE TABLE payments (id int PRIMARY KEY, created_at timestamp);
INSERT INTO payments SELECT g, timestamp '2026-06-01' + g * interval '1 second'
FROM generate_series(1, 10000) AS g;

CREATE INDEX CONCURRENTLY idx_payments_created ON payments (created_at);

SELECT indexrelid::regclass AS index_name, indisvalid
FROM pg_index WHERE indexrelid = 'idx_payments_created'::regclass;
--       index_name      | indisvalid
-- ----------------------+------------
--  idx_payments_created | t
```
Run it outside `BEGIN ... COMMIT`. If `indisvalid` is `f`, drop the index (`DROP INDEX CONCURRENTLY`) and build it again.
</details>

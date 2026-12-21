# SQL Indexes — quick view
> Source topics: GeeksforGeeks SQL tutorial, section 11. Notes are in my own words.

A one-page summary of this section for revision. The full notes, with runnable PostgreSQL examples, are in the topic files listed in [README.md](README.md).

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [What is an index](01-what-is-an-index.md) | A sorted extra structure that finds rows without a full table scan; PK and UNIQUE build one for you. |
| 02 | [Creating an index](02-creating-an-index.md) | `CREATE INDEX` on one or more columns; in a composite index the **first column** matters most. |
| 03 | [EXPLAIN](03-seeing-an-index-at-work-explain.md) | Read the plan: Seq Scan = whole table, Index / Bitmap scan = the index is used. |
| 04 | [Viewing indexes](04-viewing-showing-indexes.md) | `pg_indexes` or `\d table` in Postgres; `SHOW INDEXES` in MySQL; `sp_helpindex` in SQL Server. |
| 05 | [Unique index](05-unique-index.md) | Blocks duplicate values (or combinations) on every INSERT and UPDATE. |
| 06 | [Dropping an index](06-dropping-an-index.md) | `DROP INDEX [IF EXISTS] name;` — a PK/UNIQUE index goes only by dropping its constraint. |
| 07 | [Rebuild and rename](07-altering-rebuilding-and-renaming-an-index.md) | Postgres: `REINDEX` to rebuild, `ALTER INDEX ... RENAME TO` to rename. |
| 08 | [Clustered vs non-clustered](08-clustered-and-non-clustered-indexes.md) | Clustered = rows stored in key order (only one); non-clustered = key + pointer (many). |
| 09 | [When to add an index](09-when-to-add-an-index.md) | Index columns you filter, join or sort by; skip small tables and low-variety columns. |

## Syntax cheat sheet (PostgreSQL)

```sql
-- no-run  (templates)
CREATE INDEX idx_t_col ON t (col);                  -- single column
CREATE INDEX idx_t_a_b ON t (a, b);                  -- composite: helps a, or a + b
CREATE UNIQUE INDEX uq_t_col ON t (col);             -- no duplicates
CREATE UNIQUE INDEX uq_t_col ON t (col) NULLS NOT DISTINCT;  -- PG 15+: only one NULL
CREATE INDEX idx_users_lower_email ON users (lower(email));  -- expression index

EXPLAIN (COSTS OFF) SELECT * FROM t WHERE col = 42;  -- show the plan
EXPLAIN ANALYZE SELECT * FROM t WHERE col = 42;      -- run it, real times

SELECT indexname, indexdef FROM pg_indexes WHERE tablename = 't';  -- list
REINDEX INDEX idx_t_col;                             -- rebuild
ALTER INDEX idx_t_col RENAME TO idx_t_col2;          -- rename
DROP INDEX IF EXISTS idx_t_col2;                     -- drop
ALTER TABLE t DROP CONSTRAINT t_pkey;                -- drops the PK and its index
CREATE INDEX CONCURRENTLY idx_x ON t (x);            -- no blocking (not in a transaction)
```

## Reading an EXPLAIN plan

| Plan node | Meaning |
|---|---|
| **Seq Scan** + `Filter` | reads every row, keeps the matches |
| **Index Scan** + `Index Cond` | walks the B-tree, then fetches each row |
| **Bitmap Index Scan → Bitmap Heap Scan** | collects all matching locations first, then reads pages in physical order (many matches) |
| **Index Only Scan** | every needed column is in the index; the table is not read |

On a **tiny table** Postgres picks Seq Scan even when an index exists — reading everything is cheaper.

## Same thing in other databases

| Task | PostgreSQL | MySQL | SQL Server |
|---|---|---|---|
| List indexes | `pg_indexes` / `\d t` | `SHOW INDEXES FROM t;` | `EXEC sp_helpindex 't';` |
| Drop | `DROP INDEX name;` | `DROP INDEX name ON t;` | `DROP INDEX name ON t;` |
| Rebuild | `REINDEX INDEX name;` | `OPTIMIZE TABLE t;` | `ALTER INDEX name ON t REBUILD;` |
| Rename | `ALTER INDEX a RENAME TO b;` | `ALTER TABLE t RENAME INDEX a TO b;` | `EXEC sp_rename 't.a', 'b', 'INDEX';` |
| Force an index | no hints (planner decides) | `USE INDEX (name)` | — |
| Clustered | none kept; `CLUSTER` reorders once | InnoDB clusters by PK | PK is clustered by default |

## Clustered vs non-clustered

| Clustered | Non-clustered |
|---|---|
| Rows stored in index order; leaf = the rows | Separate structure; leaf = key + pointer |
| **One** per table | **Many** per table |
| Great for ranges and `ORDER BY` on the key | Great for lookups on other columns |
| One tree walk to the row | Tree walk + jump to the table (unless index-only) |

## Traps to remember

- **Leftmost prefix:** an index on `(a, b)` cannot jump to rows for `WHERE b = ...` alone.
- **An index never changes the result**, only the speed.
- **Writes get slower** with every index; drop unused or overlapping ones (`(a)` is redundant next to `(a, b)`).
- **Functions hide the column:** `WHERE lower(email) = ...` ignores a plain index on `email` — use an expression index.
- **Postgres does not index foreign keys** automatically; add the index yourself for joins.
- **Unique index on dirty data fails** — remove duplicates first. Many NULLs are allowed unless `NULLS NOT DISTINCT`.
- **Low-variety columns** (`is_active`, `gender`) rarely benefit from an index on their own.

## Practice questions
1. A table `orders` has an index on `(customer_id, order_date)`. Which of these can use it to jump straight to the rows: (a) `WHERE customer_id = 7`, (b) `WHERE order_date = '2026-01-01'`, (c) `WHERE customer_id = 7 AND order_date > '2026-01-01'`?
<details><summary>Answer</summary>

(a) and (c). Both filter on the **leading column** `customer_id`. (b) skips the first column, so the B-tree cannot jump to the matching keys (leftmost-prefix rule). You would need a separate index on `order_date`.
</details>

2. Write the PostgreSQL commands to (i) list all indexes of table `sales`, (ii) rename index `idx_a` to `idx_b`, (iii) remove it without an error if it does not exist.
<details><summary>Answer</summary>

(i) `SELECT indexname, indexdef FROM pg_indexes WHERE tablename = 'sales';` (or `\d sales` in psql)
(ii) `ALTER INDEX idx_a RENAME TO idx_b;`
(iii) `DROP INDEX IF EXISTS idx_b;`
</details>

3. Why can a table have only one clustered index but many non-clustered ones?
<details><summary>Answer</summary>

A clustered index decides the **physical order of the rows**, and rows can be stored in only one order. Non-clustered indexes are separate structures (key + pointer), so you can build as many as you like.
</details>

4. `CREATE UNIQUE INDEX uq ON people (salary);` fails. What is the likely reason, and how do you fix it?
<details><summary>Answer</summary>

The column already has **duplicate values** (error: *could not create unique index ... Key (salary)=(...) is duplicated*). Find them with `SELECT salary, count(*) FROM people GROUP BY salary HAVING count(*) > 1;`, clean the data, then create the index. (Or the column should simply not be unique.)
</details>

### One line to remember
An index is a sorted shortcut (usually a B-tree) to your rows: it makes reads fast and writes slower; PK/UNIQUE create one automatically, `EXPLAIN` shows if it is used, and in SQL Server only one index can be clustered.

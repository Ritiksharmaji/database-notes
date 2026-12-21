# PostgreSQL Exercises, Interview Questions and Cheat Sheet — quick view
> Source topics: GeeksforGeeks PostgreSQL tutorial, section 15. Notes are in my own words.

A one-page summary of this section for revision. The exercises, answers, cheat sheet and project ideas are in the topic files listed in [README.md](README.md).

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [Exercises](01-exercises.md) | 30 exercises (10 easy, 10 medium, 10 hard), each answer a self-contained runnable block. |
| 02 | [Interview questions](02-interview-questions.md) | 40 short-answer questions on how the Postgres engine works, grouped by topic. |
| 03 | [Cheat sheet](03-cheat-sheet.md) | psql meta-commands, DDL/DML, Postgres-only syntax, PL/pgSQL skeletons and admin queries. |
| 04 | [Projects to build](04-projects-to-build.md) | Six project ideas that combine the section's tools. |

## What the section contains

Everything here is **my own practice material** and **PostgreSQL-specific**: `ON CONFLICT`, `RETURNING`, `DISTINCT ON`, arrays, `jsonb`, `FILTER`, `generate_series`, window functions, recursive CTEs, PL/pgSQL, triggers, partial indexes, `MERGE` and the `pg_*` views.

## Topic map

| Area | Exercises | Interview questions |
|---|---|---|
| Upsert and returning rows | 2–4 (`RETURNING`, `ON CONFLICT`), 30 (`MERGE`) | — |
| Generating and grouping data | 5, 7, 8, 10, 19 (`generate_series`, `string_agg`, `FILTER`, `date_trunc`) | — |
| Arrays and `jsonb` | 6, 13–15, 20 | 36–37 (json vs jsonb, GIN) |
| Window functions, `DISTINCT ON` | 9, 16–18, 23 (gaps and islands) | — |
| Joins in DML | 11–12 (`UPDATE ... FROM`, `DELETE ... USING ... RETURNING`) | — |
| Recursive CTEs | 21–22 (org chart, bill of materials) | — |
| PL/pgSQL and triggers | 24–27 | — |
| Indexes and plans | 28–29 (partial indexes) | 16–22 (types, partial, covering, CONCURRENTLY, EXPLAIN) |
| Engine internals | — | 1–15 (MVCC, VACUUM, WAL, isolation) |
| Operations | — | 23–35 (roles, extensions, replication, partitioning, pooling), 38–40 (sequences) |

| Project idea | Main tools |
|---|---|
| Library system | procedures, a blocking trigger, `generate_series` |
| Multi-tenant notes app | `tenant_id` + Row-Level Security, `SET ROLE` |
| Event analytics | partitioned `jsonb`, GIN index, window functions |
| Audit-everything module | one generic trigger + "undo" function |
| Job queue | `FOR UPDATE SKIP LOCKED`, `LISTEN/NOTIFY` |
| Query-performance lab | `EXPLAIN (ANALYZE, BUFFERS)`, `pg_stat_statements` |

## Postgres-only syntax at a glance

```sql
-- no-run  (templates)
INSERT INTO t (...) VALUES (...) RETURNING id;
INSERT INTO t (...) VALUES (...) ON CONFLICT (key) DO NOTHING;
INSERT INTO t (...) VALUES (...)
ON CONFLICT (key) DO UPDATE SET hits = t.hits + EXCLUDED.hits;
SELECT DISTINCT ON (grp) * FROM t ORDER BY grp, placed_at DESC;   -- latest per group
SELECT COUNT(*) FILTER (WHERE ok) FROM t;
SELECT d::date FROM generate_series(date '2026-01-01', date '2026-01-31', interval '1 day') d;
SELECT * FROM t WHERE tags @> ARRAY['x'];  SELECT unnest(tags) FROM t;
SELECT doc ->> 'email' FROM t WHERE doc @> '{"active": true}';
UPDATE a SET ... FROM b WHERE ...;   DELETE FROM a USING b WHERE ... RETURNING *;
MERGE INTO target USING staging ON ... WHEN MATCHED THEN UPDATE ... WHEN NOT MATCHED THEN INSERT ...;
```

## 10 most important points to revise

1. **MVCC:** an `UPDATE` writes a new row version; readers never block writers and writers never block readers.
2. **Dead tuples and VACUUM:** old versions cause bloat until `VACUUM` marks the space reusable; `VACUUM FULL` returns space to the OS but locks the table.
3. **WAL:** every change is written to the log first and flushed at `COMMIT`; replayed after a crash, and the base of replication.
4. **Isolation:** Read Committed is the default (new snapshot per statement); Repeatable Read keeps one snapshot; Serializable may abort — retry on `40001`.
5. **Lost updates:** use one statement (`qty = qty - 1`), `SELECT ... FOR UPDATE`, a stricter level, or a version column.
6. **Index types:** B-tree default, Hash `=` only, GIN for `jsonb`/arrays/full text, GiST for geometry and ranges, BRIN for huge ordered tables.
7. **`EXPLAIN ANALYZE` really runs the query** — wrap DML in `BEGIN; ... ROLLBACK;`; look for estimate vs actual row gaps and big Seq Scans.
8. **`jsonb` over `json`:** parsed binary, faster to query, GIN-indexable.
9. **IDENTITY over SERIAL;** sequences have gaps because `nextval()` is never rolled back.
10. **Operations:** streaming replication copies the whole cluster, logical copies chosen tables; use a pooler (PgBouncer) because each connection is an OS process; partition keys must be in the primary key.

## Practice questions

1. Why must the columns inside `DISTINCT ON (...)` come first in `ORDER BY`, and what decides which row is kept?
<details><summary>Answer</summary>

`DISTINCT ON` keeps the **first row of each group**, and "first" only makes sense when the rows are sorted with the group columns leading – Postgres requires the `DISTINCT ON` expressions to be the leftmost `ORDER BY` items. The **remaining** `ORDER BY` items (e.g. `placed_at DESC`) decide which row of each group comes first, and so which row is kept.
</details>

2. A table gets 5 million updates a day and keeps growing even though the row count is stable. What is happening, and what do you check?
<details><summary>Answer</summary>

Each update leaves a **dead tuple** (MVCC). If autovacuum does not keep up, the space is not reused, so the table **bloats**. Check `n_dead_tup` and `last_autovacuum` in `pg_stat_user_tables`, look for long-running or `idle in transaction` sessions in `pg_stat_activity` (they stop vacuum from removing rows), and old replication slots. Fix: lower `autovacuum_vacuum_scale_factor` for that table, end the long transactions, and if it's already bloated use `pg_repack` (or `VACUUM FULL` in a maintenance window).
</details>

3. `ON CONFLICT DO UPDATE` vs `MERGE` – when do you use which?
<details><summary>Answer</summary>

`INSERT ... ON CONFLICT` is built for **concurrent upserts**: it uses the unique index to guarantee an insert-or-update with no duplicate-key race. It needs a unique constraint/index on the conflict columns. `MERGE` handles **many cases in one batch statement** (update, insert, delete, and since PG 17 rows "not matched by source"), but under concurrency it can still raise unique-violation errors. So: app upserts → `ON CONFLICT`; nightly syncs from a staging table → `MERGE`.
</details>

4. Your partial index `... WHERE status = 'open'` is not used by `WHERE status = $1` in a prepared statement. Why?
<details><summary>Answer</summary>

The planner may only use a partial index when it can **prove** the query's `WHERE` implies the index's `WHERE`. With a parameter (`$1`) and a **generic plan**, it cannot know the value is `'open'`, so the index is not allowed. Fix: write the literal `status = 'open'` in that query, or let Postgres use a custom plan (`plan_cache_mode = force_custom_plan`).
</details>

### One line to remember
Practise the Postgres-only tools – `ON CONFLICT`, `RETURNING`, `DISTINCT ON`, arrays, `jsonb`, `FILTER`, `generate_series`, window functions, recursive CTEs, PL/pgSQL and partial indexes – and know the engine underneath: MVCC + VACUUM, WAL, isolation levels, index types, `EXPLAIN ANALYZE` and the `pg_*` views.

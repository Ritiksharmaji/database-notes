# DROP INDEX
> Part of **Indexes** (GeeksforGeeks PostgreSQL tutorial, section 13). Notes are in my own words.

**`DROP INDEX`** removes an index. The table and its data are **not touched**; only the side-structure goes away.

Why drop an index:
- It **frees the disk space** the index used.
- Postgres no longer has to **maintain** it on every `INSERT`/`UPDATE`/`DELETE`.
- So **writes get faster** when the index was not helping any query.

## Syntax
```sql
-- no-run
DROP INDEX index_name;
```
Full syntax (my addition):
```sql
-- no-run
DROP INDEX [CONCURRENTLY] [IF EXISTS] index_name [, ...] [CASCADE | RESTRICT];
```
| Option | Meaning |
|---|---|
| `IF EXISTS` | No error if the index is missing, only a NOTICE |
| `CONCURRENTLY` | Drop without blocking reads/writes on the table (my addition, see below) |
| `CASCADE` | Also drop objects that depend on the index (rare) |
| `RESTRICT` | Refuse if anything depends on it (the default) |

## Working: sample table
```sql
DROP TABLE IF EXISTS classes CASCADE;
CREATE TABLE classes (
  class_id   int PRIMARY KEY,
  subject    text NOT NULL,
  instructor text NOT NULL
);
INSERT INTO classes
SELECT g, 'subject_' || (g % 40),
       (ARRAY['Asha','Ravi','Neha','Karan'])[1 + g % 4]
FROM generate_series(1, 20000) AS g;

-- Example 1: create an index on instructor
CREATE INDEX idx_instructor ON classes (instructor);

SELECT indexname FROM pg_indexes WHERE tablename = 'classes' ORDER BY indexname;
--    indexname
-- ----------------
--  classes_pkey
--  idx_instructor

-- Example 2: drop it
DROP INDEX idx_instructor;

SELECT indexname FROM pg_indexes WHERE tablename = 'classes' ORDER BY indexname;
--   indexname
-- --------------
--  classes_pkey

-- Example 3: drop only if it exists (it is already gone, so just a notice)
DROP INDEX IF EXISTS idx_instructor;
-- NOTICE:  index "idx_instructor" does not exist, skipping
```
Without `IF EXISTS` the last statement fails:
```sql
-- no-run
DROP INDEX idx_instructor;
-- ERROR:  index "idx_instructor" does not exist
```

## You cannot drop an index that belongs to a constraint (my addition)
The index behind a `PRIMARY KEY` or `UNIQUE` constraint is owned by that constraint. Drop the **constraint** instead.
```sql
-- no-run
DROP INDEX classes_pkey;
-- ERROR:  cannot drop index classes_pkey because constraint classes_pkey on table classes requires it
-- HINT:  You can drop constraint classes_pkey on table classes instead.

ALTER TABLE classes DROP CONSTRAINT classes_pkey;   -- this removes the index too
```

## DROP INDEX CONCURRENTLY (my addition)
A normal `DROP INDEX` takes an **ACCESS EXCLUSIVE** lock on the table for a moment, which blocks every query on it. `DROP INDEX CONCURRENTLY` waits for running transactions to finish and never blocks others.
Limits: only **one** index name, **no `CASCADE`**, and it **cannot run inside a transaction block** (`BEGIN ... COMMIT`).
```sql
DROP TABLE IF EXISTS classes CASCADE;
CREATE TABLE classes (class_id int PRIMARY KEY, instructor text);
CREATE INDEX idx_instructor ON classes (instructor);
DROP INDEX CONCURRENTLY IF EXISTS idx_instructor;
SELECT count(*) AS indexes_left FROM pg_indexes WHERE tablename = 'classes';
--  indexes_left
-- --------------
--             1
```

**One line to remember:** `DROP INDEX [CONCURRENTLY] [IF EXISTS] name` removes only the index; constraint indexes go with `ALTER TABLE ... DROP CONSTRAINT`.

---
← [CREATE INDEX](02-create-index.md) | [Section overview](README.md) · [Quick view](notes.md) | [UNIQUE Index](04-unique-index.md) →

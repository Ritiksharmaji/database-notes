# Cheat Sheet
> Part of **PostgreSQL Exercises, Interview Questions and Cheat Sheet** (GeeksforGeeks PostgreSQL tutorial, section 15). Notes are in my own words.


## psql: connecting and meta-commands
```bash
psql -h localhost -p 5432 -U asha -d college          # connect
psql -d college -c "SELECT count(*) FROM students"    # run one command and exit
psql -d college -f setup.sql -v ON_ERROR_STOP=1       # run a file, stop at first error
psql -d college -At -c "SELECT name FROM students"    # unaligned, tuples only (good for scripts)
createdb college && dropdb college                    # create / drop a database from the shell
pg_dump -Fc -d college -f college.dump                # backup (custom format)
pg_restore -d college_copy college.dump               # restore it
```

| Meta-command | Shows / does |
|---|---|
| `\l` | list databases |
| `\c dbname [user]` | connect to another database |
| `\dn` | schemas |
| `\dt [pattern]` / `\dt+` | tables (with size) |
| `\d name` / `\d+ name` | describe table: columns, indexes, constraints, triggers |
| `\di`, `\dv`, `\dm`, `\ds` | indexes, views, materialized views, sequences |
| `\df [pattern]` / `\sf fn` | functions & procedures / show a function's source |
| `\du` | roles |
| `\dp table` | access privileges |
| `\dx` | installed extensions |
| `\x [auto]` | expanded (vertical) output |
| `\timing on` | show run time of each query |
| `\e` | edit the last query in your editor |
| `\i file.sql` | run a file |
| `\copy t FROM 'f.csv' CSV HEADER` | client-side CSV import (no superuser needed) |
| `\set VERBOSITY verbose` | show SQLSTATE and source location of errors |
| `\watch 2` | re-run the last query every 2 seconds |
| `\conninfo`, `\q` | current connection / quit |
| `\?`, `\h CREATE INDEX` | help on meta-commands / SQL syntax |

## DDL in one block
```sql
DROP TABLE IF EXISTS enrolments, students, courses CASCADE;
DROP TYPE IF EXISTS level_t;
CREATE TYPE level_t AS ENUM ('beginner', 'intermediate', 'advanced');

CREATE TABLE courses (
  id     int GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  code   text NOT NULL UNIQUE,
  level  level_t NOT NULL DEFAULT 'beginner',
  fee    numeric(10,2) CHECK (fee >= 0)
);
CREATE TABLE students (
  id     int GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  name   text NOT NULL,
  email  text,
  tags   text[] DEFAULT '{}',
  extra  jsonb  DEFAULT '{}'::jsonb,
  joined date   DEFAULT current_date
);
CREATE TABLE enrolments (
  student_id int REFERENCES students ON DELETE CASCADE,
  course_id  int REFERENCES courses  ON DELETE RESTRICT,
  marks      int,
  PRIMARY KEY (student_id, course_id)
);

ALTER TABLE students ADD COLUMN city text;
ALTER TABLE students ALTER COLUMN city SET DEFAULT 'Pune';
ALTER TABLE students RENAME COLUMN city TO home_city;
ALTER TABLE students ADD CONSTRAINT students_email_uq UNIQUE (email);
ALTER TABLE students ADD COLUMN name_upper text GENERATED ALWAYS AS (upper(name)) STORED;
CREATE INDEX students_tags_gin ON students USING gin (tags);
CREATE INDEX students_extra_gin ON students USING gin (extra jsonb_path_ops);
COMMENT ON TABLE students IS 'one row per learner';

SELECT column_name, data_type FROM information_schema.columns
WHERE table_name = 'students' ORDER BY ordinal_position;
--  column_name | data_type
-- -------------+-----------
--  id          | integer
--  name        | text
--  email       | text
--  tags        | ARRAY
--  extra       | jsonb
--  joined      | date
--  home_city   | text
--  name_upper  | text
```

## DML in one block
```sql
DROP TABLE IF EXISTS students CASCADE;
CREATE TABLE students (id int GENERATED ALWAYS AS IDENTITY PRIMARY KEY, name text, city text, marks int);

INSERT INTO students (name, city, marks) VALUES ('Asha','Pune',88), ('Ravi','Delhi',72)
RETURNING id;                                                    -- 1, 2
INSERT INTO students (name, city, marks) SELECT 'Guest ' || g, 'Online', 0 FROM generate_series(1, 3) g;
UPDATE students SET marks = marks + 5 WHERE city = 'Delhi';
DELETE FROM students WHERE name LIKE 'Guest%' AND id > 4;
SELECT id, name, city, marks FROM students ORDER BY id LIMIT 10 OFFSET 0;
--  id |  name   |  city  | marks
-- ----+---------+--------+-------
--   1 | Asha    | Pune   |    88
--   2 | Ravi    | Delhi  |    77
--   3 | Guest 1 | Online |     0
--   4 | Guest 2 | Online |     0
TRUNCATE students RESTART IDENTITY;                              -- empty it, reset ids
```

## Postgres-only syntax at a glance
| Feature | Example |
|---|---|
| Cast shortcut | `'42'::int`, `now()::date` |
| Case-insensitive match | `name ILIKE 'as%'`, regex `name ~* '^a'` |
| Return changed rows | `INSERT/UPDATE/DELETE ... RETURNING *` |
| Upsert | `ON CONFLICT (key) DO UPDATE SET x = EXCLUDED.x` / `DO NOTHING` |
| First row per group | `SELECT DISTINCT ON (k) ... ORDER BY k, t DESC` |
| Conditional aggregate | `count(*) FILTER (WHERE ok)` |
| Series of rows | `generate_series(1, 10)`, `generate_series(d1, d2, '1 day')` |
| Arrays | `ARRAY[1,2]`, `'{a,b}'::text[]`, `x = ANY(arr)`, `arr @> '{a}'`, `unnest(arr)`, `array_agg(x)` |
| JSONB | `doc->'k'`, `doc->>'k'`, `doc #>> '{a,b}'`, `doc @> '{"k":1}'`, `doc ? 'k'`, `jsonb_set`, `doc - 'k'` |
| Strings | `string_agg(name, ', ' ORDER BY name)`, `format('%s has %s', a, b)`, `split_part`, `regexp_replace` |
| Join with a per-row subquery | `FROM a CROSS JOIN LATERAL (SELECT ... WHERE b.x = a.x LIMIT 3) b` |
| Join shortcut | `JOIN t USING (id)` |
| Data-modifying CTE | `WITH d AS (DELETE ... RETURNING *) INSERT INTO archive SELECT * FROM d` |
| Ranges | `int4range(1,10)`, `daterange(d1, d2) && daterange(...)`, `EXCLUDE USING gist` |
| Anonymous code | `DO $$ BEGIN RAISE NOTICE 'hi'; END $$;` |
| Null-safe compare | `a IS DISTINCT FROM b` |
| Table copy | `CREATE TABLE t2 (LIKE t INCLUDING ALL);` |

```sql
SELECT '2026-12-21'::date + 10                       AS cast_and_add,
       'Asha' ILIKE 'a%'                             AS ilike_ok,
       ARRAY[3,1,2] @> ARRAY[2]                      AS arr_contains,
       '{"k":{"n":5}}'::jsonb #>> '{k,n}'            AS json_path,
       format('%s scored %s', 'Ravi', 72)            AS formatted,
       int4range(1, 10) @> 9                         AS in_range,
       (SELECT count(*) FILTER (WHERE g % 2 = 0) FROM generate_series(1, 9) g) AS evens;
--  cast_and_add | ilike_ok | arr_contains | json_path |   formatted    | in_range | evens
-- --------------+----------+--------------+-----------+----------------+----------+-------
--  2026-12-31   | t        | t            | 5         | Ravi scored 72 | t        |     4
```

## PL/pgSQL skeletons
```sql
-- no-run
CREATE OR REPLACE FUNCTION fn(a int, b text DEFAULT 'x')
RETURNS int                       -- or: RETURNS TABLE (c1 int, c2 text) / RETURNS SETOF t / RETURNS void
LANGUAGE plpgsql STABLE           -- IMMUTABLE | STABLE | VOLATILE
AS $$
DECLARE
  v int := 0;
BEGIN
  IF a > 0 THEN v := a; ELSIF a = 0 THEN v := 1; ELSE v := -1; END IF;
  FOR r IN SELECT * FROM t LOOP ... END LOOP;
  RETURN v;                       -- or RETURN QUERY SELECT ...;
EXCEPTION WHEN others THEN
  RAISE NOTICE '% %', SQLSTATE, SQLERRM;
  RETURN NULL;
END $$;

CREATE OR REPLACE PROCEDURE p(x int) LANGUAGE plpgsql AS $$ BEGIN ...; COMMIT; END $$;
CALL p(1);

CREATE FUNCTION trg_fn() RETURNS trigger LANGUAGE plpgsql AS $$ BEGIN NEW.updated_at := now(); RETURN NEW; END $$;
CREATE TRIGGER trg BEFORE UPDATE ON t FOR EACH ROW EXECUTE FUNCTION trg_fn();
DROP TRIGGER IF EXISTS trg ON t;
```

## Admin queries (pg_* catalog views)
These run on any database; the numbers depend on your server, so the comments show the **shape** of the output.

Database and table sizes:
```sql
SELECT datname, pg_size_pretty(pg_database_size(datname)) AS size
FROM pg_database WHERE NOT datistemplate ORDER BY pg_database_size(datname) DESC;
-- result: one row per database, e.g.  postgres | 7700 kB

SELECT n.nspname AS schema, c.relname AS table_name,
       pg_size_pretty(pg_total_relation_size(c.oid)) AS total,      -- table + indexes + TOAST
       pg_size_pretty(pg_relation_size(c.oid))       AS table_only,
       pg_size_pretty(pg_indexes_size(c.oid))        AS indexes
FROM pg_class c JOIN pg_namespace n ON n.oid = c.relnamespace
WHERE c.relkind IN ('r', 'p') AND n.nspname NOT IN ('pg_catalog', 'information_schema')
ORDER BY pg_total_relation_size(c.oid) DESC
LIMIT 10;
-- result: the 10 biggest tables with total / table / index size
```

Running queries and long transactions:
```sql
SELECT pid, usename, datname, state,
       now() - xact_start  AS xact_age,
       now() - query_start AS query_age,
       wait_event_type, wait_event,
       left(query, 60) AS query
FROM pg_stat_activity
WHERE backend_type = 'client backend' AND pid <> pg_backend_pid()
ORDER BY xact_start NULLS LAST;
-- result: one row per other client session; look for state = 'idle in transaction' with a big xact_age
```

Locks and who blocks whom:
```sql
SELECT l.pid, l.locktype, l.relation::regclass AS relation, l.mode, l.granted
FROM pg_locks l
WHERE l.relation IS NOT NULL AND l.pid <> pg_backend_pid()
ORDER BY l.pid;
-- result: one row per relation lock held or waited for (granted = f means waiting)

SELECT blocked.pid               AS blocked_pid,
       left(blocked.query, 40)   AS blocked_query,
       blocker.pid               AS blocking_pid,
       left(blocker.query, 40)   AS blocking_query
FROM pg_stat_activity blocked
JOIN LATERAL unnest(pg_blocking_pids(blocked.pid)) AS b(pid) ON true
JOIN pg_stat_activity blocker ON blocker.pid = b.pid;
-- result: empty when nothing is blocked
```

Stop a query or a session (needs rights over that session):
```sql
-- no-run
SELECT pg_cancel_backend(12345);      -- cancel the running query, keep the session
SELECT pg_terminate_backend(12345);   -- kill the whole session
```

Table health: dead tuples, last vacuum/analyze, unused indexes, cache hit ratio:
```sql
SELECT relname, n_live_tup, n_dead_tup, last_autovacuum, last_autoanalyze
FROM pg_stat_user_tables ORDER BY n_dead_tup DESC LIMIT 10;
-- result: tables with the most dead rows first

SELECT relname AS table_name, indexrelname AS index_name, idx_scan,
       pg_size_pretty(pg_relation_size(indexrelid)) AS size
FROM pg_stat_user_indexes WHERE idx_scan = 0 ORDER BY pg_relation_size(indexrelid) DESC;
-- result: indexes never used since stats reset (candidates to drop – check replicas first)

SELECT datname, round(100.0 * blks_hit / nullif(blks_hit + blks_read, 0), 2) AS cache_hit_pct
FROM pg_stat_database WHERE datname = current_database();
-- result: one row; on a healthy OLTP database usually above 99
```

Settings, version, extensions, roles:
```sql
SELECT current_setting('server_version_num')::int >= 170000 AS is_pg17_or_newer;
--  is_pg17_or_newer
-- ------------------
--  t

SELECT name, setting, unit, source FROM pg_settings
WHERE name IN ('shared_buffers', 'work_mem', 'max_connections', 'autovacuum') ORDER BY name;
-- result: 4 rows with your server's values

SELECT extname, extversion FROM pg_extension ORDER BY extname;
-- result: at least  plpgsql | 1.0

SELECT rolname, rolsuper, rolcanlogin FROM pg_roles WHERE rolname !~ '^pg_' ORDER BY rolname;
-- result: your own roles (built-in pg_* roles hidden)
```

---
← [Interview Questions](02-interview-questions.md) | [Section overview](README.md) · [Quick view](notes.md) | [Projects to Build](04-projects-to-build.md) →

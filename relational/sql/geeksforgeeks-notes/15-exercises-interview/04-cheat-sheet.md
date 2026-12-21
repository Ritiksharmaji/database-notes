# Cheat Sheet (PostgreSQL)
> Part of **SQL Exercises, Interview Questions and Cheat Sheet** (GeeksforGeeks SQL tutorial, section 15). Notes are in my own words.


## Create and change structure

```sql
-- no-run
CREATE TABLE t (
    id         int GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name       text NOT NULL,
    email      text UNIQUE,
    dept_id    int REFERENCES departments(dept_id) ON DELETE SET NULL,
    salary     numeric(10,2) CHECK (salary >= 0),
    created_at timestamptz DEFAULT now()
);
ALTER TABLE t ADD COLUMN phone text;
ALTER TABLE t ALTER COLUMN phone TYPE varchar(20);
ALTER TABLE t RENAME COLUMN phone TO mobile;
ALTER TABLE t DROP COLUMN mobile;
ALTER TABLE t RENAME TO staff;
CREATE INDEX idx_staff_dept ON staff (dept_id);
CREATE VIEW v AS SELECT ...;
CREATE MATERIALIZED VIEW mv AS SELECT ...;   REFRESH MATERIALIZED VIEW mv;
TRUNCATE staff;   DROP TABLE IF EXISTS staff CASCADE;
```

## Read data

```sql
-- no-run
SELECT DISTINCT col, expr AS alias
FROM a
JOIN b ON b.a_id = a.id            -- LEFT / RIGHT / FULL / CROSS JOIN
WHERE cond                          -- =, <>, >, BETWEEN, IN (...), LIKE/ILIKE, IS NULL, EXISTS (...)
GROUP BY col
HAVING agg_cond
ORDER BY col DESC NULLS LAST
LIMIT 10 OFFSET 20;                 -- or FETCH FIRST 10 ROWS ONLY / WITH TIES

SELECT ... UNION [ALL] SELECT ...;  -- INTERSECT, EXCEPT
WITH c AS (SELECT ...) SELECT ... FROM c;
WITH RECURSIVE r AS (anchor UNION ALL step) SELECT ... FROM r;
SELECT DISTINCT ON (grp) * FROM t ORDER BY grp, score DESC;   -- first row per group
```

## Change data

```sql
-- no-run
INSERT INTO t (a, b) VALUES (1, 'x'), (2, 'y') RETURNING id;
INSERT INTO t (a, b) SELECT ... FROM other;
INSERT INTO t (id, b) VALUES (1, 'x')
    ON CONFLICT (id) DO UPDATE SET b = EXCLUDED.b;        -- upsert
UPDATE t SET b = 'z' WHERE a = 1;
UPDATE t SET total = s.sum FROM (SELECT ...) s WHERE s.id = t.id;   -- update from another table
DELETE FROM t WHERE a = 1 RETURNING *;
DELETE FROM t USING other o WHERE o.id = t.other_id;               -- delete with join
```

## Functions you use daily

| Kind | Functions |
|---|---|
| Aggregate | `COUNT(*)`, `COUNT(DISTINCT x)`, `SUM`, `AVG`, `MIN`, `MAX`, `string_agg(x, ',')`, `array_agg`, `bool_or` |
| Filtered aggregate | `SUM(x) FILTER (WHERE cond)` |
| Window | `ROW_NUMBER`, `RANK`, `DENSE_RANK`, `NTILE(n)`, `LAG/LEAD(x, n)`, `FIRST_VALUE`, `SUM(x) OVER (...)` |
| String | `UPPER`, `LOWER`, `LENGTH`, `TRIM`, `SUBSTRING(s FROM 1 FOR 3)`, `REPLACE`, `CONCAT`, `\|\|`, `SPLIT_PART`, `LEFT/RIGHT` |
| Number | `ROUND(x, 2)`, `CEIL`, `FLOOR`, `ABS`, `MOD` / `%`, `x::numeric` |
| Date | `now()`, `current_date`, `date_trunc('month', d)`, `EXTRACT(YEAR FROM d)`, `age()`, `d + INTERVAL '1 day'`, `to_char(d, 'YYYY-MM-DD')` |
| NULL / logic | `COALESCE(a, b)`, `NULLIF(a, b)`, `CASE WHEN ... THEN ... ELSE ... END`, `GREATEST`, `LEAST` |

## Transactions, users, tuning

```sql
-- no-run
BEGIN;  SAVEPOINT s1;  ROLLBACK TO s1;  COMMIT;  ROLLBACK;
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
CREATE ROLE app_user LOGIN PASSWORD '...';
GRANT SELECT, INSERT ON staff TO app_user;   REVOKE INSERT ON staff FROM app_user;
EXPLAIN ANALYZE SELECT ...;    ANALYZE staff;    VACUUM staff;
```

## psql shortcuts

| Command | Meaning |
|---|---|
| `\l` | list databases |
| `\c dbname` | connect to a database |
| `\dt` / `\d table` | list tables / describe a table |
| `\di`, `\dv`, `\df` | list indexes, views, functions |
| `\x` | expanded (vertical) output on/off |
| `\timing` | show query time |
| `\i file.sql` | run a file |
| `\q` | quit |

## Same thing in PostgreSQL / MySQL / SQL Server

| Task | PostgreSQL | MySQL | SQL Server |
|---|---|---|---|
| Auto-number column | `GENERATED ALWAYS AS IDENTITY` / `SERIAL` | `AUTO_INCREMENT` | `IDENTITY(1,1)` |
| First N rows | `LIMIT n` / `FETCH FIRST n ROWS ONLY` | `LIMIT n` | `TOP (n)` / `OFFSET ... FETCH` |
| Skip rows | `OFFSET m` | `LIMIT m, n` or `OFFSET` | `OFFSET m ROWS FETCH NEXT n ROWS ONLY` |
| Current date-time | `now()` | `NOW()` | `GETDATE()` / `SYSDATETIME()` |
| Concatenate | `a \|\| b`, `concat()` | `CONCAT(a, b)` | `a + b`, `CONCAT()` |
| NULL replace | `COALESCE` | `IFNULL`, `COALESCE` | `ISNULL`, `COALESCE` |
| String length | `length()` | `CHAR_LENGTH()` (`LENGTH` = bytes) | `LEN()` |
| Case-insensitive LIKE | `ILIKE` | `LIKE` (default collation is case-insensitive) | `LIKE` (depends on collation) |
| Upsert | `ON CONFLICT ... DO UPDATE` | `ON DUPLICATE KEY UPDATE` | `MERGE` |
| Rename table | `ALTER TABLE a RENAME TO b` | `RENAME TABLE a TO b` | `EXEC sp_rename 'a', 'b'` |
| Pick a database | `\c db` (new connection) | `USE db` | `USE db` |
| Show tables | `\dt` | `SHOW TABLES` | `SELECT * FROM sys.tables` |
| Show indexes | `\di` / `pg_indexes` | `SHOW INDEXES FROM t` | `sp_helpindex 't'` |
| Boolean type | `boolean` | `TINYINT(1)` / `BOOLEAN` alias | `BIT` |
| Pivot | `FILTER` / `crosstab()` | `CASE` + `SUM` | `PIVOT` |
| Full outer join | `FULL JOIN` | not supported (use `UNION` of LEFT and RIGHT) | `FULL JOIN` |
| Run procedure | `CALL p()` | `CALL p()` | `EXEC p` |
| String aggregate | `string_agg(x, ',')` | `GROUP_CONCAT(x)` | `STRING_AGG(x, ',')` |

---
← [Interview Questions](03-interview-questions.md) | [Section overview](README.md) · [Quick view](notes.md) | [Projects to Build](05-projects-to-build.md) →

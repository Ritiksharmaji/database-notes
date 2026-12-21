# SQL Tables — quick view
> Source topics: GeeksforGeeks SQL tutorial, section 3. Notes are in my own words.

A one-page summary of this section for revision. The full notes, with runnable PostgreSQL examples, are in the topic files listed in [README.md](README.md).

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [CREATE TABLE](01-sql-create-table.md) | `CREATE TABLE name (column type rules, ...)`; add constraints early; `AS SELECT` copies data but not rules. |
| 02 | [DROP TABLE](02-sql-drop-table.md) | Removes data + structure + everything attached; `IF EXISTS` in scripts, `CASCADE` only when you mean it. |
| 03 | [ALTER TABLE: RENAME](03-sql-alter-table-rename.md) | `RENAME TO` for tables, `RENAME COLUMN ... TO` for columns; data is never touched. |
| 04 | [TRUNCATE TABLE](04-sql-truncate-table.md) | Empties the table but keeps the box; fast, no `WHERE`, rollback-able in Postgres. |
| 05 | [Cloning a table](05-sql-cloning-or-copying-a-table.md) | Simple = data without rules, shallow = rules without data, deep = both. |
| 06 | [Temporary tables](06-sql-temporary-tables.md) | Short-lived, private working data; SQL Server `#`/`##`, Postgres `CREATE TEMP TABLE` (local only). |
| 07 | [ALTER TABLE: ADD, DROP, MODIFY](07-sql-alter-table-add-drop-modify.md) | Add, drop or change columns; Postgres says `ALTER COLUMN ... TYPE`, MySQL/Oracle say `MODIFY`. |
| 08 | [Auto increment](08-sql-auto-increment.md) | Let the database number rows; in Postgres prefer `GENERATED ... AS IDENTITY` over `SERIAL`. |
| 09 | [Sequences](09-sql-sequences.md) | A stand-alone number generator (`START`, `INCREMENT`, `MIN/MAX`, `CYCLE`, `CACHE`); numbers are never reused. |
| 10 | [Mini project: student management](10-mini-project-student-management-system.md) | One schema that uses constraints, identity, a sequence default, ALTER, a backup clone and a temp table. |

## Syntax cheat sheet (PostgreSQL)

```sql
-- no-run  (templates)
CREATE TABLE IF NOT EXISTS t (
  id    INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,   -- or SERIAL (old way)
  name  VARCHAR(50) NOT NULL,
  phone VARCHAR(15),                                    -- phone is text, not INT
  marks INT CHECK (marks BETWEEN 0 AND 100) DEFAULT 0
);

ALTER TABLE t ADD COLUMN city TEXT;
ALTER TABLE t ALTER COLUMN marks TYPE NUMERIC(5,2);
ALTER TABLE t DROP COLUMN city;
ALTER TABLE t RENAME COLUMN name TO full_name;
ALTER TABLE t RENAME TO t2;

TRUNCATE t2 [RESTART IDENTITY];        -- empty it, optionally reset the counter
DROP TABLE IF EXISTS t2 [CASCADE];     -- CASCADE also drops dependent views

CREATE TABLE c1 AS SELECT * FROM t;                       -- simple clone: data, no rules
CREATE TABLE c2 (LIKE t INCLUDING ALL);                   -- shallow clone: rules, no data
INSERT INTO c2 SELECT * FROM t;                           -- + this = deep clone

CREATE TEMP TABLE scratch (k INT, v TEXT);                -- gone when the session ends

CREATE SEQUENCE s START WITH 5 INCREMENT BY 5 MINVALUE 0 MAXVALUE 15 CYCLE CACHE 1;
SELECT nextval('s'), currval('s');
```

## Which command when

| | `DELETE` | `TRUNCATE` | `DROP TABLE` |
|---|---|---|---|
| Family | DML | DDL | DDL |
| Removes | chosen rows or all | all rows | rows **and** the table |
| `WHERE` allowed | yes | no | no |
| Speed on big tables | slow (row by row) | very fast | very fast |
| Fires row DELETE triggers | yes | no | no |
| Resets identity | no | `RESTART IDENTITY` (Postgres) / yes (MySQL, SQL Server) | – |
| Rollback | yes | Postgres, SQL Server: yes; MySQL, Oracle: no | Postgres: yes; MySQL, Oracle: no |

| Clone method | Structure | Rows | Keys / unique / auto-number |
|---|---|---|---|
| `CREATE TABLE ... AS SELECT` | columns + types | yes | **no** |
| `LIKE` | yes, with rules | no | mostly yes |
| `LIKE` + `INSERT ... SELECT` | yes, with rules | yes | mostly yes (reset the counter with `setval`) |

## Same thing in other databases

| Task | MySQL | SQL Server | PostgreSQL |
|---|---|---|---|
| describe a table | `DESC t;` | — | `\d t` or `information_schema.columns` |
| rename table | `RENAME TABLE a TO b` | `sp_rename 'a','b'` | `ALTER TABLE a RENAME TO b` |
| change column type | `MODIFY COLUMN c type` | `ALTER COLUMN c type` | `ALTER COLUMN c TYPE type` |
| auto number | `INT AUTO_INCREMENT` | `INT IDENTITY(101,1)` | `GENERATED ALWAYS AS IDENTITY` / `SERIAL` |
| next sequence value | — | `NEXT VALUE FOR s` | `nextval('s')` (Oracle: `s.NEXTVAL`) |
| temp table | drop with `DROP TEMPORARY TABLE t` | `#local`, `##global` | `CREATE TEMP TABLE` (no real global); plain `DROP TABLE` |

## Traps to remember

- **`AS SELECT` drops the rules:** no primary key, unique or auto-number, so duplicates can get in.
- **`LIKE` never copies foreign keys or triggers** (Postgres).
- **Gaps in ids are normal:** sequence numbers are not reused after `ROLLBACK`, and cached numbers are lost when a session ends.
- **An ascending `CYCLE` sequence restarts at `MINVALUE`,** not at `START WITH`.
- **A temp table with the same name hides the real one** in that session; use `public.t` to reach it.
- **Dropping a table that a view or FK depends on fails** unless you add `CASCADE`.
- **Never compute ids with `SELECT max(id) + 1`;** it breaks when two users insert at once.
- **`TRUNCATE` commits by itself in MySQL** but can be rolled back in Postgres.

### One line to remember
`CREATE TABLE` builds the box with rules, `ALTER TABLE` reshapes it, `TRUNCATE` empties it, `DROP TABLE` throws it away; clone with `AS SELECT` (data only) or `LIKE` (rules), use temp tables for scratch work, and let **identity columns / sequences** number your rows – gaps are normal.

## Practice questions

1. You copied `orders` with `CREATE TABLE orders_copy AS SELECT * FROM orders;`. Why can someone now insert two rows with the same `order_id` into the copy, and how do you fix it?
<details><summary>Answer</summary>

`CREATE TABLE ... AS SELECT` copies only column names, types and rows – **not** the primary key, unique constraints or auto-number. Fix it with `ALTER TABLE orders_copy ADD PRIMARY KEY (order_id);`, or clone with `CREATE TABLE orders_copy (LIKE orders INCLUDING ALL);` followed by `INSERT INTO orders_copy SELECT * FROM orders;` and a `setval(...)` for the identity counter.
</details>

2. A sequence is `START WITH 5 INCREMENT BY 5 MINVALUE 0 MAXVALUE 15 CYCLE`. What do the first six `nextval` calls return?
<details><summary>Answer</summary>

`5, 10, 15, 0, 5, 10`. After the maximum (15), an ascending cycling sequence restarts at MINVALUE (0), not at the start value.
</details>

3. Write the PostgreSQL commands to: change `marks` from `INT` to `NUMERIC(5,2)`, rename table `pupil` to `pupil_details`, and remove column `remarks`.
<details><summary>Answer</summary>

```
ALTER TABLE pupil ALTER COLUMN marks TYPE NUMERIC(5,2);
ALTER TABLE pupil RENAME TO pupil_details;
ALTER TABLE pupil_details DROP COLUMN remarks;
```
</details>

4. In PostgreSQL, you run `BEGIN; TRUNCATE results; ROLLBACK;`. Are the rows still there? Would the same be true in MySQL?
<details><summary>Answer</summary>

Yes, in PostgreSQL the rows come back, because `TRUNCATE` is transactional there. In MySQL, `TRUNCATE` commits by itself (implicit commit), so the rows would be gone.
</details>

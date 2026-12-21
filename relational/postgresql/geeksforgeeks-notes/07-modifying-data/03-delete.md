# DELETE
> Part of **Modifying Data** (GeeksforGeeks PostgreSQL tutorial, section 7). Notes are in my own words.

The **`DELETE`** statement **removes rows** from a table.

Key points:
- The **`WHERE`** clause chooses which rows are removed.
- With **no `WHERE`**, **all rows** are removed.
- Even when all rows are gone, the **table itself stays**: its columns, indexes and constraints are still there. Only the data is gone.

## Syntax
```sql
-- no-run
DELETE FROM table_name
WHERE condition;
```

| Part | Meaning |
|---|---|
| `table_name` | the table to delete rows from |
| `WHERE` | which rows to delete; leave it out and every row goes |

## Working: three examples
```sql
DROP TABLE IF EXISTS members CASCADE;
CREATE TABLE members (
    member_id INT PRIMARY KEY,
    full_name TEXT,
    city      TEXT,
    plan      TEXT
);
INSERT INTO members VALUES
 (1, 'Asha',  'Pune',   'Gold'),
 (2, 'Ravi',  'Delhi',  'Silver'),
 (3, 'Neha',  'Indore', 'Gold'),
 (4, 'Karan', 'Pune',   'Basic'),
 (5, 'Meera', 'Delhi',  'Gold');

-- Example 1: delete one row by its unique id
DELETE FROM members WHERE member_id = 2;
SELECT * FROM members ORDER BY member_id;
--  member_id | full_name |  city  | plan
-- -----------+-----------+--------+-------
--          1 | Asha      | Pune   | Gold
--          3 | Neha      | Indore | Gold
--          4 | Karan     | Pune   | Basic
--          5 | Meera     | Delhi  | Gold
-- (4 rows)

-- Example 2: delete every row that shares a value
DELETE FROM members WHERE plan = 'Gold';
SELECT * FROM members ORDER BY member_id;
--  member_id | full_name | city | plan
-- -----------+-----------+------+-------
--          4 | Karan     | Pune | Basic
-- (1 row)

-- Example 3: delete all rows (no WHERE)
DELETE FROM members;
SELECT * FROM members;
--  member_id | full_name | city | plan
-- -----------+-----------+------+------
-- (0 rows)

-- the table and its primary key still exist
SELECT column_name, data_type FROM information_schema.columns
WHERE table_name = 'members' ORDER BY ordinal_position;
--  column_name | data_type
-- -------------+-----------
--  member_id   | integer
--  full_name   | text
--  city        | text
--  plan        | text
-- (4 rows)
```

In psql you can also check the empty table with `\d members` — the structure is still listed.

## RETURNING with DELETE (my addition)
`RETURNING` gives you the rows **as they were just before deletion**. Good for logging, or for "moving" rows to an archive table in one statement (with a CTE).

```sql
DROP TABLE IF EXISTS sessions CASCADE;
DROP TABLE IF EXISTS sessions_archive CASCADE;
CREATE TABLE sessions (session_id INT PRIMARY KEY, username TEXT, last_seen DATE);
CREATE TABLE sessions_archive (session_id INT, username TEXT, last_seen DATE);
INSERT INTO sessions VALUES
 (1, 'asha',  '2026-12-20'),
 (2, 'ravi',  '2026-10-01'),
 (3, 'neha',  '2026-12-19'),
 (4, 'karan', '2026-09-15');

-- move sessions older than 1 Dec 2026 into the archive, in ONE statement
WITH gone AS (
    DELETE FROM sessions
    WHERE last_seen < DATE '2026-12-01'
    RETURNING *
)
INSERT INTO sessions_archive SELECT * FROM gone;

SELECT 'live' AS where_now, * FROM sessions
UNION ALL
SELECT 'archive', * FROM sessions_archive
ORDER BY where_now, session_id;
--  where_now | session_id | username | last_seen
-- -----------+------------+----------+------------
--  archive   |          2 | ravi     | 2026-10-01
--  archive   |          4 | karan    | 2026-09-15
--  live      |          1 | asha     | 2026-12-20
--  live      |          3 | neha     | 2026-12-19
-- (4 rows)
```

## DELETE ... USING — delete based on another table (my addition)
`USING` is the `DELETE` version of `UPDATE ... FROM`: it joins another table, and the join condition goes in `WHERE`.

```sql
DROP TABLE IF EXISTS enrolments CASCADE;
DROP TABLE IF EXISTS dropped_students CASCADE;
CREATE TABLE enrolments (student TEXT, course TEXT);
CREATE TABLE dropped_students (student TEXT PRIMARY KEY);

INSERT INTO enrolments VALUES
 ('Asha', 'DBMS'), ('Ravi', 'DBMS'), ('Ravi', 'Java'), ('Neha', 'Java'), ('Karan', 'OS');
INSERT INTO dropped_students VALUES ('Ravi'), ('Karan');

DELETE FROM enrolments e
USING dropped_students d
WHERE e.student = d.student
RETURNING e.student, e.course;
--  student | course
-- ---------+--------
--  Ravi    | DBMS
--  Ravi    | Java
--  Karan   | OS
-- (3 rows)

SELECT * FROM enrolments ORDER BY student, course;
--  student | course
-- ---------+--------
--  Asha    | DBMS
--  Neha    | Java
-- (2 rows)
```

The same with a subquery (portable): `DELETE FROM enrolments WHERE student IN (SELECT student FROM dropped_students);`

## DELETE vs TRUNCATE (my addition)
| | `DELETE FROM t` | `TRUNCATE t` |
|---|---|---|
| `WHERE` allowed | yes | no, always all rows |
| Speed on big tables | slower (row by row, leaves dead rows for VACUUM) | very fast (throws away the data files) |
| Fires row `DELETE` triggers | yes | no |
| `RETURNING` | yes | no |
| Reset identity counter | no | yes with `RESTART IDENTITY` |
| Inside a transaction, can `ROLLBACK` | yes | yes (in Postgres) |

## One line to remember
`DELETE FROM t WHERE ...` removes rows but keeps the table; `USING` joins another table; `RETURNING` shows what was removed.

See also: [SQL notes — DELETE Statement](../../../sql/geeksforgeeks-notes/05-sql-queries/notes.md)

---
← [UPDATE](02-update.md) | [Section overview](README.md) · [Quick view](notes.md) | [Upsert (INSERT ... ON CONFLICT)](04-upsert.md) →

# SQL Commands: DDL, DQL, DML, DCL, TCL
> Part of **SQL Basics** (GeeksforGeeks SQL tutorial, section 1). Notes are in my own words.

SQL statements are grouped into **five families** by what they do:

```
                         SQL commands
   ┌──────────┬───────────┼────────────┬────────────┐
  DDL        DQL         DML          DCL          TCL
 structure  reading    changing     access      transactions
 CREATE     SELECT     INSERT       GRANT       BEGIN
 ALTER                 UPDATE       REVOKE      COMMIT
 DROP                  DELETE                   ROLLBACK
 TRUNCATE                                       SAVEPOINT
 COMMENT
 RENAME
```

## 1. DDL – Data Definition Language
DDL **defines or changes the structure** (tables, indexes, schemas), not the rows.

| Command | What it does | Shape |
|---|---|---|
| `CREATE` | make a new object (table, index, view, function, procedure, trigger) | `CREATE TABLE t (col type, ...);` |
| `DROP` | delete an object completely | `DROP TABLE t;` |
| `ALTER` | change an object's structure | `ALTER TABLE t ADD COLUMN c type;` |
| `TRUNCATE` | remove **all rows** quickly and free their space; the table stays | `TRUNCATE TABLE t;` |
| `COMMENT` | attach a description to an object in the data dictionary | `COMMENT ON TABLE t IS '...';` |
| `RENAME` | give an object a new name | MySQL: `RENAME TABLE a TO b;` / Postgres: `ALTER TABLE a RENAME TO b;` |

```sql
DROP TABLE IF EXISTS team_member CASCADE;
DROP TABLE IF EXISTS member CASCADE;

CREATE TABLE member (                              -- CREATE
    member_id  INT PRIMARY KEY,
    first_name VARCHAR(50),
    last_name  VARCHAR(50),
    joined_on  DATE
);
ALTER TABLE member ADD COLUMN team VARCHAR(30);    -- ALTER
COMMENT ON TABLE member IS 'People in the company';-- COMMENT
ALTER TABLE member RENAME TO team_member;          -- RENAME (Postgres form)

SELECT obj_description('team_member'::regclass) AS table_comment;
-- result:
--      table_comment
-- -----------------------
--  People in the company
```

## 2. DQL – Data Query Language
DQL **reads** data. The answer comes back as a **result set** (a temporary table).
- There is really **one** DQL command: **`SELECT`**. The other words are **clauses** of `SELECT`:

| Clause | Job |
|---|---|
| `SELECT` | which columns / values to return |
| `FROM` | which table(s) |
| `WHERE` | filter rows **before** grouping |
| `GROUP BY` | put rows with the same value into groups |
| `HAVING` | filter **groups** (after grouping) |
| `DISTINCT` | remove duplicate rows |
| `ORDER BY` | sort, `ASC` or `DESC` |
| `LIMIT` | return only the first N rows (MySQL, PostgreSQL; SQL Server uses `TOP`) |

```sql
DROP TABLE IF EXISTS team_member CASCADE;
CREATE TABLE team_member (member_id INT PRIMARY KEY, first_name VARCHAR(50),
                          last_name VARCHAR(50), joined_on DATE, team VARCHAR(30));
INSERT INTO team_member VALUES
 (1,'Asha','Rao','2023-01-10','Sales'),
 (2,'Ravi','Kumar','2024-06-01','Sales'),
 (3,'Neha','Shah','2022-09-15','HR'),
 (4,'Karan','Das','2025-02-20','Sales');

SELECT first_name, last_name, joined_on
FROM team_member
WHERE team = 'Sales'
ORDER BY joined_on DESC
LIMIT 2;
-- result:
--  first_name | last_name | joined_on
-- ------------+-----------+------------
--  Karan      | Das       | 2025-02-20
--  Ravi       | Kumar     | 2024-06-01

-- GROUP BY + HAVING + DISTINCT in one view (my addition)
SELECT team, count(*) AS people FROM team_member GROUP BY team HAVING count(*) > 1;
-- result: Sales | 3
SELECT DISTINCT team FROM team_member ORDER BY team;
-- result: HR, Sales
```

## 3. DML – Data Manipulation Language
DML **changes the rows** inside tables.

| Command | Job | Shape |
|---|---|---|
| `INSERT` | add new rows | `INSERT INTO t (cols) VALUES (...);` |
| `UPDATE` | change existing rows | `UPDATE t SET col = val WHERE ...;` |
| `DELETE` | remove rows | `DELETE FROM t WHERE ...;` |

```sql
DROP TABLE IF EXISTS team_member CASCADE;
CREATE TABLE team_member (member_id INT PRIMARY KEY, first_name VARCHAR(50),
                          last_name VARCHAR(50), joined_on DATE, team VARCHAR(30));

INSERT INTO team_member (member_id, first_name, last_name, joined_on, team)
VALUES (1, 'Neha', 'Shah', '2022-09-15', 'HR'),
       (2, 'Ravi', 'Kumar', '2024-06-01', 'Sales');

UPDATE team_member SET team = 'Finance' WHERE member_id = 1;
DELETE FROM team_member WHERE member_id = 2;

SELECT member_id, first_name, team FROM team_member;
-- result:
--  member_id | first_name |  team
-- -----------+------------+---------
--          1 | Neha       | Finance
```
Always use a `WHERE` with `UPDATE`/`DELETE` unless you really mean **every** row.

## 4. DCL – Data Control Language
DCL controls **who may do what**.
- **`GRANT`** – give privileges (`SELECT`, `INSERT`, `UPDATE`, ...) on an object to a user/role. You can limit it to some **columns**, and add **`WITH GRANT OPTION`** so that user may pass the privilege on.
- **`REVOKE`** – take privileges back. **`GRANT OPTION FOR`** removes only the "may pass on" right; **`CASCADE`** also removes privileges that user had passed on to others.

```sql
DROP TABLE IF EXISTS team_member CASCADE;
DROP ROLE IF EXISTS sqlnotes_reader;

CREATE TABLE team_member (member_id INT PRIMARY KEY, first_name TEXT, team TEXT);
CREATE ROLE sqlnotes_reader;                     -- a user/role (Postgres)

GRANT SELECT, UPDATE ON team_member TO sqlnotes_reader;

SELECT privilege_type FROM information_schema.role_table_grants
WHERE grantee = 'sqlnotes_reader' ORDER BY privilege_type;
-- result:
--  privilege_type
-- ----------------
--  SELECT
--  UPDATE

REVOKE UPDATE ON team_member FROM sqlnotes_reader;

SELECT privilege_type FROM information_schema.role_table_grants
WHERE grantee = 'sqlnotes_reader';
-- result: SELECT

-- clean up the role (roles live at cluster level, not inside one database)
DROP TABLE team_member;
DROP ROLE sqlnotes_reader;
```

Extra forms (syntax only):
```sql
-- no-run
GRANT UPDATE (team) ON team_member TO ravi;               -- only one column
GRANT SELECT ON team_member TO neha WITH GRANT OPTION;    -- neha may pass it on
REVOKE GRANT OPTION FOR SELECT ON team_member FROM neha;  -- keep SELECT, lose "pass on"
REVOKE SELECT ON team_member FROM neha CASCADE;           -- also from people neha granted
```

## 5. TCL – Transaction Control Language
A **transaction** is a group of statements treated as **one unit**: either **all** of them are saved, or **none**.

| Command | Job |
|---|---|
| `BEGIN` / `BEGIN TRANSACTION` / `START TRANSACTION` | start a transaction (some systems allow a name) |
| `COMMIT` | save all changes for good |
| `ROLLBACK` | undo all changes since `BEGIN` |
| `SAVEPOINT name` | a bookmark inside the transaction |
| `ROLLBACK TO name` | undo only back to that bookmark |

```sql
DROP TABLE IF EXISTS team_member CASCADE;
CREATE TABLE team_member (member_id INT PRIMARY KEY, first_name TEXT, team TEXT);
INSERT INTO team_member VALUES (1,'Asha','Sales'), (2,'Neha','HR');

BEGIN;
  UPDATE team_member SET team = 'Marketing' WHERE team = 'Sales';
  SAVEPOINT after_marketing;
  UPDATE team_member SET team = 'IT' WHERE team = 'HR';
  ROLLBACK TO after_marketing;      -- undo only the IT change
COMMIT;                             -- keep the Marketing change

SELECT * FROM team_member ORDER BY member_id;
-- result:
--  member_id | first_name |   team
-- -----------+------------+-----------
--          1 | Asha       | Marketing
--          2 | Neha       | HR
```

```
Timeline of the transaction above
BEGIN ──► Sales→Marketing ──► SAVEPOINT ──► HR→IT ──► ROLLBACK TO ──► COMMIT
                 kept            ▲              undone ──┘                saved
```

**One line to remember:** DDL = shape, DQL = read, DML = change rows, DCL = permissions, TCL = all-or-nothing.

---
← [SQL Operators](03-sql-operators.md) | [Section overview](README.md) · [Quick view](notes.md) | [SQL Comments](05-sql-comments.md) →

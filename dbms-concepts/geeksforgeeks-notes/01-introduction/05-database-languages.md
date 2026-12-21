# Database Languages
> Part of **Introduction to DBMS** (GeeksforGeeks DBMS tutorial, section 1). Notes are in my own words.

Database languages are **groups of commands** to define, change and protect data. SQL commands are split into five groups.

```
                         SQL
   +---------+---------+-----+-----+--------+
   |   DDL   |   DML   | DCL | TCL |  DQL   |
   | structure| rows   |rights|txn | read   |
```

## 1. DDL - Data Definition Language (structure / schema)
| Command | What it does |
|---|---|
| `CREATE` | Makes a database or object (table, index, view, procedure, function, trigger) |
| `ALTER` | Changes an existing structure (add a column, etc.) |
| `DROP` | Deletes the object completely |
| `TRUNCATE` | Removes **all rows** quickly and frees their space; the table stays |
| `COMMENT` | Saves a note about an object in the data dictionary |
| `RENAME` | Gives an object a new name (in PostgreSQL: `ALTER TABLE ... RENAME TO`) |

```sql
DROP TABLE IF EXISTS learners CASCADE;
DROP TABLE IF EXISTS student CASCADE;

CREATE TABLE student (id INT PRIMARY KEY, name VARCHAR(30));
ALTER TABLE student ADD COLUMN city VARCHAR(30);          -- ALTER
COMMENT ON TABLE student IS 'One row per enrolled student'; -- COMMENT
ALTER TABLE student RENAME TO learners;                   -- RENAME

INSERT INTO learners VALUES (1, 'Asha', 'Pune'), (2, 'Ravi', 'Delhi');
TRUNCATE learners;                                         -- rows gone, table stays

SELECT COUNT(*) AS rows_left FROM learners;
-- result: rows_left = 0

SELECT obj_description('learners'::regclass) AS note;
-- result: note = One row per enrolled student

DROP TABLE learners;                                       -- table itself gone
```

## 2. DML - Data Manipulation Language (rows)
| Command | What it does |
|---|---|
| `INSERT` | Adds new rows |
| `UPDATE` | Changes existing rows |
| `DELETE` | Removes chosen rows |
| `MERGE` | "Upsert": update if the row exists, insert if not |
| `CALL` | Runs a stored procedure (PL/SQL, PL/pgSQL, Java...) |
| `EXPLAIN PLAN` | Shows **how** the DBMS will fetch the data (the access path). In PostgreSQL it is just `EXPLAIN` |
| `LOCK TABLE` | Locks a table to control concurrent access |

```sql
DROP TABLE IF EXISTS wallet CASCADE;
DROP TABLE IF EXISTS topups CASCADE;
DROP PROCEDURE IF EXISTS add_bonus(INT);

CREATE TABLE wallet (user_name VARCHAR(20) PRIMARY KEY, balance INT);
INSERT INTO wallet VALUES ('Asha', 100), ('Ravi', 50), ('Karan', 10);   -- INSERT
UPDATE wallet SET balance = balance + 20 WHERE user_name = 'Ravi';     -- UPDATE
DELETE FROM wallet WHERE user_name = 'Karan';                          -- DELETE

-- MERGE: Asha exists -> update, Neha is new -> insert
CREATE TABLE topups (user_name VARCHAR(20), amount INT);
INSERT INTO topups VALUES ('Asha', 30), ('Neha', 40);
MERGE INTO wallet w
USING topups t ON w.user_name = t.user_name
WHEN MATCHED THEN UPDATE SET balance = w.balance + t.amount
WHEN NOT MATCHED THEN INSERT VALUES (t.user_name, t.amount);

-- CALL a stored procedure
CREATE PROCEDURE add_bonus(amt INT) LANGUAGE sql AS
$$ UPDATE wallet SET balance = balance + amt; $$;
CALL add_bonus(5);

-- LOCK TABLE works inside a transaction
BEGIN;
LOCK TABLE wallet IN EXCLUSIVE MODE;
COMMIT;

SELECT * FROM wallet ORDER BY user_name;
-- result:
--  user_name | balance
--  Asha      | 135
--  Neha      | 45
--  Ravi      | 75
```

```sql
-- no-run (EXPLAIN output depends on the machine and table statistics)
EXPLAIN SELECT * FROM wallet WHERE user_name = 'Asha';
-- typical result:
-- Index Scan using wallet_pkey on wallet  (cost=0.15..8.17 rows=1 width=62)
--   Index Cond: ((user_name)::text = 'Asha'::text)
```

## 3. DCL - Data Control Language (permissions)
| Command | What it does |
|---|---|
| `GRANT` | Gives a privilege (SELECT, INSERT, ...) to a user/role |
| `REVOKE` | Takes the privilege back |

```sql
DROP TABLE IF EXISTS salaries CASCADE;
DROP ROLE IF EXISTS hr_intern;

CREATE TABLE salaries (emp VARCHAR(20), amount INT);
CREATE ROLE hr_intern;
GRANT SELECT, INSERT ON salaries TO hr_intern;     -- give rights
REVOKE INSERT ON salaries FROM hr_intern;          -- take one back

SELECT privilege_type FROM information_schema.role_table_grants
WHERE grantee = 'hr_intern' AND table_name = 'salaries';
-- result: privilege_type = SELECT   (INSERT was revoked)

DROP TABLE salaries;
DROP ROLE hr_intern;
```

## 4. TCL - Transaction Control Language
Keeps a group of changes **all-or-nothing** (atomic) and reliable.
| Command | What it does |
|---|---|
| `COMMIT` | Makes the changes permanent |
| `ROLLBACK` | Undoes the changes |
| `SAVEPOINT` | Puts a marker inside a transaction so you can roll back only to that point |

```sql
DROP TABLE IF EXISTS marks CASCADE;
CREATE TABLE marks (student VARCHAR(20), score INT);

BEGIN;
INSERT INTO marks VALUES ('Asha', 88);
SAVEPOINT after_asha;
INSERT INTO marks VALUES ('Ravi', 999);   -- typo!
ROLLBACK TO SAVEPOINT after_asha;         -- undo only Ravi's row
INSERT INTO marks VALUES ('Ravi', 79);
COMMIT;

BEGIN;
DELETE FROM marks;                        -- oops
ROLLBACK;                                 -- nothing deleted

SELECT * FROM marks ORDER BY student;
-- result:
--  student | score
--  Asha    | 88
--  Ravi    | 79
```

## 5. DQL - Data Query Language
- Only **reads** data, never changes it.
- Main command: `SELECT` (with conditions to pick exactly the rows/columns you need).

```sql
DROP TABLE IF EXISTS courses CASCADE;
CREATE TABLE courses (code VARCHAR(10), title VARCHAR(30), credits INT);
INSERT INTO courses VALUES ('CS301', 'DBMS', 4), ('CS302', 'Networks', 3), ('CS303', 'OS', 4);

SELECT title FROM courses WHERE credits = 4 ORDER BY title;
-- result:
--  title
--  DBMS
--  OS
```

**In short:** DDL = shape, DML = rows, DCL = rights, TCL = transactions, DQL = reading.

---
← [Relational vs NoSQL databases](04-relational-vs-nosql-databases.md) | [Section overview](README.md) · [Quick view](notes.md) | [Applications of DBMS](06-applications-of-dbms.md) →

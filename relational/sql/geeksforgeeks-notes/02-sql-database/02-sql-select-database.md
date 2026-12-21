# SQL Select Database (USE)
> Part of **SQL Database** (GeeksforGeeks SQL tutorial, section 2). Notes are in my own words.

Once you have several databases, you must tell the system **which one** your next queries are for.

## `USE` in MySQL and SQL Server
`USE database_name;` makes that database the **active (default) database for your session**. Every following query runs inside it until you `USE` another one.
```sql
-- no-run
-- MySQL / SQL Server
CREATE DATABASE college_db;
USE college_db;              -- from now on, "students" means college_db.students
SELECT * FROM students;
```

## PostgreSQL has no `USE`
I tried it:
```sql
-- no-run
-- PostgreSQL 17
USE sqlnotes_tmp_college;
-- real output:
-- ERROR:  syntax error at or near "USE"
-- LINE 1: USE sqlnotes_tmp_college;
--         ^
```

**Why?** In Postgres a **connection belongs to one database** for its whole life. You cannot move an open connection to a different database with a SQL statement. To "select" a database you **open a connection to it**. (my addition – this whole part)

### Way 1: `\c` inside psql
`\c` (short for `\connect`) is a **psql meta-command**, not SQL. psql closes the old connection and opens a new one to the other database.
```sql
-- no-run
-- PostgreSQL, inside psql
\c sqlnotes_tmp_college
SELECT current_database();
-- real output:
-- You are now connected to database "sqlnotes_tmp_college" as user "apple".
--    current_database
-- ----------------------
--  sqlnotes_tmp_college
```
You can also change user/host at the same time: `\c dbname username host port`.

### Way 2: choose the database when starting psql
```sql
-- no-run
-- shell
psql -d college_db                 -- -d = which database
psql -h localhost -p 5432 -U asha -d college_db
```

### Way 3: a connection string (what apps use)
Apps (Java, Node, Python...) put the database name **in the connection URL**:
```
postgresql://USER:PASSWORD@HOST:PORT/DATABASE
postgresql://asha@localhost:5432/college_db

JDBC (Spring Boot):  jdbc:postgresql://localhost:5432/college_db
```
To work with another database, the app opens a connection with a different URL.
```sql
-- no-run
-- shell: psql also accepts a connection string
psql "postgresql://localhost:5432/sqlnotes_tmp_college" -c "SELECT current_database();"
-- real output:
--    current_database
-- ----------------------
--  sqlnotes_tmp_college
```

### Check where you are
```sql
SELECT current_database() IS NOT NULL AS connected, current_user IS NOT NULL AS has_user;
-- result:
--  connected | has_user
-- -----------+----------
--  t         | t
```
(`SELECT current_database();` prints the name of the database you are connected to.)

### Schemas: the Postgres way to "switch" inside one database (my addition)
Inside one database, Postgres has **schemas** (folders for tables). `SET search_path` decides which schema an unqualified table name means – this is the closest thing to MySQL's `USE`. (In MySQL, "database" and "schema" mean the same thing.)
```sql
DROP SCHEMA IF EXISTS hostel CASCADE;
CREATE SCHEMA hostel;
CREATE TABLE hostel.room (room_no INT PRIMARY KEY, beds INT);
INSERT INTO hostel.room VALUES (101, 2), (102, 3);

SET search_path TO hostel, public;   -- look in "hostel" first
SELECT * FROM room;                  -- no prefix needed now
-- result:
--  room_no | beds
-- ---------+------
--      101 |    2
--      102 |    3

RESET search_path;
DROP SCHEMA hostel CASCADE;
```

## Querying data in the selected database
Once you are in the right database, normal `SELECT` works on its tables.

### 1. Basic SELECT – all columns, all rows
```sql
DROP TABLE IF EXISTS employee CASCADE;
CREATE TABLE employee (emp_id INT PRIMARY KEY, name TEXT, age INT, city TEXT);
INSERT INTO employee VALUES (1,'Asha',29,'Pune'), (2,'Ravi',34,'Delhi'), (3,'Neha',26,'Mumbai');

SELECT * FROM employee;
-- result:
--  emp_id | name | age |  city
-- --------+------+-----+--------
--       1 | Asha |  29 | Pune
--       2 | Ravi |  34 | Delhi
--       3 | Neha |  26 | Mumbai
```

### 2. Selecting only some columns
```sql
DROP TABLE IF EXISTS employee CASCADE;
CREATE TABLE employee (emp_id INT PRIMARY KEY, name TEXT, age INT, city TEXT);
INSERT INTO employee VALUES (1,'Asha',29,'Pune'), (2,'Ravi',34,'Delhi'), (3,'Neha',26,'Mumbai');

SELECT name, age FROM employee;
-- result:
--  name | age
-- ------+-----
--  Asha |  29
--  Ravi |  34
--  Neha |  26
```

## Same thing in MySQL / SQL Server / PostgreSQL
| Task | MySQL | SQL Server | PostgreSQL |
|---|---|---|---|
| select database | `USE db;` | `USE db;` | `\c db` / `psql -d db` / connection URL |
| which DB am I in? | `SELECT DATABASE();` | `SELECT DB_NAME();` | `SELECT current_database();` |
| table in another DB | `otherdb.table` | `otherdb.dbo.table` | not directly (needs `postgres_fdw` / `dblink`) |

**In short:** `USE` picks the active database in MySQL/SQL Server; Postgres picks the database **when you connect** (`\c`, `-d`, or the URL), and uses `search_path` for schemas.

---
← [SQL CREATE DATABASE](01-sql-create-database.md) | [Section overview](README.md) · [Quick view](notes.md) | [SQL Rename Database](03-sql-rename-database.md) →

# SQL Database
> Source topics: GeeksforGeeks SQL tutorial, section 2. Notes are in my own words.

This section is about the **database itself** (the container), not the tables inside it.

Important for practice: commands like `CREATE DATABASE`, `DROP DATABASE` and `ALTER DATABASE ... RENAME` work on the whole server, so they are in `-- no-run` blocks here. I ran each of them by hand in `psql` (connected to the `postgres` database, using throwaway names) and copied the **real PostgreSQL 17 output** into the comments.

```
 One database server (cluster)
 ├── database: postgres
 ├── database: college_db
 │     └── schema: public
 │           ├── table: students
 │           └── table: courses
 └── database: shop_db
       └── schema: public
             └── table: orders
 A database = a separate container for related tables and other objects.
```

## ===== SQL CREATE DATABASE =====
A **database** is a separate container that keeps a group of related tables, views and other objects together (for example, one database per application). You make one with `CREATE DATABASE` followed by a name.

### Naming the database
- Use **letters, digits and underscores** (`college_db`, `shop2026`).
- A name **with spaces** is possible only if you quote it – backticks in MySQL (`` `my db` ``), double quotes in Postgres (`"my db"`). Better to avoid spaces.

### Syntax
```sql
-- no-run
CREATE DATABASE database_name;
```

### Example
```sql
-- no-run
-- PostgreSQL (run in psql while connected to the "postgres" database)
CREATE DATABASE sqlnotes_tmp_college;
-- real output:
-- CREATE DATABASE
```

### If the name already exists
Creating a second database with the same name fails:
```sql
-- no-run
CREATE DATABASE sqlnotes_tmp_college;
-- real output:
-- ERROR:  database "sqlnotes_tmp_college" already exists
```
Two ways out: choose a different name, or use `IF NOT EXISTS`.

`IF NOT EXISTS` works in **MySQL**:
```sql
-- no-run
-- MySQL only
CREATE DATABASE IF NOT EXISTS college_db;
```

**PostgreSQL does not support it** for databases (it does for tables) – I tested it:
```sql
-- no-run
-- PostgreSQL 17
CREATE DATABASE IF NOT EXISTS sqlnotes_tmp_college;
-- real output:
-- ERROR:  syntax error at or near "NOT"
-- LINE 1: CREATE DATABASE IF NOT EXISTS sqlnotes_tmp_college;
--                            ^
```

Postgres workaround (my addition): build the command only if the name is missing, and let psql run it with `\gexec`:
```sql
-- no-run
-- PostgreSQL, psql only (\gexec is a psql command)
SELECT 'CREATE DATABASE sqlnotes_tmp_hostel'
WHERE NOT EXISTS (SELECT FROM pg_database WHERE datname = 'sqlnotes_tmp_hostel')\gexec
-- real output the first time:   CREATE DATABASE
-- second time: nothing happens (no row, so nothing to execute), and no error
```
From the shell you can also use the `createdb` program: `createdb college_db` (my addition).

### 1. Checking that the database was created
MySQL lists databases with `SHOW DATABASES;`. In Postgres that is not a SQL command (I got `ERROR: unrecognized configuration parameter "databases"`, because Postgres's `SHOW` only shows settings). Instead:

| Tool | MySQL | SQL Server | PostgreSQL |
|---|---|---|---|
| list databases | `SHOW DATABASES;` | `SELECT name FROM sys.databases;` | `\l` in psql, or query `pg_database` |

```sql
-- the catalog table pg_database has one row per database (this runs anywhere)
SELECT datname
FROM pg_database
WHERE datname IN ('postgres', 'template1')
ORDER BY datname;
-- result:
--   datname
-- -----------
--  postgres
--  template1
```
(`template1` is the database Postgres copies every time you run `CREATE DATABASE` – my addition.)

### 2. Switching to the database
After creating it, you must **go into** the database before you can make tables there. MySQL and SQL Server use `USE` (next topic). In Postgres you **connect** to it (`\c name`).

### 3. Deleting the database
`DROP DATABASE name;` removes it **for good**, with all its data (full topic below).

**In short:** `CREATE DATABASE name;` makes a new empty container; in Postgres list them with `\l` and there is no `IF NOT EXISTS`.

## ===== SQL Select Database (USE) =====
Once you have several databases, you must tell the system **which one** your next queries are for.

### `USE` in MySQL and SQL Server
`USE database_name;` makes that database the **active (default) database for your session**. Every following query runs inside it until you `USE` another one.
```sql
-- no-run
-- MySQL / SQL Server
CREATE DATABASE college_db;
USE college_db;              -- from now on, "students" means college_db.students
SELECT * FROM students;
```

### PostgreSQL has no `USE`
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

#### Way 1: `\c` inside psql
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

#### Way 2: choose the database when starting psql
```sql
-- no-run
-- shell
psql -d college_db                 -- -d = which database
psql -h localhost -p 5432 -U asha -d college_db
```

#### Way 3: a connection string (what apps use)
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

#### Check where you are
```sql
SELECT current_database() IS NOT NULL AS connected, current_user IS NOT NULL AS has_user;
-- result:
--  connected | has_user
-- -----------+----------
--  t         | t
```
(`SELECT current_database();` prints the name of the database you are connected to.)

#### Schemas: the Postgres way to "switch" inside one database (my addition)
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

### Querying data in the selected database
Once you are in the right database, normal `SELECT` works on its tables.

#### 1. Basic SELECT – all columns, all rows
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

#### 2. Selecting only some columns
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

### Same thing in MySQL / SQL Server / PostgreSQL
| Task | MySQL | SQL Server | PostgreSQL |
|---|---|---|---|
| select database | `USE db;` | `USE db;` | `\c db` / `psql -d db` / connection URL |
| which DB am I in? | `SELECT DATABASE();` | `SELECT DB_NAME();` | `SELECT current_database();` |
| table in another DB | `otherdb.table` | `otherdb.dbo.table` | not directly (needs `postgres_fdw` / `dblink`) |

**In short:** `USE` picks the active database in MySQL/SQL Server; Postgres picks the database **when you connect** (`\c`, `-d`, or the URL), and uses `search_path` for schemas.

## ===== SQL Rename Database =====
Renaming changes **only the name**. All tables, data and structure stay exactly the same.

Why rename?
- to make it easier to recognise (`db1` → `college_db`),
- to follow the naming rules of a project or app,
- to tidy up during a migration or upgrade (`shop_old`, `shop_v2`).

### SQL Server: `MODIFY NAME`
```sql
-- no-run
-- SQL Server (T-SQL)
-- general form
ALTER DATABASE old_database_name MODIFY NAME = new_database_name;

-- Step 1: create a database
CREATE DATABASE Trial;
-- Step 2: rename it
ALTER DATABASE Trial MODIFY NAME = Practice;
```

### PostgreSQL: `RENAME TO`
`MODIFY NAME` does not exist in Postgres (I got `ERROR: syntax error at or near "="`). Use:
```sql
-- no-run
-- PostgreSQL 17, connected to the "postgres" database
ALTER DATABASE sqlnotes_tmp_college RENAME TO sqlnotes_tmp_campus;
-- real output:
-- ALTER DATABASE
```

### Same thing in other systems
| System | Rename a database |
|---|---|
| SQL Server | `ALTER DATABASE a MODIFY NAME = b;` |
| PostgreSQL | `ALTER DATABASE a RENAME TO b;` |
| MySQL | no rename command (my addition): create the new DB, move each table with `RENAME TABLE a.t TO b.t;`, drop the old one |

### Troubleshooting a rename
1. **Database is in use.** Other connections must be closed first. I tested this in Postgres with another session open on the database:
   ```sql
   -- no-run
   -- PostgreSQL 17, another psql session is connected to sqlnotes_tmp_college
   ALTER DATABASE sqlnotes_tmp_college RENAME TO sqlnotes_tmp_campus;
   -- real output:
   -- ERROR:  database "sqlnotes_tmp_college" is being accessed by other users
   -- DETAIL:  There is 1 other session using the database.
   ```
   You also **cannot rename the database you are connected to** – connect to `postgres` first:
   ```sql
   -- no-run
   -- PostgreSQL 17, while connected to sqlnotes_tmp_college itself
   ALTER DATABASE sqlnotes_tmp_college RENAME TO sqlnotes_tmp_campus;
   -- real output:
   -- ERROR:  current database cannot be renamed
   ```
2. **No permission.** You need to be the owner (plus the `CREATEDB` right) or a superuser / admin.
3. **Bad name.** Follow the naming rules of your DBMS and do not use reserved words.

**In short:** rename keeps all data; SQL Server says `MODIFY NAME =`, Postgres says `RENAME TO`, and nobody may be connected to it.

## ===== SQL DROP DATABASE =====
`DROP DATABASE` **deletes a database and everything inside it** – all tables, data, views, functions. There is **no undo**.

Key points:
- **Permanent:** all data and objects are gone.
- **Backup first:** take a backup before you drop (Postgres: `pg_dump college_db > college.sql` – my addition).
- **Privileges:** you need the right permissions (owner or superuser in Postgres).
- **State of the database:** whether the drop is allowed depends on the DBMS and on what is happening in the database (for example, open connections).

### Syntax
```sql
-- no-run
DROP DATABASE database_name;
DROP DATABASE IF EXISTS database_name;
```

### Working, step by step
1. **Create a practice database.**
   ```sql
   -- no-run
   -- PostgreSQL 17
   CREATE DATABASE sqlnotes_tmp_hostel;
   -- real output:
   -- CREATE DATABASE
   ```
2. **Check it is there.** (MySQL: `SHOW DATABASES;`, Postgres: `\l` or the query below.)
   ```sql
   -- no-run
   SELECT datname FROM pg_database WHERE datname LIKE 'sqlnotes_tmp%';
   -- real output:
   --        datname
   -- ---------------------
   --  sqlnotes_tmp_hostel
   ```
3. **Drop it.**
   ```sql
   -- no-run
   DROP DATABASE sqlnotes_tmp_hostel;
   -- real output:
   -- DROP DATABASE
   ```
4. **Check it is gone** – run the step 2 query again: the name is no longer listed.

### `DROP DATABASE IF EXISTS`
Dropping a name that does not exist is an **error**, which stops a script. `IF EXISTS` turns that into a harmless **notice**, so it is safer in setup scripts. (Works in MySQL, PostgreSQL and SQL Server 2016+.)
```sql
-- no-run
-- PostgreSQL 17
DROP DATABASE sqlnotes_tmp_hostel;
-- real output:
-- ERROR:  database "sqlnotes_tmp_hostel" does not exist

DROP DATABASE IF EXISTS sqlnotes_tmp_hostel;
-- real output:
-- NOTICE:  database "sqlnotes_tmp_hostel" does not exist, skipping
-- DROP DATABASE
```

### Things that block a drop in PostgreSQL (my addition)
| Situation | Real error I got | Fix |
|---|---|---|
| You are connected to that database | `ERROR: cannot drop the currently open database` | `\c postgres` first |
| Someone else is connected | `ERROR: database "..." is being accessed by other users` + `DETAIL: There is 1 other session using the database.` | ask them to disconnect, or use `WITH (FORCE)` |

`WITH (FORCE)` (Postgres 13+) kills the other sessions and then drops:
```sql
-- no-run
-- PostgreSQL 17, another session was connected
DROP DATABASE sqlnotes_tmp_campus WITH (FORCE);
-- real output:
-- DROP DATABASE
-- (the other session was disconnected with:
--  FATAL:  terminating connection due to administrator command)
```
From the shell you can also run `dropdb college_db`.

**One line to remember:** `DROP DATABASE` is the biggest delete in SQL – back up first, use `IF EXISTS` in scripts, and in Postgres disconnect from it before dropping.

### One line to remember
A database is the outer container: `CREATE DATABASE` makes it, `USE` (MySQL/SQL Server) or **connecting** (`\c`, `-d`, URL in Postgres) selects it, `ALTER DATABASE ... RENAME TO` (Postgres) / `MODIFY NAME` (SQL Server) renames it, and `DROP DATABASE` deletes it forever.

## Practice questions

1. A teammate writes `USE shop_db;` in a PostgreSQL script and it fails. Why, and what should they do?
<details><summary>Answer</summary>

Postgres has no `USE` statement, because one connection is tied to one database. In psql they should write `\c shop_db`; when running a script they can start psql with `psql -d shop_db -f script.sql`; in an app they put `shop_db` at the end of the connection URL.
</details>

2. Write a safe cleanup line that removes the database `test_db` only if it exists, even if a forgotten session is still connected (PostgreSQL 13+).
<details><summary>Answer</summary>

`DROP DATABASE IF EXISTS test_db WITH (FORCE);` – run it while connected to a different database such as `postgres`.
</details>

3. Rename database `trial` to `practice` in SQL Server and in PostgreSQL.
<details><summary>Answer</summary>

SQL Server: `ALTER DATABASE trial MODIFY NAME = practice;`
PostgreSQL: `ALTER DATABASE trial RENAME TO practice;` (nobody may be connected to `trial`, including you).
</details>

4. In PostgreSQL, how do you list all databases with SQL (not a psql command)?
<details><summary>Answer</summary>

`SELECT datname FROM pg_database;` – optionally add `WHERE NOT datistemplate` to hide `template0` and `template1`.
</details>

# SQL CREATE DATABASE
> Part of **SQL Database** (GeeksforGeeks SQL tutorial, section 2). Notes are in my own words.

A **database** is a separate container that keeps a group of related tables, views and other objects together (for example, one database per application). You make one with `CREATE DATABASE` followed by a name.

## Naming the database
- Use **letters, digits and underscores** (`college_db`, `shop2026`).
- A name **with spaces** is possible only if you quote it – backticks in MySQL (`` `my db` ``), double quotes in Postgres (`"my db"`). Better to avoid spaces.

## Syntax
```sql
-- no-run
CREATE DATABASE database_name;
```

## Example
```sql
-- no-run
-- PostgreSQL (run in psql while connected to the "postgres" database)
CREATE DATABASE sqlnotes_tmp_college;
-- real output:
-- CREATE DATABASE
```

## If the name already exists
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

## 1. Checking that the database was created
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

## 2. Switching to the database
After creating it, you must **go into** the database before you can make tables there. MySQL and SQL Server use `USE` (next topic). In Postgres you **connect** to it (`\c name`).

## 3. Deleting the database
`DROP DATABASE name;` removes it **for good**, with all its data (full topic below).

**In short:** `CREATE DATABASE name;` makes a new empty container; in Postgres list them with `\l` and there is no `IF NOT EXISTS`.

---
[Section overview](README.md) · [Quick view](notes.md) | [SQL Select Database (USE)](02-sql-select-database.md) →

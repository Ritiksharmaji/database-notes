# SQL DROP DATABASE
> Part of **SQL Database** (GeeksforGeeks SQL tutorial, section 2). Notes are in my own words.

`DROP DATABASE` **deletes a database and everything inside it** – all tables, data, views, functions. There is **no undo**.

Key points:
- **Permanent:** all data and objects are gone.
- **Backup first:** take a backup before you drop (Postgres: `pg_dump college_db > college.sql` – my addition).
- **Privileges:** you need the right permissions (owner or superuser in Postgres).
- **State of the database:** whether the drop is allowed depends on the DBMS and on what is happening in the database (for example, open connections).

## Syntax
```sql
-- no-run
DROP DATABASE database_name;
DROP DATABASE IF EXISTS database_name;
```

## Working, step by step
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

## `DROP DATABASE IF EXISTS`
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

## Things that block a drop in PostgreSQL (my addition)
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

---
← [SQL Rename Database](03-sql-rename-database.md) | [Section overview](README.md) · [Quick view](notes.md)

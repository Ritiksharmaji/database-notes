# SQL Rename Database
> Part of **SQL Database** (GeeksforGeeks SQL tutorial, section 2). Notes are in my own words.

Renaming changes **only the name**. All tables, data and structure stay exactly the same.

Why rename?
- to make it easier to recognise (`db1` → `college_db`),
- to follow the naming rules of a project or app,
- to tidy up during a migration or upgrade (`shop_old`, `shop_v2`).

## SQL Server: `MODIFY NAME`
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

## PostgreSQL: `RENAME TO`
`MODIFY NAME` does not exist in Postgres (I got `ERROR: syntax error at or near "="`). Use:
```sql
-- no-run
-- PostgreSQL 17, connected to the "postgres" database
ALTER DATABASE sqlnotes_tmp_college RENAME TO sqlnotes_tmp_campus;
-- real output:
-- ALTER DATABASE
```

## Same thing in other systems
| System | Rename a database |
|---|---|
| SQL Server | `ALTER DATABASE a MODIFY NAME = b;` |
| PostgreSQL | `ALTER DATABASE a RENAME TO b;` |
| MySQL | no rename command (my addition): create the new DB, move each table with `RENAME TABLE a.t TO b.t;`, drop the old one |

## Troubleshooting a rename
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

---
← [SQL Select Database (USE)](02-sql-select-database.md) | [Section overview](README.md) · [Quick view](notes.md) | [SQL DROP DATABASE](04-sql-drop-database.md) →

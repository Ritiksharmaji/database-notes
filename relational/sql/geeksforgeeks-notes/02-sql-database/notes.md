# SQL Database — quick view
> Source topics: GeeksforGeeks SQL tutorial, section 2. Notes are in my own words.

A one-page summary of this section for revision. The full notes, with real PostgreSQL 17 outputs and errors, are in the topic files listed in [README.md](README.md).

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [CREATE DATABASE](01-sql-create-database.md) | `CREATE DATABASE name;` makes a new empty container; Postgres has no `IF NOT EXISTS` for databases. |
| 02 | [Select database (USE)](02-sql-select-database.md) | MySQL/SQL Server use `USE db;`; Postgres picks the database **when you connect** (`\c`, `-d`, URL). |
| 03 | [Rename database](03-sql-rename-database.md) | Only the name changes; SQL Server `MODIFY NAME =`, Postgres `RENAME TO`, and nobody may be connected. |
| 04 | [DROP DATABASE](04-sql-drop-database.md) | Deletes the database and everything in it, with no undo: back up first, use `IF EXISTS` in scripts. |

## Life cycle of a database

```
 CREATE DATABASE college_db
        │
        ▼
 select it ── MySQL / SQL Server: USE college_db;
        │      Postgres: \c college_db  |  psql -d college_db  |  .../college_db in the URL
        ▼
 work inside it (CREATE TABLE, SELECT, ...)
        │
        ▼
 rename it ── ALTER DATABASE college_db RENAME TO campus_db;   (connect elsewhere first)
        │
        ▼
 DROP DATABASE IF EXISTS campus_db;    (back up first — no undo)
```

## Syntax cheat sheet (PostgreSQL)

```sql
-- no-run  (templates)
CREATE DATABASE college_db;
SELECT datname FROM pg_database WHERE NOT datistemplate;   -- list databases with SQL
SELECT current_database();                                  -- where am I?
ALTER DATABASE college_db RENAME TO campus_db;              -- run from another database
DROP DATABASE IF EXISTS campus_db;
DROP DATABASE IF EXISTS campus_db WITH (FORCE);             -- Postgres 13+: ends other sessions

-- "create if missing" workaround, run in psql
SELECT 'CREATE DATABASE college_db'
WHERE NOT EXISTS (SELECT FROM pg_database WHERE datname = 'college_db')\gexec

-- closest thing to USE inside one database: schemas
SET search_path TO hostel, public;
```

```bash
psql -d college_db                          # open psql on a database
psql "postgresql://localhost:5432/college_db" -c "SELECT current_database();"
createdb college_db   /   dropdb college_db # shell helpers
pg_dump college_db > college.sql            # backup before dropping
```

## Same thing in other databases

| Task | MySQL | SQL Server | PostgreSQL |
|---|---|---|---|
| create if missing | `CREATE DATABASE IF NOT EXISTS db;` | — | not supported (use the `\gexec` trick) |
| list databases | `SHOW DATABASES;` | `SELECT name FROM sys.databases;` | `\l` or query `pg_database` |
| select database | `USE db;` | `USE db;` | `\c db` / `psql -d db` / connection URL |
| which DB am I in? | `SELECT DATABASE();` | `SELECT DB_NAME();` | `SELECT current_database();` |
| table in another DB | `otherdb.table` | `otherdb.dbo.table` | not directly (`postgres_fdw` / `dblink`) |
| rename database | no command: move tables with `RENAME TABLE a.t TO b.t` | `ALTER DATABASE a MODIFY NAME = b;` | `ALTER DATABASE a RENAME TO b;` |
| drop database | `DROP DATABASE [IF EXISTS] db;` | `DROP DATABASE [IF EXISTS] db;` (2016+) | `DROP DATABASE [IF EXISTS] db [WITH (FORCE)];` |

## Traps to remember

- **No `USE` in Postgres:** one connection belongs to one database for its whole life; reconnect instead.
- **`SHOW DATABASES` fails in Postgres:** its `SHOW` only shows settings.
- **You cannot rename or drop the database you are connected to;** `\c postgres` first.
- **Other open sessions block** rename and drop ("is being accessed by other users"); disconnect them or use `WITH (FORCE)` for a drop.
- **`DROP DATABASE` has no undo** and needs owner or superuser rights; take a `pg_dump` first.
- **Database vs schema:** in MySQL they are the same thing; in Postgres a schema is a folder of tables inside one database.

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

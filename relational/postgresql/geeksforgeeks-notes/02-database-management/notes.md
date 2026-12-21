# Database Management — quick view
> Source topics: GeeksforGeeks PostgreSQL tutorial, section 2. Notes are in my own words.

A one-page summary of this section for revision. The full notes, with runnable PostgreSQL examples, are in the topic files listed in [README.md](README.md).

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [Create database](01-create-database.md) | `CREATE DATABASE name [WITH OWNER/TEMPLATE/ENCODING/...]` or `createdb` in the shell; it copies `template1`. |
| 02 | [Show databases](02-show-databases.md) | No `SHOW DATABASES` in Postgres: use `\l` / `\l+` or `SELECT datname FROM pg_database`. |
| 03 | [ALTER DATABASE](03-alter-database.md) | Rename, change owner, move tablespace, set/reset defaults, set a connection limit — without re-creating. |
| 04 | [Rename database](04-rename-database.md) | Leave it, end other sessions, then `ALTER DATABASE old RENAME TO new`. |
| 05 | [DROP DATABASE](05-drop-database.md) | Permanent delete; not from inside it, one per statement, `WITH (FORCE)` ends other sessions. |
| 06 | [Mini project: lifecycle script](06-mini-project-database-lifecycle-script.md) | One script: create → configure → rename → inspect → drop, each step checked with a catalog query. |

## Lifecycle at a glance

```
 CREATE DATABASE ──> \l / pg_database ──> ALTER DATABASE ... SET ──> RENAME TO ──> DROP DATABASE
   (copies template1)    (list, check)       (defaults for NEW         (nobody      (nobody connected,
                                              sessions only)          connected)    no undo)
```

## Syntax cheat sheet

```sql
-- no-run  (templates)
CREATE DATABASE shop
  WITH OWNER = app_role TEMPLATE = template0 ENCODING = 'UTF8'
       LC_COLLATE = 'C' LC_CTYPE = 'C' CONNECTION LIMIT = 20;
COMMENT ON DATABASE shop IS 'Practice shop database';

SELECT datname FROM pg_database WHERE NOT datistemplate;           -- list (SQL)
SELECT datname, pg_size_pretty(pg_database_size(datname)) FROM pg_database;  -- sizes

ALTER DATABASE shop RENAME TO shop_old;                -- nobody connected
ALTER DATABASE shop OWNER TO new_owner;                -- role must exist
ALTER DATABASE shop SET TABLESPACE fastdisk;
ALTER DATABASE shop SET timezone = 'Asia/Kolkata';     -- default for new sessions
ALTER DATABASE shop RESET timezone;                    -- or RESET ALL
ALTER DATABASE shop CONNECTION LIMIT 100;              -- -1 = unlimited
ALTER DATABASE shop ALLOW_CONNECTIONS false;           -- block new logins

SELECT pg_terminate_backend(pid) FROM pg_stat_activity
WHERE datname = 'shop' AND pid <> pg_backend_pid();    -- end other sessions

DROP DATABASE IF EXISTS shop;                          -- NOTICE if missing
DROP DATABASE shop WITH (FORCE);                       -- PG 13+: ends sessions first
```

```bash
createdb -e -E UTF8 -T template0 shop "description"   # -e shows the SQL it sends
psql -l                                               # list databases from the shell
dropdb --if-exists shop                               # shell DROP DATABASE
dropdb --force shop                                   # same as WITH (FORCE)
```

## Same thing in other databases

| Task | MySQL | SQL Server | PostgreSQL |
|---|---|---|---|
| List databases | `SHOW DATABASES;` | `SELECT name FROM sys.databases;` | `\l` or `pg_database` |
| Switch database | `USE shop;` | `USE shop;` | `\c shop` (new connection) |
| Create if missing | `CREATE DATABASE IF NOT EXISTS` | — | no such form: `DROP ... IF EXISTS` first, or check `pg_database` |

## template1 vs template0

| | template1 | template0 |
|---|---|---|
| Used by default | yes | no |
| Can be changed | yes — additions appear in every new database | no, a clean copy |
| Connections | allowed | not allowed |
| Use it for | normal creates | a different encoding/locale, or a clean restore target |

## Traps to remember

- **`CREATE DATABASE` / `DROP DATABASE` cannot run inside a transaction block.**
- **You cannot rename or drop the database you are connected to** — `\c postgres` first.
- **"Being accessed by other users"** → end sessions with `pg_terminate_backend`, or use `WITH (FORCE)` for a drop.
- **A database used as a template must have nobody connected** while it is copied.
- **`ALTER DATABASE ... SET` affects new sessions only**; reconnect to see it.
- **One database per `DROP DATABASE`** — a comma list is a syntax error.
- **Encoding and locale are chosen at creation**; changing them later means dump and reload.
- **Connection limits do not apply to superusers.**
- **No undo for a drop** — take a `pg_dump` first if the data may be needed.

### One line to remember
**Create (`CREATE DATABASE`/`createdb`) → list (`\l`, `pg_database`) → change (`ALTER DATABASE`) → rename (nobody connected) → drop (`DROP DATABASE`/`dropdb`, not from inside).**

## Practice questions
1. You run `ALTER DATABASE shop RENAME TO shop_old;` and get "is being accessed by other users". What do you do?
<details><summary>Answer</summary>

Connect to another database (e.g. `\c postgres`), optionally block new logins with `ALTER DATABASE shop ALLOW_CONNECTIONS false;`, end the other sessions with
`SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE datname = 'shop' AND pid <> pg_backend_pid();`
then run the rename again (and turn connections back on).
</details>

2. Write two ways to list databases in PostgreSQL.
<details><summary>Answer</summary>

In psql: `\l` (or `\l+` for sizes and descriptions). In SQL: `SELECT datname FROM pg_database;` (add `WHERE NOT datistemplate` to hide templates).
</details>

3. What is the difference between `template1` and `template0`?
<details><summary>Answer</summary>

`CREATE DATABASE` copies `template1` by default, so anything added to template1 shows up in new databases. `template0` is a clean copy that never changes and doesn't allow connections; use it to create a database with a different encoding/locale or as a clean target for a restore.
</details>

4. After `ALTER DATABASE school SET timezone = 'Asia/Kolkata';` your open psql session still shows the old timezone. Why?
<details><summary>Answer</summary>

Database-level settings are defaults applied when a session **starts**. Sessions that are already open keep their values; reconnect (`\c school`) to pick up the new default.
</details>

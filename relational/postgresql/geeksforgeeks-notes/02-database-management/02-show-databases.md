# Show Databases
> Part of **Database Management** (GeeksforGeeks PostgreSQL tutorial, section 2). Notes are in my own words.

PostgreSQL has **no `SHOW DATABASES` command** (that is MySQL). Two ways instead:
1. psql meta-commands **`\l`** or **`\l+`**.
2. A **SELECT** on the **`pg_database`** system catalog.

## Method 1: psql meta-commands
```bash
psql -d postgres -c '\l'          # name, owner, encoding, collation, access privileges
psql -d postgres -c '\l+'         # same + size, tablespace, description
psql -d postgres -c '\l pgnotes*' # (my addition) only names matching a pattern
psql -l                           # (my addition) list without opening an interactive session
```
`\l+` output from my test (cut to the useful columns):
```
        Name        | Owner | Encoding | ... |  Size   | Tablespace |         Description
--------------------+-------+----------+-----+---------+------------+-----------------------------
 pgnotes_tmp_cli    | apple | UTF8     | ... | 7465 kB | pg_default | Created from the shell
 pgnotes_tmp_school | apple | UTF8     | ... | 7537 kB | pg_default | Practice DB for school data
```
`\list` is the long name of `\l`. Run it as a superuser (e.g. `postgres`) to see every database with full details.

## Method 2: SELECT from pg_database
`pg_database` is a **system catalog** (an internal table) with one row per database. The column **`datname`** holds the name.
```sql
-- no-run
SELECT column_name FROM pg_database;    -- general form
```
```sql
SELECT datname FROM pg_database WHERE datname IN ('postgres', 'template0', 'template1') ORDER BY datname;
-- result:
--   datname
-- -----------
--  postgres
--  template0
--  template1
-- (a plain "SELECT datname FROM pg_database;" also lists all your own databases)
```

Useful extra queries (my addition):
```sql
-- hide the template databases
SELECT count(*) > 0 AS has_dbs FROM pg_database WHERE NOT datistemplate;
-- result: t

-- what makes the templates special
SELECT datname, datistemplate, datallowconn FROM pg_database WHERE datname LIKE 'template%' ORDER BY datname;
-- result:
--   datname  | datistemplate | datallowconn
-- -----------+---------------+--------------
--  template0 | t             | f            (nobody may connect)
--  template1 | t             | t

-- which database am I in, and how big is it?
SELECT current_database() IS NOT NULL AS connected,
       pg_size_pretty(pg_database_size(current_database())) IS NOT NULL AS size_known;
-- result: t | t   (current_database() returns your DB name, e.g. 'school')
```
Typical full listing with sizes:
```sql
-- no-run
SELECT datname, pg_size_pretty(pg_database_size(datname)) AS size
FROM pg_database WHERE NOT datistemplate ORDER BY pg_database_size(datname) DESC;
-- (my addition; output depends on your server)
```

## Same thing in other systems (my addition)
| MySQL | SQL Server | PostgreSQL |
|---|---|---|
| `SHOW DATABASES;` | `SELECT name FROM sys.databases;` | `\l` or `SELECT datname FROM pg_database;` |
| `USE shop;` | `USE shop;` | `\c shop` |

## One line to remember
**No SHOW DATABASES in Postgres: use `\l` / `\l+`, or `SELECT datname FROM pg_database`.**

---
← [Create Database](01-create-database.md) | [Section overview](README.md) · [Quick view](notes.md) | [ALTER DATABASE](03-alter-database.md) →

# DROP DATABASE
> Part of **Database Management** (GeeksforGeeks PostgreSQL tutorial, section 2). Notes are in my own words.

`DROP DATABASE` **permanently deletes** a database.
- Everything inside goes with it: **tables, views, functions, data**, all objects.
- The **disk space is freed**.
- It **fails while anyone is connected** to that database.
- (my addition) It **cannot be undone** and cannot run inside a transaction block. Take a `pg_dump` first if you might need the data.

## Syntax
```sql
-- no-run
DROP DATABASE database_name;
DROP DATABASE [IF EXISTS] database_name [ [WITH] (FORCE) ];   -- full form (my addition for FORCE)
```
`database_name` = the database to delete.

## Steps (drop several unused databases)
1. **List** databases with `\l` and decide which are no longer used.
2. **Drop one**: `DROP DATABASE name;`
3. **Drop more**: one statement per database (Postgres can't drop several in one `DROP DATABASE`).
4. **Check** with `\l` that they are gone.
```sql
DROP DATABASE IF EXISTS pgnotes_tmp_old1;
DROP DATABASE IF EXISTS pgnotes_tmp_old2;
CREATE DATABASE pgnotes_tmp_old1;
CREATE DATABASE pgnotes_tmp_old2;
SELECT datname FROM pg_database WHERE datname LIKE 'pgnotes_tmp_old%' ORDER BY datname;  -- step 1
-- result: pgnotes_tmp_old1, pgnotes_tmp_old2

DROP DATABASE pgnotes_tmp_old1;                     -- step 2
DROP DATABASE pgnotes_tmp_old2;                     -- step 3

DROP DATABASE IF EXISTS pgnotes_tmp_old2;           -- already gone: only a NOTICE
-- NOTICE:  database "pgnotes_tmp_old2" does not exist, skipping
DROP DATABASE IF EXISTS pgnotes_tmp_old1 WITH (FORCE);

SELECT count(*) AS left_over FROM pg_database WHERE datname LIKE 'pgnotes_tmp_old%';   -- step 4
-- result: 0
```
```sql
-- no-run
DROP DATABASE pgnotes_tmp_shop, pgnotes_tmp_cli;
-- ERROR:  syntax error at or near ","          (one database per statement)
DROP DATABASE pgnotes_tmp_college;             -- after it is gone, without IF EXISTS
-- ERROR:  database "pgnotes_tmp_college" does not exist
```

## IF EXISTS
With `IF EXISTS`, a missing database is **not an error**: Postgres prints a **NOTICE** and moves on. Handy in scripts.
```sql
-- no-run
DROP DATABASE IF EXISTS database_name;
```

## The `dropdb` program
`dropdb` is the shell version of `DROP DATABASE`.
```bash
dropdb pgnotes_tmp_cli               # same as DROP DATABASE pgnotes_tmp_cli;
dropdb -e pgnotes_tmp_cli            # (my addition) -e shows the SQL it sends
# SELECT pg_catalog.set_config('search_path', '', false);
# DROP DATABASE pgnotes_tmp_cli;
dropdb pgnotes_tmp_cli               # second time:
# dropdb: error: database removal failed: ERROR:  database "pgnotes_tmp_cli" does not exist
dropdb --if-exists pgnotes_tmp_cli   # (my addition)
# NOTICE:  database "pgnotes_tmp_cli" does not exist, skipping
dropdb --force pgnotes_tmp_cli       # (my addition) same as WITH (FORCE)
```

## You cannot drop the database you are in
```bash
# connected to pgnotes_tmp_college:
#   pgnotes_tmp_college=# DROP DATABASE pgnotes_tmp_college;
#   ERROR:  cannot drop the currently open database
# fix:
#   pgnotes_tmp_college=# \c postgres
#   postgres=# DROP DATABASE pgnotes_tmp_college;
#   DROP DATABASE
```

## Other people connected (my addition)
```sql
-- no-run   (real output, with a second session connected)
DROP DATABASE pgnotes_tmp_college;
-- ERROR:  database "pgnotes_tmp_college" is being accessed by other users
-- DETAIL:  There is 1 other session using the database.
DROP DATABASE pgnotes_tmp_college WITH (FORCE);   -- PG 13+: ends their sessions, then drops
-- DROP DATABASE
```
`WITH (FORCE)` still fails if the other sessions can't be ended (e.g. prepared transactions or replication slots use the database).

## One line to remember
**`DROP DATABASE [IF EXISTS] name [WITH (FORCE)]` – not from inside it, one per statement, no undo (`dropdb` does the same from the shell).**

See also: [SQL database notes](../../../sql/geeksforgeeks-notes/02-sql-database/notes.md)

---
← [Rename Database](04-rename-database.md) | [Section overview](README.md) · [Quick view](notes.md) | [Mini project: Database lifecycle script](06-mini-project-database-lifecycle-script.md) →

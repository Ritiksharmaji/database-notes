# Rename Database
> Part of **Database Management** (GeeksforGeeks PostgreSQL tutorial, section 2). Notes are in my own words.

Renaming changes **only the name**. Data, tables and settings stay exactly the same.

Why rename:
- To make the database **easier to identify**.
- To **match naming rules** of a project or application.
- To **organise databases** during a migration or update (e.g. `shop` → `shop_old`, then load a new `shop`).

## Syntax
```sql
-- no-run
ALTER DATABASE old_database_name RENAME TO new_database_name;
```
| Part | Meaning |
|---|---|
| `ALTER DATABASE` | we are changing an existing database |
| `old_database_name` | its current name |
| `RENAME TO` | the rename action |
| `new_database_name` | the new name |

## Steps
1. **Create** (or pick) the database: `CREATE DATABASE pgnotes_tmp_campus;`
2. **Leave it**: connect somewhere else, e.g. `\connect postgres` (short form `\c postgres`). You can't rename the database you are in.
3. **Check who is still connected** via `pg_stat_activity`.
4. **End those sessions** with `pg_terminate_backend(pid)`.
5. **Rename**: `ALTER DATABASE ... RENAME TO ...;`

What it looked like when I tested with another session open:
```sql
-- no-run   (output from a real test with a second session connected)
ALTER DATABASE pgnotes_tmp_campus RENAME TO pgnotes_tmp_college;
-- ERROR:  database "pgnotes_tmp_campus" is being accessed by other users
-- DETAIL:  There is 1 other session using the database.

SELECT pid, usename, datname, state FROM pg_stat_activity WHERE datname = 'pgnotes_tmp_campus';
--   pid  | usename |      datname       | state
-- -------+---------+--------------------+--------
--  43408 | apple   | pgnotes_tmp_campus | active

SELECT pg_terminate_backend(pid) FROM pg_stat_activity
WHERE datname = 'pgnotes_tmp_campus' AND pid <> pg_backend_pid();
--  pg_terminate_backend
-- ----------------------
--  t

ALTER DATABASE pgnotes_tmp_campus RENAME TO pgnotes_tmp_college;
-- ALTER DATABASE
```

The same steps as a runnable block (no other sessions here, so step 4 ends nobody):
```sql
DROP DATABASE IF EXISTS pgnotes_tmp_reports;
DROP DATABASE IF EXISTS pgnotes_tmp_reports_2026;
CREATE DATABASE pgnotes_tmp_reports;                             -- step 1

SELECT count(*) AS sessions_using_it                             -- step 3
FROM pg_stat_activity WHERE datname = 'pgnotes_tmp_reports';
-- result: 0

SELECT pg_terminate_backend(pid)                                 -- step 4
FROM pg_stat_activity
WHERE datname = 'pgnotes_tmp_reports' AND pid <> pg_backend_pid();
-- result: (0 rows)

ALTER DATABASE pgnotes_tmp_reports RENAME TO pgnotes_tmp_reports_2026;   -- step 5
SELECT datname FROM pg_database WHERE datname LIKE 'pgnotes_tmp_reports%';
-- result: pgnotes_tmp_reports_2026

DROP DATABASE pgnotes_tmp_reports_2026;
```
(my addition) To stop people reconnecting between step 4 and step 5 on a busy server, first run `ALTER DATABASE db ALLOW_CONNECTIONS false;` (and set it back to `true` after the rename).

## Troubleshooting
| Problem | Message I got | Fix |
|---|---|---|
| Someone is connected | `database "x" is being accessed by other users` | disconnect them / `pg_terminate_backend` |
| You are inside it | `current database cannot be renamed` | `\c postgres` first |
| Not allowed | `must be owner of database x` | be the owner (with CREATEDB) or a superuser |
| Name taken | `database "pgnotes_tmp_shop" already exists` | pick another name |
| Bad name | `syntax error at or near "select"` (reserved word) | avoid keywords/odd characters, or use `"double quotes"` |

## One line to remember
**Leave the database, kick out other sessions (`pg_terminate_backend`), then `ALTER DATABASE old RENAME TO new`.**

---
← [ALTER DATABASE](03-alter-database.md) | [Section overview](README.md) · [Quick view](notes.md) | [DROP DATABASE](05-drop-database.md) →

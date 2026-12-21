# ALTER DATABASE
> Part of **Database Management** (GeeksforGeeks PostgreSQL tutorial, section 2). Notes are in my own words.

`ALTER DATABASE` changes the **properties of an existing database** – name, owner, settings, connection limit, tablespace – **without re-creating it**. It is an admin tool for jobs like renaming or handing a database to a new owner.

## The six forms
```sql
-- no-run
ALTER DATABASE db_name RENAME TO new_name;               -- 1. rename
ALTER DATABASE db_name OWNER TO new_owner;               -- 2. change owner
ALTER DATABASE db_name SET TABLESPACE tablespace_name;   -- 3. move to another tablespace
ALTER DATABASE db_name SET parameter = value;            -- 4. set a default setting
ALTER DATABASE db_name RESET parameter;                  -- 5. remove that default (RESET ALL = all)
ALTER DATABASE db_name CONNECTION LIMIT n;               -- 6. max concurrent connections
```
(my addition) Also: `ALTER DATABASE db ALLOW_CONNECTIONS false;` and `ALTER DATABASE db IS_TEMPLATE true;`.

## Examples 1, 2, 4, 5, 6 (runnable, self-cleaning)
```sql
DROP DATABASE IF EXISTS pgnotes_tmp_test_db;
DROP DATABASE IF EXISTS pgnotes_tmp_renamed_db;
DROP ROLE IF EXISTS pgnotes_role_dba;
CREATE DATABASE pgnotes_tmp_test_db;
CREATE ROLE pgnotes_role_dba VALID UNTIL 'infinity';     -- new owner must exist first

ALTER DATABASE pgnotes_tmp_test_db RENAME TO pgnotes_tmp_renamed_db;     -- 1. rename
ALTER DATABASE pgnotes_tmp_renamed_db OWNER TO pgnotes_role_dba;         -- 2. new owner
ALTER DATABASE pgnotes_tmp_renamed_db SET work_mem = '16MB';             -- 4. set a parameter
ALTER DATABASE pgnotes_tmp_renamed_db SET timezone = 'Asia/Kolkata';
ALTER DATABASE pgnotes_tmp_renamed_db CONNECTION LIMIT 100;              -- 6. connection limit

SELECT d.datname, r.rolname AS owner, d.datconnlimit
FROM pg_database d JOIN pg_roles r ON r.oid = d.datdba
WHERE d.datname = 'pgnotes_tmp_renamed_db';
-- result:
--         datname         |      owner       | datconnlimit
-- ------------------------+------------------+--------------
--  pgnotes_tmp_renamed_db | pgnotes_role_dba |          100

-- per-database settings are stored in pg_db_role_setting
SELECT unnest(s.setconfig) AS saved_setting
FROM pg_db_role_setting s JOIN pg_database d ON d.oid = s.setdatabase
WHERE d.datname = 'pgnotes_tmp_renamed_db';
-- result:
--      saved_setting
-- -----------------------
--  work_mem=16MB
--  TimeZone=Asia/Kolkata

ALTER DATABASE pgnotes_tmp_renamed_db RESET work_mem;                    -- 5. reset one
SELECT unnest(s.setconfig) AS saved_setting
FROM pg_db_role_setting s JOIN pg_database d ON d.oid = s.setdatabase
WHERE d.datname = 'pgnotes_tmp_renamed_db';
-- result: TimeZone=Asia/Kolkata
ALTER DATABASE pgnotes_tmp_renamed_db RESET ALL;                         -- reset everything

DROP DATABASE pgnotes_tmp_renamed_db;
DROP ROLE pgnotes_role_dba;
```
Notes:
- A `SET` value becomes the **default for new sessions** in that database. Sessions that are already open don't change. Tested: after the `SET`, a new `psql -d ... -c 'SHOW work_mem'` printed `16MB`.
- psql shortcut to see these saved settings: `\drds`.
- The new owner role must **exist** first (`CREATE ROLE ...`), otherwise: `ERROR: role "..." does not exist`.

## Example 3: change the default tablespace
A **tablespace** is a folder on disk where Postgres can keep data files. You create it with a path the server can write to (absolute path, empty folder).
```sql
-- no-run   (needs a real folder on the server; tested by hand with a scratch folder)
CREATE ROLE pgnotes_role_admin LOGIN;
CREATE TABLESPACE pgnotes_tmp_fastdisk OWNER pgnotes_role_admin LOCATION '/path/to/empty/folder';
ALTER DATABASE pgnotes_tmp_campus SET TABLESPACE pgnotes_tmp_fastdisk;
-- ALTER DATABASE
-- \l+ pgnotes_tmp_campus  now shows   Tablespace = pgnotes_tmp_fastdisk
-- cleanup (after dropping/moving the database):
DROP TABLESPACE pgnotes_tmp_fastdisk;
DROP ROLE pgnotes_role_admin;
```
On Windows the `LOCATION` is a folder like `'C:\pg_tablespaces\fast'`. Moving a tablespace needs **no one connected** to that database.

## What the connection limit does (tested)
```bash
psql -d postgres -c "ALTER DATABASE pgnotes_tmp_campus CONNECTION LIMIT 0"
psql -U pgnotes_role_admin -d pgnotes_tmp_campus
# psql: error: ... FATAL:  too many connections for database "pgnotes_tmp_campus"
#   (superusers are not limited by it)

psql -d postgres -c "ALTER DATABASE pgnotes_tmp_campus ALLOW_CONNECTIONS false"
psql -d pgnotes_tmp_campus
# psql: error: ... FATAL:  database "pgnotes_tmp_campus" is not currently accepting connections

psql -d postgres -c "ALTER DATABASE pgnotes_tmp_campus CONNECTION LIMIT -1"   # back to unlimited
```

## Who may run ALTER DATABASE (my addition)
| Action | Needs |
|---|---|
| RENAME | owner (+ CREATEDB) or superuser; nobody connected |
| OWNER TO | owner who is a member of the new role (+ CREATEDB), or superuser |
| SET TABLESPACE | owner + CREATE on the tablespace; nobody connected |
| SET / RESET param | owner or superuser |
| CONNECTION LIMIT | owner or superuser |

## One line to remember
**`ALTER DATABASE db RENAME TO / OWNER TO / SET TABLESPACE / SET p = v / RESET p / CONNECTION LIMIT n`.**

---
← [Show Databases](02-show-databases.md) | [Section overview](README.md) · [Quick view](notes.md) | [Rename Database](04-rename-database.md) →

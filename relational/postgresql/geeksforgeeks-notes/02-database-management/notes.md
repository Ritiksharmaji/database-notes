# Database Management
> Source topics: GeeksforGeeks PostgreSQL tutorial, section 2. Notes are in my own words.

How the commands in this file were tested (my addition): database-level commands were run by hand with psql against the `postgres` database using throwaway names that start with `pgnotes_tmp_`, and dropped afterwards. The ```sql blocks that are not marked `-- no-run` create and drop their own throwaway databases, so they run as they are. Throwaway roles start with `pgnotes_role_` and are dropped at the end of each block.

```
 One PostgreSQL server ("cluster")
 +-----------------------------------------------------------+
 |  roles (users) - shared by all databases                  |
 |  tablespaces   - shared by all databases                  |
 |                                                           |
 |  +-----------+  +-----------+  +-----------+  +--------+  |
 |  | postgres  |  | template1 |  | template0 |  | school |  |
 |  | (default) |  | (copied   |  | (clean,   |  | (yours)|  |
 |  |           |  |  for new  |  |  read-    |  |        |  |
 |  |           |  |  DBs)     |  |  only)    |  |        |  |
 |  +-----------+  +-----------+  +-----------+  +--------+  |
 |        each database: schemas -> tables, views, ...       |
 +-----------------------------------------------------------+
 A connection is always to ONE database. To use another one, you reconnect (\c).
```

## ===== Create Database =====
A **database** is a separate container for related data. Creating one gives the data its **own environment**.
- One PostgreSQL **server can hold many databases**.
- Each database holds its own **schemas, tables, views, functions** and other objects.

### Steps in psql
**Step 1 – See who you are and which roles exist: `\du`**
```bash
psql -d postgres -c '\du'
#                              List of roles
#  Role name |                         Attributes
# -----------+------------------------------------------------------------
#  apple     | Superuser, Create role, Create DB, Replication, Bypass RLS
```
You need a role with **Superuser** or **Create DB** to create a database.

**Step 2 – Create the database**
```sql
DROP DATABASE IF EXISTS pgnotes_tmp_school;
CREATE DATABASE pgnotes_tmp_school;
SELECT datname, pg_encoding_to_char(encoding) AS encoding, datconnlimit
FROM pg_database WHERE datname = 'pgnotes_tmp_school';
-- result:
--       datname       | encoding | datconnlimit
-- --------------------+----------+--------------
--  pgnotes_tmp_school | UTF8     |           -1      (-1 = no limit)
DROP DATABASE pgnotes_tmp_school;
```
psql answers `CREATE DATABASE` when it works.

**Step 3 – Verify with `\l`** (list databases)
```bash
psql -d postgres -c '\l pgnotes_tmp*'
#                                     List of databases
#         Name        | Owner | Encoding | Locale Provider |   Collate   |    Ctype    | ...
# --------------------+-------+----------+-----------------+-------------+-------------+
#  pgnotes_tmp_school | apple | UTF8     | libc            | en_US.UTF-8 | en_US.UTF-8 |
```

**Step 4 – Connect to it with `\c`**
```bash
# inside psql:
#   postgres=# \c pgnotes_tmp_school
#   You are now connected to database "pgnotes_tmp_school" as user "apple".
#   pgnotes_tmp_school=#            <- the prompt shows the current database
```

Errors I hit while testing (my addition):
```sql
-- no-run
CREATE DATABASE pgnotes_tmp_school;   -- run twice
-- ERROR:  database "pgnotes_tmp_school" already exists

BEGIN; CREATE DATABASE pgnotes_tmp_x; ROLLBACK;
-- ERROR:  CREATE DATABASE cannot run inside a transaction block
```
There is **no** `CREATE DATABASE IF NOT EXISTS` in PostgreSQL (MySQL has it). Use `DROP DATABASE IF EXISTS` first, or check `pg_database`.

### Full CREATE DATABASE syntax (my addition)
```sql
-- no-run
CREATE DATABASE name
  [ WITH ] [ OWNER [=] role_name ]
         [ TEMPLATE [=] template ]          -- template1 by default
         [ ENCODING [=] encoding ]          -- e.g. 'UTF8'
         [ STRATEGY [=] wal_log | file_copy ]
         [ LOCALE [=] locale ]
         [ LC_COLLATE [=] lc_collate ]      -- sort order
         [ LC_CTYPE [=] lc_ctype ]          -- character classes (upper/lower)
         [ TABLESPACE [=] tablespace_name ]
         [ ALLOW_CONNECTIONS [=] true|false ]
         [ CONNECTION LIMIT [=] n ]         -- -1 = unlimited
         [ IS_TEMPLATE [=] true|false ];
```

Using several options together:
```sql
DROP DATABASE IF EXISTS pgnotes_tmp_shop;
DROP ROLE IF EXISTS pgnotes_role_shop_owner;
CREATE ROLE pgnotes_role_shop_owner LOGIN;
CREATE DATABASE pgnotes_tmp_shop
  WITH OWNER            = pgnotes_role_shop_owner
       TEMPLATE         = template0      -- needed when locale differs from template1
       ENCODING         = 'UTF8'
       LC_COLLATE       = 'C'
       LC_CTYPE         = 'C'
       CONNECTION LIMIT = 20;
COMMENT ON DATABASE pgnotes_tmp_shop IS 'Practice shop database';

SELECT d.datname, r.rolname AS owner, pg_encoding_to_char(d.encoding) AS encoding,
       d.datcollate, d.datconnlimit, shobj_description(d.oid, 'pg_database') AS comment
FROM pg_database d JOIN pg_roles r ON r.oid = d.datdba
WHERE d.datname = 'pgnotes_tmp_shop';
-- result:
--      datname      |          owner          | encoding | datcollate | datconnlimit |        comment
-- ------------------+-------------------------+----------+------------+--------------+------------------------
--  pgnotes_tmp_shop | pgnotes_role_shop_owner | UTF8     | C          |           20 | Practice shop database

DROP DATABASE pgnotes_tmp_shop;
DROP ROLE pgnotes_role_shop_owner;
```

### Templates (my addition)
`CREATE DATABASE` really **copies a template database**.
- **template1** is copied by default. Anything you put into template1 (tables, extensions) appears in every new database.
- **template0** is a clean, untouched copy. Use it when you want a different encoding/locale, or a clean restore target.
- Any database can be a template, but **nobody may be connected to it** while it is copied.
```bash
createdb pgnotes_tmp_tpl
psql -d pgnotes_tmp_tpl -c "CREATE TABLE settings (k text, v text); INSERT INTO settings VALUES ('theme','dark')"
psql -d postgres -c "CREATE DATABASE pgnotes_tmp_from_tpl TEMPLATE pgnotes_tmp_tpl"
psql -d pgnotes_tmp_from_tpl -c "SELECT * FROM settings"
#    k   |  v
# -------+------
#  theme | dark          <- the table came along with the copy

# while another session is connected to pgnotes_tmp_tpl (Postgres waits ~5 s, then):
# ERROR:  source database "pgnotes_tmp_tpl" is being accessed by other users
# DETAIL:  There is 1 other session using the database.
dropdb pgnotes_tmp_from_tpl; dropdb pgnotes_tmp_tpl
```

### The `createdb` shell program
`createdb` is a wrapper: it connects to the server and runs `CREATE DATABASE` for you.
```bash
createdb [connection-options] [options] [dbname [description]]
```
**Parameters**
| Parameter | Meaning |
|---|---|
| `dbname` | name of the new database (default: your user name) |
| `description` | a comment to attach to the database |
| `options` | any of the flags below |

**Options**
| Option | Meaning |
|---|---|
| `-D tablespace` | default tablespace for the database |
| `-e` | echo the SQL commands that `createdb` sends |
| `-E encoding` | character encoding (e.g. `UTF8`) |
| `-l locale` | locale for the database |
| `-T template` | template database to copy |
| `-O owner` | (my addition) owner of the new database |
| `--help` | show help and exit |
| `-h host` | server host (or socket directory) |
| `-p port` | server port |
| `-U username` | connect as this user |
| `-w` | never prompt for a password |
| `-W` | always prompt for a password |

Tested:
```bash
createdb -e -E UTF8 -T template0 pgnotes_tmp_cli "Created from the shell"
# SELECT pg_catalog.set_config('search_path', '', false);
# CREATE DATABASE pgnotes_tmp_cli ENCODING 'UTF8' TEMPLATE template0;
# COMMENT ON DATABASE pgnotes_tmp_cli IS 'Created from the shell';
dropdb pgnotes_tmp_cli
```
`-e` shows exactly what SQL the tool ran: a `CREATE DATABASE` plus a `COMMENT ON DATABASE` for the description.

### Best practices
- **Naming:** unique, descriptive, lower-case names (`school_prod`, not `DB1`). Lower-case avoids needing `"quotes"`.
- **Owner:** set the right **owner role** (usually the app's role), not always the superuser.
- **Encoding / locale:** choose them at creation time (normally `UTF8`); changing them later means dump and reload.
- **Connections:** set a sensible **connection limit** so one app cannot use every server connection.
- **Tablespace:** pick the right **tablespace** (disk location) if you have more than one.

### Create a database in pgAdmin (GUI)
1. Open **pgAdmin**, expand the server in the **Object Explorer**, log in if asked.
2. Right-click the server (or **Databases**) → **Create → Database...**
3. On the **General** tab type the **Name** and choose the **Owner** – these two are the minimum.
4. (Optional) On the **Definition** tab set **Template**, **Encoding**, **Tablespace** (defaults are fine most of the time).
5. Click **Save**. The new database appears under the server in the Object Explorer.

### One line to remember
**`CREATE DATABASE name [WITH OWNER/TEMPLATE/ENCODING/...]` or `createdb name` in the shell; check with `\l`, enter with `\c name`.**

## ===== Show Databases =====
PostgreSQL has **no `SHOW DATABASES` command** (that is MySQL). Two ways instead:
1. psql meta-commands **`\l`** or **`\l+`**.
2. A **SELECT** on the **`pg_database`** system catalog.

### Method 1: psql meta-commands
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

### Method 2: SELECT from pg_database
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

### Same thing in other systems (my addition)
| MySQL | SQL Server | PostgreSQL |
|---|---|---|
| `SHOW DATABASES;` | `SELECT name FROM sys.databases;` | `\l` or `SELECT datname FROM pg_database;` |
| `USE shop;` | `USE shop;` | `\c shop` |

### One line to remember
**No SHOW DATABASES in Postgres: use `\l` / `\l+`, or `SELECT datname FROM pg_database`.**

## ===== ALTER DATABASE =====
`ALTER DATABASE` changes the **properties of an existing database** – name, owner, settings, connection limit, tablespace – **without re-creating it**. It is an admin tool for jobs like renaming or handing a database to a new owner.

### The six forms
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

### Examples 1, 2, 4, 5, 6 (runnable, self-cleaning)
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

### Example 3: change the default tablespace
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

### What the connection limit does (tested)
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

### Who may run ALTER DATABASE (my addition)
| Action | Needs |
|---|---|
| RENAME | owner (+ CREATEDB) or superuser; nobody connected |
| OWNER TO | owner who is a member of the new role (+ CREATEDB), or superuser |
| SET TABLESPACE | owner + CREATE on the tablespace; nobody connected |
| SET / RESET param | owner or superuser |
| CONNECTION LIMIT | owner or superuser |

### One line to remember
**`ALTER DATABASE db RENAME TO / OWNER TO / SET TABLESPACE / SET p = v / RESET p / CONNECTION LIMIT n`.**

## ===== Rename Database =====
Renaming changes **only the name**. Data, tables and settings stay exactly the same.

Why rename:
- To make the database **easier to identify**.
- To **match naming rules** of a project or application.
- To **organise databases** during a migration or update (e.g. `shop` → `shop_old`, then load a new `shop`).

### Syntax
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

### Steps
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

### Troubleshooting
| Problem | Message I got | Fix |
|---|---|---|
| Someone is connected | `database "x" is being accessed by other users` | disconnect them / `pg_terminate_backend` |
| You are inside it | `current database cannot be renamed` | `\c postgres` first |
| Not allowed | `must be owner of database x` | be the owner (with CREATEDB) or a superuser |
| Name taken | `database "pgnotes_tmp_shop" already exists` | pick another name |
| Bad name | `syntax error at or near "select"` (reserved word) | avoid keywords/odd characters, or use `"double quotes"` |

### One line to remember
**Leave the database, kick out other sessions (`pg_terminate_backend`), then `ALTER DATABASE old RENAME TO new`.**

## ===== DROP DATABASE =====
`DROP DATABASE` **permanently deletes** a database.
- Everything inside goes with it: **tables, views, functions, data**, all objects.
- The **disk space is freed**.
- It **fails while anyone is connected** to that database.
- (my addition) It **cannot be undone** and cannot run inside a transaction block. Take a `pg_dump` first if you might need the data.

### Syntax
```sql
-- no-run
DROP DATABASE database_name;
DROP DATABASE [IF EXISTS] database_name [ [WITH] (FORCE) ];   -- full form (my addition for FORCE)
```
`database_name` = the database to delete.

### Steps (drop several unused databases)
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

### IF EXISTS
With `IF EXISTS`, a missing database is **not an error**: Postgres prints a **NOTICE** and moves on. Handy in scripts.
```sql
-- no-run
DROP DATABASE IF EXISTS database_name;
```

### The `dropdb` program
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

### You cannot drop the database you are in
```bash
# connected to pgnotes_tmp_college:
#   pgnotes_tmp_college=# DROP DATABASE pgnotes_tmp_college;
#   ERROR:  cannot drop the currently open database
# fix:
#   pgnotes_tmp_college=# \c postgres
#   postgres=# DROP DATABASE pgnotes_tmp_college;
#   DROP DATABASE
```

### Other people connected (my addition)
```sql
-- no-run   (real output, with a second session connected)
DROP DATABASE pgnotes_tmp_college;
-- ERROR:  database "pgnotes_tmp_college" is being accessed by other users
-- DETAIL:  There is 1 other session using the database.
DROP DATABASE pgnotes_tmp_college WITH (FORCE);   -- PG 13+: ends their sessions, then drops
-- DROP DATABASE
```
`WITH (FORCE)` still fails if the other sessions can't be ended (e.g. prepared transactions or replication slots use the database).

### One line to remember
**`DROP DATABASE [IF EXISTS] name [WITH (FORCE)]` – not from inside it, one per statement, no undo (`dropdb` does the same from the shell).**

See also: [SQL database notes](../../../sql/geeksforgeeks-notes/02-sql-database/notes.md)

## ===== Mini project: Database lifecycle script =====
(my addition) One script that walks a database through its whole life: create → configure → rename → inspect → drop. Every step is checked with a catalog query.
```sql
DROP DATABASE IF EXISTS pgnotes_tmp_hostel;
DROP DATABASE IF EXISTS pgnotes_tmp_hostel_2027;
DROP ROLE IF EXISTS pgnotes_role_warden;
CREATE ROLE pgnotes_role_warden LOGIN;

-- 1. create with options
CREATE DATABASE pgnotes_tmp_hostel WITH OWNER = pgnotes_role_warden ENCODING = 'UTF8' CONNECTION LIMIT = 10;
COMMENT ON DATABASE pgnotes_tmp_hostel IS 'Hostel rooms and students';

-- 2. inspect it
SELECT datname, pg_get_userbyid(datdba) AS owner, datconnlimit,
       shobj_description(oid, 'pg_database') AS comment
FROM pg_database WHERE datname = 'pgnotes_tmp_hostel';
-- result:
--       datname       |        owner        | datconnlimit |          comment
-- --------------------+---------------------+--------------+---------------------------
--  pgnotes_tmp_hostel | pgnotes_role_warden |           10 | Hostel rooms and students

-- 3. configure default settings for every new session in it
ALTER DATABASE pgnotes_tmp_hostel SET timezone = 'Asia/Kolkata';
ALTER DATABASE pgnotes_tmp_hostel SET statement_timeout = '30s';
SELECT unnest(setconfig) AS setting FROM pg_db_role_setting
WHERE setdatabase = (SELECT oid FROM pg_database WHERE datname = 'pgnotes_tmp_hostel')
ORDER BY 1;
-- result:
--          setting
-- -------------------------
--  TimeZone=Asia/Kolkata
--  statement_timeout=30s

-- 4. new academic year: rename, raise the limit
ALTER DATABASE pgnotes_tmp_hostel RENAME TO pgnotes_tmp_hostel_2027;
ALTER DATABASE pgnotes_tmp_hostel_2027 CONNECTION LIMIT 50;

-- 5. is anyone using it?
SELECT count(*) AS sessions FROM pg_stat_activity WHERE datname = 'pgnotes_tmp_hostel_2027';
-- result: 0

-- 6. all databases owned by the warden
SELECT datname, datconnlimit FROM pg_database
WHERE datdba = (SELECT oid FROM pg_roles WHERE rolname = 'pgnotes_role_warden');
-- result:
--          datname         | datconnlimit
-- -------------------------+--------------
--  pgnotes_tmp_hostel_2027 |           50

-- 7. drop it and the role; the settings row disappears too
DROP DATABASE pgnotes_tmp_hostel_2027;
DROP ROLE pgnotes_role_warden;
SELECT count(*) AS leftover_settings FROM pg_db_role_setting
WHERE setdatabase NOT IN (SELECT oid FROM pg_database) AND setdatabase <> 0;
-- result: 0
```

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

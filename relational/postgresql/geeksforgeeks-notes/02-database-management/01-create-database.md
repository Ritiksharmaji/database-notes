# Create Database
> Part of **Database Management** (GeeksforGeeks PostgreSQL tutorial, section 2). Notes are in my own words.

A **database** is a separate container for related data. Creating one gives the data its **own environment**.
- One PostgreSQL **server can hold many databases**.
- Each database holds its own **schemas, tables, views, functions** and other objects.

## Steps in psql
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

## Full CREATE DATABASE syntax (my addition)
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

## Templates (my addition)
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

## The `createdb` shell program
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

## Best practices
- **Naming:** unique, descriptive, lower-case names (`school_prod`, not `DB1`). Lower-case avoids needing `"quotes"`.
- **Owner:** set the right **owner role** (usually the app's role), not always the superuser.
- **Encoding / locale:** choose them at creation time (normally `UTF8`); changing them later means dump and reload.
- **Connections:** set a sensible **connection limit** so one app cannot use every server connection.
- **Tablespace:** pick the right **tablespace** (disk location) if you have more than one.

## Create a database in pgAdmin (GUI)
1. Open **pgAdmin**, expand the server in the **Object Explorer**, log in if asked.
2. Right-click the server (or **Databases**) → **Create → Database...**
3. On the **General** tab type the **Name** and choose the **Owner** – these two are the minimum.
4. (Optional) On the **Definition** tab set **Template**, **Encoding**, **Tablespace** (defaults are fine most of the time).
5. Click **Save**. The new database appears under the server in the Object Explorer.

## One line to remember
**`CREATE DATABASE name [WITH OWNER/TEMPLATE/ENCODING/...]` or `createdb name` in the shell; check with `\l`, enter with `\c name`.**

---
[Section overview](README.md) · [Quick view](notes.md) | [Show Databases](02-show-databases.md) →

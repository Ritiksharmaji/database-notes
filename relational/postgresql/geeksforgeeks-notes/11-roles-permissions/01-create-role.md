# CREATE ROLE
> Part of **Roles and Permissions** (GeeksforGeeks PostgreSQL tutorial, section 11). Notes are in my own words.


`CREATE ROLE` makes a new role. One role can stand for one person, one application, or a group of people. Roles are used for:
- deciding **who can log in**,
- deciding **what each login can access**,
- making privilege management simpler (give privileges to a group role once, then add people to it).

## Syntax

```sql
-- no-run
-- syntax templates
CREATE ROLE role_name;                                   -- basic role, cannot log in
CREATE ROLE role_name LOGIN PASSWORD 'change_me';        -- a role that can log in
CREATE ROLE role_name WITH option [option ...];          -- WITH is optional
CREATE USER role_name PASSWORD 'change_me';              -- same as CREATE ROLE ... LOGIN (my addition)
```

| Part | Meaning |
|---|---|
| `role_name` | Name of the new role (unique in the whole cluster) |
| `LOGIN` | The role may connect to the server |
| `PASSWORD 'x'` | Password used when it logs in (stored as a SCRAM hash) |

Note: a role **without LOGIN cannot connect**. Such roles are used as **groups** or as **owners** of objects.

## All role attributes (my addition: the full list from the Postgres docs)

| Attribute | Opposite | Default | Meaning |
|---|---|---|---|
| `LOGIN` | `NOLOGIN` | NOLOGIN (CREATE USER: LOGIN) | Can connect |
| `SUPERUSER` | `NOSUPERUSER` | NOSUPERUSER | Skips **all** permission checks. Use very rarely. |
| `CREATEDB` | `NOCREATEDB` | NOCREATEDB | Can create databases |
| `CREATEROLE` | `NOCREATEROLE` | NOCREATEROLE | Can create, alter and drop (some) roles |
| `INHERIT` | `NOINHERIT` | INHERIT | Automatically uses privileges of roles it is a member of |
| `REPLICATION` | `NOREPLICATION` | NOREPLICATION | Can start streaming replication |
| `BYPASSRLS` | `NOBYPASSRLS` | NOBYPASSRLS | Ignores row-level security policies |
| `CONNECTION LIMIT n` | | -1 (no limit) | Max parallel connections for this role |
| `PASSWORD 'x'` / `PASSWORD NULL` | | NULL | Login password |
| `VALID UNTIL 'timestamp'` | | forever | Password stops working after this time |
| `IN ROLE r` | | | Make the new role a member of `r` right away |

## Examples 1 to 4

```sql
DROP ROLE IF EXISTS pgnotes_role_developer;
DROP ROLE IF EXISTS pgnotes_role_analyst;
DROP ROLE IF EXISTS pgnotes_role_manager;

-- Example 1: basic role (no LOGIN, so it cannot connect)
CREATE ROLE pgnotes_role_developer;

-- Example 2: a role that can log in with a password
CREATE ROLE pgnotes_role_analyst LOGIN PASSWORD 'change_me';

-- Example 3: login + permission to create databases (+ a connection cap, my addition)
CREATE ROLE pgnotes_role_manager LOGIN PASSWORD 'change_me' CREATEDB CONNECTION LIMIT 3;

-- Example 4: verify through the pg_roles catalog
SELECT rolname, rolcanlogin, rolcreatedb, rolsuper, rolconnlimit
FROM pg_roles
WHERE rolname LIKE 'pgnotes_role_%'
ORDER BY rolname;
-- result:
--         rolname         | rolcanlogin | rolcreatedb | rolsuper | rolconnlimit
-- ------------------------+-------------+-------------+----------+--------------
--  pgnotes_role_analyst   | t           | f           | f        |           -1
--  pgnotes_role_developer | f           | f           | f        |           -1
--  pgnotes_role_manager   | t           | t           | f        |            3

-- clean up
DROP ROLE pgnotes_role_developer;
DROP ROLE pgnotes_role_analyst;
DROP ROLE pgnotes_role_manager;
```

- `pg_roles` is a view over `pg_authid` that hides the password column, so anyone can read it.
- Who can run `CREATE ROLE`: a superuser, or a role with `CREATEROLE` (my addition). Since PostgreSQL 16 a CREATEROLE user automatically gets **ADMIN** on the roles it creates, and can only manage those.

## `\du`: list roles in psql (my addition)

| Command | Shows |
|---|---|
| `\du` | All roles and their attributes |
| `\du+` | Same plus description |
| `\du pattern` | Only matching roles, e.g. `\du pgnotes_role_*` |
| `\drg` | Role memberships (PostgreSQL 16+) |

```sql
DROP ROLE IF EXISTS pgnotes_role_viewer;
DROP ROLE IF EXISTS pgnotes_role_builder;

CREATE ROLE pgnotes_role_viewer;
CREATE ROLE pgnotes_role_builder LOGIN PASSWORD 'change_me' CREATEDB VALID UNTIL '2030-01-01';

\du pgnotes_role_*
-- result:
--                             List of roles
--       Role name       |                 Attributes
-- ----------------------+---------------------------------------------
--  pgnotes_role_builder | Create DB                                  +
--                       | Password valid until 2030-01-01 00:00:00+05:30
--  pgnotes_role_viewer  | Cannot login
-- (the time zone part depends on your server's TimeZone setting)

DROP ROLE pgnotes_role_viewer;
DROP ROLE pgnotes_role_builder;
```

A plain login role with nothing special shows an **empty** Attributes column.

**In short:** `CREATE ROLE name [LOGIN PASSWORD '...'] [attributes]`. No LOGIN = group/owner role. Check with `pg_roles` or `\du`.

---

---
[Section overview](README.md) · [Quick view](notes.md) | [ALTER ROLE](02-alter-role.md) →

# ALTER ROLE
> Part of **Roles and Permissions** (GeeksforGeeks PostgreSQL tutorial, section 11). Notes are in my own words.


`ALTER ROLE` changes an existing role **without dropping and re-creating it**, so its privileges, memberships and owned objects stay in place. You can:
- rename a role,
- change its password,
- switch attributes on or off (LOGIN/NOLOGIN, CREATEDB/NOCREATEDB, CREATEROLE, SUPERUSER, ...),
- (my addition) set per-role defaults for settings like `search_path` or `statement_timeout`.

## Syntax

```sql
-- no-run
-- syntax templates
ALTER ROLE role_name RENAME TO new_role_name;
ALTER ROLE role_name WITH PASSWORD 'change_me';
ALTER ROLE role_name WITH attribute [attribute ...];
-- attribute: LOGIN | NOLOGIN | CREATEDB | NOCREATEDB | CREATEROLE | NOCREATEROLE
--          | SUPERUSER | NOSUPERUSER | INHERIT | NOINHERIT | BYPASSRLS | CONNECTION LIMIT n
--          | VALID UNTIL 'ts' ...
ALTER ROLE role_name [IN DATABASE db] SET setting = value;   -- my addition
ALTER ROLE role_name RESET setting;                           -- my addition
```

| Part | Meaning |
|---|---|
| `role_name` | Existing role |
| `new_role_name` | New name |
| `new_password` | The new password text |
| `attribute` | One of the switches listed above |

Rules (my addition): you cannot rename the role you are currently logged in as. Only a superuser can grant or remove `SUPERUSER`, `REPLICATION` and `BYPASSRLS`.

## Examples (setup + 1 to 5)

```sql
DROP ROLE IF EXISTS pgnotes_role_dev;
DROP ROLE IF EXISTS pgnotes_role_dev_team;

-- setup
CREATE ROLE pgnotes_role_dev LOGIN PASSWORD 'change_me';

-- Example 1: rename (privileges and attributes are kept)
ALTER ROLE pgnotes_role_dev RENAME TO pgnotes_role_dev_team;

-- Example 2: new password, used on the next login
ALTER ROLE pgnotes_role_dev_team WITH PASSWORD 'change_me';

-- Example 3: allow creating databases
ALTER ROLE pgnotes_role_dev_team CREATEDB;

-- Example 4: block logins (still usable as a group / for privileges)
ALTER ROLE pgnotes_role_dev_team NOLOGIN;

-- (my addition) per-role setting, applied at the start of its future sessions
ALTER ROLE pgnotes_role_dev_team SET statement_timeout = '30s';

-- Example 5: verify
SELECT rolname, rolcanlogin, rolcreatedb, rolconfig
FROM pg_roles
WHERE rolname LIKE 'pgnotes_role_dev%';
-- result:
--         rolname        | rolcanlogin | rolcreatedb |        rolconfig
-- -----------------------+-------------+-------------+-------------------------
--  pgnotes_role_dev_team | f           | t           | {statement_timeout=30s}

DROP ROLE pgnotes_role_dev_team;
```

Note (my addition): with the old `md5` password type, renaming a role **clears** its password (the hash used the name as salt) and Postgres prints a notice. With the default `scram-sha-256` (PG 14+) the password survives the rename.

**In short:** `ALTER ROLE` edits name, password, attributes and per-role settings in place.

---

---
← [CREATE ROLE](01-create-role.md) | [Section overview](README.md) · [Quick view](notes.md) | [DROP ROLE](03-drop-role.md) →

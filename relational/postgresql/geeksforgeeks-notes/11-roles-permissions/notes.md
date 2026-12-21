# Roles and Permissions — quick view
> Source topics: GeeksforGeeks PostgreSQL tutorial, section 11. Notes are in my own words.

A one-page summary of this section for revision. The full notes, with runnable PostgreSQL examples, are in the topic files listed in [README.md](README.md).

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [CREATE ROLE](01-create-role.md) | A role is a user or a group; without `LOGIN` it cannot connect. |
| 02 | [ALTER ROLE](02-alter-role.md) | Edits name, password, attributes and per-role settings in place. |
| 03 | [DROP ROLE](03-drop-role.md) | Works only once the role owns nothing; `REASSIGN OWNED` + `DROP OWNED` first. |
| 04 | [GRANT](04-grant.md) | Gives privileges on an object; reading needs CONNECT, schema USAGE and the table privilege. |
| 05 | [REVOKE](05-revoke.md) | Takes privileges back; grants through PUBLIC or a group stay. |
| 06 | [Role Membership](06-role-membership.md) | `GRANT group TO person`: members inherit object privileges, not attributes. |
| 07 | [ALTER DEFAULT PRIVILEGES (my addition)](07-alter-default-privileges.md) | Auto-grants on **future** objects; `ON ALL TABLES` covers only existing ones. |
| 08 | [Row-Level Security (my addition)](08-row-level-security.md) | Policies decide **which rows** a role can see or change. |
| 09 | [Mini project: Exam Portal Access Control](09-mini-project-exam-portal-access-control.md) | Three group roles on one schema, checked person by person. |

## The three gates to read a table

```
 1. CONNECT on the database     (PUBLIC has it by default)
        |
 2. USAGE on the schema         (PUBLIC has it on "public")
        |
 3. SELECT on the table         (new tables are private to the owner)
        |
 4. RLS policy (if enabled)     -> which rows
```

## Syntax cheat sheet (PostgreSQL)

```sql
-- no-run  (templates)
CREATE ROLE readers;                                        -- group role, NOLOGIN
CREATE ROLE asha LOGIN PASSWORD 'change_me' IN ROLE readers;
CREATE USER ravi;                                           -- same as CREATE ROLE ... LOGIN

ALTER ROLE asha RENAME TO asha_v;
ALTER ROLE asha WITH PASSWORD 'change_me';
ALTER ROLE asha CREATEDB NOLOGIN VALID UNTIL '2027-01-01';
ALTER ROLE asha SET statement_timeout = '30s';              -- per-role default

REASSIGN OWNED BY leaver TO CURRENT_USER;                   -- keep the data
DROP OWNED BY leaver;                                       -- drop leftover privileges
DROP ROLE IF EXISTS leaver;

GRANT CONNECT ON DATABASE college TO readers;
GRANT USAGE ON SCHEMA library TO readers;
GRANT SELECT, INSERT ON library.books TO readers;
GRANT SELECT ON ALL TABLES IN SCHEMA library TO readers;    -- existing tables only
GRANT UPDATE ON books TO asha WITH GRANT OPTION;
REVOKE INSERT ON library.books FROM readers;

GRANT readers TO asha;                                      -- membership
REVOKE readers FROM asha;
SET ROLE readers;  RESET ROLE;

ALTER DEFAULT PRIVILEGES FOR ROLE app IN SCHEMA results
    GRANT SELECT ON TABLES TO readers;                      -- future tables

ALTER TABLE marks ENABLE ROW LEVEL SECURITY;
CREATE POLICY own_rows ON marks FOR SELECT TO students
    USING (student = current_user);
CREATE POLICY own_insert ON marks FOR INSERT TO students
    WITH CHECK (student = current_user);

SELECT has_table_privilege('asha', 'library.books', 'SELECT');
```

psql: `\du` roles, `\drg` memberships (PG 16+), `\dp table` / `\z table` privileges, `\dn+` schema privileges.

## Key tables

| Attribute | Default | Meaning |
|---|---|---|
| `LOGIN` | NOLOGIN (CREATE USER: LOGIN) | can connect |
| `SUPERUSER` | no | skips all permission checks |
| `CREATEDB` / `CREATEROLE` | no | create databases / manage roles |
| `INHERIT` | yes | uses member-of privileges automatically |
| `BYPASSRLS` | no | ignores row-level security |
| `CONNECTION LIMIT n` | -1 (no limit) | max connections |
| `VALID UNTIL` | forever | password expiry |

| Table privilege | `\dp` letter | Allows |
|---|---|---|
| `SELECT` | r | read rows |
| `INSERT` | a | add rows |
| `UPDATE` | w | change rows |
| `DELETE` | d | remove rows |
| `TRUNCATE` | D | empty the table |
| `REFERENCES` | x | make an FK to it |
| `TRIGGER` | t | create triggers |
| `MAINTAIN` (PG 17) | m | VACUUM, ANALYZE, REINDEX ... |

Other objects: schema `USAGE`, `CREATE`; database `CONNECT`, `CREATE`, `TEMPORARY`; sequence `USAGE`, `SELECT`, `UPDATE`; function `EXECUTE`.

| Tool | Answers |
|---|---|
| `GRANT` / `REVOKE` | may you touch this object? |
| `ALTER DEFAULT PRIVILEGES` | what will new objects grant? |
| Row-level security | which rows of it? |

## Traps to remember

- **Roles are cluster-wide,** not per database.
- **GRANT SELECT is useless without schema USAGE.**
- **REVOKE from a user** does not remove access that comes through PUBLIC or a group role.
- **Attributes are never inherited** (LOGIN, SUPERUSER, CREATEDB, CREATEROLE); only object privileges are. Use `SET ROLE` for the group's attributes, or with `NOINHERIT`.
- **`ON ALL TABLES` is a one-time grant;** add `ALTER DEFAULT PRIVILEGES`, and use `FOR ROLE <creator>` if another role creates the tables.
- **DROP ROLE fails** while the role owns objects or holds privileges; `REASSIGN OWNED` / `DROP OWNED` work only in the current database.
- **RLS is default deny:** once enabled, a role with no matching policy sees zero rows (no error). Superusers, `BYPASSRLS` roles and the table owner skip it unless `FORCE ROW LEVEL SECURITY`.
- **Permissive policies combine with OR, restrictive ones with AND.** RLS filters on top of GRANT; it does not replace it.
- **Only a superuser** can grant or remove `SUPERUSER`, `REPLICATION`, `BYPASSRLS`. You cannot rename the role you are logged in as.
- **Old `md5` passwords are cleared on rename;** `scram-sha-256` (default since PG 14) survives.

### Practice questions

1. You ran `GRANT SELECT ON ALL TABLES IN SCHEMA app TO pgnotes_role_reader;`. A week later a new table `app.events` appears and the reader gets `permission denied`. Why, and what is the fix?
<details><summary>Answer</summary>

`ON ALL TABLES` only covers tables that existed at that moment. Grant on the new table, and set default privileges for future tables created by the role that creates them:

```sql
-- no-run
GRANT SELECT ON app.events TO pgnotes_role_reader;
ALTER DEFAULT PRIVILEGES FOR ROLE pgnotes_role_app_owner IN SCHEMA app
    GRANT SELECT ON TABLES TO pgnotes_role_reader;
```
</details>

2. `DROP ROLE pgnotes_role_old;` fails with "cannot be dropped because some objects depend on it". What are the steps?
<details><summary>Answer</summary>

In **every database** where the role has objects or privileges: `REASSIGN OWNED BY pgnotes_role_old TO <new owner>;` (to keep the objects) and then `DROP OWNED BY pgnotes_role_old;` (to remove remaining privileges). Then, once, `DROP ROLE pgnotes_role_old;`.
</details>

3. User Karan is a member of group `accounts`, which has `CREATEDB`. Can Karan create a database directly?
<details><summary>Answer</summary>

No. Role attributes (LOGIN, SUPERUSER, CREATEDB, CREATEROLE, ...) are never inherited. Karan must `SET ROLE accounts;` first (allowed if the membership has the SET option), and then `CREATE DATABASE` runs as `accounts`.
</details>

4. RLS is enabled on `report_cards` with a policy only for students. The class teacher has `GRANT SELECT` on the table. How many rows does the teacher see, and why?
<details><summary>Answer</summary>

Zero rows (and no error). With RLS enabled, a non-owner sees only rows allowed by a policy that applies to them. No policy covers the teacher, so the default is deny. Add a policy `TO teacher USING (true)` (or give `BYPASSRLS`, which is rarely a good idea).
</details>

### One line to remember
**Roles are cluster-wide users/groups; GRANT/REVOKE control what they can touch (database CONNECT, schema USAGE, object privileges), group membership shares privileges but not attributes, default privileges cover future tables, and RLS filters rows.**

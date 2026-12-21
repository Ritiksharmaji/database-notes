# DROP ROLE
> Part of **Roles and Permissions** (GeeksforGeeks PostgreSQL tutorial, section 11). Notes are in my own words.


`DROP ROLE` deletes a role. Before Postgres lets you do that:
- the role must **not own** any objects (tables, schemas, sequences, ...) in **any** database,
- it should have **no privileges** granted to it left (otherwise those also block the drop).

So first **transfer** ownership (or drop the objects) and **remove** the privileges.

Why drop roles:
- remove accounts nobody uses any more,
- less attack surface (security),
- keep the role list tidy.

## Syntax

```sql
-- no-run
-- syntax templates
DROP ROLE role_name;
DROP ROLE IF EXISTS role_name;                 -- no error if it does not exist
DROP ROLE IF EXISTS r1, r2, r3;                -- several at once (my addition)

-- helpers, run in EACH database where the role owns things (my addition):
REASSIGN OWNED BY old_role TO new_role;        -- give all its objects to someone else
DROP OWNED BY old_role;                        -- drop its objects + revoke its privileges
```

| Part | Meaning |
|---|---|
| `role_name` | Role to delete |
| `IF EXISTS` | Only a notice (not an error) when the role is missing |

## Examples 1 to 4

```sql
DROP TABLE IF EXISTS monthly_reports CASCADE;
DROP ROLE IF EXISTS pgnotes_role_temp_dev;
DROP ROLE IF EXISTS pgnotes_role_report_writer;

-- Example 1: a role that owns nothing drops cleanly
CREATE ROLE pgnotes_role_temp_dev;
DROP ROLE pgnotes_role_temp_dev;

-- Example 2: IF EXISTS on a missing role -> only a notice
DROP ROLE IF EXISTS pgnotes_role_never_made;
-- NOTICE:  role "pgnotes_role_never_made" does not exist, skipping

-- Example 3: a role that owns a table cannot be dropped
CREATE ROLE pgnotes_role_report_writer LOGIN PASSWORD 'change_me';
CREATE TABLE monthly_reports (month TEXT, total NUMERIC);
ALTER TABLE monthly_reports OWNER TO pgnotes_role_report_writer;

DO $$
BEGIN
    DROP ROLE pgnotes_role_report_writer;
EXCEPTION WHEN dependent_objects_still_exist THEN
    RAISE NOTICE '%', SQLERRM;
END $$;
-- NOTICE:  role "pgnotes_role_report_writer" cannot be dropped because some objects depend on it

-- Example 4: give the table to someone else, then drop works
ALTER TABLE monthly_reports OWNER TO CURRENT_USER;
DROP ROLE pgnotes_role_report_writer;

SELECT count(*) AS left_over FROM pg_roles WHERE rolname = 'pgnotes_role_report_writer';
-- result: 0

DROP TABLE monthly_reports;
```

In psql, Example 3 prints a `DETAIL:  owner of table monthly_reports` line that tells you **what** is blocking.

## The safe recipe for a role with many objects (my addition)

```sql
DROP TABLE IF EXISTS old_logs CASCADE;
DROP TABLE IF EXISTS old_notes CASCADE;
DROP ROLE IF EXISTS pgnotes_role_leaver;

CREATE ROLE pgnotes_role_leaver;
CREATE TABLE old_logs  (line TEXT);
CREATE TABLE old_notes (line TEXT);
ALTER TABLE old_logs  OWNER TO pgnotes_role_leaver;
ALTER TABLE old_notes OWNER TO pgnotes_role_leaver;
GRANT SELECT ON old_logs TO pgnotes_role_leaver;

-- 1) keep the data: hand everything to the current user
REASSIGN OWNED BY pgnotes_role_leaver TO CURRENT_USER;
-- 2) remove whatever is still linked to it (privileges, default privileges)
DROP OWNED BY pgnotes_role_leaver;
-- 3) now the role is free
DROP ROLE pgnotes_role_leaver;

SELECT tablename, tableowner = current_user AS owned_by_me
FROM pg_tables WHERE tablename IN ('old_logs', 'old_notes') ORDER BY 1;
-- result:
--  tablename | owned_by_me
-- -----------+-------------
--  old_logs  | t
--  old_notes | t

DROP TABLE old_logs, old_notes;
```

`REASSIGN OWNED` and `DROP OWNED` only act on the **current database** (plus shared objects). If the role owns things in other databases, connect to each and repeat.

**In short:** to drop a role, first move or drop what it owns (`REASSIGN OWNED` / `DROP OWNED`), then `DROP ROLE`.

---

---
← [ALTER ROLE](02-alter-role.md) | [Section overview](README.md) · [Quick view](notes.md) | [GRANT](04-grant.md) →

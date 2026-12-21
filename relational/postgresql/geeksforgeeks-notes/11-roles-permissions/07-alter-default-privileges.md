# ALTER DEFAULT PRIVILEGES (my addition)
> Part of **Roles and Permissions** (GeeksforGeeks PostgreSQL tutorial, section 11). Notes are in my own words.


`GRANT ... ON ALL TABLES IN SCHEMA` covers only tables that **already exist**. Tables created **tomorrow** are private again. **Default privileges** fix that: "whenever role X creates a table in schema S, automatically grant SELECT to role R".

```sql
-- no-run
-- syntax template
ALTER DEFAULT PRIVILEGES
    [FOR ROLE creator_role]            -- whose new objects (default: me)
    [IN SCHEMA schema_name]            -- only in this schema (default: everywhere)
    GRANT privileges ON TABLES | SEQUENCES | FUNCTIONS | TYPES | SCHEMAS TO role_name;

ALTER DEFAULT PRIVILEGES ... REVOKE privileges ON TABLES FROM role_name;
```

```sql
DROP SCHEMA IF EXISTS results CASCADE;
DROP ROLE IF EXISTS pgnotes_role_report_reader;

CREATE ROLE pgnotes_role_report_reader;
CREATE SCHEMA results;
GRANT USAGE ON SCHEMA results TO pgnotes_role_report_reader;

CREATE TABLE results.sem1 (student TEXT, gpa NUMERIC);          -- created BEFORE
ALTER DEFAULT PRIVILEGES IN SCHEMA results
    GRANT SELECT ON TABLES TO pgnotes_role_report_reader;
CREATE TABLE results.sem2 (student TEXT, gpa NUMERIC);          -- created AFTER

SELECT t AS table_name,
       has_table_privilege('pgnotes_role_report_reader', 'results.' || t, 'SELECT') AS reader_can_select
FROM unnest(ARRAY['sem1', 'sem2']) AS t;
-- result:
--  table_name | reader_can_select
-- ------------+-------------------
--  sem1       | f
--  sem2       | t

\ddp results
-- result:
--             Default access privileges
--  Owner | Schema  | Type  |         Access privileges
-- -------+---------+-------+------------------------------------
--  apple | results | table | pgnotes_role_report_reader=r/apple

-- clean up (DROP OWNED also removes the default-privilege entry)
DROP SCHEMA results CASCADE;
DROP OWNED BY pgnotes_role_report_reader;
DROP ROLE pgnotes_role_report_reader;
```

Important: default privileges belong to the **creator**. If `pgnotes_role_app` creates the tables, write `ALTER DEFAULT PRIVILEGES FOR ROLE pgnotes_role_app ...`, otherwise nothing happens for its tables.

**In short:** `GRANT ON ALL TABLES` = existing tables; `ALTER DEFAULT PRIVILEGES` = future tables. Use both.

---

---
← [Role Membership](06-role-membership.md) | [Section overview](README.md) · [Quick view](notes.md) | [Row-Level Security (my addition)](08-row-level-security.md) →

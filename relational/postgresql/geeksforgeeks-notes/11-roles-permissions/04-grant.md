# GRANT
> Part of **Roles and Permissions** (GeeksforGeeks PostgreSQL tutorial, section 11). Notes are in my own words.


`GRANT` gives **privileges** on database objects (tables, schemas, databases, sequences, functions, ...) to roles. Benefits:
- tighter security: each role gets only what it needs,
- different access levels for different people or apps.

## Syntax

```sql
-- no-run
-- syntax templates
GRANT privilege [, ...] ON [TABLE] table_name TO role_name;
GRANT ALL PRIVILEGES ON [TABLE] table_name TO role_name;
GRANT privilege ON ALL TABLES IN SCHEMA schema_name TO role_name;   -- my addition
GRANT USAGE ON SCHEMA schema_name TO role_name;                     -- my addition
GRANT CONNECT ON DATABASE db_name TO role_name;                     -- my addition
GRANT SELECT (col1, col2) ON table_name TO role_name;               -- column level, my addition
GRANT privilege ON table_name TO role_name WITH GRANT OPTION;       -- may pass it on, my addition
GRANT privilege ON table_name TO PUBLIC;                            -- every role, my addition
```

| Part | Meaning |
|---|---|
| `privilege` | SELECT, INSERT, UPDATE, DELETE, ... |
| `table_name` | The table the privilege is for |
| `role_name` | The role receiving it (or `PUBLIC` for everyone) |

Only the object's **owner** (or a superuser, or someone who got the privilege `WITH GRANT OPTION`) can grant privileges on it.

## Table privileges

| Privilege | Letter in `\dp` | Allows |
|---|---|---|
| `SELECT` | r | Read rows (also needed for `UPDATE/DELETE ... WHERE` on the columns read) |
| `INSERT` | a | Add rows |
| `UPDATE` | w | Change rows |
| `DELETE` | d | Remove rows |
| `TRUNCATE` | D | Empty the table |
| `REFERENCES` | x | Create a foreign key pointing to it |
| `TRIGGER` | t | Create triggers on it |
| `MAINTAIN` (PG 17) | m | VACUUM, ANALYZE, REINDEX, REFRESH MATERIALIZED VIEW, CLUSTER, LOCK TABLE (my addition) |
| `ALL PRIVILEGES` | all the above | Everything that applies to this object type |

Other object types (my addition): schemas have `USAGE` and `CREATE`; databases have `CONNECT`, `CREATE`, `TEMPORARY`; sequences have `USAGE`, `SELECT`, `UPDATE`; functions have `EXECUTE`.

## The three gates to read a table (my addition)

```
 1. CONNECT on the database   (PUBLIC has it by default)
        |
 2. USAGE on the schema       (PUBLIC has it on "public" by default)
        |
 3. SELECT on the table       (nobody but the owner by default)
```

A new table is **private**: only its owner (and superusers) can use it until someone runs `GRANT`.

## Examples 1 to 4 (and SET ROLE to prove them)

```sql
DROP TABLE IF EXISTS exam_marks CASCADE;
DROP ROLE IF EXISTS pgnotes_role_analyst;

-- setup
CREATE ROLE pgnotes_role_analyst;
CREATE TABLE exam_marks (student TEXT, subject TEXT, marks INT);
INSERT INTO exam_marks VALUES ('Asha', 'DBMS', 88), ('Ravi', 'DBMS', 74);

-- before any GRANT: the analyst cannot read
SET ROLE pgnotes_role_analyst;
DO $$
BEGIN
    PERFORM * FROM exam_marks;
EXCEPTION WHEN insufficient_privilege THEN
    RAISE NOTICE 'no grant yet: %', SQLERRM;
END $$;
RESET ROLE;
-- NOTICE:  no grant yet: permission denied for table exam_marks

-- Example 1: read-only access
GRANT SELECT ON exam_marks TO pgnotes_role_analyst;

SET ROLE pgnotes_role_analyst;
SELECT count(*) AS rows_seen FROM exam_marks;
-- result: 2
DO $$
BEGIN
    INSERT INTO exam_marks VALUES ('Neha', 'DBMS', 91);
EXCEPTION WHEN insufficient_privilege THEN
    RAISE NOTICE 'read-only: %', SQLERRM;
END $$;
RESET ROLE;
-- NOTICE:  read-only: permission denied for table exam_marks

-- Example 2: several privileges at once
GRANT SELECT, INSERT ON exam_marks TO pgnotes_role_analyst;

SET ROLE pgnotes_role_analyst;
INSERT INTO exam_marks VALUES ('Neha', 'DBMS', 91);       -- works now
DO $$
BEGIN
    DELETE FROM exam_marks WHERE student = 'Ravi';        -- DELETE was not granted
EXCEPTION WHEN insufficient_privilege THEN
    RAISE NOTICE 'no delete: %', SQLERRM;
END $$;
RESET ROLE;
-- NOTICE:  no delete: permission denied for table exam_marks

-- Example 3: everything
GRANT ALL PRIVILEGES ON exam_marks TO pgnotes_role_analyst;

-- Example 4: verify through information_schema
SELECT privilege_type
FROM information_schema.role_table_grants
WHERE table_name = 'exam_marks' AND grantee = 'pgnotes_role_analyst'
ORDER BY privilege_type;
-- result:
--  privilege_type
-- ----------------
--  DELETE
--  INSERT
--  REFERENCES
--  SELECT
--  TRIGGER
--  TRUNCATE
--  UPDATE
-- (MAINTAIN is Postgres-only, so information_schema does not list it; \dp shows it as "m")

-- clean up
DROP TABLE exam_marks;
DROP OWNED BY pgnotes_role_analyst;
DROP ROLE pgnotes_role_analyst;
```

## Other ways to check privileges (my addition)

- `has_table_privilege('role', 'table', 'SELECT')` returns true/false. There are also `has_schema_privilege`, `has_database_privilege`, `has_column_privilege`, `has_function_privilege`.
- `\dp table` (or `\z table`) shows the raw ACL, like `pgnotes_role_x=r/apple` = "x has SELECT, granted by apple".

```sql
DROP TABLE IF EXISTS timetable CASCADE;
DROP ROLE IF EXISTS pgnotes_role_clerk;

CREATE ROLE pgnotes_role_clerk;
CREATE TABLE timetable (day TEXT, subject TEXT, room TEXT);
GRANT SELECT, UPDATE (room) ON timetable TO pgnotes_role_clerk;   -- UPDATE on one column only

SELECT has_table_privilege('pgnotes_role_clerk', 'timetable', 'SELECT')        AS can_select,
       has_table_privilege('pgnotes_role_clerk', 'timetable', 'UPDATE')        AS can_update_table,
       has_column_privilege('pgnotes_role_clerk', 'timetable', 'room', 'UPDATE')    AS can_update_room,
       has_column_privilege('pgnotes_role_clerk', 'timetable', 'subject', 'UPDATE') AS can_update_subject;
-- result:
--  can_select | can_update_table | can_update_room | can_update_subject
-- ------------+------------------+-----------------+--------------------
--  t          | f                | t               | f

\dp timetable
-- result:
--                                          Access privileges
--  Schema |   Name    | Type  |     Access privileges      |      Column privileges       | Policies
-- --------+-----------+-------+----------------------------+------------------------------+----------
--  public | timetable | table | apple=arwdDxtm/apple      +| room:                       +|
--         |           |       | pgnotes_role_clerk=r/apple |   pgnotes_role_clerk=w/apple |
-- (apple is the owner who ran the GRANT; yours will differ)

DROP TABLE timetable;
DROP OWNED BY pgnotes_role_clerk;
DROP ROLE pgnotes_role_clerk;
```

## Schema-level grants (my addition)

Granting SELECT on a table is useless if the role cannot **enter the schema**.

```sql
DROP SCHEMA IF EXISTS library CASCADE;
DROP ROLE IF EXISTS pgnotes_role_librarian;

CREATE ROLE pgnotes_role_librarian;
CREATE SCHEMA library;
CREATE TABLE library.books (title TEXT);
CREATE TABLE library.members (name TEXT);
INSERT INTO library.books VALUES ('Clean Queries');

GRANT SELECT ON ALL TABLES IN SCHEMA library TO pgnotes_role_librarian;  -- existing tables only

SET ROLE pgnotes_role_librarian;
DO $$
BEGIN
    PERFORM * FROM library.books;
EXCEPTION WHEN insufficient_privilege THEN
    RAISE NOTICE 'gate 2 closed: %', SQLERRM;
END $$;
RESET ROLE;
-- NOTICE:  gate 2 closed: permission denied for schema library

GRANT USAGE ON SCHEMA library TO pgnotes_role_librarian;

SET ROLE pgnotes_role_librarian;
SELECT title FROM library.books;
-- result: Clean Queries
RESET ROLE;

DROP SCHEMA library CASCADE;
DROP OWNED BY pgnotes_role_librarian;
DROP ROLE pgnotes_role_librarian;
```

**In short:** `GRANT what ON which object TO whom`. Remember the three gates: database CONNECT, schema USAGE, object privilege.

---

---
← [DROP ROLE](03-drop-role.md) | [Section overview](README.md) · [Quick view](notes.md) | [REVOKE](05-revoke.md) →

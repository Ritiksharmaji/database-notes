# Roles and Permissions
> Source topics: GeeksforGeeks PostgreSQL tutorial, section 11. Notes are in my own words.

PostgreSQL controls "who can do what" with **roles** and **privileges**:
- A **role** is an identity. It can be a **user** (can log in) or a **group** (holds privileges for others), or both.
- A **privilege** is one permission on one object (for example SELECT on a table).
- **GRANT** gives privileges or role memberships; **REVOKE** takes them back.

### Important: roles are cluster-wide

```
 Postgres server (cluster)
 ├── Roles  <- shared by ALL databases (pg_authid / pg_roles)
 │     apple, pgnotes_role_reader, ...
 ├── Database A   (tables, schemas, privileges on them)
 └── Database B   (tables, schemas, privileges on them)
```

- A role created while connected to database A is **also visible** in database B.
- Privileges on tables, schemas and so on live **inside each database**.
- So `DROP DATABASE` does **not** remove roles, and a role may own objects in several databases.

### How the examples in this file are written

- Every role a block creates starts with **`pgnotes_role_`**, and the **same block drops it** at the end (`DROP OWNED BY` first, then `DROP ROLE`). So every block can be run again and again.
- Passwords are the placeholder **`'change_me'`**. Never put real passwords in notes or scripts.
- I run the blocks as a **superuser**. To see what a normal role would see, I use **`SET ROLE`**, which switches the current permissions to another role until `RESET ROLE`.
- Expected errors are caught inside `DO ... EXCEPTION` and printed with `RAISE NOTICE`.

---

## ===== CREATE ROLE =====

`CREATE ROLE` makes a new role. One role can stand for one person, one application, or a group of people. Roles are used for:
- deciding **who can log in**,
- deciding **what each login can access**,
- making privilege management simpler (give privileges to a group role once, then add people to it).

### Syntax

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

### All role attributes (my addition: the full list from the Postgres docs)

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

### Examples 1 to 4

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

### `\du`: list roles in psql (my addition)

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

## ===== ALTER ROLE =====

`ALTER ROLE` changes an existing role **without dropping and re-creating it**, so its privileges, memberships and owned objects stay in place. You can:
- rename a role,
- change its password,
- switch attributes on or off (LOGIN/NOLOGIN, CREATEDB/NOCREATEDB, CREATEROLE, SUPERUSER, ...),
- (my addition) set per-role defaults for settings like `search_path` or `statement_timeout`.

### Syntax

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

### Examples (setup + 1 to 5)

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

## ===== DROP ROLE =====

`DROP ROLE` deletes a role. Before Postgres lets you do that:
- the role must **not own** any objects (tables, schemas, sequences, ...) in **any** database,
- it should have **no privileges** granted to it left (otherwise those also block the drop).

So first **transfer** ownership (or drop the objects) and **remove** the privileges.

Why drop roles:
- remove accounts nobody uses any more,
- less attack surface (security),
- keep the role list tidy.

### Syntax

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

### Examples 1 to 4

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

### The safe recipe for a role with many objects (my addition)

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

## ===== GRANT =====

`GRANT` gives **privileges** on database objects (tables, schemas, databases, sequences, functions, ...) to roles. Benefits:
- tighter security: each role gets only what it needs,
- different access levels for different people or apps.

### Syntax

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

### Table privileges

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

### The three gates to read a table (my addition)

```
 1. CONNECT on the database   (PUBLIC has it by default)
        |
 2. USAGE on the schema       (PUBLIC has it on "public" by default)
        |
 3. SELECT on the table       (nobody but the owner by default)
```

A new table is **private**: only its owner (and superusers) can use it until someone runs `GRANT`.

### Examples 1 to 4 (and SET ROLE to prove them)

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

### Other ways to check privileges (my addition)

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

### Schema-level grants (my addition)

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

## ===== REVOKE =====

`REVOKE` **takes back** privileges that were granted earlier, on tables, schemas, databases, functions and so on. Use it to follow the rule of **least privilege**: each role keeps only what it really needs.

### Syntax

```sql
-- no-run
-- syntax templates
REVOKE privilege [, ...] ON [TABLE] table_name FROM role_name;
REVOKE ALL PRIVILEGES ON [TABLE] table_name FROM role_name;
REVOKE GRANT OPTION FOR privilege ON table_name FROM role_name;   -- keep the privilege, lose "pass it on" (my addition)
REVOKE privilege ON table_name FROM role_name CASCADE;            -- also from people they passed it to (my addition)
REVOKE CREATE ON SCHEMA public FROM PUBLIC;                       -- classic hardening step (my addition)
```

| Part | Meaning |
|---|---|
| `privilege` | SELECT, INSERT, UPDATE, DELETE, ... |
| `table_name` | Table the privilege is removed from |
| `role_name` | Role that loses it |

### Examples 1 to 4

```sql
DROP TABLE IF EXISTS staff_salaries CASCADE;
DROP ROLE IF EXISTS pgnotes_role_analyst;

-- setup: the analyst starts with full access
CREATE ROLE pgnotes_role_analyst;
CREATE TABLE staff_salaries (name TEXT, salary NUMERIC);
INSERT INTO staff_salaries VALUES ('Karan', 51000);
GRANT ALL PRIVILEGES ON staff_salaries TO pgnotes_role_analyst;

-- Example 1: no more reading
REVOKE SELECT ON staff_salaries FROM pgnotes_role_analyst;

SET ROLE pgnotes_role_analyst;
DO $$
BEGIN
    PERFORM * FROM staff_salaries;
EXCEPTION WHEN insufficient_privilege THEN
    RAISE NOTICE 'after revoke select: %', SQLERRM;
END $$;
INSERT INTO staff_salaries VALUES ('Asha', 42000);   -- INSERT still allowed
RESET ROLE;
-- NOTICE:  after revoke select: permission denied for table staff_salaries

-- Example 2: several at once
REVOKE INSERT, UPDATE ON staff_salaries FROM pgnotes_role_analyst;

SELECT privilege_type
FROM information_schema.role_table_grants
WHERE table_name = 'staff_salaries' AND grantee = 'pgnotes_role_analyst'
ORDER BY 1;
-- result: DELETE, REFERENCES, TRIGGER, TRUNCATE

-- Example 3: remove everything that is left
REVOKE ALL PRIVILEGES ON staff_salaries FROM pgnotes_role_analyst;

-- Example 4: verify -> no rows
SELECT count(*) AS grants_left
FROM information_schema.role_table_grants
WHERE table_name = 'staff_salaries' AND grantee = 'pgnotes_role_analyst';
-- result: 0

DROP TABLE staff_salaries;
DROP OWNED BY pgnotes_role_analyst;
DROP ROLE pgnotes_role_analyst;
```

### Gotcha: REVOKE from a user does not touch PUBLIC or group grants (my addition)

If a privilege came through **PUBLIC** or through a **group role**, revoking it from the user directly changes nothing. The user still has it the other way.

```sql
DROP TABLE IF EXISTS notice_board CASCADE;
DROP ROLE IF EXISTS pgnotes_role_guest;

CREATE ROLE pgnotes_role_guest;
CREATE TABLE notice_board (msg TEXT);
GRANT SELECT ON notice_board TO PUBLIC;                 -- everyone

REVOKE SELECT ON notice_board FROM pgnotes_role_guest;  -- "does nothing"
SELECT has_table_privilege('pgnotes_role_guest', 'notice_board', 'SELECT') AS still_can_read;
-- result: t

REVOKE SELECT ON notice_board FROM PUBLIC;              -- the real fix
SELECT has_table_privilege('pgnotes_role_guest', 'notice_board', 'SELECT') AS still_can_read;
-- result: f

DROP TABLE notice_board;
DROP OWNED BY pgnotes_role_guest;
DROP ROLE pgnotes_role_guest;
```

**In short:** `REVOKE what ON which object FROM whom`. Check PUBLIC and group grants too, or the access may still be there.

---

## ===== Role Membership =====

A role can be made a **member** of another role. The member then **inherits** the privileges of the parent (group) role. This lets you:
- give privileges to a **group role** once (`teachers`),
- add or remove people from the group instead of granting to each person.

### Syntax

```sql
-- no-run
-- syntax templates
GRANT parent_role TO member_role;           -- add to group
REVOKE parent_role FROM member_role;        -- remove from group

-- PostgreSQL 16+ options (my addition)
GRANT parent_role TO member_role WITH ADMIN OPTION;     -- member may add/remove others
GRANT parent_role TO member_role WITH INHERIT FALSE;    -- no automatic use; must SET ROLE
GRANT parent_role TO member_role WITH SET FALSE;        -- may not SET ROLE to the parent
```

| Part | Meaning |
|---|---|
| `parent_role` | The group whose privileges are shared |
| `member_role` | The role that joins the group |

```
        pgnotes_role_teachers   (NOLOGIN, has SELECT+UPDATE on marks)
           /            \
  member  /              \  member
         v                v
 pgnotes_role_meera   pgnotes_role_arjun     (LOGIN roles, no direct grants)
```

### Examples (setup + 1 to 4)

```sql
DROP TABLE IF EXISTS internal_marks CASCADE;
DROP ROLE IF EXISTS pgnotes_role_teacher_meera;
DROP ROLE IF EXISTS pgnotes_role_teachers;

-- setup: a group and a login role
CREATE ROLE pgnotes_role_teachers;                                   -- group, no login
CREATE ROLE pgnotes_role_teacher_meera LOGIN PASSWORD 'change_me';   -- a person

CREATE TABLE internal_marks (student TEXT, marks INT);
INSERT INTO internal_marks VALUES ('Asha', 18), ('Ravi', 15);
GRANT SELECT, UPDATE ON internal_marks TO pgnotes_role_teachers;     -- grant to the GROUP

-- Example 1: Meera joins the group
GRANT pgnotes_role_teachers TO pgnotes_role_teacher_meera;

SET ROLE pgnotes_role_teacher_meera;
UPDATE internal_marks SET marks = 16 WHERE student = 'Ravi';  -- works through the group
SELECT student, marks FROM internal_marks ORDER BY student;
-- result:
--  student | marks
-- ---------+-------
--  Asha    |    18
--  Ravi    |    16
RESET ROLE;

-- Example 2: verify membership in pg_auth_members
SELECT pg_get_userbyid(roleid) AS parent_role,
       pg_get_userbyid(member) AS member_role,
       inherit_option, set_option, admin_option
FROM pg_auth_members
WHERE pg_get_userbyid(member) LIKE 'pgnotes_role_%';
-- result:
--       parent_role      |        member_role         | inherit_option | set_option | admin_option
-- -----------------------+----------------------------+----------------+------------+--------------
--  pgnotes_role_teachers | pgnotes_role_teacher_meera | t              | t          | f

-- Example 3: remove her from the group
REVOKE pgnotes_role_teachers FROM pgnotes_role_teacher_meera;

SET ROLE pgnotes_role_teacher_meera;
DO $$
BEGIN
    PERFORM * FROM internal_marks;
EXCEPTION WHEN insufficient_privilege THEN
    RAISE NOTICE 'left the group: %', SQLERRM;
END $$;
RESET ROLE;
-- NOTICE:  left the group: permission denied for table internal_marks

-- Example 4: verify -> no rows
SELECT count(*) AS memberships
FROM pg_auth_members
WHERE pg_get_userbyid(member) = 'pgnotes_role_teacher_meera';
-- result: 0

-- clean up
DROP TABLE internal_marks;
DROP OWNED BY pgnotes_role_teachers, pgnotes_role_teacher_meera;
DROP ROLE pgnotes_role_teacher_meera;
DROP ROLE pgnotes_role_teachers;
```

### INHERIT vs SET ROLE (my addition)

- With **INHERIT** (default), the member uses the group's privileges **automatically**.
- With **NOINHERIT** on the member (or `WITH INHERIT FALSE` on the grant), the member must run **`SET ROLE group`** first. Good for "dangerous" admin roles you want people to switch into on purpose.
- Attributes like `LOGIN`, `SUPERUSER`, `CREATEDB`, `CREATEROLE` are **never inherited**. Only object privileges are. To use the group's CREATEDB, you must `SET ROLE` to the group.

```sql
DROP TABLE IF EXISTS fee_ledger CASCADE;
DROP ROLE IF EXISTS pgnotes_role_karan;
DROP ROLE IF EXISTS pgnotes_role_accounts;

CREATE ROLE pgnotes_role_accounts;
CREATE ROLE pgnotes_role_karan LOGIN PASSWORD 'change_me';
CREATE TABLE fee_ledger (student TEXT, amount NUMERIC);
INSERT INTO fee_ledger VALUES ('Asha', 15000);
GRANT SELECT ON fee_ledger TO pgnotes_role_accounts;

GRANT pgnotes_role_accounts TO pgnotes_role_karan WITH INHERIT FALSE;

SET ROLE pgnotes_role_karan;
DO $$
BEGIN
    PERFORM * FROM fee_ledger;
EXCEPTION WHEN insufficient_privilege THEN
    RAISE NOTICE 'not inherited: %', SQLERRM;
END $$;
SET ROLE pgnotes_role_accounts;           -- switch into the group on purpose
SELECT current_user, sum(amount) AS total FROM fee_ledger GROUP BY 1;
-- result:
--      current_user      | total
-- -----------------------+-------
--  pgnotes_role_accounts | 15000
RESET ROLE;
-- NOTICE:  not inherited: permission denied for table fee_ledger

-- \drg shows the grant options in psql (PG 16+)
\drg pgnotes_role_karan
-- result:
--                          List of role grants
--      Role name      |       Member of       | Options | Grantor
-- --------------------+-----------------------+---------+---------
--  pgnotes_role_karan | pgnotes_role_accounts | SET     | apple

DROP TABLE fee_ledger;
DROP OWNED BY pgnotes_role_karan, pgnotes_role_accounts;
DROP ROLE pgnotes_role_karan;
DROP ROLE pgnotes_role_accounts;
```

(Note: the superuser running this block can always `SET ROLE` to anything. A real login of Karan can `SET ROLE pgnotes_role_accounts` only because the grant has `SET TRUE`, the default.)

**In short:** grant privileges to group roles, then `GRANT group TO person`. Members inherit object privileges, not attributes.

---

## ===== ALTER DEFAULT PRIVILEGES (my addition) =====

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

## ===== Row-Level Security (my addition) =====

Normal privileges work on **whole tables** (or columns). **Row-level security (RLS)** decides **which rows** each role can see or change.

Steps:
1. `ALTER TABLE t ENABLE ROW LEVEL SECURITY;` Now, for non-owners, **no rows** are visible until a policy allows them ("default deny").
2. `CREATE POLICY name ON t [FOR SELECT|INSERT|UPDATE|DELETE|ALL] TO role USING (condition) [WITH CHECK (condition)];`
   - `USING`: which **existing** rows are visible / can be updated or deleted.
   - `WITH CHECK`: which **new** rows (INSERT, or the result of UPDATE) are allowed.
3. Still GRANT the normal table privileges. RLS only **filters** on top of them.

Who skips RLS: superusers, roles with `BYPASSRLS`, and the **table owner** (unless `ALTER TABLE ... FORCE ROW LEVEL SECURITY`).

```sql
DROP TABLE IF EXISTS report_cards CASCADE;
DROP ROLE IF EXISTS pgnotes_role_asha;
DROP ROLE IF EXISTS pgnotes_role_ravi;
DROP ROLE IF EXISTS pgnotes_role_class_teacher;

CREATE ROLE pgnotes_role_asha;
CREATE ROLE pgnotes_role_ravi;
CREATE ROLE pgnotes_role_class_teacher;

CREATE TABLE report_cards (
    student_role TEXT,          -- which role this row belongs to
    subject      TEXT,
    marks        INT
);
INSERT INTO report_cards VALUES
    ('pgnotes_role_asha', 'DBMS', 88), ('pgnotes_role_asha', 'OS', 79),
    ('pgnotes_role_ravi', 'DBMS', 74), ('pgnotes_role_ravi', 'OS', 81);

GRANT SELECT ON report_cards TO pgnotes_role_asha, pgnotes_role_ravi;
GRANT SELECT, UPDATE ON report_cards TO pgnotes_role_class_teacher;

ALTER TABLE report_cards ENABLE ROW LEVEL SECURITY;

-- students: only their own rows
CREATE POLICY own_rows ON report_cards
    FOR SELECT
    TO pgnotes_role_asha, pgnotes_role_ravi
    USING (student_role = current_user);

-- class teacher: see all rows, update marks but only within 0..100
CREATE POLICY teacher_all ON report_cards
    FOR ALL
    TO pgnotes_role_class_teacher
    USING (true)
    WITH CHECK (marks BETWEEN 0 AND 100);

SET ROLE pgnotes_role_asha;
SELECT subject, marks FROM report_cards ORDER BY subject;
-- result:
--  subject | marks
-- ---------+-------
--  DBMS    |    88
--  OS      |    79
RESET ROLE;

SET ROLE pgnotes_role_ravi;
SELECT count(*) AS rows_ravi_sees FROM report_cards;
-- result: 2
RESET ROLE;

SET ROLE pgnotes_role_class_teacher;
SELECT count(*) AS rows_teacher_sees FROM report_cards;
-- result: 4
UPDATE report_cards SET marks = 76 WHERE student_role = 'pgnotes_role_ravi' AND subject = 'DBMS';
DO $$
BEGIN
    UPDATE report_cards SET marks = 120 WHERE subject = 'OS';
EXCEPTION WHEN insufficient_privilege THEN
    RAISE NOTICE '%', SQLERRM;
END $$;
RESET ROLE;
-- NOTICE:  new row violates row-level security policy for table "report_cards"

-- list the policies (also visible in \d report_cards)
SELECT policyname, cmd, roles, qual, with_check
FROM pg_policies WHERE tablename = 'report_cards' ORDER BY policyname;
-- result:
--  policyname  |  cmd   |                 roles                 |             qual              |            with_check
-- -------------+--------+---------------------------------------+-------------------------------+-----------------------------------
--  own_rows    | SELECT | {pgnotes_role_asha,pgnotes_role_ravi} | (student_role = CURRENT_USER) |
--  teacher_all | ALL    | {pgnotes_role_class_teacher}          | true                          | ((marks >= 0) AND (marks <= 100))

-- clean up
DROP TABLE report_cards;
DROP OWNED BY pgnotes_role_asha, pgnotes_role_ravi, pgnotes_role_class_teacher;
DROP ROLE pgnotes_role_asha;
DROP ROLE pgnotes_role_ravi;
DROP ROLE pgnotes_role_class_teacher;
```

Notes:
- A role with **no matching policy** sees **zero rows** (no error), once RLS is enabled.
- Several permissive policies for the same command are combined with **OR**. `AS RESTRICTIVE` policies are combined with **AND**.
- Real apps often use `current_setting('app.user_id')` instead of `current_user`, because the app connects with one login role.

**In short:** GRANT decides "may you touch this table"; RLS decides "which rows of it".

---

## ===== Mini project: Exam Portal Access Control =====

My own small project. One schema, three group roles, a few people, and checks that each person can do exactly what they should.

```
 Groups (NOLOGIN)          Privileges on schema "exam"
 ------------------        -------------------------------------------------
 pgnotes_role_g_admin      ALL on all tables, CREATE on schema
 pgnotes_role_g_teacher    SELECT on all, INSERT/UPDATE on marks
 pgnotes_role_g_student    SELECT on papers; SELECT on own marks via RLS

 People (LOGIN)            Member of
 ------------------        -------------------------------------------------
 pgnotes_role_p_neha       g_admin
 pgnotes_role_p_meera      g_teacher
 pgnotes_role_p_asha       g_student
 pgnotes_role_p_ravi       g_student
```

```sql
DROP SCHEMA IF EXISTS exam CASCADE;
DROP ROLE IF EXISTS pgnotes_role_p_neha, pgnotes_role_p_meera, pgnotes_role_p_asha, pgnotes_role_p_ravi;
DROP ROLE IF EXISTS pgnotes_role_g_admin, pgnotes_role_g_teacher, pgnotes_role_g_student;

-- 1. groups and people
CREATE ROLE pgnotes_role_g_admin;
CREATE ROLE pgnotes_role_g_teacher;
CREATE ROLE pgnotes_role_g_student;
CREATE ROLE pgnotes_role_p_neha  LOGIN PASSWORD 'change_me' IN ROLE pgnotes_role_g_admin;
CREATE ROLE pgnotes_role_p_meera LOGIN PASSWORD 'change_me' IN ROLE pgnotes_role_g_teacher;
CREATE ROLE pgnotes_role_p_asha  LOGIN PASSWORD 'change_me' IN ROLE pgnotes_role_g_student;
CREATE ROLE pgnotes_role_p_ravi  LOGIN PASSWORD 'change_me' IN ROLE pgnotes_role_g_student;

-- 2. schema and tables
CREATE SCHEMA exam;
CREATE TABLE exam.papers (paper_id INT PRIMARY KEY, title TEXT, exam_date DATE);
CREATE TABLE exam.marks  (paper_id INT REFERENCES exam.papers, student_role TEXT, marks INT,
                          PRIMARY KEY (paper_id, student_role));
INSERT INTO exam.papers VALUES (1, 'DBMS', '2026-12-10'), (2, 'OS', '2026-12-12');
INSERT INTO exam.marks VALUES (1, 'pgnotes_role_p_asha', 88), (1, 'pgnotes_role_p_ravi', 71),
                              (2, 'pgnotes_role_p_asha', 79);

-- 3. privileges
GRANT USAGE ON SCHEMA exam TO pgnotes_role_g_admin, pgnotes_role_g_teacher, pgnotes_role_g_student;
GRANT CREATE ON SCHEMA exam TO pgnotes_role_g_admin;
GRANT ALL ON ALL TABLES IN SCHEMA exam TO pgnotes_role_g_admin;
GRANT SELECT ON ALL TABLES IN SCHEMA exam TO pgnotes_role_g_teacher;
GRANT INSERT, UPDATE ON exam.marks TO pgnotes_role_g_teacher;
GRANT SELECT ON exam.papers, exam.marks TO pgnotes_role_g_student;

-- 4. row-level security on marks
ALTER TABLE exam.marks ENABLE ROW LEVEL SECURITY;
CREATE POLICY student_own ON exam.marks FOR SELECT TO pgnotes_role_g_student
    USING (student_role = current_user);
CREATE POLICY staff_all ON exam.marks FOR ALL TO pgnotes_role_g_admin, pgnotes_role_g_teacher
    USING (true) WITH CHECK (marks BETWEEN 0 AND 100);

-- Q1. Who is in which group
SELECT pg_get_userbyid(member) AS person, pg_get_userbyid(roleid) AS grp
FROM pg_auth_members
WHERE pg_get_userbyid(member) LIKE 'pgnotes_role_p_%'
ORDER BY grp, person;
-- result:
--         person        |          grp
-- ----------------------+------------------------
--  pgnotes_role_p_neha  | pgnotes_role_g_admin
--  pgnotes_role_p_asha  | pgnotes_role_g_student
--  pgnotes_role_p_ravi  | pgnotes_role_g_student
--  pgnotes_role_p_meera | pgnotes_role_g_teacher

-- Q2. Permission matrix for exam.marks (inherited through groups)
SELECT p AS person,
       has_table_privilege(p, 'exam.marks', 'SELECT') AS sel,
       has_table_privilege(p, 'exam.marks', 'INSERT') AS ins,
       has_table_privilege(p, 'exam.marks', 'UPDATE') AS upd,
       has_table_privilege(p, 'exam.marks', 'DELETE') AS del
FROM unnest(ARRAY['pgnotes_role_p_neha', 'pgnotes_role_p_meera', 'pgnotes_role_p_asha']) AS p;
-- result:
--         person        | sel | ins | upd | del
-- ----------------------+-----+-----+-----+-----
--  pgnotes_role_p_neha  | t   | t   | t   | t
--  pgnotes_role_p_meera | t   | t   | t   | f
--  pgnotes_role_p_asha  | t   | f   | f   | f

-- Q3. Asha sees only her own marks
SET ROLE pgnotes_role_p_asha;
SELECT p.title, m.marks FROM exam.marks m JOIN exam.papers p USING (paper_id) ORDER BY p.title;
-- result:
--  title | marks
-- -------+-------
--  DBMS  |    88
--  OS    |    79
RESET ROLE;

-- Q4. Ravi sees one row, and cannot change it
SET ROLE pgnotes_role_p_ravi;
SELECT count(*) AS ravi_rows FROM exam.marks;
-- result: 1
DO $$
BEGIN
    UPDATE exam.marks SET marks = 100;
EXCEPTION WHEN insufficient_privilege THEN
    RAISE NOTICE 'Ravi: %', SQLERRM;
END $$;
RESET ROLE;
-- NOTICE:  Ravi: permission denied for table marks

-- Q5. Meera (teacher) enters a new mark, but cannot delete or go above 100
SET ROLE pgnotes_role_p_meera;
INSERT INTO exam.marks VALUES (2, 'pgnotes_role_p_ravi', 83);
DO $$
BEGIN
    DELETE FROM exam.marks WHERE paper_id = 1;
EXCEPTION WHEN insufficient_privilege THEN
    RAISE NOTICE 'Meera delete: %', SQLERRM;
END $$;
DO $$
BEGIN
    UPDATE exam.marks SET marks = 105 WHERE student_role = 'pgnotes_role_p_asha' AND paper_id = 2;
EXCEPTION WHEN insufficient_privilege THEN
    RAISE NOTICE 'Meera 105: %', SQLERRM;
END $$;
RESET ROLE;
-- NOTICE:  Meera delete: permission denied for table marks
-- NOTICE:  Meera 105: new row violates row-level security policy for table "marks"

-- Q6. Neha (admin) can create a new table in the schema; students cannot
SET ROLE pgnotes_role_p_neha;
CREATE TABLE exam.rechecks (paper_id INT, student_role TEXT);
RESET ROLE;
SET ROLE pgnotes_role_p_asha;
DO $$
BEGIN
    CREATE TABLE exam.cheat_sheet (x TEXT);
EXCEPTION WHEN insufficient_privilege THEN
    RAISE NOTICE 'Asha create: %', SQLERRM;
END $$;
RESET ROLE;
-- NOTICE:  Asha create: permission denied for schema exam

-- Q7. Ravi moves out of the student group: access gone
REVOKE pgnotes_role_g_student FROM pgnotes_role_p_ravi;
SELECT has_table_privilege('pgnotes_role_p_ravi', 'exam.marks', 'SELECT') AS ravi_can_read;
-- result: f

-- Q8. Final marks list (as the owner, RLS does not filter)
SELECT replace(student_role, 'pgnotes_role_p_', '') AS student, paper_id, marks
FROM exam.marks ORDER BY student, paper_id;
-- result:
--  student | paper_id | marks
-- ---------+----------+-------
--  asha    |        1 |    88
--  asha    |        2 |    79
--  ravi    |        1 |    71
--  ravi    |        2 |    83

-- clean up: schema first (Neha owns exam.rechecks, CASCADE drops it), then every role
DROP SCHEMA exam CASCADE;
DROP OWNED BY pgnotes_role_p_neha, pgnotes_role_p_meera, pgnotes_role_p_asha, pgnotes_role_p_ravi,
              pgnotes_role_g_admin, pgnotes_role_g_teacher, pgnotes_role_g_student;
DROP ROLE pgnotes_role_p_neha, pgnotes_role_p_meera, pgnotes_role_p_asha, pgnotes_role_p_ravi;
DROP ROLE pgnotes_role_g_admin, pgnotes_role_g_teacher, pgnotes_role_g_student;
```

### Final check: nothing left behind

Because roles are cluster-wide, always make sure your practice roles are gone:

```sql
SELECT count(*) AS practice_roles_left
FROM pg_roles
WHERE rolname LIKE 'pgnotes\_role\_%';
-- result: 0
```

(`\_` makes `_` a literal underscore in LIKE; a bare `_` would match any one character.)

See also: [SQL notes, DCL commands](../../../sql/geeksforgeeks-notes/01-sql-basics/notes.md)

---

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

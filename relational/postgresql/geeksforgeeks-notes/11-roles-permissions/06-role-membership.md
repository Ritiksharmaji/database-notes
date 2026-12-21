# Role Membership
> Part of **Roles and Permissions** (GeeksforGeeks PostgreSQL tutorial, section 11). Notes are in my own words.


A role can be made a **member** of another role. The member then **inherits** the privileges of the parent (group) role. This lets you:
- give privileges to a **group role** once (`teachers`),
- add or remove people from the group instead of granting to each person.

## Syntax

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

## Examples (setup + 1 to 4)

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

## INHERIT vs SET ROLE (my addition)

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

---
← [REVOKE](05-revoke.md) | [Section overview](README.md) · [Quick view](notes.md) | [ALTER DEFAULT PRIVILEGES (my addition)](07-alter-default-privileges.md) →

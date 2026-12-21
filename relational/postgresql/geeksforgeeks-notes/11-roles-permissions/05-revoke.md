# REVOKE
> Part of **Roles and Permissions** (GeeksforGeeks PostgreSQL tutorial, section 11). Notes are in my own words.


`REVOKE` **takes back** privileges that were granted earlier, on tables, schemas, databases, functions and so on. Use it to follow the rule of **least privilege**: each role keeps only what it really needs.

## Syntax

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

## Examples 1 to 4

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

## Gotcha: REVOKE from a user does not touch PUBLIC or group grants (my addition)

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

---
← [GRANT](04-grant.md) | [Section overview](README.md) · [Quick view](notes.md) | [Role Membership](06-role-membership.md) →

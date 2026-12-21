# Roles and Permissions

GeeksforGeeks PostgreSQL tutorial — section 11. Notes are in my own words.

PostgreSQL controls "who can do what" with **roles** and **privileges**:
- A **role** is an identity. It can be a **user** (can log in) or a **group** (holds privileges for others), or both.
- A **privilege** is one permission on one object (for example SELECT on a table).
- **GRANT** gives privileges or role memberships; **REVOKE** takes them back.

## Important: roles are cluster-wide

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

## How the examples in this file are written

- Every role a block creates starts with **`pgnotes_role_`**, and the **same block drops it** at the end (`DROP OWNED BY` first, then `DROP ROLE`). So every block can be run again and again.
- Passwords are the placeholder **`'change_me'`**. Never put real passwords in notes or scripts.
- I run the blocks as a **superuser**. To see what a normal role would see, I use **`SET ROLE`**, which switches the current permissions to another role until `RESET ROLE`.
- Expected errors are caught inside `DO ... EXCEPTION` and printed with `RAISE NOTICE`.

---

## Topics

- [x] CREATE ROLE → [`01-create-role.md`](01-create-role.md)
- [x] ALTER ROLE → [`02-alter-role.md`](02-alter-role.md)
- [x] DROP ROLE → [`03-drop-role.md`](03-drop-role.md)
- [x] GRANT → [`04-grant.md`](04-grant.md)
- [x] REVOKE → [`05-revoke.md`](05-revoke.md)
- [x] Role Membership → [`06-role-membership.md`](06-role-membership.md)
- [x] ALTER DEFAULT PRIVILEGES (my addition) → [`07-alter-default-privileges.md`](07-alter-default-privileges.md)
- [x] Row-Level Security (my addition) → [`08-row-level-security.md`](08-row-level-security.md)
- [x] Mini project: Exam Portal Access Control → [`09-mini-project-exam-portal-access-control.md`](09-mini-project-exam-portal-access-control.md)

**Quick view / revision:** [`notes.md`](notes.md) — the whole section on one page, with practice questions.

# DROP TABLE
> Part of **Table Management** (GeeksforGeeks PostgreSQL tutorial, section 3). Notes are in my own words.

`DROP TABLE` **permanently removes** a table:
- the **structure** and all **rows**, plus its **indexes, constraints, triggers** and other objects that belong to it;
- the table's **disk space is released**;
- one command can drop **one or many tables**.

## Syntax
```sql
-- no-run
DROP TABLE [IF EXISTS] table_name [, ...] [CASCADE | RESTRICT];
```
| Part | Meaning |
|---|---|
| `table_name` | table(s) to delete |
| `IF EXISTS` (optional) | no error if the table is missing – just a NOTICE |
| `CASCADE` (optional) | also drop objects that **depend** on the table (foreign keys pointing to it, views using it) |
| `RESTRICT` (optional, **default**) | refuse to drop if anything depends on the table |

## Setup for the examples
```sql
DROP TABLE IF EXISTS departments, staff, staff_backup, old_logs CASCADE;
CREATE TABLE departments (dept_id int PRIMARY KEY, dept_name text);
CREATE TABLE staff (
  staff_id int PRIMARY KEY,
  name     text,
  dept_id  int REFERENCES departments(dept_id)     -- staff depends on departments
);
CREATE TABLE staff_backup (LIKE staff);
CREATE TABLE old_logs (msg text);
INSERT INTO departments VALUES (10, 'IT'), (20, 'HR');
INSERT INTO staff VALUES (1, 'Asha', 10), (2, 'Ravi', 20);
CREATE VIEW it_people AS                            -- this view also depends on departments
  SELECT s.name FROM staff s JOIN departments d USING (dept_id) WHERE d.dept_name = 'IT';

-- 1. drop one table
DROP TABLE old_logs;

-- 2. drop only if it exists (no error the second time)
DROP TABLE IF EXISTS old_logs;
-- NOTICE:  table "old_logs" does not exist, skipping

-- 3. drop with CASCADE: removes the FK constraint on staff and the view
DROP TABLE departments CASCADE;
-- NOTICE:  drop cascades to 2 other objects
-- DETAIL:  drop cascades to constraint staff_dept_id_fkey on table staff
-- drop cascades to view it_people

SELECT count(*) AS views_left FROM pg_views WHERE viewname = 'it_people';
-- result: 0
-- staff itself is NOT dropped: only its foreign-key constraint is removed.

-- 4. drop several tables at once
DROP TABLE IF EXISTS staff_backup, staff;
SELECT count(*) AS tables_left FROM pg_tables
WHERE schemaname = 'public' AND tablename IN ('departments', 'staff', 'staff_backup', 'old_logs');
-- result: 0
```

What happens without CASCADE (real messages):
```sql
-- no-run
DROP TABLE old_logs;            -- already dropped
-- ERROR:  table "old_logs" does not exist

DROP TABLE departments;         -- same as DROP TABLE departments RESTRICT;
-- ERROR:  cannot drop table departments because other objects depend on it
-- DETAIL:  constraint staff_dept_id_fkey on table staff depends on table departments
-- view it_people depends on table departments
-- HINT:  Use DROP ... CASCADE to drop the dependent objects too.
```

## Troubleshooting
| Problem | Fix |
|---|---|
| Table does not exist | add `IF EXISTS` |
| Other objects depend on it | `CASCADE` to drop them too, or keep the default `RESTRICT` and remove/fix them yourself first |
| Permission denied (`must be owner of table x`) | only the owner, a member of the owning role, or a superuser can drop it |
| Data loss | there is **no undo** outside a transaction – take a backup (`pg_dump -t table`) first |

(my addition) In Postgres, `DROP TABLE` **is transactional**: inside `BEGIN ... ROLLBACK` the table comes back.

## One line to remember
**`DROP TABLE [IF EXISTS] t1, t2 [CASCADE]` – RESTRICT is the default; CASCADE removes dependent views and FK constraints, not the other tables.**

---
← [ALTER TABLE](02-alter-table.md) | [Section overview](README.md) · [Quick view](notes.md) | [TRUNCATE TABLE](04-truncate-table.md) →

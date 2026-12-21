# Dropping a View
> Part of **SQL Views** (GeeksforGeeks SQL tutorial, section 10). Notes are in my own words.

`DROP VIEW` deletes **only the view's definition**. The base tables and their data are **not touched**.

When to drop a view:
- It is **no longer needed** (less clutter, less to maintain).
- It shows data that **should not be visible** any more (security).
- You want to **keep only the views that are used**, so the schema is easy to manage.

## Syntax
```sql
-- no-run
DROP VIEW view_name;
DROP VIEW IF EXISTS view_name;              -- no error if it does not exist (my addition)
DROP VIEW view_name CASCADE;                -- also drops views built on it (my addition)
```

| Part | Meaning |
|---|---|
| `DROP VIEW` | removes an existing view |
| `view_name` | the view to delete |

## Example: create three views, then drop two
```sql
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (
    staff_id   INT PRIMARY KEY,
    name       TEXT,
    position   TEXT,
    department TEXT,
    salary     INT
);
INSERT INTO staff VALUES
 (1, 'Asha',  'Backend Developer',  'IT',    72000),
 (2, 'Ravi',  'HR Executive',       'HR',    38000),
 (3, 'Neha',  'Frontend Developer', 'IT',    55000),
 (4, 'Karan', 'Sales Manager',      'Sales', 61000);

-- view 1: high earners
CREATE VIEW high_paid_staff AS
SELECT * FROM staff WHERE salary > 60000;

-- view 2: developers only
CREATE VIEW developers AS
SELECT name, position, department FROM staff WHERE position LIKE '%Developer%';

-- view 3: IT department
CREATE VIEW it_staff AS
SELECT * FROM staff WHERE department = 'IT';

-- list the views in the current schema
SELECT table_name FROM information_schema.views
WHERE table_schema = 'public' AND table_name IN ('high_paid_staff', 'developers', 'it_staff')
ORDER BY table_name;
-- result:
--    table_name
-- -----------------
--  developers
--  high_paid_staff
--  it_staff

DROP VIEW high_paid_staff;
DROP VIEW it_staff;

-- check again: only one is left
SELECT table_name FROM information_schema.views
WHERE table_schema = 'public' AND table_name IN ('high_paid_staff', 'developers', 'it_staff');
-- result:
--  table_name
-- ------------
--  developers

SELECT count(*) FROM staff;   -- result: 4   (table data is safe)
```

(my addition) In psql you can also list views with `\dv`.

## Dependent views and CASCADE (my addition)
If another view is built on top of a view, PostgreSQL will not let you drop the lower one without `CASCADE`.

```sql
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (staff_id INT PRIMARY KEY, name TEXT, department TEXT, salary INT);
INSERT INTO staff VALUES (1, 'Asha', 'IT', 72000), (2, 'Neha', 'IT', 55000);

CREATE VIEW it_staff AS SELECT * FROM staff WHERE department = 'IT';
CREATE VIEW it_high_paid AS SELECT * FROM it_staff WHERE salary > 60000;  -- built on it_staff

-- DROP VIEW it_staff;  would fail:
-- ERROR:  cannot drop view it_staff because other objects depend on it
DROP VIEW it_staff CASCADE;    -- drops it_staff AND it_high_paid

SELECT count(*) FROM information_schema.views
WHERE table_name IN ('it_staff', 'it_high_paid');
-- result: 0
```

**In short:** `DROP VIEW` removes the saved query only; data stays. Use `IF EXISTS` and `CASCADE` when needed.

---
← [Renaming a View](03-renaming-a-view.md) | [Section overview](README.md) · [Quick view](notes.md) | [Materialized Views (my addition)](05-materialized-views.md) →

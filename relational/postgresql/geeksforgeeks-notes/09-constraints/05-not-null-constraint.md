# NOT NULL Constraint
> Part of **Constraints** (GeeksforGeeks PostgreSQL tutorial, section 9). Notes are in my own words.


A **NOT NULL** constraint means the column must **always have a value**. An `INSERT` that leaves it out (with no default) or sets it to `NULL` fails, and so does an `UPDATE ... SET col = NULL`.

Why:
- Makes a field **mandatory** (name, email, date of birth).
- Keeps data complete and consistent, so queries don't need `IS NULL` checks everywhere.

Remember: `NULL` means "unknown / missing". It is **not** zero and **not** an empty string `''`. An empty string passes NOT NULL.

## Syntax

```sql
-- no-run
-- syntax template
CREATE TABLE table_name (
    column_name data_type NOT NULL
);

ALTER TABLE table_name ALTER COLUMN column_name SET NOT NULL;   -- add
ALTER TABLE table_name ALTER COLUMN column_name DROP NOT NULL;  -- remove
```

## Examples 1 to 4

```sql
DROP TABLE IF EXISTS staff CASCADE;

-- Example 1: staff_name is mandatory
CREATE TABLE staff (
    staff_id   INT PRIMARY KEY,
    staff_name VARCHAR(50) NOT NULL,
    department VARCHAR(50),
    salary     NUMERIC
);
INSERT INTO staff VALUES
    (101, 'Asha',  'Admissions', 42000),
    (102, 'Karan', 'Accounts',   51000);

-- Example 2: NULL name is rejected
DO $$
BEGIN
    INSERT INTO staff VALUES (103, NULL, 'Library', 38000);
EXCEPTION WHEN not_null_violation THEN
    RAISE NOTICE '%', SQLERRM;
END $$;
-- NOTICE:  null value in column "staff_name" of relation "staff" violates not-null constraint

-- Example 3: remove the rule
ALTER TABLE staff ALTER COLUMN staff_name DROP NOT NULL;

-- Example 4: the same insert now works
INSERT INTO staff VALUES (103, NULL, 'Library', 38000);

SELECT staff_id, coalesce(staff_name, '(missing)') AS staff_name, department
FROM staff ORDER BY staff_id;
-- result:
--  staff_id | staff_name | department
-- ----------+------------+------------
--       101 | Asha       | Admissions
--       102 | Karan      | Accounts
--       103 | (missing)  | Library
```

## SET NOT NULL on a column that already has NULLs (my addition)

`SET NOT NULL` scans the table. If any NULL is there, it fails. Fill the gaps first.

```sql
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (staff_id INT PRIMARY KEY, staff_name TEXT);
INSERT INTO staff VALUES (1, 'Asha'), (2, NULL);

DO $$
BEGIN
    ALTER TABLE staff ALTER COLUMN staff_name SET NOT NULL;
EXCEPTION WHEN not_null_violation THEN
    RAISE NOTICE '%', SQLERRM;
END $$;
-- NOTICE:  column "staff_name" of relation "staff" contains null values

UPDATE staff SET staff_name = 'Unknown' WHERE staff_name IS NULL;
ALTER TABLE staff ALTER COLUMN staff_name SET NOT NULL;     -- works now

SELECT attname, attnotnull
FROM pg_attribute
WHERE attrelid = 'staff'::regclass AND attname = 'staff_name';
-- result:
--   attname   | attnotnull
-- ------------+------------
--  staff_name | t
```

(my addition) In PostgreSQL 17, NOT NULL is stored as a flag on the column (`pg_attribute.attnotnull`), not as a row in `pg_constraint`. So it does not show up in the `pg_constraint` query at the end of this file.

**In short:** NOT NULL makes a column mandatory; `SET NOT NULL` / `DROP NOT NULL` turn it on and off.

---

---
← [UNIQUE Constraint](04-unique-constraint.md) | [Section overview](README.md) · [Quick view](notes.md) | [EXCLUDE Constraints (my addition)](06-exclude-constraints.md) →

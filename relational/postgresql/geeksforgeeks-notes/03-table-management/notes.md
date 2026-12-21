# Table Management — quick view
> Source topics: GeeksforGeeks PostgreSQL tutorial, section 3. Notes are in my own words.

A one-page summary of this section for revision. The full notes, with runnable PostgreSQL examples, are in the topic files listed in [README.md](README.md).

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [CREATE TABLE](01-create-table.md) | Define columns, types and constraints; `CREATE TABLE AS` copies data but not constraints. |
| 02 | [ALTER TABLE](02-alter-table.md) | Add, drop, rename or retype columns and add/drop constraints — the data stays. |
| 03 | [DROP TABLE](03-drop-table.md) | Removes the table, its rows, indexes and triggers; `RESTRICT` by default, `CASCADE` removes dependents. |
| 04 | [TRUNCATE TABLE](04-truncate-table.md) | Empties tables fast and keeps their structure; can be rolled back. |
| 05 | [Mini project: course registration](05-mini-project-course-registration-tables.md) | Build, change, archive, empty and drop a small course-registration schema. |

## Syntax cheat sheet (PostgreSQL)

```sql
-- no-run  (templates)
CREATE TABLE IF NOT EXISTS staff (
  staff_id  int GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  name      text NOT NULL,
  email     text UNIQUE,
  salary    numeric(10,2) CHECK (salary >= 0),
  dept_id   int REFERENCES departments(dept_id),
  joined_on date DEFAULT CURRENT_DATE
);
CREATE TEMP TABLE scratch (k text, v int);              -- gone at session end
CREATE TABLE staff_copy  AS SELECT * FROM staff;        -- columns + rows, no constraints
CREATE TABLE staff_empty AS SELECT * FROM staff WITH NO DATA;
CREATE TABLE staff_shape (LIKE staff INCLUDING ALL);    -- shape + constraints, no rows

ALTER TABLE staff ADD COLUMN phone text;
ALTER TABLE staff RENAME COLUMN name TO full_name;
ALTER TABLE staff ALTER COLUMN price TYPE numeric(8,2) USING price::numeric;
ALTER TABLE staff ALTER COLUMN phone SET DEFAULT 'n/a';  -- DROP DEFAULT to remove
ALTER TABLE staff ALTER COLUMN phone SET NOT NULL;       -- DROP NOT NULL to remove
ALTER TABLE staff ADD CONSTRAINT chk_min CHECK (salary >= 30000);
ALTER TABLE staff DROP CONSTRAINT chk_min;
ALTER TABLE staff DROP COLUMN phone;
ALTER TABLE staff RENAME TO staff_members;
ALTER TABLE t ADD COLUMN a int, ALTER COLUMN b SET NOT NULL;  -- several actions at once

DROP TABLE IF EXISTS t1, t2;                            -- RESTRICT is the default
DROP TABLE departments CASCADE;                         -- also drops dependent views + FK constraints

TRUNCATE projects;                                      -- counters continue
TRUNCATE projects RESTART IDENTITY;                     -- counters back to 1
TRUNCATE child, parent;                                 -- FK pair in one statement
TRUNCATE parent CASCADE;                                -- also empties referencing tables
```

## Ways to copy a table

| Way | Columns | Rows | PK / CHECK / defaults / indexes |
|---|---|---|---|
| `CREATE TABLE t2 AS SELECT * FROM t` | yes | yes | no |
| `... AS SELECT * FROM t WITH NO DATA` | yes | no | no |
| `CREATE TABLE t2 (LIKE t INCLUDING ALL)` | yes | no | yes |
| `SELECT * INTO t2 FROM t` | yes | yes | no (older form) |

## DELETE vs TRUNCATE vs DROP

| | `DELETE FROM t` | `TRUNCATE t` | `DROP TABLE t` |
|---|---|---|---|
| Removes | chosen or all rows | all rows | rows **and** the table |
| `WHERE` | yes | no | no |
| Speed on big tables | slow, leaves dead rows | very fast | very fast |
| Row `DELETE` triggers | yes | no | no |
| Resets identity | no | with `RESTART IDENTITY` | n/a |
| Rollback in Postgres | yes | yes | yes |
| Lock | row locks | ACCESS EXCLUSIVE | ACCESS EXCLUSIVE |

## Constraint quick view

| Constraint | Rule | Auto name |
|---|---|---|
| `PRIMARY KEY` | unique + not null; builds a btree index | `<table>_pkey` |
| `UNIQUE` | no duplicates (NULLs don't clash) | `<table>_<col>_key` |
| `CHECK (cond)` | every row must be true (or NULL) | `<table>_<col>_check` |
| `NOT NULL` | value required | — |
| `DEFAULT v` | used when INSERT skips the column | — |
| `REFERENCES t(col)` | value must exist in the other table | `<table>_<col>_fkey` |

## Traps to remember

- **`CREATE TABLE AS` drops the constraints** — use `LIKE ... INCLUDING ALL` when you need them.
- **`CREATE TABLE IF NOT EXISTS`** only checks the name, not whether the columns match.
- **Changing a type with existing data** may need `USING` ("cannot be cast automatically").
- **Adding a CHECK checks old rows too**; add `NOT VALID` to skip them.
- **`DROP ... CASCADE` drops the FK constraint and views**, not the other tables.
- **Truncating the child first, then the parent still fails** — the FK is checked, not the data. List both in one TRUNCATE or use `CASCADE`.
- **TRUNCATE keeps identity counters** unless you say `RESTART IDENTITY`.
- **No undo once committed** — back up with `pg_dump -t table` first.

### One line to remember
**CREATE defines, ALTER reshapes, TRUNCATE empties (fast, keeps shape), DROP deletes everything – add IF EXISTS / CASCADE / RESTART IDENTITY when you need them.**

## Practice questions
1. You ran `CREATE TABLE marks_copy AS SELECT * FROM marks;`. Does `marks_copy` have the primary key of `marks`?
<details><summary>Answer</summary>

No. `CREATE TABLE ... AS` copies only column names, types and rows. Constraints, defaults and indexes are not copied. Use `CREATE TABLE marks_copy (LIKE marks INCLUDING ALL);` followed by `INSERT INTO marks_copy SELECT * FROM marks;` if you need them.
</details>

2. Change column `price` from `text` to `numeric(8,2)` when it already holds values like `'20'`.
<details><summary>Answer</summary>

`ALTER TABLE products ALTER COLUMN price TYPE numeric(8,2) USING price::numeric;` – without `USING`, Postgres refuses with "cannot be cast automatically".
</details>

3. `TRUNCATE orders;` fails with "cannot truncate a table referenced in a foreign key constraint". Give two fixes.
<details><summary>Answer</summary>

(a) `TRUNCATE orders CASCADE;` (also empties the referencing tables), or (b) list the child table too: `TRUNCATE order_items, orders;`. Truncating the child first and then the parent separately does **not** work, because the FK still exists; the referencing table must be in the same TRUNCATE.
</details>

4. What does `DROP TABLE departments CASCADE;` remove when `staff.dept_id` references it and a view joins both tables?
<details><summary>Answer</summary>

It drops `departments`, the view, and the foreign-key **constraint** on `staff`. The `staff` table and its rows stay.
</details>

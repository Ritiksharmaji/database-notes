# UNION Operator
> Part of **Set Operators** (GeeksforGeeks PostgreSQL tutorial, section 5). Notes are in my own words.

**UNION** puts the rows of two or more SELECTs into **one result** and **removes duplicate rows**.

Rules:
- Each SELECT must return the **same number of columns**.
- Matching columns must have **compatible types**.

## Syntax
```sql
-- no-run
SELECT column_1, column_2, ... FROM table_1
UNION
SELECT column_1, column_2, ... FROM table_2;
```
- `table_1`, `table_2` - the tables whose results are combined.
- `column_1, column_2, ...` - the columns, same count and compatible types on both sides.
- `UNION` - combines both results and drops duplicates.

## Examples
Two class sections. Neha (103) is in **both**.

```sql
DROP TABLE IF EXISTS section_a CASCADE;
DROP TABLE IF EXISTS section_b CASCADE;
CREATE TABLE section_a (student_id int PRIMARY KEY, student_name text, course text);
CREATE TABLE section_b (student_id int PRIMARY KEY, student_name text, course text);
INSERT INTO section_a VALUES (101, 'Asha', 'CS'), (102, 'Ravi', 'Maths'), (103, 'Neha', 'Physics');
INSERT INTO section_b VALUES (103, 'Neha', 'Physics'), (104, 'Karan', 'Chemistry'), (105, 'Diya', 'Biology');

-- Example 1: combine both sections; Neha appears only once
SELECT student_id, student_name, course FROM section_a
UNION
SELECT student_id, student_name, course FROM section_b
ORDER BY student_id;
--  student_id | student_name |  course
-- ------------+--------------+-----------
--         101 | Asha         | CS
--         102 | Ravi         | Maths
--         103 | Neha         | Physics
--         104 | Karan        | Chemistry
--         105 | Diya         | Biology

-- Example 2: UNION + ORDER BY on a name; ORDER BY comes after the LAST select
SELECT student_id, student_name, course FROM section_a
UNION
SELECT student_id, student_name, course FROM section_b
ORDER BY student_name;
--  student_id | student_name |  course
-- ------------+--------------+-----------
--         101 | Asha         | CS
--         105 | Diya         | Biology
--         104 | Karan        | Chemistry
--         103 | Neha         | Physics
--         102 | Ravi         | Maths

-- Example 3: filter each side with its own WHERE before combining (skip Physics)
SELECT student_name, course FROM section_a WHERE course <> 'Physics'
UNION
SELECT student_name, course FROM section_b WHERE course <> 'Physics'
ORDER BY student_name;
--  student_name |  course
-- --------------+-----------
--  Asha         | CS
--  Diya         | Biology
--  Karan        | Chemistry
--  Ravi         | Maths
```

Why ORDER BY above? To remove duplicates, Postgres often uses a **hash**, so the rows of a plain UNION can come out in **any order**. Add ORDER BY whenever order matters.

## Troubleshooting UNION
| Problem | Cause | Fix |
|---|---|---|
| `each UNION query must have the same number of columns` | the SELECTs return a different number of columns | make the lists the same length (add `NULL` or a constant as filler) |
| `UNION types integer and text cannot be matched` | matching columns have incompatible types | cast one side, e.g. `id::text` |
| Rows you expected are "missing" | UNION removed duplicates | use `UNION ALL` |
| `syntax error at or near "UNION"` | ORDER BY / LIMIT written inside the first SELECT | move it to the end, or wrap that SELECT in parentheses |

The real error messages (from psql):
```sql
-- no-run
SELECT 1, 'a' UNION SELECT 2;
-- ERROR:  each UNION query must have the same number of columns

SELECT 1 UNION SELECT 'x'::text;
-- ERROR:  UNION types integer and text cannot be matched

SELECT 1 ORDER BY 1 UNION SELECT 2;
-- ERROR:  syntax error at or near "UNION"
```

Fixing them:
```sql
-- filler NULL for the missing column, and a cast to make the types match
SELECT 1 AS id, 'a' AS label
UNION
SELECT 2, NULL
UNION
SELECT '3'::int, 'c'
ORDER BY id;
--  id | label
-- ----+--------
--   1 | a
--   2 | (null)
--   3 | c

-- per-branch ORDER BY / LIMIT: wrap each SELECT in parentheses
(SELECT 'small' AS kind, g AS n FROM generate_series(1, 5) AS g ORDER BY g LIMIT 2)
UNION ALL
(SELECT 'big', g FROM generate_series(1, 5) AS g ORDER BY g DESC LIMIT 2);
--  kind  | n
-- -------+---
--  small | 1
--  small | 2
--  big   | 5
--  big   | 4
```
`generate_series(1, 5)` is a Postgres function that makes the rows 1, 2, 3, 4, 5. It is handy for quick tests.

## Column names come from the first SELECT (my addition)
```sql
DROP TABLE IF EXISTS teachers CASCADE;
DROP TABLE IF EXISTS students CASCADE;
CREATE TABLE teachers (t_name text);
CREATE TABLE students (s_name text);
INSERT INTO teachers VALUES ('Meera'), ('Om');
INSERT INTO students VALUES ('Asha'), ('Om');

SELECT t_name AS person, 'teacher' AS role FROM teachers
UNION
SELECT s_name, 'student' FROM students
ORDER BY person, role;          -- must use the first SELECT's names
--  person |  role
-- --------+---------
--  Asha   | student
--  Meera  | teacher
--  Om     | student
--  Om     | teacher
```
Om is in both tables, but the two Om rows differ in `role`, so UNION keeps both. Duplicates are judged on the **whole row**.

In short: UNION stacks results and removes duplicate rows; same column count, compatible types, one ORDER BY at the end.

---
← [Rules shared by all set operators](01-rules-shared-by-all-set-operators.md) | [Section overview](README.md) · [Quick view](notes.md) | [UNION ALL](03-union-all.md) →

# Updating a View
> Part of **SQL Views** (GeeksforGeeks SQL tutorial, section 10). Notes are in my own words.

"Updating a view" can mean two different things:

| Goal | How |
|---|---|
| Change the **data** seen through the view | `UPDATE view_name SET ... WHERE ...` (works only for simple views) |
| Change the **definition** (the query) of the view | `CREATE OR REPLACE VIEW view_name AS SELECT ...` |

Changing the definition does **not** change any data in the base tables.

## Syntax
```sql
-- no-run
-- 1) change data through a simple view
UPDATE view_name
SET column1 = value1, column2 = value2, ...
WHERE condition;

-- 2) change the view's query
CREATE OR REPLACE VIEW view_name AS
SELECT column1, column2, ...
FROM table_name
WHERE condition;
```

## Example 1: UPDATE through a view, using IN
When you update a simple view, the database really updates the **base table** under it.

```sql
DROP TABLE IF EXISTS student_marks CASCADE;
CREATE TABLE student_marks (
    roll_no INT PRIMARY KEY,
    name    TEXT,
    subject TEXT,
    marks   NUMERIC(5,2)
);
INSERT INTO student_marks VALUES
 (1, 'Asha',  'Maths',   78),
 (2, 'Ravi',  'Science', 64),
 (3, 'Neha',  'Maths',   45),
 (4, 'Karan', 'Science', 88),
 (5, 'Pooja', 'Maths',   39);

CREATE VIEW marks_view AS
SELECT roll_no, name, subject, marks FROM student_marks;

UPDATE marks_view SET marks = 50 WHERE roll_no IN (3, 5);

SELECT roll_no, name, marks FROM student_marks ORDER BY roll_no;   -- the base table changed
-- result:
--  roll_no | name  | marks
-- ---------+-------+-------
--        1 | Asha  | 78.00
--        2 | Ravi  | 64.00
--        3 | Neha  | 50.00
--        4 | Karan | 88.00
--        5 | Pooja | 50.00
```

## Example 2: UPDATE through a view, using arithmetic
Cut every mark by 5% (multiply by 0.95).

```sql
DROP TABLE IF EXISTS student_marks CASCADE;
CREATE TABLE student_marks (roll_no INT PRIMARY KEY, name TEXT, subject TEXT, marks NUMERIC(5,2));
INSERT INTO student_marks VALUES
 (1, 'Asha', 'Maths', 80), (2, 'Ravi', 'Science', 60), (3, 'Neha', 'Maths', 40);
CREATE VIEW marks_view AS SELECT roll_no, name, subject, marks FROM student_marks;

UPDATE marks_view SET marks = marks * 0.95;

SELECT roll_no, name, marks FROM marks_view ORDER BY roll_no;
-- result:
--  roll_no | name | marks
-- ---------+------+-------
--        1 | Asha | 76.00
--        2 | Ravi | 57.00
--        3 | Neha | 38.00
```

## Example 3: CREATE OR REPLACE VIEW with an aggregate
Now we change the **shape** of the view: one row per subject with the total marks.

```sql
DROP TABLE IF EXISTS student_marks CASCADE;
CREATE TABLE student_marks (roll_no INT PRIMARY KEY, name TEXT, subject TEXT, marks NUMERIC(5,2));
INSERT INTO student_marks VALUES
 (1, 'Asha', 'Maths', 78), (2, 'Ravi', 'Science', 64), (3, 'Neha', 'Maths', 45),
 (4, 'Karan', 'Science', 88), (5, 'Pooja', 'Maths', 39);

CREATE VIEW subject_view AS SELECT subject FROM student_marks;   -- first version

CREATE OR REPLACE VIEW subject_view AS                            -- new version
SELECT subject, SUM(marks) AS total_marks
FROM student_marks
GROUP BY subject;

SELECT * FROM subject_view ORDER BY subject;
-- result:
--  subject | total_marks
-- ---------+-------------
--  Maths   |      162.00
--  Science |      152.00
```

## Example 4: CREATE OR REPLACE VIEW with a subquery
Each student's name, plus the total marks of **their subject** (found by a subquery that looks at the outer row).

```sql
DROP TABLE IF EXISTS student_marks CASCADE;
CREATE TABLE student_marks (roll_no INT PRIMARY KEY, name TEXT, subject TEXT, marks NUMERIC(5,2));
INSERT INTO student_marks VALUES
 (1, 'Asha', 'Maths', 78), (2, 'Ravi', 'Science', 64), (3, 'Neha', 'Maths', 45),
 (4, 'Karan', 'Science', 88), (5, 'Pooja', 'Maths', 39);

CREATE OR REPLACE VIEW name_subject_total AS
SELECT sm.name,
       (SELECT SUM(x.marks)
        FROM student_marks x
        WHERE x.subject = sm.subject) AS subject_total
FROM student_marks sm;

SELECT * FROM name_subject_total ORDER BY name;
-- result:
--  name  | subject_total
-- -------+---------------
--  Asha  |        162.00
--  Karan |        152.00
--  Neha  |        162.00
--  Pooja |        162.00
--  Ravi  |        152.00
```

## Limits of CREATE OR REPLACE in PostgreSQL (my addition)
PostgreSQL lets `CREATE OR REPLACE VIEW` only **add new columns at the end**. You cannot remove a column, rename it, or change its type. In those cases, `DROP VIEW` and `CREATE VIEW` again.

```sql
-- no-run
-- PostgreSQL error demo (old view had columns: subject, total_marks)
CREATE OR REPLACE VIEW subject_view AS
SELECT subject FROM student_marks;
-- ERROR:  cannot drop columns from view
```

Note: Example 3 above worked because the first version had only `subject`, and the new version **kept** `subject` first and **added** `total_marks` at the end.

## Which views can be updated? (my addition)
A view is **automatically updatable** in PostgreSQL only if it is "simple":

1. Exactly **one table (or updatable view)** in `FROM`.
2. No `GROUP BY`, `HAVING`, `DISTINCT`, aggregates (`SUM`, `COUNT` ...) or window functions at the top level.
3. No `LIMIT` / `OFFSET`.
4. No `UNION`, `INTERSECT`, `EXCEPT` at the top level.
5. Only plain columns can be updated; a computed column like `marks * 2` cannot be written to.

So `marks_view` (Examples 1 and 2) is updatable, but `subject_view` (Example 3) is not:

```sql
-- no-run
UPDATE subject_view SET total_marks = 0;
-- ERROR:  cannot update view "subject_view"
-- DETAIL:  Views containing GROUP BY are not automatically updatable.
```

For non-simple views you can write an `INSTEAD OF` trigger that says what to do (advanced, not covered here).

## WITH CHECK OPTION (my addition)
Problem: with a filtered view, you can insert or update a row so that it **falls out of the view**. The row "disappears" from what you can see.

`WITH CHECK OPTION` stops this. Any `INSERT`/`UPDATE` through the view must produce a row that **still matches the view's WHERE**.

```sql
DROP TABLE IF EXISTS courses CASCADE;
CREATE TABLE courses (course_id INT PRIMARY KEY, course_name TEXT, fee INT);
INSERT INTO courses VALUES (1, 'SQL Basics', 3000), (2, 'Data Science', 9000);

CREATE VIEW costly_courses AS
SELECT course_id, course_name, fee FROM courses
WHERE fee > 5000
WITH CHECK OPTION;

INSERT INTO costly_courses VALUES (3, 'Cloud', 7000);   -- OK, 7000 > 5000
SELECT * FROM costly_courses ORDER BY course_id;
-- result:
--  course_id | course_name  | fee
-- -----------+--------------+------
--          2 | Data Science | 9000
--          3 | Cloud        | 7000
```

```sql
-- no-run
-- continuing the block above: these are rejected
INSERT INTO costly_courses VALUES (4, 'Excel', 1500);
-- ERROR:  new row violates check option for view "costly_courses"
-- DETAIL:  Failing row contains (4, Excel, 1500).

UPDATE costly_courses SET fee = 2000 WHERE course_id = 2;
-- ERROR:  new row violates check option for view "costly_courses"
-- DETAIL:  Failing row contains (2, Data Science, 2000).
```

| Option | Checks |
|---|---|
| `WITH LOCAL CHECK OPTION` | only this view's own WHERE |
| `WITH CASCADED CHECK OPTION` (the default when you just write `WITH CHECK OPTION`) | this view's WHERE **and** the WHERE of every view it is built on |

**In short:** `UPDATE view` changes base-table data (simple views only). `CREATE OR REPLACE VIEW` changes the view's query. `WITH CHECK OPTION` keeps writes inside the view's filter.

---
← [What is a View (CREATE VIEW)](01-what-is-a-view.md) | [Section overview](README.md) · [Quick view](notes.md) | [Renaming a View](03-renaming-a-view.md) →

# EXCEPT Operator
> Part of **Set Operators** (GeeksforGeeks PostgreSQL tutorial, section 5). Notes are in my own words.

**EXCEPT** returns the rows of the **first** query that are **not** in the second query. It answers "what is only on the left side?".

Key points:
- Only rows **unique to the first** SELECT come back.
- **Duplicates are removed** by default (`EXCEPT ALL` keeps them).
- Good for **comparing two tables** and finding **unmatched** records.
- **Order matters**: `A EXCEPT B` is not the same as `B EXCEPT A`. (Oracle calls this operator `MINUS`.)

## Syntax
```sql
-- no-run
SELECT column_1, column_2, ... FROM table_1
EXCEPT
SELECT column_1, column_2, ... FROM table_2;
```
- `column_1, column_2, ...` - the columns; both queries must list matching columns.
- `table_1` - the first table/query; results come from here.
- `EXCEPT` - keeps the rows of the first query that the second query does not have.
- `table_2` - the second table/query; its rows are taken away.

## Examples
All students, and the students who also work as teaching assistants. Note there are **two different students named Asha**.

```sql
DROP TABLE IF EXISTS students CASCADE;
DROP TABLE IF EXISTS assistant CASCADE;
CREATE TABLE students  (student_id int PRIMARY KEY, name text, department text);
CREATE TABLE assistant (student_id int PRIMARY KEY, name text, department text);
INSERT INTO students VALUES
  (1, 'Asha',  'CS'),
  (2, 'Ravi',  'Maths'),
  (3, 'Neha',  'CS'),
  (4, 'Karan', 'Physics'),
  (5, 'Diya',  'CS'),
  (6, 'Asha',  'Maths');
INSERT INTO assistant VALUES
  (3, 'Neha',  'CS'),
  (4, 'Karan', 'Physics'),
  (7, 'Om',    'CS');

-- Example 1: EXCEPT ALL keeps duplicates - both Ashas stay
SELECT name FROM students
EXCEPT ALL
SELECT name FROM assistant
ORDER BY name;
--  name
-- ------
--  Asha
--  Asha
--  Diya
--  Ravi

-- the same with plain EXCEPT - duplicates removed, Asha once
SELECT name FROM students
EXCEPT
SELECT name FROM assistant
ORDER BY name;
--  name
-- ------
--  Asha
--  Diya
--  Ravi

-- Example 2: EXCEPT with WHERE - CS students who are not assistants
SELECT name FROM students WHERE department = 'CS'
EXCEPT
SELECT name FROM assistant;
--  name
-- ------
--  Asha
--  Diya

-- Example 3: EXCEPT with ORDER BY (descending this time)
SELECT name FROM students
EXCEPT
SELECT name FROM assistant
ORDER BY name DESC;
--  name
-- ------
--  Ravi
--  Diya
--  Asha

-- Example 4: several columns - whole student records that are not in assistant
SELECT student_id, name, department FROM students
EXCEPT
SELECT student_id, name, department FROM assistant
ORDER BY student_id;
--  student_id | name | department
-- ------------+------+------------
--           1 | Asha | CS
--           2 | Ravi | Maths
--           5 | Diya | CS
--           6 | Asha | Maths

-- order matters: assistants who are not in the students table
SELECT name FROM assistant
EXCEPT
SELECT name FROM students;
--  name
-- ------
--  Om
```
(Example 2 has no ORDER BY, so its row order is not promised; here Postgres printed Asha, then Diya.)

How EXCEPT ALL counts (Example 1):
```
students names : Asha, Ravi, Neha, Karan, Diya, Asha
assistant names:             Neha, Karan,             Om
take away one copy per match:
  Asha x2 - 0 = 2     Ravi 1 - 0 = 1     Neha 1 - 1 = 0
  Karan 1 - 1 = 0     Diya 1 - 0 = 1     (Om is not on the left: ignored)
result: Asha, Asha, Diya, Ravi
```

## EXCEPT vs NOT EXISTS (my addition)
`NOT EXISTS` is the other common way to find "rows with no match". Use EXCEPT when you compare **whole rows** and want only those columns back; use NOT EXISTS when you match on a **key** but want **other columns** too.

```sql
DROP TABLE IF EXISTS students CASCADE;
DROP TABLE IF EXISTS assistant CASCADE;
CREATE TABLE students  (student_id int PRIMARY KEY, name text, department text);
CREATE TABLE assistant (student_id int PRIMARY KEY);
INSERT INTO students VALUES (1, 'Asha', 'CS'), (2, 'Ravi', 'Maths'), (3, 'Neha', 'CS');
INSERT INTO assistant VALUES (3);

SELECT s.student_id, s.name, s.department
FROM students s
WHERE NOT EXISTS (SELECT 1 FROM assistant a WHERE a.student_id = s.student_id)
ORDER BY s.student_id;
--  student_id | name | department
-- ------------+------+------------
--           1 | Asha | CS
--           2 | Ravi | Maths
```

One line to remember: A EXCEPT B = rows of A that B does not have; swap them and you get a different answer.

---
← [INTERSECT Operator](04-intersect-operator.md) | [Section overview](README.md) · [Quick view](notes.md) | [Combining several set operators (my addition)](06-combining-several-set-operators.md) →

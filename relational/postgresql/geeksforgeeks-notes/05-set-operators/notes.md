# Set Operators
> Source topics: GeeksforGeeks PostgreSQL tutorial, section 5. Notes are in my own words.

**Set operators** join the **results of two (or more) SELECT queries** into one result, **row by row**. They do not join tables side by side like `JOIN` does; they stack or compare whole rows.

| Operator | Returns | Picture (A = first query, B = second) |
|---|---|---|
| `UNION` | rows in A **or** B (duplicates removed) | everything in both circles |
| `UNION ALL` | rows in A **plus** rows in B (duplicates kept) | everything, counted twice if in both |
| `INTERSECT` | rows in A **and** B | only the overlap |
| `EXCEPT` | rows in A but **not** in B | left circle minus the overlap |

```
      A           B              UNION       = [###(###)###]
   +-----+     +-----+           INTERSECT   =     (###)
   |  ###|#####|###  |           A EXCEPT B  = [###]
   |  ###|#####|###  |           B EXCEPT A  =           [###]
   +-----+     +-----+
       only A | both | only B
```

All runnable examples are for **PostgreSQL 17**. Every ```sql block drops and creates its own tables.

## ===== Rules shared by all set operators =====
1. Every SELECT must return the **same number of columns**.
2. Columns in the same **position** must have **compatible data types** (`int` with `bigint` or `numeric` is fine; `int` with `text` is not).
3. Columns are matched **by position, not by name**. The **output column names come from the first SELECT**.
4. `ORDER BY` (and `LIMIT`) go **once, at the very end**, and sort the **combined** result.
5. Without `ALL`, duplicates are removed (the result is a true "set"). With `ALL`, duplicates are kept.
6. For duplicate checking, two NULLs count as **equal** (unlike `=` in WHERE) (my addition).

### Syntax template
```sql
-- no-run
SELECT column_1, column_2, ... FROM table_1 [WHERE ...]
{ UNION | UNION ALL | INTERSECT | INTERSECT ALL | EXCEPT | EXCEPT ALL }
SELECT column_1, column_2, ... FROM table_2 [WHERE ...]
[ORDER BY ...]
[LIMIT ...];
```

## ===== UNION Operator =====
**UNION** puts the rows of two or more SELECTs into **one result** and **removes duplicate rows**.

Rules:
- Each SELECT must return the **same number of columns**.
- Matching columns must have **compatible types**.

### Syntax
```sql
-- no-run
SELECT column_1, column_2, ... FROM table_1
UNION
SELECT column_1, column_2, ... FROM table_2;
```
- `table_1`, `table_2` - the tables whose results are combined.
- `column_1, column_2, ...` - the columns, same count and compatible types on both sides.
- `UNION` - combines both results and drops duplicates.

### Examples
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

### Troubleshooting UNION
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

### Column names come from the first SELECT (my addition)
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

## ===== UNION ALL =====
**UNION ALL** stacks the results **without** removing duplicates. It is also **faster**, because Postgres does not need to sort or hash the rows to find duplicates (my addition).

```sql
DROP TABLE IF EXISTS section_a CASCADE;
DROP TABLE IF EXISTS section_b CASCADE;
CREATE TABLE section_a (student_id int PRIMARY KEY, student_name text);
CREATE TABLE section_b (student_id int PRIMARY KEY, student_name text);
INSERT INTO section_a VALUES (101, 'Asha'), (102, 'Ravi'), (103, 'Neha');
INSERT INTO section_b VALUES (103, 'Neha'), (104, 'Karan'), (105, 'Diya');

SELECT student_id, student_name FROM section_a
UNION ALL
SELECT student_id, student_name FROM section_b;
--  student_id | student_name
-- ------------+--------------
--         101 | Asha
--         102 | Ravi
--         103 | Neha
--         103 | Neha
--         104 | Karan
--         105 | Diya

-- counting heads across both sections: UNION ALL is the right choice
SELECT student_name, COUNT(*) AS sections
FROM (
  SELECT student_name FROM section_a
  UNION ALL
  SELECT student_name FROM section_b
) AS everyone
GROUP BY student_name
HAVING COUNT(*) > 1;
--  student_name | sections
-- --------------+----------
--  Neha         |        2
```

| | UNION | UNION ALL |
|---|---|---|
| Duplicates | removed | kept |
| Speed | slower (extra sort/hash step) | faster |
| Use when | you need a distinct list | you know there are no duplicates, or you want to count them |

One line to remember: use UNION ALL by default and UNION only when you really need duplicates removed.

## ===== INTERSECT Operator =====
**INTERSECT** returns only the rows that appear in the result of **both** SELECTs (in **every** SELECT if there are more than two).

Key points:
- **Removes duplicates** automatically (use `INTERSECT ALL` to keep them).
- Matching columns must have **compatible types** (and the same count).
- An **ORDER BY** at the end sorts the final result.

### Syntax
```sql
-- no-run
SELECT column_1, column_2, ... FROM table_1
INTERSECT
SELECT column_1, column_2, ... FROM table_2;
```
- `column_1, column_2, ...` - the columns to compare and return.
- `table_1, table_2, ...` - the tables whose **common** rows you want.

### Examples
A training institute runs some courses online, some offline, and some in both modes.

```sql
DROP TABLE IF EXISTS online_courses CASCADE;
DROP TABLE IF EXISTS offline_courses CASCADE;
CREATE TABLE online_courses  (course_id int PRIMARY KEY, course_name text);
CREATE TABLE offline_courses (course_id int PRIMARY KEY, course_name text);
INSERT INTO online_courses  VALUES (1, 'SQL Basics'), (2, 'Python'), (3, 'Data Viz'), (4, 'Java');
INSERT INTO offline_courses VALUES (2, 'Python'), (4, 'Java'), (5, 'Excel'), (1, 'SQL Basics');

-- Example 1: courses offered in both modes
SELECT * FROM online_courses
INTERSECT
SELECT * FROM offline_courses;
--  course_id | course_name
-- -----------+-------------
--          2 | Python
--          4 | Java
--          1 | SQL Basics

-- Example 2: same, sorted A to Z by name
SELECT * FROM online_courses
INTERSECT
SELECT * FROM offline_courses
ORDER BY course_name;
--  course_id | course_name
-- -----------+-------------
--          4 | Java
--          2 | Python
--          1 | SQL Basics
```
Step by step for Example 1:
1. The first SELECT reads all 4 online courses.
2. The second SELECT reads all 4 offline courses.
3. INTERSECT keeps only rows present in both: (1, SQL Basics), (2, Python), (4, Java). "Data Viz" (online only) and "Excel" (offline only) are dropped.
4. With no ORDER BY, the row order is whatever the hash step produced. Example 2 fixes the order.

### INTERSECT ALL (my addition)
With `ALL`, a row that appears **m** times on the left and **n** times on the right appears **min(m, n)** times in the result.

```sql
DROP TABLE IF EXISTS mon_visits CASCADE;
DROP TABLE IF EXISTS tue_visits CASCADE;
CREATE TABLE mon_visits (visitor text);
CREATE TABLE tue_visits (visitor text);
INSERT INTO mon_visits VALUES ('Asha'), ('Asha'), ('Asha'), ('Ravi');
INSERT INTO tue_visits VALUES ('Asha'), ('Asha'), ('Neha');

SELECT visitor FROM mon_visits INTERSECT     SELECT visitor FROM tue_visits;
--  visitor
-- ---------
--  Asha

SELECT visitor FROM mon_visits INTERSECT ALL SELECT visitor FROM tue_visits;
--  visitor
-- ---------
--  Asha
--  Asha
```
Asha: 3 times on Monday, 2 on Tuesday -> min(3, 2) = 2 rows.

### INTERSECT vs JOIN / EXISTS (my addition)
The same "in both" question can be written with `EXISTS`. The differences: INTERSECT compares **all selected columns** and treats NULLs as equal; `EXISTS`/`JOIN` compare only the columns you name, with normal `=` (NULL never matches).

```sql
DROP TABLE IF EXISTS online_courses CASCADE;
DROP TABLE IF EXISTS offline_courses CASCADE;
CREATE TABLE online_courses  (course_id int, course_name text);
CREATE TABLE offline_courses (course_id int, course_name text);
INSERT INTO online_courses  VALUES (1, 'SQL Basics'), (2, 'Python'), (NULL, 'Workshop');
INSERT INTO offline_courses VALUES (2, 'Python'), (NULL, 'Workshop');

SELECT course_id, course_name FROM online_courses
INTERSECT
SELECT course_id, course_name FROM offline_courses
ORDER BY course_name;
--  course_id | course_name
-- -----------+-------------
--          2 | Python
--     (null) | Workshop

SELECT n.course_id, n.course_name
FROM online_courses n
WHERE EXISTS (SELECT 1 FROM offline_courses f
              WHERE f.course_id = n.course_id AND f.course_name = n.course_name);
--  course_id | course_name
-- -----------+-------------
--          2 | Python
```
The NULL-id "Workshop" row matches in INTERSECT but not with `=`.

One line to remember: INTERSECT = rows found in every query; duplicates removed unless you say ALL.

## ===== EXCEPT Operator =====
**EXCEPT** returns the rows of the **first** query that are **not** in the second query. It answers "what is only on the left side?".

Key points:
- Only rows **unique to the first** SELECT come back.
- **Duplicates are removed** by default (`EXCEPT ALL` keeps them).
- Good for **comparing two tables** and finding **unmatched** records.
- **Order matters**: `A EXCEPT B` is not the same as `B EXCEPT A`. (Oracle calls this operator `MINUS`.)

### Syntax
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

### Examples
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

### EXCEPT vs NOT EXISTS (my addition)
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

## ===== Combining several set operators (my addition) =====
- **INTERSECT binds tighter** than UNION and EXCEPT (like `*` before `+`).
- UNION and EXCEPT have the **same** priority and run **left to right**.
- Use **parentheses** to make the order clear.

```sql
DROP TABLE IF EXISTS a CASCADE;
DROP TABLE IF EXISTS b CASCADE;
DROP TABLE IF EXISTS c CASCADE;
CREATE TABLE a (x int); CREATE TABLE b (x int); CREATE TABLE c (x int);
INSERT INTO a VALUES (1), (2);
INSERT INTO b VALUES (2), (3);
INSERT INTO c VALUES (3), (4);

-- read as: a UNION (b INTERSECT c)  ->  {1,2} UNION {3}
SELECT x FROM a UNION SELECT x FROM b INTERSECT SELECT x FROM c ORDER BY x;
--  x
-- ---
--  1
--  2
--  3

-- forced: (a UNION b) INTERSECT c  ->  {1,2,3} INTERSECT {3,4}
(SELECT x FROM a UNION SELECT x FROM b) INTERSECT SELECT x FROM c ORDER BY x;
--  x
-- ---
--  3

-- left to right: (a UNION b) EXCEPT c  ->  {1,2,3} minus {3,4}
SELECT x FROM a UNION SELECT x FROM b EXCEPT SELECT x FROM c ORDER BY x;
--  x
-- ---
--  1
--  2
```

### Same thing in other databases (my addition)
| Operation | PostgreSQL | MySQL 8.0.31+ | SQL Server | Oracle |
|---|---|---|---|---|
| Union | `UNION` / `UNION ALL` | same | same | same |
| Intersect | `INTERSECT [ALL]` | `INTERSECT [ALL]` | `INTERSECT` (no ALL) | `INTERSECT` (`ALL` from 21c) |
| Difference | `EXCEPT [ALL]` | `EXCEPT [ALL]` | `EXCEPT` (no ALL) | `MINUS` (`EXCEPT` from 21c) |

See also: [SQL operators (UNION, INTERSECT, EXCEPT)](../../../sql/geeksforgeeks-notes/07-sql-operators/notes.md).

## ===== Mini project: Gym branch membership =====
A gym has two branches (east and west) and a list of people who took a free trial. Some members are registered at both branches. We use only set operators to answer the manager's questions.

```
members_east          members_west          trial_users
+-------+--------+    +-------+--------+    +-------+
| name  | plan   |    | name  | plan   |    | name  |
+-------+--------+    +-------+--------+    +-------+
| Asha  | Gold   |    | Neha  | Gold   |    | Ravi  |
| Ravi  | Silver |    | Karan | Silver |    | Om    |
| Neha  | Gold   |    | Diya  | Basic  |    | Meera |
| Karan | Basic  |    | Om    | Gold   |    +-------+
+-------+--------+    +-------+--------+
```

```sql
DROP TABLE IF EXISTS members_east CASCADE;
DROP TABLE IF EXISTS members_west CASCADE;
DROP TABLE IF EXISTS trial_users CASCADE;
CREATE TABLE members_east (name text, plan text);
CREATE TABLE members_west (name text, plan text);
CREATE TABLE trial_users  (name text);
INSERT INTO members_east VALUES ('Asha', 'Gold'), ('Ravi', 'Silver'), ('Neha', 'Gold'), ('Karan', 'Basic');
INSERT INTO members_west VALUES ('Neha', 'Gold'), ('Karan', 'Silver'), ('Diya', 'Basic'), ('Om', 'Gold');
INSERT INTO trial_users  VALUES ('Ravi'), ('Om'), ('Meera');

-- Q1. Every distinct member name across both branches
SELECT name FROM members_east
UNION
SELECT name FROM members_west
ORDER BY name;
--  name
-- -------
--  Asha
--  Diya
--  Karan
--  Neha
--  Om
--  Ravi

-- Q2. People registered at both branches
SELECT name FROM members_east
INTERSECT
SELECT name FROM members_west
ORDER BY name;
--  name
-- -------
--  Karan
--  Neha

-- Q3. Same person AND same plan at both branches (compares two columns)
SELECT name, plan FROM members_east
INTERSECT
SELECT name, plan FROM members_west;
--  name | plan
-- ------+------
--  Neha | Gold

-- Q4. Members of the east branch only
SELECT name FROM members_east
EXCEPT
SELECT name FROM members_west
ORDER BY name;
--  name
-- ------
--  Asha
--  Ravi

-- Q5. Members of exactly one branch (symmetric difference)
(SELECT name FROM members_east EXCEPT SELECT name FROM members_west)
UNION
(SELECT name FROM members_west EXCEPT SELECT name FROM members_east)
ORDER BY name;
--  name
-- ------
--  Asha
--  Diya
--  Om
--  Ravi

-- Q6. Memberships per plan across both branches (UNION ALL keeps Neha's two Gold rows)
SELECT plan, COUNT(*) AS memberships
FROM (
  SELECT plan FROM members_east
  UNION ALL
  SELECT plan FROM members_west
) AS all_memberships
GROUP BY plan
ORDER BY memberships DESC, plan;
--   plan  | memberships
-- --------+-------------
--  Gold   |           4
--  Basic  |           2
--  Silver |           2

-- Q7. Trial users who never became members anywhere (parentheses matter!)
SELECT name FROM trial_users
EXCEPT
(SELECT name FROM members_east UNION SELECT name FROM members_west);
--  name
-- -------
--  Meera

-- Q8. Without parentheses it reads left to right: (trial EXCEPT east) UNION west - a different question
SELECT name FROM trial_users
EXCEPT
SELECT name FROM members_east
UNION
SELECT name FROM members_west
ORDER BY name;
--  name
-- -------
--  Diya
--  Karan
--  Meera
--  Neha
--  Om
```

What the manager learns:
- 6 different people are members; 2 of them (Karan, Neha) use both branches, but only Neha has the same plan at both.
- Gold is the most popular plan.
- Only Meera took a trial and did not join, so she is the one to call back.

### One line to remember
UNION (ALL) stacks results, INTERSECT keeps the overlap, EXCEPT keeps what only the first query has; all need the same column count and compatible types, and ORDER BY goes once at the end.

## ===== Practice questions =====
**1.** `SELECT city FROM customers UNION SELECT city FROM suppliers;` returns 8 rows. The same query with `UNION ALL` returns 11. What does that tell you?
<details><summary>Answer</summary>

There are 11 city rows in total, but only 8 distinct cities. So 3 rows were duplicates (a city repeated inside one table, or present in both tables). UNION removed them; UNION ALL kept them.
</details>

**2.** Why does this fail, and how do you fix it? `SELECT id, name FROM a ORDER BY name UNION SELECT id, name FROM b;`
<details><summary>Answer</summary>

`ORDER BY` is not allowed inside a branch of a set operation, so Postgres reports `syntax error at or near "UNION"`. Move it to the end so it sorts the combined result, or wrap the first SELECT in parentheses if you really want to sort/limit just that branch.

```sql
DROP TABLE IF EXISTS a CASCADE;
DROP TABLE IF EXISTS b CASCADE;
CREATE TABLE a (id int, name text); CREATE TABLE b (id int, name text);
INSERT INTO a VALUES (1, 'Ravi'); INSERT INTO b VALUES (2, 'Asha');

SELECT id, name FROM a UNION SELECT id, name FROM b ORDER BY name;
--  id | name
-- ----+------
--   2 | Asha
--   1 | Ravi
```
</details>

**3.** Table `x` holds values 1, 1, 1, 2 and table `y` holds 1, 3. What do `x EXCEPT y`, `x EXCEPT ALL y` and `x INTERSECT ALL y` return?
<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS x CASCADE;
DROP TABLE IF EXISTS y CASCADE;
CREATE TABLE x (v int); CREATE TABLE y (v int);
INSERT INTO x VALUES (1), (1), (1), (2);
INSERT INTO y VALUES (1), (3);

SELECT v FROM x EXCEPT SELECT v FROM y;
--  v
-- ---
--  2
SELECT v FROM x EXCEPT ALL SELECT v FROM y ORDER BY v;
--  v
-- ---
--  1
--  1
--  2
SELECT v FROM x INTERSECT ALL SELECT v FROM y;
--  v
-- ---
--  1
```
- `EXCEPT`: every 1 is removed because 1 exists in y -> just 2.
- `EXCEPT ALL`: one copy of 1 is removed for the one 1 in y -> 1, 1, 2.
- `INTERSECT ALL`: min(3, 1) = one 1.
</details>

**4.** `SELECT 1 UNION SELECT 'x';` fails with `invalid input syntax for type integer: "x"`. Why does Postgres try to make `'x'` an integer?
<details><summary>Answer</summary>

`'x'` is an untyped literal. Postgres picks one result type for each column of a UNION, and here the only known type is `integer` (from `1`), so it tries to read `'x'` as an integer and fails. Make the types agree on purpose, e.g. `SELECT 1::text UNION SELECT 'x';`.
</details>

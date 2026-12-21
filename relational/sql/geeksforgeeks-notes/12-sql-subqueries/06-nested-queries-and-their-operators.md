# Nested Queries and Their Operators
> Part of **SQL Subqueries** (GeeksforGeeks SQL tutorial, section 12). Notes are in my own words.

A **nested query** is a query inside another. For an **independent** nested query the inner part runs **first** and hands its result to the outer part. Nested queries are used to **filter**, **update** and **read** data across related tables.

Example tables: students, courses, and who is enrolled in what.

```
 student                                         course              student_course
 +------+-------+--------+-----------+-----+     +------+-------+    +------+------+
 | s_id | name  | city   | phone     | age |     | c_id | title |    | s_id | c_id |
 +------+-------+--------+-----------+-----+     +------+-------+    +------+------+
 |  S1  | Asha  | Pune   | 900000011 | 19  |     |  C1  | DSA   |    |  S1  |  C1  |
 |  S2  | Ravi  | Indore | 900000012 | 21  |     |  C2  | DBMS  |    |  S1  |  C3  |
 |  S3  | Neha  | Pune   | 900000013 | 22  |     |  C3  | OS    |    |  S2  |  C2  |
 |  S4  | Karan | Nagpur | 900000014 | 20  |     +------+-------+    |  S3  |  C3  |
 |  S5  | Pooja | Indore | 900000015 | 23  |                         |  S4  |  C1  |
 +------+-------+--------+-----------+-----+                         +------+------+
                                                                     (S5 has no course)
```

## Two kinds
| Kind | Inner query | Typical operators |
|---|---|---|
| **Independent** | runs on its own, result used directly | `IN`, `NOT IN`, `ANY`, `ALL` |
| **Correlated** | uses outer columns, runs per outer row | `EXISTS`, `NOT EXISTS`, comparisons |

## Independent example: build it in steps (IN)
Goal: ids of students enrolled in **DSA or DBMS**.

```sql
DROP TABLE IF EXISTS student_course CASCADE;
DROP TABLE IF EXISTS student CASCADE;
DROP TABLE IF EXISTS course CASCADE;
CREATE TABLE student (s_id TEXT PRIMARY KEY, name TEXT, city TEXT, phone TEXT, age INT);
CREATE TABLE course (c_id TEXT PRIMARY KEY, title TEXT);
CREATE TABLE student_course (s_id TEXT REFERENCES student, c_id TEXT REFERENCES course);
INSERT INTO student VALUES
 ('S1', 'Asha', 'Pune', '900000011', 19), ('S2', 'Ravi', 'Indore', '900000012', 21),
 ('S3', 'Neha', 'Pune', '900000013', 22), ('S4', 'Karan', 'Nagpur', '900000014', 20),
 ('S5', 'Pooja', 'Indore', '900000015', 23);
INSERT INTO course VALUES ('C1', 'DSA'), ('C2', 'DBMS'), ('C3', 'OS');
INSERT INTO student_course VALUES ('S1', 'C1'), ('S1', 'C3'), ('S2', 'C2'), ('S3', 'C3'), ('S4', 'C1');

-- step 1: which course ids are DSA or DBMS?
SELECT c_id FROM course WHERE title IN ('DSA', 'DBMS') ORDER BY c_id;
-- result: C1, C2

-- step 2: put step 1 inside -> which students take those courses?
SELECT s_id FROM student_course
WHERE c_id IN (SELECT c_id FROM course WHERE title IN ('DSA', 'DBMS'))
ORDER BY s_id;
-- result: S1, S2, S4
```

## Correlated example (EXISTS)
Goal: names of students enrolled in course **C1**.

```sql
DROP TABLE IF EXISTS student_course CASCADE;
DROP TABLE IF EXISTS student CASCADE;
DROP TABLE IF EXISTS course CASCADE;
CREATE TABLE student (s_id TEXT PRIMARY KEY, name TEXT, city TEXT, phone TEXT, age INT);
CREATE TABLE course (c_id TEXT PRIMARY KEY, title TEXT);
CREATE TABLE student_course (s_id TEXT REFERENCES student, c_id TEXT REFERENCES course);
INSERT INTO student VALUES
 ('S1', 'Asha', 'Pune', '900000011', 19), ('S2', 'Ravi', 'Indore', '900000012', 21),
 ('S3', 'Neha', 'Pune', '900000013', 22), ('S4', 'Karan', 'Nagpur', '900000014', 20),
 ('S5', 'Pooja', 'Indore', '900000015', 23);
INSERT INTO course VALUES ('C1', 'DSA'), ('C2', 'DBMS'), ('C3', 'OS');
INSERT INTO student_course VALUES ('S1', 'C1'), ('S1', 'C3'), ('S2', 'C2'), ('S3', 'C3'), ('S4', 'C1');

SELECT s.name
FROM student s
WHERE EXISTS (SELECT 1
              FROM student_course sc
              WHERE sc.s_id = s.s_id      -- link to the outer row
                AND sc.c_id = 'C1')
ORDER BY s.name;
-- for each student, the inner query checks "is there an enrolment in C1 for this student?"
-- result: Asha, Karan
```

## Operator 1: IN
`x IN (subquery)` is TRUE if `x` **equals any value** in the list. It replaces a long chain of `OR`s.

Three levels deep: **names** of students in DSA or DBMS.

```sql
DROP TABLE IF EXISTS student_course CASCADE;
DROP TABLE IF EXISTS student CASCADE;
DROP TABLE IF EXISTS course CASCADE;
CREATE TABLE student (s_id TEXT PRIMARY KEY, name TEXT, city TEXT, phone TEXT, age INT);
CREATE TABLE course (c_id TEXT PRIMARY KEY, title TEXT);
CREATE TABLE student_course (s_id TEXT REFERENCES student, c_id TEXT REFERENCES course);
INSERT INTO student VALUES
 ('S1', 'Asha', 'Pune', '900000011', 19), ('S2', 'Ravi', 'Indore', '900000012', 21),
 ('S3', 'Neha', 'Pune', '900000013', 22), ('S4', 'Karan', 'Nagpur', '900000014', 20),
 ('S5', 'Pooja', 'Indore', '900000015', 23);
INSERT INTO course VALUES ('C1', 'DSA'), ('C2', 'DBMS'), ('C3', 'OS');
INSERT INTO student_course VALUES ('S1', 'C1'), ('S1', 'C3'), ('S2', 'C2'), ('S3', 'C3'), ('S4', 'C1');

SELECT name FROM student
WHERE s_id IN (                              -- level 1: students
    SELECT s_id FROM student_course
    WHERE c_id IN (                          -- level 2: enrolments
        SELECT c_id FROM course              -- level 3: courses
        WHERE title IN ('DSA', 'DBMS')))
ORDER BY name;
-- level 3 -> C1, C2 ; level 2 -> S1, S2, S4 ; level 1 -> names
-- result: Asha, Karan, Ravi
```

## Operator 2: NOT IN
`x NOT IN (subquery)` keeps rows whose value is **not** in the list.

```sql
DROP TABLE IF EXISTS student_course CASCADE;
DROP TABLE IF EXISTS student CASCADE;
DROP TABLE IF EXISTS course CASCADE;
CREATE TABLE student (s_id TEXT PRIMARY KEY, name TEXT, city TEXT, phone TEXT, age INT);
CREATE TABLE course (c_id TEXT PRIMARY KEY, title TEXT);
CREATE TABLE student_course (s_id TEXT REFERENCES student, c_id TEXT REFERENCES course);
INSERT INTO student VALUES
 ('S1', 'Asha', 'Pune', '900000011', 19), ('S2', 'Ravi', 'Indore', '900000012', 21),
 ('S3', 'Neha', 'Pune', '900000013', 22), ('S4', 'Karan', 'Nagpur', '900000014', 20),
 ('S5', 'Pooja', 'Indore', '900000015', 23);
INSERT INTO course VALUES ('C1', 'DSA'), ('C2', 'DBMS'), ('C3', 'OS');
INSERT INTO student_course VALUES ('S1', 'C1'), ('S1', 'C3'), ('S2', 'C2'), ('S3', 'C3'), ('S4', 'C1');

-- students NOT enrolled in DSA or DBMS
SELECT s_id FROM student
WHERE s_id NOT IN (SELECT s_id FROM student_course
                   WHERE c_id IN (SELECT c_id FROM course WHERE title IN ('DSA', 'DBMS')))
ORDER BY s_id;
-- result: S3, S5
```

**The NULL trap.** If the subquery returns even **one NULL**, `NOT IN` returns **no rows at all**. Reason: `x NOT IN (a, NULL)` means `x <> a AND x <> NULL`, and `x <> NULL` is **UNKNOWN**, never TRUE.

```sql
DROP TABLE IF EXISTS student_course CASCADE;
DROP TABLE IF EXISTS student CASCADE;
CREATE TABLE student (s_id TEXT PRIMARY KEY, name TEXT);
CREATE TABLE student_course (s_id TEXT, c_id TEXT);
INSERT INTO student VALUES ('S1', 'Asha'), ('S2', 'Ravi'), ('S3', 'Neha');
INSERT INTO student_course VALUES ('S1', 'C1'), (NULL, 'C2');   -- a row with NULL s_id

-- wrong: returns nothing because of the NULL
SELECT name FROM student
WHERE s_id NOT IN (SELECT s_id FROM student_course);
-- result: (0 rows)

-- fix 1: filter NULLs out inside the subquery
SELECT name FROM student
WHERE s_id NOT IN (SELECT s_id FROM student_course WHERE s_id IS NOT NULL)
ORDER BY name;
-- result: Neha, Ravi

-- fix 2 (my addition, usually best): NOT EXISTS is NULL-safe
SELECT name FROM student s
WHERE NOT EXISTS (SELECT 1 FROM student_course sc WHERE sc.s_id = s.s_id)
ORDER BY name;
-- result: Neha, Ravi
```

## Operator 3: ANY
`x op ANY (subquery)` is TRUE if the comparison is TRUE for **at least one** value in the list. `op` can be `=`, `<>`, `<`, `>`, `<=`, `>=`. (`= ANY` is the same as `IN`.)

## Operator 4: ALL
`x op ALL (subquery)` is TRUE only if the comparison is TRUE for **every** value in the list.

```sql
DROP TABLE IF EXISTS student CASCADE;
CREATE TABLE student (s_id TEXT PRIMARY KEY, name TEXT, city TEXT, age INT);
INSERT INTO student VALUES
 ('S1', 'Asha', 'Pune', 19), ('S2', 'Ravi', 'Indore', 21), ('S3', 'Neha', 'Pune', 22),
 ('S4', 'Karan', 'Nagpur', 20), ('S5', 'Pooja', 'Indore', 23);

-- ages of Pune students: 19, 22

-- ANY: older than AT LEAST ONE Pune student (i.e. older than 19, the minimum)
SELECT name, age FROM student
WHERE age > ANY (SELECT age FROM student WHERE city = 'Pune')
ORDER BY age;
-- result:
--  name  | age
-- -------+-----
--  Karan |  20
--  Ravi  |  21
--  Neha  |  22
--  Pooja |  23

-- ALL: older than EVERY Pune student (i.e. older than 22, the maximum)
SELECT name, age FROM student
WHERE age > ALL (SELECT age FROM student WHERE city = 'Pune')
ORDER BY age;
-- result:
--  name  | age
-- -------+-----
--  Pooja |  23
```

Quick table (my addition):
| Written as | Means the same as |
|---|---|
| `x > ANY (list)` | `x > MIN(list)` |
| `x > ALL (list)` | `x > MAX(list)` |
| `x < ANY (list)` | `x < MAX(list)` |
| `x < ALL (list)` | `x < MIN(list)` |
| `x = ANY (list)` | `x IN (list)` |
| `x <> ALL (list)` | `x NOT IN (list)` |

Edge case (my addition): if the list is **empty**, `ALL` is **TRUE** and `ANY` is **FALSE**.

---
← [Correlated Subqueries in Detail](05-correlated-subqueries-in-detail.md) | [Section overview](README.md) · [Quick view](notes.md) | [Subquery or JOIN? (my addition)](07-subquery-or-join.md) →

# PostgreSQL Joins (overview)
> Part of **Joins and Schemas** (GeeksforGeeks PostgreSQL tutorial, section 10). Notes are in my own words.


A **JOIN** puts rows from two (or more) tables side by side, using a **related column** (usually a primary key in one table and a foreign key in the other).

Why joins matter:
- Data is split into many tables (normalisation). Joins bring it back together for reading.
- You match rows on a common column instead of copying data around.
- You can build one meaningful result (a report) from several tables.

## Types of join in PostgreSQL

| Join | Returns | Unmatched rows |
|---|---|---|
| **INNER JOIN** (`JOIN`) | Only rows that match in **both** tables | Dropped from both sides |
| **LEFT JOIN** (`LEFT OUTER JOIN`) | **All** left rows + matching right rows | Right columns become NULL |
| **RIGHT JOIN** (`RIGHT OUTER JOIN`) | **All** right rows + matching left rows | Left columns become NULL |
| **FULL JOIN** (`FULL OUTER JOIN`) | **All** rows from **both** tables | NULL on whichever side is missing |
| **NATURAL JOIN** | Joins automatically on **all columns with the same name** | Like INNER (unless `NATURAL LEFT ...`) |
| **CROSS JOIN** (my addition) | Every left row with every right row | (no condition at all) |
| **SELF JOIN** | A table joined with itself (covered later) | Depends on the join type used |

```
  A = students       B = enrollments

  INNER         LEFT          RIGHT         FULL
  ( A (##) B )  (##A##) B )   ( A (##B##)   (##A##B##)
     only the   all of A +    all of B +    everything
     overlap    the overlap   the overlap
```

Keywords that mean the same thing:
- `JOIN` = `INNER JOIN`
- `LEFT JOIN` = `LEFT OUTER JOIN`
- `RIGHT JOIN` = `RIGHT OUTER JOIN`
- `FULL JOIN` = `FULL OUTER JOIN`

## Sample data used in this overview

```
 students                          enrollments
 +----+-------+-----+              +-----------+------------+-----------+
 | id | name  | age |              | enroll_id | student_id | course_id |
 +----+-------+-----+              +-----------+------------+-----------+
 |  1 | Asha  |  20 |              |    11     |     1      |   DBMS    |
 |  2 | Ravi  |  21 |              |    12     |     1      |   OS      |
 |  3 | Neha  |  19 |  (no course) |    13     |     2      |   DBMS    |
 |  4 | Karan |  22 |  (no course) |    14     |     9      |   CN      |  (student 9 does not exist)
 +----+-------+-----+              +-----------+------------+-----------+
```

(Enrollment 14 points to a student who does not exist. In real life a foreign key would stop that; I left the FK out on purpose so RIGHT and FULL joins have something to show.)

## 1. INNER JOIN

Returns only matching pairs. Use it to:
- get only records that are related,
- combine related data into one row,
- leave out rows with no partner,
- follow the relationship between tables.

```sql
-- no-run
-- syntax template
SELECT t1.col_a, t1.col_b, t2.col_c
FROM table_1 t1
INNER JOIN table_2 t2
    ON t1.common_column = t2.common_column;
```

```sql
DROP TABLE IF EXISTS enrollments CASCADE;
DROP TABLE IF EXISTS students CASCADE;
CREATE TABLE students (student_id INT PRIMARY KEY, student_name TEXT, age INT);
CREATE TABLE enrollments (enroll_id INT PRIMARY KEY, student_id INT, course_id TEXT);
INSERT INTO students VALUES (1,'Asha',20), (2,'Ravi',21), (3,'Neha',19), (4,'Karan',22);
INSERT INTO enrollments VALUES (11,1,'DBMS'), (12,1,'OS'), (13,2,'DBMS'), (14,9,'CN');

SELECT e.course_id, s.student_name, s.age
FROM students s
INNER JOIN enrollments e ON s.student_id = e.student_id
ORDER BY s.student_name, e.course_id;
-- result:
--  course_id | student_name | age
-- -----------+--------------+-----
--  DBMS      | Asha         |  20
--  OS        | Asha         |  20
--  DBMS      | Ravi         |  21
```

Neha and Karan (no course) and enrollment 14 (no student) are all missing.

## 2. LEFT JOIN

All rows of the **left** table, with NULL where the right side has no match. Use it when you need the **complete** left list.

```sql
-- no-run
-- syntax template
SELECT t1.col_a, t2.col_b
FROM table_1 t1
LEFT JOIN table_2 t2 ON t1.common_column = t2.common_column;
```

```sql
DROP TABLE IF EXISTS enrollments CASCADE;
DROP TABLE IF EXISTS students CASCADE;
CREATE TABLE students (student_id INT PRIMARY KEY, student_name TEXT, age INT);
CREATE TABLE enrollments (enroll_id INT PRIMARY KEY, student_id INT, course_id TEXT);
INSERT INTO students VALUES (1,'Asha',20), (2,'Ravi',21), (3,'Neha',19), (4,'Karan',22);
INSERT INTO enrollments VALUES (11,1,'DBMS'), (12,1,'OS'), (13,2,'DBMS'), (14,9,'CN');

SELECT s.student_name, e.course_id
FROM students s
LEFT JOIN enrollments e ON s.student_id = e.student_id
ORDER BY s.student_id, e.course_id;
-- result:
--  student_name | course_id
-- --------------+-----------
--  Asha         | DBMS
--  Asha         | OS
--  Ravi         | DBMS
--  Neha         |
--  Karan        |
```

## 3. RIGHT JOIN

The mirror of LEFT JOIN: all rows of the **right** table. `RIGHT JOIN` and `RIGHT OUTER JOIN` are the same.

```sql
-- no-run
-- syntax template
SELECT t1.col_a, t2.col_b
FROM table_1 t1
RIGHT JOIN table_2 t2 ON t1.common_column = t2.common_column;
```

```sql
DROP TABLE IF EXISTS enrollments CASCADE;
DROP TABLE IF EXISTS students CASCADE;
CREATE TABLE students (student_id INT PRIMARY KEY, student_name TEXT, age INT);
CREATE TABLE enrollments (enroll_id INT PRIMARY KEY, student_id INT, course_id TEXT);
INSERT INTO students VALUES (1,'Asha',20), (2,'Ravi',21), (3,'Neha',19), (4,'Karan',22);
INSERT INTO enrollments VALUES (11,1,'DBMS'), (12,1,'OS'), (13,2,'DBMS'), (14,9,'CN');

SELECT s.student_name, e.course_id
FROM students s
RIGHT JOIN enrollments e ON s.student_id = e.student_id
ORDER BY e.enroll_id;
-- result:
--  student_name | course_id
-- --------------+-----------
--  Asha         | DBMS
--  Asha         | OS
--  Ravi         | DBMS
--               | CN
```

Tip (my addition): any RIGHT JOIN can be written as a LEFT JOIN by swapping the table order. Most people stick to LEFT JOIN because it reads top-to-bottom.

## 4. FULL JOIN

LEFT + RIGHT together: every row from both tables, matched when possible.

```sql
-- no-run
-- syntax template
SELECT t1.col_a, t2.col_b
FROM table_1 t1
FULL JOIN table_2 t2 ON t1.common_column = t2.common_column;
```

```sql
DROP TABLE IF EXISTS enrollments CASCADE;
DROP TABLE IF EXISTS students CASCADE;
CREATE TABLE students (student_id INT PRIMARY KEY, student_name TEXT, age INT);
CREATE TABLE enrollments (enroll_id INT PRIMARY KEY, student_id INT, course_id TEXT);
INSERT INTO students VALUES (1,'Asha',20), (2,'Ravi',21), (3,'Neha',19), (4,'Karan',22);
INSERT INTO enrollments VALUES (11,1,'DBMS'), (12,1,'OS'), (13,2,'DBMS'), (14,9,'CN');

SELECT s.student_name, e.course_id
FROM students s
FULL OUTER JOIN enrollments e ON s.student_id = e.student_id
ORDER BY s.student_id NULLS LAST, e.course_id;
-- result:
--  student_name | course_id
-- --------------+-----------
--  Asha         | DBMS
--  Asha         | OS
--  Ravi         | DBMS
--  Neha         |
--  Karan        |
--               | CN
```

## 5. NATURAL JOIN

Postgres finds **all columns with the same name** in both tables (they must have compatible types) and joins on them. The common column appears **only once** in `SELECT *`, and you write no `ON`.

```sql
-- no-run
-- syntax template
SELECT column_list
FROM table_1
NATURAL JOIN table_2;
```

```sql
DROP TABLE IF EXISTS enrollments CASCADE;
DROP TABLE IF EXISTS students CASCADE;
CREATE TABLE students (student_id INT PRIMARY KEY, student_name TEXT, age INT);
CREATE TABLE enrollments (enroll_id INT PRIMARY KEY, student_id INT, course_id TEXT);
INSERT INTO students VALUES (1,'Asha',20), (2,'Ravi',21), (3,'Neha',19), (4,'Karan',22);
INSERT INTO enrollments VALUES (11,1,'DBMS'), (12,1,'OS'), (13,2,'DBMS'), (14,9,'CN');

SELECT student_name, course_id
FROM students
NATURAL JOIN enrollments          -- joins on student_id, the only shared name
ORDER BY student_name, course_id;
-- result:
--  student_name | course_id
-- --------------+-----------
--  Asha         | DBMS
--  Asha         | OS
--  Ravi         | DBMS

SELECT * FROM students NATURAL JOIN enrollments ORDER BY enroll_id LIMIT 1;
-- result (student_id shown once, first):
--  student_id | student_name | age | enroll_id | course_id
-- ------------+--------------+-----+-----------+-----------
--           1 | Asha         |  20 |        11 | DBMS
```

Warning (my addition): NATURAL JOIN is risky. If someone later adds a column like `created_at` or `name` to both tables, the join silently starts matching on that too. Prefer `JOIN ... USING (student_id)`, which names the column but still shows it once.

## USING and CROSS JOIN (my addition)

```sql
DROP TABLE IF EXISTS enrollments CASCADE;
DROP TABLE IF EXISTS students CASCADE;
DROP TABLE IF EXISTS slots CASCADE;
CREATE TABLE students (student_id INT PRIMARY KEY, student_name TEXT, age INT);
CREATE TABLE enrollments (enroll_id INT PRIMARY KEY, student_id INT, course_id TEXT);
CREATE TABLE slots (slot TEXT);
INSERT INTO students VALUES (1,'Asha',20), (2,'Ravi',21);
INSERT INTO enrollments VALUES (11,1,'DBMS'), (13,2,'DBMS');
INSERT INTO slots VALUES ('Morning'), ('Evening');

-- USING: like ON s.student_id = e.student_id, column appears once
SELECT student_id, student_name, course_id
FROM students JOIN enrollments USING (student_id)
ORDER BY student_id;
-- result:
--  student_id | student_name | course_id
-- ------------+--------------+-----------
--           1 | Asha         | DBMS
--           2 | Ravi         | DBMS

-- CROSS JOIN: 2 students x 2 slots = 4 rows
SELECT student_name, slot
FROM students CROSS JOIN slots
ORDER BY student_name, slot DESC;
-- result:
--  student_name |  slot
-- --------------+---------
--  Asha         | Morning
--  Asha         | Evening
--  Ravi         | Morning
--  Ravi         | Evening
```

**In short:** INNER keeps matches only; LEFT/RIGHT keep one whole side; FULL keeps both sides; NATURAL guesses the join column from names (handy but fragile).

---

---
[Section overview](README.md) · [Quick view](notes.md) | [LEFT JOIN](02-left-join.md) →

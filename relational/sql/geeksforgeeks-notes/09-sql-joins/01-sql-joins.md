# SQL Joins (INNER, LEFT, RIGHT, FULL, NATURAL)
> Part of **SQL Joins** (GeeksforGeeks SQL tutorial, section 9). Notes are in my own words.

A **join** combines rows from two (or more) tables using a **related column** — usually a foreign key in one table that points to a key in the other.

Without joins we would need to store everything in one big table (repeated data). With joins we keep tables small and normalised, and **connect them at query time**.

## Sample tables used in this topic
```
students                         enrollments
+---------+-------+-----+        +-----------+---------+
| roll_no | name  | age |        | course_id | roll_no |
+---------+-------+-----+        +-----------+---------+
|    1    | Asha  | 20  |        |    C1     |    1    |
|    2    | Ravi  | 21  |        |    C2     |    1    |
|    3    | Neha  | 19  |        |    C1     |    2    |
|    4    | Karan | 22  |        |    C3     |    3    |
+---------+-------+-----+        |    C2     |    9    |  <- roll 9 has no student
                                 +-----------+---------+
Karan (4) has no enrollment.
```
- **Matching rows:** roll_no 1, 2, 3.
- **Only on the left (students):** Karan (4).
- **Only on the right (enrollments):** roll_no 9.

## General syntax
```sql
-- no-run
SELECT a.col, b.col
FROM table_a AS a
<INNER | LEFT | RIGHT | FULL> JOIN table_b AS b
  ON a.key = b.key;
```
- `a` and `b` are **aliases** (short names).
- `ON` gives the **matching condition**.
- `JOIN` alone means `INNER JOIN`. `LEFT JOIN` = `LEFT OUTER JOIN` (the word OUTER is optional).

## 1. INNER JOIN — only matching rows
```
   students        enrollments
   ┌──────────┐  ┌──────────┐
   │          │██│          │
   │   left   │██│  right   │      INNER = only the overlap (██)
   │   only   │██│  only    │
   └──────────┘  └──────────┘
```
```sql
DROP TABLE IF EXISTS enrollments, students CASCADE;
CREATE TABLE students (roll_no int PRIMARY KEY, name text, age int);
CREATE TABLE enrollments (course_id text, roll_no int);
INSERT INTO students VALUES (1,'Asha',20), (2,'Ravi',21), (3,'Neha',19), (4,'Karan',22);
INSERT INTO enrollments VALUES ('C1',1), ('C2',1), ('C1',2), ('C3',3), ('C2',9);

SELECT e.course_id, s.name, s.age
FROM students s
INNER JOIN enrollments e ON s.roll_no = e.roll_no
ORDER BY s.roll_no, e.course_id;
--  course_id | name | age
-- -----------+------+-----
--  C1        | Asha |  20
--  C2        | Asha |  20
--  C1        | Ravi |  21
--  C3        | Neha |  19
```
Karan (no course) and roll 9 (no student) are **dropped**. Asha appears twice because she has two matching rows.

## 2. LEFT JOIN — all rows of the left table
```
   ┌──────────┐  ┌──────────┐
   │██████████│██│          │      LEFT = whole left circle + overlap
   │██████████│██│          │      (no match on the right -> NULLs)
   └──────────┘  └──────────┘
```
```sql
DROP TABLE IF EXISTS enrollments, students CASCADE;
CREATE TABLE students (roll_no int PRIMARY KEY, name text, age int);
CREATE TABLE enrollments (course_id text, roll_no int);
INSERT INTO students VALUES (1,'Asha',20), (2,'Ravi',21), (3,'Neha',19), (4,'Karan',22);
INSERT INTO enrollments VALUES ('C1',1), ('C2',1), ('C1',2), ('C3',3), ('C2',9);

SELECT s.name, e.course_id
FROM students s
LEFT JOIN enrollments e ON s.roll_no = e.roll_no
ORDER BY s.roll_no, e.course_id;
--  name  | course_id
-- -------+-----------
--  Asha  | C1
--  Asha  | C2
--  Ravi  | C1
--  Neha  | C3
--  Karan |              <- NULL: Karan has no course
```

## 3. RIGHT JOIN — all rows of the right table
It is the **mirror** of LEFT JOIN. `A RIGHT JOIN B` gives the same rows as `B LEFT JOIN A`.
```
   ┌──────────┐  ┌──────────┐
   │          │██│██████████│      RIGHT = overlap + whole right circle
   │          │██│██████████│      (no match on the left -> NULLs)
   └──────────┘  └──────────┘
```
```sql
DROP TABLE IF EXISTS enrollments, students CASCADE;
CREATE TABLE students (roll_no int PRIMARY KEY, name text, age int);
CREATE TABLE enrollments (course_id text, roll_no int);
INSERT INTO students VALUES (1,'Asha',20), (2,'Ravi',21), (3,'Neha',19), (4,'Karan',22);
INSERT INTO enrollments VALUES ('C1',1), ('C2',1), ('C1',2), ('C3',3), ('C2',9);

SELECT s.name, e.course_id, e.roll_no
FROM students s
RIGHT JOIN enrollments e ON s.roll_no = e.roll_no
ORDER BY e.roll_no, e.course_id;
--  name | course_id | roll_no
-- ------+-----------+---------
--  Asha | C1        |       1
--  Asha | C2        |       1
--  Ravi | C1        |       2
--  Neha | C3        |       3
--       | C2        |       9     <- NULL name: no student 9
```

## 4. FULL JOIN — all rows of both tables
```
   ┌──────────┐  ┌──────────┐
   │██████████│██│██████████│      FULL = everything from both sides
   │██████████│██│██████████│      (NULLs wherever one side is missing)
   └──────────┘  └──────────┘
```
```sql
DROP TABLE IF EXISTS enrollments, students CASCADE;
CREATE TABLE students (roll_no int PRIMARY KEY, name text, age int);
CREATE TABLE enrollments (course_id text, roll_no int);
INSERT INTO students VALUES (1,'Asha',20), (2,'Ravi',21), (3,'Neha',19), (4,'Karan',22);
INSERT INTO enrollments VALUES ('C1',1), ('C2',1), ('C1',2), ('C3',3), ('C2',9);

SELECT s.name, e.course_id
FROM students s
FULL JOIN enrollments e ON s.roll_no = e.roll_no
ORDER BY coalesce(s.roll_no, e.roll_no), e.course_id;
--  name  | course_id
-- -------+-----------
--  Asha  | C1
--  Asha  | C2
--  Ravi  | C1
--  Neha  | C3
--  Karan |              <- only in students
--        | C2           <- only in enrollments (roll 9)
```

**MySQL has no FULL JOIN.** Build it from LEFT + RIGHT with `UNION`:
```sql
-- no-run
-- MySQL workaround (also works in Postgres)
SELECT s.name, e.course_id FROM students s LEFT  JOIN enrollments e ON s.roll_no = e.roll_no
UNION
SELECT s.name, e.course_id FROM students s RIGHT JOIN enrollments e ON s.roll_no = e.roll_no;
```
Note (my addition): `UNION` removes duplicates, which can also remove **real** duplicate rows. The safer version is `UNION ALL` with the second half filtered to `WHERE s.roll_no IS NULL` (only the right-only rows).

## 5. NATURAL JOIN — automatic match on same-named columns
- Joins on **every column that has the same name** in both tables (here only `roll_no`).
- No `ON` clause; the shared column appears **once** in the output.
```sql
DROP TABLE IF EXISTS enrollments, students CASCADE;
CREATE TABLE students (roll_no int PRIMARY KEY, name text, age int);
CREATE TABLE enrollments (course_id text, roll_no int);
INSERT INTO students VALUES (1,'Asha',20), (2,'Ravi',21), (3,'Neha',19), (4,'Karan',22);
INSERT INTO enrollments VALUES ('C1',1), ('C2',1), ('C1',2), ('C3',3), ('C2',9);

SELECT * FROM students NATURAL JOIN enrollments ORDER BY roll_no, course_id;
--  roll_no | name | age | course_id
-- ---------+------+-----+-----------
--        1 | Asha |  20 | C1
--        1 | Asha |  20 | C2
--        2 | Ravi |  21 | C1
--        3 | Neha |  19 | C3
```
Same rows as the INNER JOIN. **Danger (my addition):** if someone later adds a column like `created_at` to both tables, NATURAL JOIN silently starts matching on it too. Prefer `JOIN ... USING (roll_no)` — same "one shared column" output, but you name the column.

## Summary table
| Join | Rows kept | Missing side shows |
|---|---|---|
| INNER | only matches | (row dropped) |
| LEFT | all left + matches | NULL on the right |
| RIGHT | all right + matches | NULL on the left |
| FULL | everything from both | NULL on whichever side is missing |
| NATURAL | only matches, on same-named columns | (row dropped) |

## Anti-join: rows with NO match (my addition)
"Which students are not enrolled?" = LEFT JOIN, then keep the rows where the right side is NULL.
```
   ┌──────────┐  ┌──────────┐
   │██████████│  │          │      left only (overlap removed)
   │██████████│  │          │
   └──────────┘  └──────────┘
```
```sql
DROP TABLE IF EXISTS enrollments, students CASCADE;
CREATE TABLE students (roll_no int PRIMARY KEY, name text, age int);
CREATE TABLE enrollments (course_id text, roll_no int);
INSERT INTO students VALUES (1,'Asha',20), (2,'Ravi',21), (3,'Neha',19), (4,'Karan',22);
INSERT INTO enrollments VALUES ('C1',1), ('C2',1), ('C1',2), ('C3',3), ('C2',9);

SELECT s.name
FROM students s
LEFT JOIN enrollments e ON s.roll_no = e.roll_no
WHERE e.roll_no IS NULL;
--  name
-- -------
--  Karan
```

## The trap: filter in ON vs WHERE for LEFT JOIN (my addition)
Question: "Show **every** student, and their C1 enrollment if they have one."

```sql
DROP TABLE IF EXISTS enrollments, students CASCADE;
CREATE TABLE students (roll_no int PRIMARY KEY, name text, age int);
CREATE TABLE enrollments (course_id text, roll_no int);
INSERT INTO students VALUES (1,'Asha',20), (2,'Ravi',21), (3,'Neha',19), (4,'Karan',22);
INSERT INTO enrollments VALUES ('C1',1), ('C2',1), ('C1',2), ('C3',3), ('C2',9);

-- RIGHT: filter inside ON -> it only decides what counts as a "match"
SELECT s.name, e.course_id
FROM students s
LEFT JOIN enrollments e ON s.roll_no = e.roll_no AND e.course_id = 'C1'
ORDER BY s.roll_no;
--  name  | course_id
-- -------+-----------
--  Asha  | C1
--  Ravi  | C1
--  Neha  |
--  Karan |

-- WRONG: filter in WHERE -> runs AFTER the join, throws away the NULL rows
SELECT s.name, e.course_id
FROM students s
LEFT JOIN enrollments e ON s.roll_no = e.roll_no
WHERE e.course_id = 'C1'
ORDER BY s.roll_no;
--  name | course_id
-- ------+-----------
--  Asha | C1
--  Ravi | C1
```
Why:
1. The join first builds rows; Neha and Karan get `course_id = NULL`.
2. `WHERE e.course_id = 'C1'` is **NULL (unknown)** for those rows, so they are removed.
3. The LEFT JOIN has quietly become an **INNER JOIN**.

Rule: **conditions on the right table of a LEFT JOIN go in `ON`**. Conditions on the left table go in `WHERE` (putting them in ON would not remove left rows — it would just stop them matching).

**One line to remember:** INNER keeps the overlap, LEFT/RIGHT keep one whole side, FULL keeps both; filters on the optional side belong in ON.

---
[Section overview](README.md) · [Quick view](notes.md) | [SQL Outer Join](02-sql-outer-join.md) →

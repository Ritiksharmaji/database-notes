# INTERSECT Operator
> Part of **Set Operators** (GeeksforGeeks PostgreSQL tutorial, section 5). Notes are in my own words.

**INTERSECT** returns only the rows that appear in the result of **both** SELECTs (in **every** SELECT if there are more than two).

Key points:
- **Removes duplicates** automatically (use `INTERSECT ALL` to keep them).
- Matching columns must have **compatible types** (and the same count).
- An **ORDER BY** at the end sorts the final result.

## Syntax
```sql
-- no-run
SELECT column_1, column_2, ... FROM table_1
INTERSECT
SELECT column_1, column_2, ... FROM table_2;
```
- `column_1, column_2, ...` - the columns to compare and return.
- `table_1, table_2, ...` - the tables whose **common** rows you want.

## Examples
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

## INTERSECT ALL (my addition)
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

## INTERSECT vs JOIN / EXISTS (my addition)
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

---
← [UNION ALL](03-union-all.md) | [Section overview](README.md) · [Quick view](notes.md) | [EXCEPT Operator](05-except-operator.md) →

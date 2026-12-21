# COUNT()
> Part of **Built-in Functions** (GeeksforGeeks PostgreSQL tutorial, section 12). Notes are in my own words.

**`COUNT()`** is an aggregate that returns **how many** rows (or non-NULL values) there are. Very common with `WHERE`, `GROUP BY` and `HAVING`.

Uses:
- Count all rows of a table.
- Count rows that match a condition.
- Summarise data per group (`GROUP BY`) and keep only some groups (`HAVING`).

## Syntax
| Form | Counts |
|---|---|
| `COUNT(*)` | **every row**, even rows full of NULLs |
| `COUNT(column)` | only rows where `column` is **not NULL** |
| `COUNT(DISTINCT column)` | number of **different** non-NULL values (my addition) |

The result type is **`bigint`**, and `COUNT` never returns NULL — an empty set gives **0** (my addition).

## Examples
```sql
DROP TABLE IF EXISTS students CASCADE;
CREATE TABLE students (
  student_id int PRIMARY KEY,
  name       text NOT NULL,
  course     text NOT NULL,
  marks      int
);
INSERT INTO students VALUES
  (1, 'Asha',  'Computer Science', 88),
  (2, 'Ravi',  'Computer Science', 74),
  (3, 'Neha',  'Physics',          91),
  (4, 'Karan', 'Computer Science', NULL),   -- exam not taken yet
  (5, 'Divya', 'Maths',            67);

-- Example 1: count all rows
SELECT COUNT(*) AS total_students FROM students;
--  total_students
-- ----------------
--               5

-- Example 2: count a column -> NULL marks are skipped
SELECT COUNT(marks) AS students_with_marks FROM students;
--  students_with_marks
-- ---------------------
--                    4

-- Example 3: COUNT with GROUP BY -> students per course
SELECT course, COUNT(*) AS total_students
FROM students
GROUP BY course
ORDER BY course;
--       course      | total_students
-- ------------------+----------------
--  Computer Science |              3
--  Maths            |              1
--  Physics          |              1

-- Example 4: COUNT with HAVING -> only courses with more than one student
SELECT course, COUNT(*) AS total_students
FROM students
GROUP BY course
HAVING COUNT(*) > 1;
--       course      | total_students
-- ------------------+----------------
--  Computer Science |              3
```

More forms (my addition):
```sql
DROP TABLE IF EXISTS students CASCADE;
CREATE TABLE students (student_id int PRIMARY KEY, course text, marks int);
INSERT INTO students VALUES
  (1, 'Computer Science', 88), (2, 'Computer Science', 74), (3, 'Physics', 91),
  (4, 'Computer Science', NULL), (5, 'Maths', 67);

SELECT COUNT(DISTINCT course)            AS different_courses,
       COUNT(*) - COUNT(marks)           AS missing_marks,
       COUNT(*) FILTER (WHERE marks >= 75) AS scored_75_plus
FROM students;
--  different_courses | missing_marks | scored_75_plus
-- -------------------+---------------+----------------
--                  3 |             1 |              2

SELECT COUNT(*) AS nobody FROM students WHERE course = 'History';
--  nobody
-- --------
--       0
```

**One line to remember:** `COUNT(*)` counts rows; `COUNT(col)` counts non-NULL values; empty input gives 0.

---
← [AVG()](02-avg.md) | [Section overview](README.md) · [Quick view](notes.md) | [MAX()](04-max.md) →

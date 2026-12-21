# Mini project: Online course platform
> Part of **Subqueries** (GeeksforGeeks PostgreSQL tutorial, section 6). Notes are in my own words.

A small learning platform has students, courses and enrollments. A score is NULL until the course is graded. We answer eight questions using subqueries, EXISTS, ANY/ALL and LATERAL.

```
students                     courses                          enrollments
+----+-------+--------+      +-----+--------------+------+    +------------+-----------+--------+
| id | name  | city   |      | id  | title        | fee  |    | student_id | course_id | score  |
+----+-------+--------+      +-----+--------------+------+    +------------+-----------+--------+
|  1 | Asha  | Pune   |      |  10 | SQL Basics   | 2000 |    | 1 Asha     | 10, 20, 30| 88,92,75
|  2 | Ravi  | Delhi  |      |  20 | Postgres Pro | 3500 |    | 2 Ravi     | 10, 30    | 55,NULL
|  3 | Neha  | Pune   |      |  30 | Python       | 2500 |    | 3 Neha     | 10, 20    | 91,67
|  4 | Karan | Mumbai |      |  40 | Data Viz     | 1500 |    | 4 Karan    | 30        | 82
|  5 | Diya  | Delhi  |      +-----+--------------+------+    | 5 Diya     | 20        | 48
|  6 | Om    | Mumbai |                                       | 6 Om       | (none)    |
+----+-------+--------+                                       +------------+-----------+--------+
```

```sql
DROP TABLE IF EXISTS enrollments CASCADE;
DROP TABLE IF EXISTS students CASCADE;
DROP TABLE IF EXISTS courses CASCADE;
CREATE TABLE students (student_id int PRIMARY KEY, name text NOT NULL, city text NOT NULL);
CREATE TABLE courses  (course_id int PRIMARY KEY, title text NOT NULL, fee int NOT NULL);
CREATE TABLE enrollments (
  student_id int REFERENCES students,
  course_id  int REFERENCES courses,
  score      int,                       -- NULL = not graded yet
  PRIMARY KEY (student_id, course_id)
);
INSERT INTO students VALUES
  (1, 'Asha', 'Pune'), (2, 'Ravi', 'Delhi'), (3, 'Neha', 'Pune'),
  (4, 'Karan', 'Mumbai'), (5, 'Diya', 'Delhi'), (6, 'Om', 'Mumbai');
INSERT INTO courses VALUES (10, 'SQL Basics', 2000), (20, 'Postgres Pro', 3500), (30, 'Python', 2500), (40, 'Data Viz', 1500);
INSERT INTO enrollments VALUES
  (1, 10, 88), (1, 20, 92), (1, 30, 75),
  (2, 10, 55), (2, 30, NULL),
  (3, 10, 91), (3, 20, 67),
  (4, 30, 82),
  (5, 20, 48);

-- Q1. Courses nobody has joined (NOT EXISTS)
SELECT c.title
FROM courses c
WHERE NOT EXISTS (SELECT 1 FROM enrollments e WHERE e.course_id = c.course_id);
--   title
-- ----------
--  Data Viz

-- Q2. Students who have not joined any course (NOT EXISTS)
SELECT s.name
FROM students s
WHERE NOT EXISTS (SELECT 1 FROM enrollments e WHERE e.student_id = s.student_id);
--  name
-- ------
--  Om

-- Q3. Students taking more courses than the average enrolled student (subquery in FROM + HAVING)
SELECT s.name, COUNT(*) AS courses_taken
FROM students s
JOIN enrollments e ON e.student_id = s.student_id
GROUP BY s.student_id, s.name
HAVING COUNT(*) > (SELECT AVG(cnt)
                   FROM (SELECT COUNT(*) AS cnt FROM enrollments GROUP BY student_id) AS per_student)
ORDER BY s.student_id;
--  name | courses_taken
-- ------+---------------
--  Asha |             3
--  Ravi |             2
--  Neha |             2

-- Q4. Top scorer of each course; ungraded scores go last; keep courses with no students (LEFT JOIN LATERAL)
SELECT c.title, best.name, best.score
FROM courses c
LEFT JOIN LATERAL (
  SELECT s.name, e.score
  FROM enrollments e JOIN students s ON s.student_id = e.student_id
  WHERE e.course_id = c.course_id
  ORDER BY e.score DESC NULLS LAST
  LIMIT 1
) AS best ON true
ORDER BY c.course_id;
--     title     |  name  | score
-- --------------+--------+--------
--  SQL Basics   | Neha   |     91
--  Postgres Pro | Asha   |     92
--  Python       | Karan  |     82
--  Data Viz     | (null) | (null)

-- Q5. Students who scored 60+ in EVERY graded course (ALL + correlated subquery)
--     EXISTS is needed: without it Om (no courses = empty set) would pass "ALL"
SELECT s.name
FROM students s
WHERE 60 <= ALL (SELECT e.score FROM enrollments e
                 WHERE e.student_id = s.student_id AND e.score IS NOT NULL)
  AND EXISTS (SELECT 1 FROM enrollments e WHERE e.student_id = s.student_id)
ORDER BY s.student_id;
--  name
-- -------
--  Asha
--  Neha
--  Karan

-- Q6. Students and revenue per course (scalar subqueries in SELECT)
SELECT c.title, c.fee,
       (SELECT COUNT(*) FROM enrollments e WHERE e.course_id = c.course_id)         AS students,
       c.fee * (SELECT COUNT(*) FROM enrollments e WHERE e.course_id = c.course_id) AS revenue
FROM courses c
ORDER BY revenue DESC;
--     title     | fee  | students | revenue
-- --------------+------+----------+---------
--  Postgres Pro | 3500 |        3 |   10500
--  Python       | 2500 |        3 |    7500
--  SQL Basics   | 2000 |        3 |    6000
--  Data Viz     | 1500 |        0 |       0

-- Q7. Enrollments where the student beat that course's average score (correlated subquery)
SELECT s.name, c.title, e.score
FROM enrollments e
JOIN students s ON s.student_id = e.student_id
JOIN courses  c ON c.course_id  = e.course_id
WHERE e.score > (SELECT AVG(x.score) FROM enrollments x WHERE x.course_id = e.course_id)
ORDER BY s.student_id, c.course_id;
--  name  |    title     | score
-- -------+--------------+-------
--  Asha  | SQL Basics   |    88
--  Asha  | Postgres Pro |    92
--  Neha  | SQL Basics   |    91
--  Karan | Python       |    82

-- Q8. Pune students enrolled in any course that costs more than 3000 (= ANY with a nested subquery)
SELECT s.name
FROM students s
WHERE s.city = 'Pune'
  AND s.student_id = ANY (SELECT e.student_id FROM enrollments e
                          WHERE e.course_id IN (SELECT course_id FROM courses WHERE fee > 3000))
ORDER BY s.student_id;
--  name
-- ------
--  Asha
--  Neha
```
How Q7 gets its averages (AVG skips the NULL score):
```
SQL Basics   : (88 + 55 + 91) / 3 = 78     -> Asha 88, Neha 91 beat it
Postgres Pro : (92 + 67 + 48) / 3 = 69     -> Asha 92 beats it
Python       : (75 + 82) / 2      = 78.5   -> Karan 82 beats it (Ravi's NULL is ignored)
```

What the platform learns:
- "Data Viz" has no students, and Om has never enrolled, so both need a marketing push.
- Postgres Pro brings the most revenue.
- Asha, Neha and Karan are passing everything they have been graded on.

## One line to remember
A subquery is a query inside a query: single-row ones pair with `=`/`>`, multi-row ones with `IN`/`ANY`/`ALL`, correlated ones run per outer row; use `EXISTS`/`NOT EXISTS` for "is there a match?", remember ALL over an empty set is TRUE, and reach for `LATERAL` when a FROM-subquery must see the current row.

---
← [LATERAL subqueries (my addition)](09-lateral-subqueries.md) | [Section overview](README.md) · [Quick view](notes.md) | [Practice questions](11-practice-questions.md) →

# Subquery Examples: WHERE, FROM and JOIN
> Part of **SQL Subqueries** (GeeksforGeeks SQL tutorial, section 12). Notes are in my own words.

Two tables about students: which **section** they are in, and their **contact info**.

```
 student_section            student_info
 +---------+---------+      +---------+-------+----------+------------+
 | roll_no | section |      | roll_no | name  | city     | phone      |
 +---------+---------+      +---------+-------+----------+------------+
 |   1     |   A     |      |   1     | Asha  | Thane    | 9000000001 |
 |   2     |   B     |      |   2     | Ravi  | Delhi    | 9000000002 |
 |   3     |   A     |      |   3     | Neha  | Trichy   | 9000000003 |
 |   4     |   B     |      |   4     | Karan | Tumkur   | 9000000004 |
 |   5     |   A     |      |   5     | Pooja | Agra     | 9000000005 |
 +---------+---------+      +---------+-------+----------+------------+
```

```sql
DROP TABLE IF EXISTS student_section CASCADE;
DROP TABLE IF EXISTS student_info CASCADE;
CREATE TABLE student_section (roll_no INT PRIMARY KEY, section CHAR(1));
CREATE TABLE student_info (roll_no INT PRIMARY KEY, name TEXT, city TEXT, phone TEXT);
INSERT INTO student_section VALUES (1, 'A'), (2, 'B'), (3, 'A'), (4, 'B'), (5, 'A');
INSERT INTO student_info VALUES
 (1, 'Asha',  'Thane',  '9000000001'),
 (2, 'Ravi',  'Delhi',  '9000000002'),
 (3, 'Neha',  'Trichy', '9000000003'),
 (4, 'Karan', 'Tumkur', '9000000004'),
 (5, 'Pooja', 'Agra',   '9000000005');

-- Example 1: subquery in WHERE -> contact details of section A students
SELECT name, city, phone
FROM student_info
WHERE roll_no IN (SELECT roll_no FROM student_section WHERE section = 'A')
ORDER BY name;
-- result:
--  name  |  city  |   phone
-- -------+--------+------------
--  Asha  | Thane  | 9000000001
--  Neha  | Trichy | 9000000003
--  Pooja | Agra   | 9000000005

-- Example 2: subquery in FROM (derived table) -> students from a city starting with 'T'
SELECT t.name, t.phone
FROM (SELECT name, city, phone FROM student_info) AS t
WHERE t.city LIKE 'T%'
ORDER BY t.name;
-- result:
--  name  |   phone
-- -------+------------
--  Asha  | 9000000001
--  Karan | 9000000004
--  Neha  | 9000000003

-- Example 3: JOIN with a subquery -> name, city and section of section A students
SELECT si.name, si.city, sa.section
FROM student_info si
INNER JOIN (SELECT roll_no, section
            FROM student_section
            WHERE section = 'A') AS sa
        ON si.roll_no = sa.roll_no
ORDER BY si.name;
-- result:
--  name  |  city  | section
-- -------+--------+---------
--  Asha  | Thane  | A
--  Neha  | Trichy | A
--  Pooja | Agra   | A
```

(Example 2 is only to show the shape. In real code a plain `WHERE city LIKE 'T%'` on the table is simpler. A derived table is useful when the inner query **aggregates** or **joins** first.)

---
← [Types of Subqueries](03-types-of-subqueries.md) | [Section overview](README.md) · [Quick view](notes.md) | [Correlated Subqueries in Detail](05-correlated-subqueries-in-detail.md) →

# Inner Join vs Outer Join
> Part of **Relational Algebra and Calculus** (GeeksforGeeks DBMS tutorial, section 5). Notes are in my own words.

SQL **joins** link rows from two or more tables through a related column. The two big families are **inner** and **outer** joins.

My sample tables (my own data):
```
student                                student_course
+-----------+-------+---------+        +-----------+-----------+
| enroll_no | name  | address |        | course_id | enroll_no |
+-----------+-------+---------+        +-----------+-----------+
|   1001    | Asha  | Pune    |        |    C1     |   1001    |
|   1002    | Ravi  | Delhi   |        |    C2     |   1001    |
|   1003    | Neha  | Pune    |        |    C3     |   1001    |
|   1004    | Karan | Mumbai  |        |    C1     |   1002    |
+-----------+-------+---------+        |    C2     |   1003    |
                                       |    C3     |   1009    |   <- 1009 is not a student
                                       +-----------+-----------+
```
Karan (1004) has no course. Row `C3/1009` has no student.

## Inner Join (also called simple join)
- Returns **only rows that match in both tables**.
- The match condition is written after **ON**.
- Unmatched rows from either side are **dropped**.
- The word `INNER` is optional: plain `JOIN` means `INNER JOIN`.
- If nothing matches, the result is **empty**.

```sql
-- no-run
-- syntax template
SELECT columns
FROM table1
INNER JOIN table2 ON table1.common_col = table2.common_col;

-- three tables: chain the joins
SELECT columns
FROM table1
JOIN table2 ON table1.c = table2.c
JOIN table3 ON table2.d = table3.d;
```

```sql
DROP TABLE IF EXISTS student CASCADE;
DROP TABLE IF EXISTS student_course CASCADE;
DROP TABLE IF EXISTS course_info CASCADE;
CREATE TABLE student (enroll_no int PRIMARY KEY, name text, address text);
CREATE TABLE student_course (course_id text, enroll_no int);
CREATE TABLE course_info (course_id text PRIMARY KEY, title text);
INSERT INTO student VALUES (1001,'Asha','Pune'), (1002,'Ravi','Delhi'), (1003,'Neha','Pune'), (1004,'Karan','Mumbai');
INSERT INTO student_course VALUES ('C1',1001), ('C2',1001), ('C3',1001), ('C1',1002), ('C2',1003), ('C3',1009);
INSERT INTO course_info VALUES ('C1','DBMS'), ('C2','OS'), ('C3','Networks');

-- Inner join: only matching rows
SELECT sc.course_id, s.name
FROM student s
JOIN student_course sc ON s.enroll_no = sc.enroll_no
ORDER BY sc.course_id, s.name;
-- result (5 rows; Karan and enroll 1009 are missing):
--  course_id | name
--  C1        | Asha
--  C1        | Ravi
--  C2        | Asha
--  C2        | Neha
--  C3        | Asha

-- Three-table inner join
SELECT s.name, ci.title
FROM student s
JOIN student_course sc ON s.enroll_no = sc.enroll_no
JOIN course_info ci    ON sc.course_id = ci.course_id
WHERE s.name = 'Asha'
ORDER BY ci.title;
-- result: (Asha, DBMS) (Asha, Networks) (Asha, OS)
```

**Advantages of inner join**
- **Less extra data**: only matched rows come back.
- **Usually faster**: it works only with matched rows.
- **Cleaner results**: rows that have no partner are filtered out.

**Disadvantages of inner join**
- **Data can be "lost"**: rows with no match (like Karan) silently disappear.
- **Hard to write** when many tables are chained.
- **Repeated rows**: one-to-many matches repeat the "one" side (Asha appears 3 times).

## Outer Join
- Returns all **matching** rows **plus** the **unmatched** rows of one table (left/right) or both (full).
- The condition is still given with **ON**.
- Where there is no match, the other table's columns are filled with **NULL**.
- The word `OUTER` is optional (`LEFT JOIN` = `LEFT OUTER JOIN`).

| Type | Keeps all rows from | NULLs appear in |
|---|---|---|
| **LEFT JOIN** | left table | right table's columns |
| **RIGHT JOIN** | right table | left table's columns |
| **FULL JOIN** | both tables | whichever side is missing |

```sql
DROP TABLE IF EXISTS student CASCADE;
DROP TABLE IF EXISTS student_course CASCADE;
CREATE TABLE student (enroll_no int PRIMARY KEY, name text, address text);
CREATE TABLE student_course (course_id text, enroll_no int);
INSERT INTO student VALUES (1001,'Asha','Pune'), (1002,'Ravi','Delhi'), (1003,'Neha','Pune'), (1004,'Karan','Mumbai');
INSERT INTO student_course VALUES ('C1',1001), ('C2',1001), ('C3',1001), ('C1',1002), ('C2',1003), ('C3',1009);

-- LEFT JOIN: every student, even with no course
SELECT s.name, sc.course_id
FROM student s LEFT JOIN student_course sc ON s.enroll_no = sc.enroll_no
ORDER BY s.enroll_no, sc.course_id;
-- result (6 rows):
--  name  | course_id
--  Asha  | C1
--  Asha  | C2
--  Asha  | C3
--  Ravi  | C1
--  Neha  | C2
--  Karan |             <- NULL: Karan has no course

-- RIGHT JOIN: every course row, even with no student
SELECT s.name, sc.course_id, sc.enroll_no
FROM student s RIGHT JOIN student_course sc ON s.enroll_no = sc.enroll_no
ORDER BY sc.enroll_no, sc.course_id;
-- result (6 rows):
--  name | course_id | enroll_no
--  Asha | C1        |      1001
--  Asha | C2        |      1001
--  Asha | C3        |      1001
--  Ravi | C1        |      1002
--  Neha | C2        |      1003
--       | C3        |      1009   <- NULL name: no such student

-- FULL JOIN: both kinds of unmatched rows
SELECT s.name, sc.course_id, COALESCE(s.enroll_no, sc.enroll_no) AS enroll_no
FROM student s FULL JOIN student_course sc ON s.enroll_no = sc.enroll_no
ORDER BY 3, 2;
-- result (7 rows):
--  name  | course_id | enroll_no
--  Asha  | C1        |      1001
--  Asha  | C2        |      1001
--  Asha  | C3        |      1001
--  Ravi  | C1        |      1002
--  Neha  | C2        |      1003
--  Karan |           |      1004
--        | C3        |      1009
```

## How to use outer joins
- Outer joins can pull rows from **all** the tables you list, matched or not.
- **LEFT**: all rows of the left table + matching rows of the right.
- **RIGHT**: all rows of the right table + matching rows of the left.
- **FULL**: all rows from both sides, joined where a match exists.
- (my addition) A very common use: **"find rows with no partner"** — `LEFT JOIN ... WHERE right.key IS NULL` finds students with no course.

**Advantages of outer join**
- **More data returned**: non-matching rows are included.
- **Completeness**: every record of the main table appears, even with no related record.
- **Analysis**: easy to spot gaps (students with no course, courses with no students).

**Disadvantages of outer join**
- **Can be slower** than an inner join on big tables.
- **Duplicated rows** when the other table has many matches.
- **Data quality**: if the source data is incomplete, NULL-filled rows can mislead.

## Comparison table
| Point | Inner Join | Outer Join |
|---|---|---|
| Rows returned | Only rows that match in both tables | Matching rows + unmatched rows |
| When to use | You need only related data | You need all data, matched or not |
| Types | One kind | Three: LEFT, RIGHT, FULL |
| Unmatched data | Dropped | Kept, with NULLs filled in |

**One line to remember:** inner = intersection of matches; outer = matches **plus** the leftovers, padded with NULL.

---
← [Extended (Derived) Operators](03-extended-operators.md) | [Section overview](README.md) · [Quick view](notes.md) | [Join Operation vs Nested Query](05-join-operation-vs-nested-query.md) →

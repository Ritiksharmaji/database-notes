# SQL Joins
> Source topics: GeeksforGeeks SQL tutorial, section 9. Notes are in my own words.

All runnable examples are **PostgreSQL 17**. Dialect-only forms (MySQL, SQL Server) are shown in `-- no-run` blocks.

## ===== SQL Joins (INNER, LEFT, RIGHT, FULL, NATURAL) =====
A **join** combines rows from two (or more) tables using a **related column** — usually a foreign key in one table that points to a key in the other.

Without joins we would need to store everything in one big table (repeated data). With joins we keep tables small and normalised, and **connect them at query time**.

### Sample tables used in this topic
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

### General syntax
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

### 1. INNER JOIN — only matching rows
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

### 2. LEFT JOIN — all rows of the left table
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

### 3. RIGHT JOIN — all rows of the right table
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

### 4. FULL JOIN — all rows of both tables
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

### 5. NATURAL JOIN — automatic match on same-named columns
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

### Summary table
| Join | Rows kept | Missing side shows |
|---|---|---|
| INNER | only matches | (row dropped) |
| LEFT | all left + matches | NULL on the right |
| RIGHT | all right + matches | NULL on the left |
| FULL | everything from both | NULL on whichever side is missing |
| NATURAL | only matches, on same-named columns | (row dropped) |

### Anti-join: rows with NO match (my addition)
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

### The trap: filter in ON vs WHERE for LEFT JOIN (my addition)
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

## ===== SQL Outer Join =====
An **outer join** returns the matching rows **plus** the rows that did not match, filling the missing side with **NULL**. So it keeps more data than an INNER JOIN.

Three kinds:
| Outer join | Keeps unmatched rows from |
|---|---|
| LEFT OUTER JOIN | left table |
| RIGHT OUTER JOIN | right table |
| FULL OUTER JOIN | both tables |

### Sample: employees and departments
```
employees                                  departments
+--------+-------+---------+               +---------+-----------+--------+
| emp_id | name  | dept_id |               | dept_id | dept_name | city   |
+--------+-------+---------+               +---------+-----------+--------+
|  101   | Asha  |   10    |               |   10    | Sales     | Pune   |
|  102   | Ravi  |   20    |               |   20    | IT        | London |
|  103   | Neha  |   20    |               |   30    | HR        | Delhi  |
|  104   | Karan |  NULL   |  <- no dept   |   40    | Legal     | London |  <- no staff
|  105   | Meera |   10    |               +---------+-----------+--------+
+--------+-------+---------+               (HR and Legal have nobody)
```

### LEFT OUTER JOIN — all employees
```sql
DROP TABLE IF EXISTS employees, departments CASCADE;
CREATE TABLE departments (dept_id int PRIMARY KEY, dept_name text, city text);
CREATE TABLE employees (emp_id int PRIMARY KEY, name text, dept_id int REFERENCES departments);
INSERT INTO departments VALUES (10,'Sales','Pune'), (20,'IT','London'), (30,'HR','Delhi'), (40,'Legal','London');
INSERT INTO employees VALUES (101,'Asha',10), (102,'Ravi',20), (103,'Neha',20), (104,'Karan',NULL), (105,'Meera',10);

SELECT e.name, e.dept_id, d.dept_name
FROM employees e
LEFT OUTER JOIN departments d ON e.dept_id = d.dept_id
ORDER BY e.emp_id;
--  name  | dept_id | dept_name
-- -------+---------+-----------
--  Asha  |      10 | Sales
--  Ravi  |      20 | IT
--  Neha  |      20 | IT
--  Karan |         |
--  Meera |      10 | Sales
```

### RIGHT OUTER JOIN — all departments
```sql
DROP TABLE IF EXISTS employees, departments CASCADE;
CREATE TABLE departments (dept_id int PRIMARY KEY, dept_name text, city text);
CREATE TABLE employees (emp_id int PRIMARY KEY, name text, dept_id int REFERENCES departments);
INSERT INTO departments VALUES (10,'Sales','Pune'), (20,'IT','London'), (30,'HR','Delhi'), (40,'Legal','London');
INSERT INTO employees VALUES (101,'Asha',10), (102,'Ravi',20), (103,'Neha',20), (104,'Karan',NULL), (105,'Meera',10);

SELECT e.name, d.dept_id, d.dept_name
FROM employees e
RIGHT OUTER JOIN departments d ON e.dept_id = d.dept_id
ORDER BY d.dept_id, e.name;
--  name  | dept_id | dept_name
-- -------+---------+-----------
--  Asha  |      10 | Sales
--  Meera |      10 | Sales
--  Neha  |      20 | IT
--  Ravi  |      20 | IT
--        |      30 | HR
--        |      40 | Legal
```

### FULL OUTER JOIN — everybody and every department
```sql
DROP TABLE IF EXISTS employees, departments CASCADE;
CREATE TABLE departments (dept_id int PRIMARY KEY, dept_name text, city text);
CREATE TABLE employees (emp_id int PRIMARY KEY, name text, dept_id int REFERENCES departments);
INSERT INTO departments VALUES (10,'Sales','Pune'), (20,'IT','London'), (30,'HR','Delhi'), (40,'Legal','London');
INSERT INTO employees VALUES (101,'Asha',10), (102,'Ravi',20), (103,'Neha',20), (104,'Karan',NULL), (105,'Meera',10);

SELECT e.name, d.dept_name
FROM employees e
FULL OUTER JOIN departments d ON e.dept_id = d.dept_id
ORDER BY d.dept_id NULLS LAST, e.name;
--  name  | dept_name
-- -------+-----------
--  Asha  | Sales
--  Meera | Sales
--  Neha  | IT
--  Ravi  | IT
--        | HR
--        | Legal
--  Karan |
```
FULL JOIN works in PostgreSQL, SQL Server and Oracle — **not in MySQL**.

**In short:** "outer" = keep the rows that did not match and fill the gaps with NULL.

## ===== SQL LEFT JOIN =====
`LEFT JOIN` (= `LEFT OUTER JOIN`) returns **every row of the left table**, plus the matching rows of the right table. If there is no match, the right-side columns are NULL.

Syntax parts:
| Part | Job |
|---|---|
| `SELECT` | the columns you want |
| `FROM table_a` | the **left** table — all its rows are kept |
| `LEFT JOIN table_b` | the **right** table |
| `ON a.col = b.col` | how rows match |

### Example 1: basic LEFT JOIN (same data as above)
See "LEFT OUTER JOIN — all employees" above: Karan has no department, so he appears with NULLs.

### Example 2: LEFT JOIN with WHERE
"Employees who work in London":
```sql
DROP TABLE IF EXISTS employees, departments CASCADE;
CREATE TABLE departments (dept_id int PRIMARY KEY, dept_name text, city text);
CREATE TABLE employees (emp_id int PRIMARY KEY, name text, dept_id int REFERENCES departments);
INSERT INTO departments VALUES (10,'Sales','Pune'), (20,'IT','London'), (30,'HR','Delhi'), (40,'Legal','London');
INSERT INTO employees VALUES (101,'Asha',10), (102,'Ravi',20), (103,'Neha',20), (104,'Karan',NULL), (105,'Meera',10);

SELECT e.emp_id, e.name, d.dept_name, d.city
FROM employees e
LEFT JOIN departments d ON e.dept_id = d.dept_id
WHERE d.city = 'London'
ORDER BY e.emp_id;
--  emp_id | name | dept_name |  city
-- --------+------+-----------+--------
--     102 | Ravi | IT        | London
--     103 | Neha | IT        | London
```
- Karan (NULL city) is removed by the WHERE — exactly the ON-vs-WHERE effect described earlier.
- Legal is in London but has no employees. It never appears, because the **left** table is `employees`.

### Example 3: table aliases
`employees e` and `departments d` — the letters are **aliases**. They make the query shorter and are **required** when the same table appears twice (self join). The result is the same as without aliases.

**In short:** LEFT JOIN = "all of the left, whatever matches from the right".

## ===== SQL RIGHT JOIN =====
`RIGHT JOIN` (= `RIGHT OUTER JOIN`) returns **every row of the right table** and the matching rows of the left table; missing left values are NULL.
- The table written **after** `RIGHT JOIN` is the one that is always fully kept.

```sql
DROP TABLE IF EXISTS employees, departments CASCADE;
CREATE TABLE departments (dept_id int PRIMARY KEY, dept_name text, city text);
CREATE TABLE employees (emp_id int PRIMARY KEY, name text, dept_id int REFERENCES departments);
INSERT INTO departments VALUES (10,'Sales','Pune'), (20,'IT','London'), (30,'HR','Delhi'), (40,'Legal','London');
INSERT INTO employees VALUES (101,'Asha',10), (102,'Ravi',20), (103,'Neha',20), (104,'Karan',NULL), (105,'Meera',10);

SELECT e.emp_id, e.name, d.dept_name, d.city
FROM employees e
RIGHT JOIN departments d ON e.dept_id = d.dept_id
ORDER BY d.dept_id, e.emp_id;
--  emp_id | name  | dept_name |  city
-- --------+-------+-----------+--------
--     101 | Asha  | Sales     | Pune
--     105 | Meera | Sales     | Pune
--     102 | Ravi  | IT        | London
--     103 | Neha  | IT        | London
--         |       | HR        | Delhi
--         |       | Legal     | London
```
HR and Legal have no employees, so their employee columns are NULL. Karan (no department) is not shown.

### Applications
1. **Merging data** from related tables.
2. **Completeness** — make sure every record of the right table is in the report.
3. **Finding missing values** — right-side rows with no partner on the left.
4. **Analysing relationships** — spotting gaps (e.g. empty departments).

Tip (my addition): most teams rewrite RIGHT JOIN as LEFT JOIN by swapping the table order — it reads more naturally.

## ===== SQL FULL JOIN =====
`FULL JOIN` (= `FULL OUTER JOIN`) returns **all rows from both tables**. Matching rows are combined; non-matching rows get NULLs on the missing side. Think of it as **LEFT JOIN + RIGHT JOIN together**.

Syntax: `SELECT cols FROM table1 FULL JOIN table2 ON table1.col = table2.col;`

### Example 1: FULL JOIN across three tables
```
books (book_id, title, author_id, publisher_id)
authors (author_id, author_name)
publishers (publisher_id, publisher_name)
```
```sql
DROP TABLE IF EXISTS books, authors, publishers CASCADE;
CREATE TABLE authors (author_id int PRIMARY KEY, author_name text);
CREATE TABLE publishers (publisher_id int PRIMARY KEY, publisher_name text);
CREATE TABLE books (book_id int PRIMARY KEY, title text, author_id int, publisher_id int);
INSERT INTO authors VALUES (1,'Asha Rao'), (2,'Ravi Menon'), (3,'Neha Shah');     -- Neha has no book
INSERT INTO publishers VALUES (10,'Lotus Press'), (20,'Indigo Books'), (30,'Peak House'); -- Peak has no book
INSERT INTO books VALUES
  (100,'SQL Made Simple',1,10),
  (101,'River Songs',2,20),
  (102,'Maths by Sharma',NULL,10),    -- unknown author
  (103,'Draft Notes',1,NULL);         -- no publisher yet

SELECT b.title, a.author_name, p.publisher_name
FROM books b
FULL JOIN authors    a ON b.author_id    = a.author_id
FULL JOIN publishers p ON b.publisher_id = p.publisher_id
ORDER BY b.book_id NULLS LAST, a.author_name, p.publisher_name;
--       title      | author_name | publisher_name
-- -----------------+-------------+----------------
--  SQL Made Simple | Asha Rao    | Lotus Press
--  River Songs     | Ravi Menon  | Indigo Books
--  Maths by Sharma |             | Lotus Press
--  Draft Notes     | Asha Rao    |
--                  | Neha Shah   |
--                  |             | Peak House
```
- Each FULL JOIN uses the **right matching columns** (`author_id` with `author_id`, `publisher_id` with `publisher_id`). Joining different kinds of IDs (e.g. book_id = author_id) only "works" by accident. (my addition)
- Rows with no partner still appear, with NULLs.

### Example 2: FULL JOIN with WHERE
```sql
DROP TABLE IF EXISTS books, authors, publishers CASCADE;
CREATE TABLE authors (author_id int PRIMARY KEY, author_name text);
CREATE TABLE publishers (publisher_id int PRIMARY KEY, publisher_name text);
CREATE TABLE books (book_id int PRIMARY KEY, title text, author_id int, publisher_id int);
INSERT INTO authors VALUES (1,'Asha Rao'), (2,'Ravi Menon'), (3,'Neha Shah');
INSERT INTO publishers VALUES (10,'Lotus Press'), (20,'Indigo Books'), (30,'Peak House');
INSERT INTO books VALUES (100,'SQL Made Simple',1,10), (101,'River Songs',2,20),
                         (102,'Maths by Sharma',NULL,10), (103,'Draft Notes',1,NULL);

SELECT b.title, a.author_name, p.publisher_name
FROM books b
FULL JOIN authors    a ON b.author_id    = a.author_id
FULL JOIN publishers p ON b.publisher_id = p.publisher_id
WHERE b.title LIKE '%Sharma%';
--       title      | author_name | publisher_name
-- -----------------+-------------+----------------
--  Maths by Sharma |             | Lotus Press
```

### Same thing in MySQL / SQL Server / PostgreSQL
| | MySQL | SQL Server | PostgreSQL |
|---|---|---|---|
| FULL JOIN | not supported (use LEFT ∪ RIGHT) | yes | yes |

**In short:** FULL JOIN never loses a row from either table.

## ===== SQL CROSS JOIN =====
A **CROSS JOIN** pairs **every row** of the first table with **every row** of the second. The result is called the **Cartesian product**.
- No join condition.
- If table A has **m** rows and B has **n** rows, the result has **m × n** rows.

```
sizes          colours          sizes CROSS JOIN colours  (3 x 2 = 6 rows)
+----+         +-------+        S-Red   S-Blue
| S  |         | Red   |        M-Red   M-Blue
| M  |   x     | Blue  |   =    L-Red   L-Blue
| L  |         +-------+
+----+
```

Syntax: `SELECT * FROM table1 CROSS JOIN table2;`

```sql
DROP TABLE IF EXISTS customers, menu CASCADE;
CREATE TABLE customers (cust text);
CREATE TABLE menu (dish text);
INSERT INTO customers VALUES ('Asha'), ('Ravi');
INSERT INTO menu VALUES ('Dosa'), ('Poha');

SELECT * FROM customers CROSS JOIN menu ORDER BY cust, dish;
--  cust | dish
-- ------+------
--  Asha | Dosa
--  Asha | Poha
--  Ravi | Dosa
--  Ravi | Poha

SELECT count(*) AS rows_in_result FROM customers CROSS JOIN menu;   -- 2 x 2
--  rows_in_result
-- ----------------
--               4
```
Also written as `FROM customers, menu` (comma, no WHERE). (my addition)

Useful for (my addition): building all combinations (size × colour), a calendar × store grid for reports, test data. Danger: two tables of 10,000 rows give 100 million rows.

**In short:** CROSS JOIN = every row with every row, m × n.

## ===== SQL Self Join =====
A **self join** joins a table **to itself**, so rows of the same table can be compared or linked.
- It is **not a new join type** — just a normal (INNER/LEFT) join where both sides are the same table.
- You **must** use two different **aliases**, so SQL treats it as two copies.

Syntax:
```sql
-- no-run
SELECT cols
FROM my_table AS a
JOIN my_table AS b ON a.some_col = b.related_col;
```

### Example: employees and their managers
```
staff
+----+-------+------------+
| id | name  | manager_id |
+----+-------+------------+
| 1  | Asha  |    NULL    |   <- top boss
| 2  | Ravi  |     1      |
| 3  | Neha  |     1      |
| 4  | Karan |     2      |
| 5  | Meera |     2      |
+----+-------+------------+
copy "e" (employee) . manager_id  =  copy "m" (manager) . id
```
```sql
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (id int PRIMARY KEY, name text, manager_id int REFERENCES staff(id), dept text, salary int);
INSERT INTO staff VALUES
  (1,'Asha',NULL,'Mgmt',150000), (2,'Ravi',1,'IT',90000), (3,'Neha',1,'Sales',85000),
  (4,'Karan',2,'IT',70000), (5,'Meera',2,'IT',72000);

SELECT e.name AS employee, m.name AS manager
FROM staff AS e
JOIN staff AS m ON e.manager_id = m.id
ORDER BY e.id;
--  employee | manager
-- ----------+---------
--  Ravi     | Asha
--  Neha     | Asha
--  Karan    | Ravi
--  Meera    | Ravi

-- LEFT JOIN keeps the top boss too (my addition)
SELECT e.name AS employee, coalesce(m.name, '(no manager)') AS manager
FROM staff e LEFT JOIN staff m ON e.manager_id = m.id
ORDER BY e.id;
--  employee |   manager
-- ----------+--------------
--  Asha     | (no manager)
--  Ravi     | Asha
--  Neha     | Asha
--  Karan    | Ravi
--  Meera    | Ravi
```

### Applications
| Use | Example |
|---|---|
| Hierarchies | employee → manager, category → sub-category, parent → child |
| Relationships inside one table | friends in a social network, task depends on task |
| Comparing rows | employees in the same department earning more than a colleague |
| Finding duplicates | same email on two different ids |
| Sequential analysis | this month's sales vs last month's row |

```sql
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (id int PRIMARY KEY, name text, manager_id int, dept text, salary int);
INSERT INTO staff VALUES
  (1,'Asha',NULL,'Mgmt',150000), (2,'Ravi',1,'IT',90000), (3,'Neha',1,'Sales',85000),
  (4,'Karan',2,'IT',70000), (5,'Meera',2,'IT',72000);

-- pairs in the same department; a.id < b.id avoids (x,x) and duplicate (y,x) pairs
SELECT a.name AS person1, b.name AS person2, a.dept, b.salary - a.salary AS diff
FROM staff a
JOIN staff b ON a.dept = b.dept AND a.id < b.id
ORDER BY a.id, b.id;
--  person1 | person2 | dept | diff
-- ---------+---------+------+--------
--  Ravi    | Karan   | IT   | -20000
--  Ravi    | Meera   | IT   | -18000
--  Karan   | Meera   | IT   |   2000
```

**In short:** self join = same table, two aliases, one join condition.

## ===== SQL UPDATE with JOIN =====
Sometimes the new value for a row lives in **another table**. "UPDATE with JOIN" changes rows of one table using matching rows from another — for syncing data, fixing values, or applying rates.

The page shows the **SQL Server** form. Each database writes it differently:

```sql
-- no-run
-- SQL Server (T-SQL)
UPDATE e
SET    salary = e.salary + d.bonus
FROM   employee AS e
JOIN   department AS d ON e.dept_id = d.dept_id;

-- general T-SQL shape
UPDATE target
SET    target.col = source.col
FROM   target
INNER JOIN source ON target.id = source.id
WHERE  condition;

-- MySQL
UPDATE employee e
JOIN   department d ON e.dept_id = d.dept_id
SET    e.salary = e.salary + d.bonus;
```

Parts:
| Part | Meaning |
|---|---|
| target table | the table being changed |
| source table | holds the new values |
| `SET` | which columns change |
| `INNER JOIN ... ON` | which rows match (only matched rows change) |
| `WHERE` | optional extra limit |

### PostgreSQL: `UPDATE ... FROM`
Postgres puts the **source** in `FROM` and the join condition in `WHERE`. Do **not** repeat the target table in FROM (that would make a cross join with itself).
```sql
DROP TABLE IF EXISTS emp, dept CASCADE;
CREATE TABLE dept (dept_id int PRIMARY KEY, dept_name text, bonus int);
CREATE TABLE emp (emp_id int PRIMARY KEY, name text, dept_id int, salary int);
INSERT INTO dept VALUES (10,'Sales',5000), (20,'IT',8000), (30,'HR',3000);
INSERT INTO emp VALUES (1,'Asha',10,50000), (2,'Ravi',20,60000), (3,'Neha',20,65000), (4,'Karan',NULL,40000);

UPDATE emp e
SET    salary = e.salary + d.bonus
FROM   dept d
WHERE  e.dept_id = d.dept_id;

SELECT emp_id, name, salary FROM emp ORDER BY emp_id;
--  emp_id | name  | salary
-- --------+-------+--------
--       1 | Asha  |  55000
--       2 | Ravi  |  68000
--       3 | Neha  |  73000
--       4 | Karan |  40000      <- no department, not touched
```

### Update two columns, only for some rows
```sql
DROP TABLE IF EXISTS products, price_list CASCADE;
CREATE TABLE products (code int PRIMARY KEY, price int, stock int);
CREATE TABLE price_list (code int PRIMARY KEY, price int, stock int);
INSERT INTO products VALUES (11,100,5), (21,200,8), (31,300,2), (41,400,9);
INSERT INTO price_list VALUES (11,110,50), (21,220,80), (31,330,20);

UPDATE products p
SET    price = pl.price,
       stock = pl.stock
FROM   price_list pl
WHERE  p.code = pl.code
  AND  p.code IN (21, 31);

SELECT * FROM products ORDER BY code;
--  code | price | stock
-- ------+-------+-------
--    11 |   100 |     5      <- matches but not in (21, 31)
--    21 |   220 |    80
--    31 |   330 |    20
--    41 |   400 |     9      <- no match
```

### UPDATE with LEFT JOIN (default for "no match")
SQL Server can write `UPDATE ... FROM t1 LEFT JOIN t2 ... SET col = ISNULL(t2.col, 0)`, so rows **without** a match also change (to a default).
```sql
-- no-run
-- SQL Server
UPDATE p
SET    p.price = ISNULL(pl.price, 0)
FROM   products p
LEFT JOIN price_list pl ON p.code = pl.code;
```
In Postgres the target cannot be the left side of an outer join in `UPDATE ... FROM`. Two easy ways:
```sql
DROP TABLE IF EXISTS products, price_list CASCADE;
CREATE TABLE products (code int PRIMARY KEY, price int, stock int);
CREATE TABLE price_list (code int PRIMARY KEY, price int, stock int);
INSERT INTO products VALUES (11,100,5), (21,200,8), (31,300,2), (41,400,9);
INSERT INTO price_list VALUES (11,110,50), (21,220,80), (31,330,20);

-- Way 1: correlated subquery + coalesce (ISNULL -> coalesce)
UPDATE products p
SET price = coalesce((SELECT pl.price FROM price_list pl WHERE pl.code = p.code), 0);

SELECT code, price FROM products ORDER BY code;
--  code | price
-- ------+-------
--    11 |   110
--    21 |   220
--    31 |   330
--    41 |     0      <- no match -> default 0
```
```sql
DROP TABLE IF EXISTS products, price_list CASCADE;
CREATE TABLE products (code int PRIMARY KEY, price int, stock int);
CREATE TABLE price_list (code int PRIMARY KEY, price int, stock int);
INSERT INTO products VALUES (11,100,5), (21,200,8), (31,300,2), (41,400,9);
INSERT INTO price_list VALUES (11,110,50), (21,220,80), (31,330,20);

-- Way 2: do the LEFT JOIN inside FROM and link back by primary key
UPDATE products p
SET    price = coalesce(src.new_price, 0)
FROM  (SELECT p2.code, pl.price AS new_price
       FROM products p2 LEFT JOIN price_list pl ON pl.code = p2.code) AS src
WHERE  src.code = p.code;

SELECT code, price FROM products ORDER BY code;
--  code | price
-- ------+-------
--    11 |   110
--    21 |   220
--    31 |   330
--    41 |     0
```
A RIGHT JOIN can do the same job by swapping the table order, but LEFT JOIN is easier to read.

**Watch out (my addition):** if the source has **two** matching rows for one target row, Postgres picks one of them unpredictably. Make sure the join key is unique in the source.

## ===== SQL DELETE JOIN =====
**DELETE JOIN** removes rows from one table based on matching rows in another table — e.g. "delete all employees of the HR department" when the department name is only in `departments`. It helps keep linked data consistent.
- The join type allowed (INNER, LEFT) depends on the DBMS.
- `WHERE` decides which matched rows are deleted.

The page's syntax is the **MySQL / SQL Server** form:
```sql
-- no-run
-- MySQL / SQL Server
DELETE t1
FROM   t1
JOIN   t2 ON t1.col = t2.col
WHERE  condition;

DELETE employees
FROM   employees
JOIN   departments ON employees.dept_id = departments.dept_id
WHERE  departments.dept_name = 'HR';
```
| Part | Meaning |
|---|---|
| `t1` | the table rows are deleted **from** |
| `t2` | the table used only to **check/filter** |
| `ON` | how they match |
| `WHERE` | which matched rows go |

### PostgreSQL: `DELETE ... USING`
Steps:
1. Join `staff_list` to `depts` on `dept_id`.
2. Keep the rows where the department is HR.
3. Delete those rows from `staff_list` only.
```sql
DROP TABLE IF EXISTS staff_list, depts CASCADE;
CREATE TABLE depts (dept_id int PRIMARY KEY, dept_name text);
CREATE TABLE staff_list (emp_id int PRIMARY KEY, name text, dept_id int);
INSERT INTO depts VALUES (1,'IT'), (2,'HR'), (3,'Sales');
INSERT INTO staff_list VALUES (101,'Asha',1), (102,'Ravi',2), (103,'Neha',2), (104,'Karan',3);

DELETE FROM staff_list s
USING depts d
WHERE s.dept_id = d.dept_id
  AND d.dept_name = 'HR';

SELECT * FROM staff_list ORDER BY emp_id;
--  emp_id | name  | dept_id
-- --------+-------+---------
--     101 | Asha  |       1
--     104 | Karan |       3
```

### Example 2: delete orders of inactive customers
```sql
DROP TABLE IF EXISTS orders, customers CASCADE;
CREATE TABLE customers (customer_id int PRIMARY KEY, name text, status text);
CREATE TABLE orders (order_id int PRIMARY KEY, customer_id int, amount int);
INSERT INTO customers VALUES (1,'Asha','active'), (2,'Ravi','inactive'), (3,'Neha','active'), (4,'Karan','inactive');
INSERT INTO orders VALUES (501,1,1200), (502,2,800), (503,2,450), (504,3,300), (505,4,999);

DELETE FROM orders o
USING customers c
WHERE o.customer_id = c.customer_id
  AND c.status = 'inactive'
RETURNING o.order_id, o.customer_id;    -- RETURNING shows what was deleted (my addition)
--  order_id | customer_id
-- ----------+-------------
--       502 |           2
--       503 |           2
--       505 |           4

SELECT * FROM orders ORDER BY order_id;   -- check what is left
--  order_id | customer_id | amount
-- ----------+-------------+--------
--       501 |           1 |   1200
--       504 |           3 |    300
```

### "Delete rows with NO match" (LEFT JOIN idea) in Postgres (my addition)
MySQL can write `DELETE o FROM orders o LEFT JOIN customers c ... WHERE c.customer_id IS NULL`. In Postgres use `NOT EXISTS`:
```sql
DROP TABLE IF EXISTS orders, customers CASCADE;
CREATE TABLE customers (customer_id int PRIMARY KEY, name text);
CREATE TABLE orders (order_id int PRIMARY KEY, customer_id int);
INSERT INTO customers VALUES (1,'Asha'), (2,'Ravi');
INSERT INTO orders VALUES (601,1), (602,7), (603,2), (604,8);   -- 7 and 8 are orphans

DELETE FROM orders o
WHERE NOT EXISTS (SELECT 1 FROM customers c WHERE c.customer_id = o.customer_id);

SELECT * FROM orders ORDER BY order_id;
--  order_id | customer_id
-- ----------+-------------
--       601 |           1
--       603 |           2
```

| Task | MySQL | SQL Server | PostgreSQL |
|---|---|---|---|
| update from other table | `UPDATE a JOIN b ON .. SET ..` | `UPDATE a SET .. FROM a JOIN b ON ..` | `UPDATE a SET .. FROM b WHERE ..` |
| delete using other table | `DELETE a FROM a JOIN b ON ..` | `DELETE a FROM a JOIN b ON ..` | `DELETE FROM a USING b WHERE ..` |

**In short:** in Postgres, UPDATE uses **FROM**, DELETE uses **USING**, and the join condition goes in **WHERE**.

## ===== Recursive Join in SQL =====
A **recursive join** walks **hierarchical** (tree-shaped) data, like employee → manager → manager's manager, using a **recursive CTE** (`WITH RECURSIVE`). It keeps joining the table to its own previous results until there is nothing new.

Key points:
- Handles **tree / parent-child** data of any depth.
- Repeatedly joins a table to itself (a self join done again and again).
- Written with `WITH RECURSIVE`.

### Syntax
```sql
-- no-run
WITH RECURSIVE cte_name AS (
    -- 1. anchor member: the starting row(s)
    SELECT cols FROM my_table WHERE <start condition>
    UNION ALL
    -- 2. recursive member: join the table to what the CTE found last time
    SELECT t.cols
    FROM my_table t
    JOIN cte_name c ON t.parent_col = c.id_col
)
SELECT * FROM cte_name;
```
How it runs:
1. Run the **anchor** → these rows are level 1.
2. Run the **recursive** part using only the rows found in the previous step → next level.
3. Add them with `UNION ALL`.
4. Repeat step 2 until it returns **no new rows**, then stop.

### Example: everyone under Asha
```
              Asha (1)
             /        \
        Ravi (2)     Neha (3)
        /     \           \
  Karan (4)  Meera (5)   Arjun (6)
     |
  Divya (7)
```
```sql
DROP TABLE IF EXISTS org CASCADE;
CREATE TABLE org (emp_id int PRIMARY KEY, emp_name text, manager_id int, age int);
INSERT INTO org VALUES
  (1,'Asha',NULL,52), (2,'Ravi',1,45), (3,'Neha',1,41),
  (4,'Karan',2,33),   (5,'Meera',2,29), (6,'Arjun',3,30), (7,'Divya',4,25);

WITH RECURSIVE hierarchy AS (
    SELECT emp_id, emp_name, manager_id, 1 AS level, emp_name::text AS path
    FROM org
    WHERE emp_id = 1                                  -- anchor: Asha
    UNION ALL
    SELECT o.emp_id, o.emp_name, o.manager_id, h.level + 1, h.path || ' > ' || o.emp_name
    FROM org o
    JOIN hierarchy h ON o.manager_id = h.emp_id       -- direct reports of last level
)
SELECT emp_id, emp_name, level, path FROM hierarchy ORDER BY path;
--  emp_id | emp_name | level |            path
-- --------+----------+-------+----------------------------
--       1 | Asha     |     1 | Asha
--       3 | Neha     |     2 | Asha > Neha
--       6 | Arjun    |     3 | Asha > Neha > Arjun
--       2 | Ravi     |     2 | Asha > Ravi
--       4 | Karan    |     3 | Asha > Ravi > Karan
--       7 | Divya    |     4 | Asha > Ravi > Karan > Divya
--       5 | Meera    |     3 | Asha > Ravi > Meera
```
Walk-through:
| Pass | Rows found | Why |
|---|---|---|
| anchor | Asha | `emp_id = 1` |
| 1 | Ravi, Neha | manager_id = 1 |
| 2 | Karan, Meera, Arjun | manager_id in (2, 3) |
| 3 | Divya | manager_id = 4 |
| 4 | none → stop | nobody reports to 5, 6, 7 |

### Going up: the chain of managers above Divya (my addition)
```sql
DROP TABLE IF EXISTS org CASCADE;
CREATE TABLE org (emp_id int PRIMARY KEY, emp_name text, manager_id int, age int);
INSERT INTO org VALUES
  (1,'Asha',NULL,52), (2,'Ravi',1,45), (3,'Neha',1,41),
  (4,'Karan',2,33),   (5,'Meera',2,29), (6,'Arjun',3,30), (7,'Divya',4,25);

WITH RECURSIVE up AS (
    SELECT emp_id, emp_name, manager_id, 0 AS steps FROM org WHERE emp_name = 'Divya'
    UNION ALL
    SELECT o.emp_id, o.emp_name, o.manager_id, u.steps + 1
    FROM org o JOIN up u ON o.emp_id = u.manager_id     -- join the other way round
)
SELECT steps, emp_name FROM up ORDER BY steps;
--  steps | emp_name
-- -------+----------
--      0 | Divya
--      1 | Karan
--      2 | Ravi
--      3 | Asha
```

### Graph traversal with a cycle guard (my addition)
Graphs (roads, friends) can have **cycles**; without a guard the query loops forever. Postgres 14+ has a `CYCLE` clause.
```sql
DROP TABLE IF EXISTS routes CASCADE;
CREATE TABLE routes (from_city text, to_city text);
INSERT INTO routes VALUES ('Pune','Mumbai'), ('Mumbai','Surat'), ('Surat','Pune'), ('Mumbai','Goa');

WITH RECURSIVE reach AS (
    SELECT to_city AS city, 1 AS hops FROM routes WHERE from_city = 'Pune'
    UNION ALL
    SELECT r.to_city, reach.hops + 1
    FROM routes r JOIN reach ON r.from_city = reach.city
) CYCLE city SET is_cycle USING visited
SELECT city, hops FROM reach WHERE NOT is_cycle ORDER BY hops, city;
--   city  | hops
-- --------+------
--  Mumbai |    1
--  Goa    |    2
--  Surat  |    2
--  Pune   |    3
```

### Applications
1. **Hierarchies** — org charts, bill of materials (a part made of parts).
2. **Parent-child** — product categories and sub-categories, folder trees, comment threads.
3. **Graph traversal** — social networks, transport routes.

### Dialects
| Database | Keyword |
|---|---|
| PostgreSQL, MySQL 8+, SQLite | `WITH RECURSIVE` |
| SQL Server, Oracle (11gR2+) | plain `WITH` (recursion detected automatically); Oracle also has `CONNECT BY` |

**In short:** anchor + `UNION ALL` + recursive member that joins back to the CTE; it stops when a pass finds no new rows.

## ===== Mini project: Healthcare Data Analysis =====
My own small hospital database to practise every join from this section.

```
departments (dept_id PK, dept_name)
     │ 1
     │ N
doctors (doctor_id PK, doctor_name, dept_id FK, senior_id FK -> doctors)   <- self reference
     │ 1
     │ N
appointments (appt_id PK, patient_id FK, doctor_id FK, appt_date, fee, status)
     │ N
     │ 1
patients (patient_id PK, patient_name, city, birth_year)

prescriptions (appt_id FK, medicine)
```

Each block below creates the same data so it can run alone.

```sql
DROP TABLE IF EXISTS hc_prescriptions, hc_appointments, hc_patients, hc_doctors, hc_departments CASCADE;
CREATE TABLE hc_departments (dept_id int PRIMARY KEY, dept_name text);
CREATE TABLE hc_doctors (doctor_id int PRIMARY KEY, doctor_name text,
                         dept_id int REFERENCES hc_departments, senior_id int REFERENCES hc_doctors);
CREATE TABLE hc_patients (patient_id int PRIMARY KEY, patient_name text, city text, birth_year int);
CREATE TABLE hc_appointments (appt_id int PRIMARY KEY, patient_id int REFERENCES hc_patients,
                              doctor_id int REFERENCES hc_doctors, appt_date date, fee int, status text);
CREATE TABLE hc_prescriptions (appt_id int REFERENCES hc_appointments, medicine text);
INSERT INTO hc_departments VALUES (1,'Cardiology'), (2,'Orthopedics'), (3,'Pediatrics'), (4,'Dermatology');
INSERT INTO hc_doctors VALUES
  (10,'Dr. Asha Rao',1,NULL), (11,'Dr. Ravi Iyer',1,10), (12,'Dr. Neha Kapoor',2,NULL),
  (13,'Dr. Karan Shah',2,12), (14,'Dr. Meera Das',3,NULL), (15,'Dr. Arjun Pillai',2,13);
INSERT INTO hc_patients VALUES
  (100,'Sunil','Pune',1960), (101,'Priya','Mumbai',1992), (102,'Imran','Pune',1985),
  (103,'Lata','Delhi',1955), (104,'Rohan','Mumbai',2015), (105,'Farah','Delhi',1999);
INSERT INTO hc_appointments VALUES
  (1,100,10,'2026-01-10',800,'done'),   (2,101,12,'2026-01-12',600,'done'),
  (3,100,11,'2026-02-03',700,'done'),   (4,103,10,'2026-02-07',800,'cancelled'),
  (5,104,14,'2026-02-15',500,'done'),   (6,102,13,'2026-03-01',650,'done'),
  (7,103,11,'2026-03-05',700,'done'),   (8,101,15,'2026-03-09',550,'done');
INSERT INTO hc_prescriptions VALUES
  (1,'Aspirin'), (1,'Atorvastatin'), (2,'Ibuprofen'), (3,'Aspirin'),
  (5,'Paracetamol'), (6,'Calcium'), (7,'Atorvastatin');

-- Q1. INNER JOIN x3: who saw which doctor in which department
SELECT a.appt_date, p.patient_name, d.doctor_name, dp.dept_name
FROM hc_appointments a
JOIN hc_patients    p  ON p.patient_id = a.patient_id
JOIN hc_doctors     d  ON d.doctor_id  = a.doctor_id
JOIN hc_departments dp ON dp.dept_id   = d.dept_id
WHERE a.status = 'done'
ORDER BY a.appt_date;
--  appt_date  | patient_name |   doctor_name    |  dept_name
-- ------------+--------------+------------------+-------------
--  2026-01-10 | Sunil        | Dr. Asha Rao     | Cardiology
--  2026-01-12 | Priya        | Dr. Neha Kapoor  | Orthopedics
--  2026-02-03 | Sunil        | Dr. Ravi Iyer    | Cardiology
--  2026-02-15 | Rohan        | Dr. Meera Das    | Pediatrics
--  2026-03-01 | Imran        | Dr. Karan Shah   | Orthopedics
--  2026-03-05 | Lata         | Dr. Ravi Iyer    | Cardiology
--  2026-03-09 | Priya        | Dr. Arjun Pillai | Orthopedics

-- Q2. LEFT JOIN + COUNT: visits per patient, including patients with none
SELECT p.patient_name, count(a.appt_id) AS visits
FROM hc_patients p
LEFT JOIN hc_appointments a ON a.patient_id = p.patient_id AND a.status = 'done'
GROUP BY p.patient_id, p.patient_name
ORDER BY visits DESC, p.patient_name;
--  patient_name | visits
-- --------------+--------
--  Priya        |      2
--  Sunil        |      2
--  Imran        |      1
--  Lata         |      1
--  Rohan        |      1
--  Farah        |      0
```
Note in Q2: `a.status = 'done'` is in the **ON**, so Farah (no visits) stays. Lata's cancelled visit is not counted but she still has one done visit. `count(a.appt_id)` counts only non-NULL ids, so Farah gets 0, not 1.

```sql
DROP TABLE IF EXISTS hc_prescriptions, hc_appointments, hc_patients, hc_doctors, hc_departments CASCADE;
CREATE TABLE hc_departments (dept_id int PRIMARY KEY, dept_name text);
CREATE TABLE hc_doctors (doctor_id int PRIMARY KEY, doctor_name text,
                         dept_id int REFERENCES hc_departments, senior_id int REFERENCES hc_doctors);
CREATE TABLE hc_patients (patient_id int PRIMARY KEY, patient_name text, city text, birth_year int);
CREATE TABLE hc_appointments (appt_id int PRIMARY KEY, patient_id int REFERENCES hc_patients,
                              doctor_id int REFERENCES hc_doctors, appt_date date, fee int, status text);
CREATE TABLE hc_prescriptions (appt_id int REFERENCES hc_appointments, medicine text);
INSERT INTO hc_departments VALUES (1,'Cardiology'), (2,'Orthopedics'), (3,'Pediatrics'), (4,'Dermatology');
INSERT INTO hc_doctors VALUES
  (10,'Dr. Asha Rao',1,NULL), (11,'Dr. Ravi Iyer',1,10), (12,'Dr. Neha Kapoor',2,NULL),
  (13,'Dr. Karan Shah',2,12), (14,'Dr. Meera Das',3,NULL), (15,'Dr. Arjun Pillai',2,13);
INSERT INTO hc_patients VALUES
  (100,'Sunil','Pune',1960), (101,'Priya','Mumbai',1992), (102,'Imran','Pune',1985),
  (103,'Lata','Delhi',1955), (104,'Rohan','Mumbai',2015), (105,'Farah','Delhi',1999);
INSERT INTO hc_appointments VALUES
  (1,100,10,'2026-01-10',800,'done'),   (2,101,12,'2026-01-12',600,'done'),
  (3,100,11,'2026-02-03',700,'done'),   (4,103,10,'2026-02-07',800,'cancelled'),
  (5,104,14,'2026-02-15',500,'done'),   (6,102,13,'2026-03-01',650,'done'),
  (7,103,11,'2026-03-05',700,'done'),   (8,101,15,'2026-03-09',550,'done');
INSERT INTO hc_prescriptions VALUES
  (1,'Aspirin'), (1,'Atorvastatin'), (2,'Ibuprofen'), (3,'Aspirin'),
  (5,'Paracetamol'), (6,'Calcium'), (7,'Atorvastatin');

-- Q3. RIGHT JOIN: revenue per department, including departments with no doctors/visits
SELECT dp.dept_name, coalesce(sum(a.fee), 0) AS revenue
FROM hc_appointments a
JOIN hc_doctors d ON d.doctor_id = a.doctor_id AND a.status = 'done'
RIGHT JOIN hc_departments dp ON dp.dept_id = d.dept_id
GROUP BY dp.dept_name
ORDER BY revenue DESC;
--   dept_name  | revenue
-- -------------+---------
--  Cardiology  |    2200
--  Orthopedics |    1800
--  Pediatrics  |     500
--  Dermatology |       0

-- Q4. Anti-join: patients who never had a completed appointment (follow-up call list)
SELECT p.patient_name, p.city
FROM hc_patients p
LEFT JOIN hc_appointments a ON a.patient_id = p.patient_id AND a.status = 'done'
WHERE a.appt_id IS NULL;
--  patient_name | city
-- --------------+-------
--  Farah        | Delhi

-- Q5. Self join: each doctor with their senior
SELECT d.doctor_name AS doctor, coalesce(s.doctor_name, '-') AS senior
FROM hc_doctors d
LEFT JOIN hc_doctors s ON s.doctor_id = d.senior_id
ORDER BY d.doctor_id;
--       doctor      |     senior
-- ------------------+-----------------
--  Dr. Asha Rao     | -
--  Dr. Ravi Iyer    | Dr. Asha Rao
--  Dr. Neha Kapoor  | -
--  Dr. Karan Shah   | Dr. Neha Kapoor
--  Dr. Meera Das    | -
--  Dr. Arjun Pillai | Dr. Karan Shah
```

```sql
DROP TABLE IF EXISTS hc_prescriptions, hc_appointments, hc_patients, hc_doctors, hc_departments CASCADE;
CREATE TABLE hc_departments (dept_id int PRIMARY KEY, dept_name text);
CREATE TABLE hc_doctors (doctor_id int PRIMARY KEY, doctor_name text,
                         dept_id int REFERENCES hc_departments, senior_id int REFERENCES hc_doctors);
CREATE TABLE hc_patients (patient_id int PRIMARY KEY, patient_name text, city text, birth_year int);
CREATE TABLE hc_appointments (appt_id int PRIMARY KEY, patient_id int REFERENCES hc_patients,
                              doctor_id int REFERENCES hc_doctors, appt_date date, fee int, status text);
CREATE TABLE hc_prescriptions (appt_id int REFERENCES hc_appointments, medicine text);
INSERT INTO hc_departments VALUES (1,'Cardiology'), (2,'Orthopedics'), (3,'Pediatrics'), (4,'Dermatology');
INSERT INTO hc_doctors VALUES
  (10,'Dr. Asha Rao',1,NULL), (11,'Dr. Ravi Iyer',1,10), (12,'Dr. Neha Kapoor',2,NULL),
  (13,'Dr. Karan Shah',2,12), (14,'Dr. Meera Das',3,NULL), (15,'Dr. Arjun Pillai',2,13);
INSERT INTO hc_patients VALUES
  (100,'Sunil','Pune',1960), (101,'Priya','Mumbai',1992), (102,'Imran','Pune',1985),
  (103,'Lata','Delhi',1955), (104,'Rohan','Mumbai',2015), (105,'Farah','Delhi',1999);
INSERT INTO hc_appointments VALUES
  (1,100,10,'2026-01-10',800,'done'),   (2,101,12,'2026-01-12',600,'done'),
  (3,100,11,'2026-02-03',700,'done'),   (4,103,10,'2026-02-07',800,'cancelled'),
  (5,104,14,'2026-02-15',500,'done'),   (6,102,13,'2026-03-01',650,'done'),
  (7,103,11,'2026-03-05',700,'done'),   (8,101,15,'2026-03-09',550,'done');
INSERT INTO hc_prescriptions VALUES
  (1,'Aspirin'), (1,'Atorvastatin'), (2,'Ibuprofen'), (3,'Aspirin'),
  (5,'Paracetamol'), (6,'Calcium'), (7,'Atorvastatin');

-- Q6. Recursive: the full chain of seniors above Dr. Arjun Pillai
WITH RECURSIVE chain AS (
    SELECT doctor_id, doctor_name, senior_id, 0 AS steps FROM hc_doctors WHERE doctor_id = 15
    UNION ALL
    SELECT d.doctor_id, d.doctor_name, d.senior_id, c.steps + 1
    FROM hc_doctors d JOIN chain c ON d.doctor_id = c.senior_id
)
SELECT steps, doctor_name FROM chain ORDER BY steps;
--  steps |   doctor_name
-- -------+------------------
--      0 | Dr. Arjun Pillai
--      1 | Dr. Karan Shah
--      2 | Dr. Neha Kapoor

-- Q7. FULL JOIN: compare February and March visit counts per doctor
WITH feb AS (SELECT doctor_id, count(*) AS n FROM hc_appointments
             WHERE status = 'done' AND appt_date >= '2026-02-01' AND appt_date < '2026-03-01' GROUP BY doctor_id),
     mar AS (SELECT doctor_id, count(*) AS n FROM hc_appointments
             WHERE status = 'done' AND appt_date >= '2026-03-01' AND appt_date < '2026-04-01' GROUP BY doctor_id)
SELECT d.doctor_name, coalesce(feb.n, 0) AS feb, coalesce(mar.n, 0) AS mar
FROM feb
FULL JOIN mar ON mar.doctor_id = feb.doctor_id
JOIN hc_doctors d ON d.doctor_id = coalesce(feb.doctor_id, mar.doctor_id)
ORDER BY d.doctor_id;
--     doctor_name    | feb | mar
-- ------------------+-----+-----
--  Dr. Ravi Iyer    |   1 |   1
--  Dr. Karan Shah   |   0 |   1
--  Dr. Meera Das    |   1 |   0
--  Dr. Arjun Pillai |   0 |   1

-- Q8. Medicines prescribed by each department (join through 4 tables, string_agg)
SELECT dp.dept_name, string_agg(DISTINCT pr.medicine, ', ' ORDER BY pr.medicine) AS medicines
FROM hc_prescriptions pr
JOIN hc_appointments a ON a.appt_id = pr.appt_id
JOIN hc_doctors d      ON d.doctor_id = a.doctor_id
JOIN hc_departments dp ON dp.dept_id = d.dept_id
GROUP BY dp.dept_name ORDER BY dp.dept_name;
--   dept_name  |      medicines
-- -------------+----------------------
--  Cardiology  | Aspirin, Atorvastatin
--  Orthopedics | Calcium, Ibuprofen
--  Pediatrics  | Paracetamol
```

```sql
DROP TABLE IF EXISTS hc_prescriptions, hc_appointments, hc_patients, hc_doctors, hc_departments CASCADE;
CREATE TABLE hc_departments (dept_id int PRIMARY KEY, dept_name text);
CREATE TABLE hc_doctors (doctor_id int PRIMARY KEY, doctor_name text,
                         dept_id int REFERENCES hc_departments, senior_id int REFERENCES hc_doctors);
CREATE TABLE hc_patients (patient_id int PRIMARY KEY, patient_name text, city text, birth_year int);
CREATE TABLE hc_appointments (appt_id int PRIMARY KEY, patient_id int REFERENCES hc_patients,
                              doctor_id int REFERENCES hc_doctors, appt_date date, fee int, status text);
INSERT INTO hc_departments VALUES (1,'Cardiology'), (2,'Orthopedics'), (3,'Pediatrics'), (4,'Dermatology');
INSERT INTO hc_doctors VALUES
  (10,'Dr. Asha Rao',1,NULL), (11,'Dr. Ravi Iyer',1,10), (12,'Dr. Neha Kapoor',2,NULL),
  (13,'Dr. Karan Shah',2,12), (14,'Dr. Meera Das',3,NULL), (15,'Dr. Arjun Pillai',2,13);
INSERT INTO hc_patients VALUES
  (100,'Sunil','Pune',1960), (101,'Priya','Mumbai',1992), (102,'Imran','Pune',1985),
  (103,'Lata','Delhi',1955), (104,'Rohan','Mumbai',2015), (105,'Farah','Delhi',1999);
INSERT INTO hc_appointments VALUES
  (1,100,10,'2026-01-10',800,'done'),   (2,101,12,'2026-01-12',600,'done'),
  (3,100,11,'2026-02-03',700,'done'),   (4,103,10,'2026-02-07',800,'cancelled'),
  (5,104,14,'2026-02-15',500,'done'),   (6,102,13,'2026-03-01',650,'done'),
  (7,103,11,'2026-03-05',700,'done'),   (8,101,15,'2026-03-09',550,'done');

-- Q9. CROSS JOIN: a city x department grid of patients seen (zeros included)
SELECT c.city, dp.dept_name, count(a.appt_id) AS patients_seen
FROM (SELECT DISTINCT city FROM hc_patients) c
CROSS JOIN hc_departments dp
LEFT JOIN hc_doctors d       ON d.dept_id = dp.dept_id
LEFT JOIN hc_appointments a  ON a.doctor_id = d.doctor_id AND a.status = 'done'
                            AND a.patient_id IN (SELECT patient_id FROM hc_patients WHERE city = c.city)
WHERE dp.dept_id <= 3
GROUP BY c.city, dp.dept_name
ORDER BY c.city, dp.dept_name;
--   city  |  dept_name  | patients_seen
-- --------+-------------+---------------
--  Delhi  | Cardiology  |             1
--  Delhi  | Orthopedics |             0
--  Delhi  | Pediatrics  |             0
--  Mumbai | Cardiology  |             0
--  Mumbai | Orthopedics |             2
--  Mumbai | Pediatrics  |             1
--  Pune   | Cardiology  |             2
--  Pune   | Orthopedics |             1
--  Pune   | Pediatrics  |             0

-- Q10. UPDATE ... FROM and DELETE ... USING: 10% fee rise for Cardiology, remove cancelled visits
UPDATE hc_appointments a
SET    fee = round(a.fee * 1.10)
FROM   hc_doctors d
JOIN   hc_departments dp ON dp.dept_id = d.dept_id
WHERE  a.doctor_id = d.doctor_id AND dp.dept_name = 'Cardiology';

DELETE FROM hc_appointments a
USING  hc_patients p
WHERE  a.patient_id = p.patient_id AND a.status = 'cancelled'
RETURNING a.appt_id, p.patient_name;
--  appt_id | patient_name
-- ---------+--------------
--        4 | Lata

SELECT appt_id, doctor_id, fee FROM hc_appointments WHERE doctor_id IN (10, 11) ORDER BY appt_id;
--  appt_id | doctor_id | fee
-- ---------+-----------+-----
--        1 |        10 | 880
--        3 |        11 | 770
--        7 |        11 | 770
```

### One line to remember
Pick the join by **which rows must survive**: INNER = matches only, LEFT/RIGHT = one whole side, FULL = both sides, CROSS = every pair, SELF = a table with itself, RECURSIVE = a self join repeated down a tree — and in Postgres, UPDATE joins with **FROM**, DELETE joins with **USING**.

## Practice questions

1. Table A has 4 rows and table B has 5 rows. How many rows does `A CROSS JOIN B` return? What is the minimum and maximum number of rows `A LEFT JOIN B ON ...` can return?
<details><summary>Answer</summary>

CROSS JOIN: 4 × 5 = **20** rows.
LEFT JOIN: at least **4** (every A row appears at least once, with NULLs if no match). At most **20** (if every A row matches every B row).
</details>

2. Why does this query lose students who have no enrollment, and how do you fix it?
`SELECT s.name, e.course_id FROM students s LEFT JOIN enrollments e ON s.roll_no = e.roll_no WHERE e.course_id = 'C1';`
<details><summary>Answer</summary>

For unmatched students `e.course_id` is NULL, and `NULL = 'C1'` is not TRUE, so WHERE removes them — the LEFT JOIN acts like an INNER JOIN. Move the filter into ON: `... LEFT JOIN enrollments e ON s.roll_no = e.roll_no AND e.course_id = 'C1'`.
</details>

3. Rewrite this SQL Server statement for PostgreSQL: `DELETE o FROM orders o JOIN customers c ON o.customer_id = c.customer_id WHERE c.country = 'X';`
<details><summary>Answer</summary>

```sql
-- no-run
DELETE FROM orders o
USING customers c
WHERE o.customer_id = c.customer_id
  AND c.country = 'X';
```
</details>

4. Write a query listing each employee with their manager's name from `staff(id, name, manager_id)`, keeping the top boss with "(none)".
<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (id int PRIMARY KEY, name text, manager_id int);
INSERT INTO staff VALUES (1,'Asha',NULL), (2,'Ravi',1), (3,'Neha',2);

SELECT e.name, coalesce(m.name, '(none)') AS manager
FROM staff e LEFT JOIN staff m ON m.id = e.manager_id
ORDER BY e.id;
--  name | manager
-- ------+---------
--  Asha | (none)
--  Ravi | Asha
--  Neha | Ravi
```
A self join with LEFT JOIN so the row whose `manager_id` is NULL is kept.
</details>

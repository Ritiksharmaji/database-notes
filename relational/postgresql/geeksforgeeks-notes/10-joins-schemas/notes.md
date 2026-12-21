# Joins and Schemas
> Source topics: GeeksforGeeks PostgreSQL tutorial, section 10. Notes are in my own words.

This section has two parts:
- **Part A, Joins**: how to combine rows from two or more tables.
- **Part B, Schemas**: how to organise tables into named folders inside one database.

---

# Part A: Joins

## ===== PostgreSQL Joins (overview) =====

A **JOIN** puts rows from two (or more) tables side by side, using a **related column** (usually a primary key in one table and a foreign key in the other).

Why joins matter:
- Data is split into many tables (normalisation). Joins bring it back together for reading.
- You match rows on a common column instead of copying data around.
- You can build one meaningful result (a report) from several tables.

### Types of join in PostgreSQL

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

### Sample data used in this overview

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

### 1. INNER JOIN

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

### 2. LEFT JOIN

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

### 3. RIGHT JOIN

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

### 4. FULL JOIN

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

### 5. NATURAL JOIN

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

### USING and CROSS JOIN (my addition)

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

## ===== LEFT JOIN =====

A **LEFT JOIN** returns **every row from the left table**, plus the matching right rows. If a left row has no partner, the right-side columns are **NULL**.

Use it to:
- keep all records from the left table,
- pull matching details from the right table when they exist,
- show NULL where nothing matches,
- find rows that **have** or **do not have** related data.

```sql
-- no-run
-- syntax template
SELECT t1.col_1, t1.col_2, t2.col_1
FROM table_1 t1
LEFT JOIN table_2 t2
    ON t1.matching_column = t2.matching_column;
```

### Example: all canteen items with their orders (if any)

```sql
DROP TABLE IF EXISTS item_orders CASCADE;
DROP TABLE IF EXISTS items CASCADE;

CREATE TABLE items (item_name TEXT PRIMARY KEY, price INT);
CREATE TABLE item_orders (order_id INT PRIMARY KEY, item_name TEXT, ordered_by TEXT);

INSERT INTO items VALUES ('Samosa', 15), ('Tea', 10), ('Poha', 25), ('Sandwich', 35);
INSERT INTO item_orders VALUES
    (1, 'Tea',    'Asha'),
    (2, 'Samosa', 'Ravi'),
    (3, 'Tea',    'Neha');

SELECT i.item_name, o.order_id
FROM items i
LEFT JOIN item_orders o ON i.item_name = o.item_name
ORDER BY i.item_name, o.order_id;
-- result:
--  item_name | order_id
-- -----------+----------
--  Poha      |
--  Samosa    |        2
--  Sandwich  |
--  Tea       |        1
--  Tea       |        3
```

Poha and Sandwich were never ordered, but they still appear, with NULL `order_id`.

### LEFT JOIN with WHERE: find rows with NO match (anti-join)

Keep only rows where the right side came back NULL.

```sql
DROP TABLE IF EXISTS item_orders CASCADE;
DROP TABLE IF EXISTS items CASCADE;
CREATE TABLE items (item_name TEXT PRIMARY KEY, price INT);
CREATE TABLE item_orders (order_id INT PRIMARY KEY, item_name TEXT, ordered_by TEXT);
INSERT INTO items VALUES ('Samosa', 15), ('Tea', 10), ('Poha', 25), ('Sandwich', 35);
INSERT INTO item_orders VALUES (1, 'Tea', 'Asha'), (2, 'Samosa', 'Ravi'), (3, 'Tea', 'Neha');

SELECT i.item_name, o.order_id
FROM items i
LEFT JOIN item_orders o ON i.item_name = o.item_name
WHERE o.order_id IS NULL
ORDER BY i.item_name;
-- result:
--  item_name | order_id
-- -----------+----------
--  Poha      |
--  Sandwich  |

-- Same answer with NOT EXISTS (my addition), often clearer:
SELECT i.item_name
FROM items i
WHERE NOT EXISTS (SELECT 1 FROM item_orders o WHERE o.item_name = i.item_name)
ORDER BY i.item_name;
-- result: Poha, Sandwich
```

### ON vs WHERE in a LEFT JOIN (my addition)

A filter on the **right** table behaves differently in `ON` and in `WHERE`:
- In **ON**: it limits which right rows can match. Left rows are still all kept.
- In **WHERE**: it runs **after** the join and throws away the NULL rows, so the LEFT JOIN acts like an INNER JOIN.

```sql
DROP TABLE IF EXISTS item_orders CASCADE;
DROP TABLE IF EXISTS items CASCADE;
CREATE TABLE items (item_name TEXT PRIMARY KEY, price INT);
CREATE TABLE item_orders (order_id INT PRIMARY KEY, item_name TEXT, ordered_by TEXT);
INSERT INTO items VALUES ('Samosa', 15), ('Tea', 10), ('Poha', 25), ('Sandwich', 35);
INSERT INTO item_orders VALUES (1, 'Tea', 'Asha'), (2, 'Samosa', 'Ravi'), (3, 'Tea', 'Neha');

-- filter in ON: all 4 items stay
SELECT i.item_name, o.ordered_by
FROM items i
LEFT JOIN item_orders o ON i.item_name = o.item_name AND o.ordered_by = 'Asha'
ORDER BY i.item_name;
-- result:
--  item_name | ordered_by
-- -----------+------------
--  Poha      |
--  Samosa    |
--  Sandwich  |
--  Tea       | Asha

-- filter in WHERE: only 1 row survives
SELECT i.item_name, o.ordered_by
FROM items i
LEFT JOIN item_orders o ON i.item_name = o.item_name
WHERE o.ordered_by = 'Asha';
-- result:
--  item_name | ordered_by
-- -----------+------------
--  Tea       | Asha
```

**In short:** LEFT JOIN = "all of the left, plus what matches"; add `WHERE right.key IS NULL` to find the ones with no match.

---

## ===== INNER JOIN =====

An **INNER JOIN** returns only rows whose join column has a **match in both** tables. Rows without a partner on either side are dropped.

Use it to:
- read related information spread over several tables,
- filter out rows that have no related row,
- build combined results for reports.

```sql
-- no-run
-- syntax template
SELECT t1.col_1, t1.col_2, t2.col_1
FROM table_1 t1
INNER JOIN table_2 t2
    ON t1.matching_column = t2.matching_column;
```

| Part | Meaning |
|---|---|
| `table_1` | The first (left) table in the join |
| `table_2` | The second (right) table, which supplies matching rows |
| `matching_column` | The shared column the two tables are joined on |

Note: for INNER JOIN, "left" and "right" do not change the result. Only rows that match on both sides come back. (With LEFT JOIN, the left table would keep all its rows.)

### Example: books and their writers

```sql
DROP TABLE IF EXISTS books CASCADE;
DROP TABLE IF EXISTS writers CASCADE;

CREATE TABLE writers (writer_id INT PRIMARY KEY, writer_name TEXT, country TEXT);
CREATE TABLE books   (book_id INT PRIMARY KEY, title TEXT, writer_id INT);

INSERT INTO writers VALUES
    (1, 'Meera Nair',  'India'),
    (2, 'Tom Baker',   'UK'),
    (3, 'Lena Fischer','Germany'),
    (4, 'Arjun Das',   'India');
INSERT INTO books VALUES
    (10, 'SQL in 30 Days',     1),
    (11, 'Postgres Internals', 2),
    (12, 'Clean Queries',      1),
    (13, 'Indexing Made Easy', 4),
    (14, 'Lost Manuscript',    9);   -- writer 9 does not exist

SELECT b.title, w.writer_name
FROM books b
INNER JOIN writers w ON b.writer_id = w.writer_id
ORDER BY b.book_id;
-- result:
--        title        | writer_name
-- --------------------+-------------
--  SQL in 30 Days     | Meera Nair
--  Postgres Internals | Tom Baker
--  Clean Queries      | Meera Nair
--  Indexing Made Easy | Arjun Das
```

"Lost Manuscript" is missing because writer 9 has no row in `writers`. Lena Fischer is missing because she has no books.

### INNER JOIN with WHERE

```sql
DROP TABLE IF EXISTS books CASCADE;
DROP TABLE IF EXISTS writers CASCADE;
CREATE TABLE writers (writer_id INT PRIMARY KEY, writer_name TEXT, country TEXT);
CREATE TABLE books   (book_id INT PRIMARY KEY, title TEXT, writer_id INT);
INSERT INTO writers VALUES (1,'Meera Nair','India'), (2,'Tom Baker','UK'),
                           (3,'Lena Fischer','Germany'), (4,'Arjun Das','India');
INSERT INTO books VALUES (10,'SQL in 30 Days',1), (11,'Postgres Internals',2),
                         (12,'Clean Queries',1), (13,'Indexing Made Easy',4), (14,'Lost Manuscript',9);

SELECT b.title, w.writer_name, w.country
FROM books b
INNER JOIN writers w ON b.writer_id = w.writer_id
WHERE w.country = 'India'
ORDER BY b.title;
-- result:
--        title        | writer_name | country
-- --------------------+-------------+---------
--  Clean Queries      | Meera Nair  | India
--  Indexing Made Easy | Arjun Das   | India
--  SQL in 30 Days     | Meera Nair  | India
```

### Joining three tables (my addition)

Just keep adding `JOIN ... ON ...`.

```sql
DROP TABLE IF EXISTS sales CASCADE;
DROP TABLE IF EXISTS books CASCADE;
DROP TABLE IF EXISTS writers CASCADE;
CREATE TABLE writers (writer_id INT PRIMARY KEY, writer_name TEXT);
CREATE TABLE books   (book_id INT PRIMARY KEY, title TEXT, writer_id INT REFERENCES writers);
CREATE TABLE sales   (sale_id INT PRIMARY KEY, book_id INT REFERENCES books, copies INT);
INSERT INTO writers VALUES (1, 'Meera Nair'), (2, 'Tom Baker');
INSERT INTO books VALUES (10, 'SQL in 30 Days', 1), (11, 'Postgres Internals', 2), (12, 'Clean Queries', 1);
INSERT INTO sales VALUES (1, 10, 5), (2, 10, 3), (3, 11, 4), (4, 12, 2);

SELECT w.writer_name, sum(s.copies) AS copies_sold
FROM writers w
JOIN books b ON b.writer_id = w.writer_id
JOIN sales s ON s.book_id = b.book_id
GROUP BY w.writer_name
ORDER BY copies_sold DESC;
-- result:
--  writer_name | copies_sold
-- -------------+-------------
--  Meera Nair  |          10
--  Tom Baker   |           4
```

**In short:** INNER JOIN = "only pairs that exist on both sides". `JOIN` alone means INNER JOIN.

---

## ===== FULL OUTER JOIN =====

A **FULL OUTER JOIN** joins on a common column and returns:
- every **matched** pair as one combined row,
- every **unmatched left** row (right columns NULL),
- every **unmatched right** row (left columns NULL).

```
     staff                     assignments
   +-------+              +----------------+
   | Asha  |----match-----| Website revamp |
   | Ravi  |----match-----| Exam portal    |
   | Neha  |   (none)     |                |
   |       |   (none)     | Library app    |  <- nobody assigned
   +-------+              +----------------+

   FULL OUTER JOIN keeps all four lines.
```

```sql
-- no-run
-- syntax template
SELECT t1.col_1, t1.col_2, t2.col_1
FROM table_1 t1
FULL OUTER JOIN table_2 t2
    ON t1.matching_column = t2.matching_column;
```

| Part | Meaning |
|---|---|
| `table_1` | Left table (all its rows are kept) |
| `table_2` | Right table (all its rows are kept too) |
| `matching_column` | Column used to pair the rows |

### Example: all staff and all projects

```sql
DROP TABLE IF EXISTS projects CASCADE;
DROP TABLE IF EXISTS staff CASCADE;

CREATE TABLE staff (staff_id INT PRIMARY KEY, staff_name TEXT);
CREATE TABLE projects (project_id INT PRIMARY KEY, project_name TEXT, staff_id INT);

INSERT INTO staff VALUES (1, 'Asha'), (2, 'Ravi'), (3, 'Neha');
INSERT INTO projects VALUES
    (100, 'Website revamp', 1),
    (101, 'Exam portal',    2),
    (102, 'Library app',    NULL);   -- not assigned yet

SELECT s.staff_name, p.project_name
FROM staff s
FULL OUTER JOIN projects p ON s.staff_id = p.staff_id
ORDER BY s.staff_id NULLS LAST;
-- result:
--  staff_name |  project_name
-- ------------+----------------
--  Asha       | Website revamp
--  Ravi       | Exam portal
--  Neha       |
--             | Library app
```

### FULL OUTER JOIN with WHERE: only the unmatched rows

```sql
DROP TABLE IF EXISTS projects CASCADE;
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (staff_id INT PRIMARY KEY, staff_name TEXT);
CREATE TABLE projects (project_id INT PRIMARY KEY, project_name TEXT, staff_id INT);
INSERT INTO staff VALUES (1, 'Asha'), (2, 'Ravi'), (3, 'Neha');
INSERT INTO projects VALUES (100, 'Website revamp', 1), (101, 'Exam portal', 2), (102, 'Library app', NULL);

SELECT s.staff_name, p.project_name
FROM staff s
FULL OUTER JOIN projects p ON s.staff_id = p.staff_id
WHERE s.staff_id IS NULL        -- project with no staff
   OR p.project_id IS NULL      -- staff with no project
ORDER BY s.staff_name NULLS LAST;
-- result:
--  staff_name | project_name
-- ------------+--------------
--  Neha       |
--             | Library app
```

Tip (my addition): test the right table's **primary key** (`p.project_id IS NULL`), not its FK column. The FK column can be NULL even on a real row (like Library app's `staff_id`), which would give wrong answers in other queries.

(my addition) `COALESCE` is handy to label the gaps:

```sql
DROP TABLE IF EXISTS projects CASCADE;
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (staff_id INT PRIMARY KEY, staff_name TEXT);
CREATE TABLE projects (project_id INT PRIMARY KEY, project_name TEXT, staff_id INT);
INSERT INTO staff VALUES (1, 'Asha'), (2, 'Ravi'), (3, 'Neha');
INSERT INTO projects VALUES (100, 'Website revamp', 1), (101, 'Exam portal', 2), (102, 'Library app', NULL);

SELECT coalesce(s.staff_name, '-- unassigned --') AS staff,
       coalesce(p.project_name, '-- free --')    AS project
FROM staff s
FULL JOIN projects p ON s.staff_id = p.staff_id
ORDER BY s.staff_id NULLS LAST;
-- result:
--       staff       |    project
-- ------------------+----------------
--  Asha             | Website revamp
--  Ravi             | Exam portal
--  Neha             | -- free --
--  -- unassigned -- | Library app
```

**In short:** FULL OUTER JOIN = "show me everything from both sides, matched where possible"; add `WHERE a.pk IS NULL OR b.pk IS NULL` to see only the leftovers.

---

## ===== SELF JOIN =====

A **self join** is an ordinary join where **both sides are the same table**. It is used when rows of one table relate to **other rows of the same table**:
- employee → manager (both are employees),
- category → parent category,
- comparing rows of one table with each other (same city, same price, ...),
- any **hierarchy** stored in a single table.

```sql
-- no-run
-- syntax template
SELECT t1.col_1, t2.col_1
FROM table_name t1
JOIN table_name t2
    ON t1.common_column = t2.common_column;
```

- `t1`, `t2` are **aliases**: two names for two "copies" of the same table.
- `common_column` links one row to another row (for example `manager_id` to `staff_id`).
- **Aliases are required.** Without them Postgres cannot tell which copy a column belongs to, and gives `ERROR: table name "staff" specified more than once`.

```
 college_staff
 +----------+------------+------------+
 | staff_id | staff_name | manager_id |
 +----------+------------+------------+
 |    1     | Dr. Iyer   |   NULL     |   <- principal
 |    2     | Asha       |    1       |
 |    3     | Ravi       |    1       |
 |    4     | Neha       |    2       |
 |    5     | Karan      |    2       |
 +----------+------------+------------+

          Dr. Iyer
          /      \
       Asha      Ravi
       /  \
    Neha  Karan
```

### Example: each staff member with their manager

```sql
DROP TABLE IF EXISTS college_staff CASCADE;

CREATE TABLE college_staff (
    staff_id   INT PRIMARY KEY,
    staff_name TEXT NOT NULL,
    manager_id INT REFERENCES college_staff (staff_id)
);
INSERT INTO college_staff VALUES
    (1, 'Dr. Iyer', NULL),
    (2, 'Asha', 1),
    (3, 'Ravi', 1),
    (4, 'Neha', 2),
    (5, 'Karan', 2);

SELECT e.staff_name AS employee,
       m.staff_name AS manager
FROM college_staff e                       -- e = the employee copy
LEFT JOIN college_staff m                  -- m = the manager copy
       ON e.manager_id = m.staff_id
ORDER BY e.staff_id;
-- result:
--  employee | manager
-- ----------+----------
--  Dr. Iyer |
--  Asha     | Dr. Iyer
--  Ravi     | Dr. Iyer
--  Neha     | Asha
--  Karan    | Asha
```

- `e` and `m` are two views of the same table.
- LEFT JOIN keeps Dr. Iyer even though she has no manager (NULL).

### Self join with WHERE: who reports to Asha?

```sql
DROP TABLE IF EXISTS college_staff CASCADE;
CREATE TABLE college_staff (staff_id INT PRIMARY KEY, staff_name TEXT NOT NULL,
                            manager_id INT REFERENCES college_staff (staff_id));
INSERT INTO college_staff VALUES (1,'Dr. Iyer',NULL), (2,'Asha',1), (3,'Ravi',1), (4,'Neha',2), (5,'Karan',2);

SELECT e.staff_name AS employee, m.staff_name AS manager
FROM college_staff e
INNER JOIN college_staff m ON e.manager_id = m.staff_id
WHERE m.staff_name = 'Asha'
ORDER BY e.staff_name;
-- result:
--  employee | manager
-- ----------+---------
--  Karan    | Asha
--  Neha     | Asha
```

- The join pairs every employee with their manager.
- `WHERE` keeps only the pairs where the manager is Asha.
- Result: Asha's direct reports.

### Comparing rows of one table (my addition)

Pairs of students from the same city. `a.id < b.id` avoids showing (Asha, Neha) and (Neha, Asha) both, and avoids pairing someone with themselves.

```sql
DROP TABLE IF EXISTS hostel_students CASCADE;
CREATE TABLE hostel_students (id INT PRIMARY KEY, name TEXT, city TEXT);
INSERT INTO hostel_students VALUES (1,'Asha','Pune'), (2,'Ravi','Indore'), (3,'Neha','Pune'), (4,'Karan','Indore'), (5,'Dev','Delhi');

SELECT a.name AS student_1, b.name AS student_2, a.city
FROM hostel_students a
JOIN hostel_students b ON a.city = b.city AND a.id < b.id
ORDER BY a.city;
-- result:
--  student_1 | student_2 |  city
-- -----------+-----------+--------
--  Ravi      | Karan     | Indore
--  Asha      | Neha      | Pune
```

### Whole hierarchy with a recursive CTE (my addition)

A self join goes **one level**. For all levels, use `WITH RECURSIVE`.

```sql
DROP TABLE IF EXISTS college_staff CASCADE;
CREATE TABLE college_staff (staff_id INT PRIMARY KEY, staff_name TEXT NOT NULL,
                            manager_id INT REFERENCES college_staff (staff_id));
INSERT INTO college_staff VALUES (1,'Dr. Iyer',NULL), (2,'Asha',1), (3,'Ravi',1), (4,'Neha',2), (5,'Karan',2);

WITH RECURSIVE chain AS (
    SELECT staff_id, staff_name, 0 AS level, staff_name::TEXT AS path
    FROM college_staff WHERE manager_id IS NULL
  UNION ALL
    SELECT c.staff_id, c.staff_name, ch.level + 1, ch.path || ' > ' || c.staff_name
    FROM college_staff c JOIN chain ch ON c.manager_id = ch.staff_id
)
SELECT level, path FROM chain ORDER BY path;
-- result:
--  level |          path
-- -------+------------------------
--      0 | Dr. Iyer
--      1 | Dr. Iyer > Asha
--      2 | Dr. Iyer > Asha > Karan
--      2 | Dr. Iyer > Asha > Neha
--      1 | Dr. Iyer > Ravi
```

**In short:** a self join is one table under two aliases; LEFT JOIN it to keep the top of the tree.

See also: [SQL notes on joins](../../../sql/geeksforgeeks-notes/09-sql-joins/notes.md)

---

# Part B: Schemas

## ===== PostgreSQL Schema =====

A **schema** is a **named container inside a database** that holds tables, views, indexes, sequences, functions, types and so on. Think of it as a **folder**.

Why use schemas:
- **Group** related objects in one **namespace** (`sales.orders`, `hr.employees`).
- The same table name can live in two schemas without a clash (`sales.orders` vs `archive.orders`).
- **Permissions** can be given per schema (for example, the accounts team can use only `finance`).

### Where schemas sit (Postgres hierarchy)

```
 Cluster (one running Postgres server)
 ├── Roles (users/groups)  -- cluster-wide, shared by all databases
 ├── Database: college
 │   ├── Schema: public        (default, made for you)
 │   │   └── table: notices
 │   ├── Schema: academics
 │   │   ├── table: students
 │   │   └── table: courses
 │   ├── Schema: finance
 │   │   └── table: fees
 │   └── Schema: pg_catalog    (system tables, always searched)
 └── Database: postgres
     └── Schema: public ...
```

- A query can use tables from **different schemas of the same database** in one statement.
- It **cannot** directly join tables from **two different databases** (that needs extensions like `postgres_fdw` or `dblink`) (my addition).
- Full name of a table: `database.schema.table`, but in practice you write `schema.table`.

### Syntax

```sql
-- no-run
-- syntax templates
CREATE SCHEMA schema_name;                                   -- make a schema
CREATE TABLE schema_name.table_name (column_name data_type); -- table inside it
DROP SCHEMA schema_name;                                     -- remove (must be empty)
DROP SCHEMA schema_name CASCADE;                             -- remove with everything inside
```

| Word | Meaning |
|---|---|
| `schema_name` | Name of the schema |
| `table_name` | A table created inside that schema |
| `CASCADE` | Also drop everything the schema contains |

### Examples 1 to 4: create, add a table, read, drop

```sql
DROP SCHEMA IF EXISTS shop CASCADE;

-- Example 1: create a schema
CREATE SCHEMA shop;

-- Example 2: a table inside it (schema-qualified name)
CREATE TABLE shop.orders (
    order_id      INT PRIMARY KEY,
    customer_name VARCHAR(50),
    amount        NUMERIC
);
INSERT INTO shop.orders VALUES
    (101, 'Asha', 1200),
    (102, 'Ravi',  850),
    (103, 'Neha', 2300);

-- Example 3: read it, again with the schema prefix
SELECT * FROM shop.orders ORDER BY order_id;
-- result:
--  order_id | customer_name | amount
-- ----------+---------------+--------
--       101 | Asha          |   1200
--       102 | Ravi          |    850
--       103 | Neha          |   2300

-- Example 4: drop the schema and the table inside
DROP SCHEMA shop CASCADE;
-- NOTICE:  drop cascades to table shop.orders

SELECT count(*) AS shop_schemas FROM pg_namespace WHERE nspname = 'shop';
-- result: 0
```

Without `CASCADE`, Example 4 would fail because the schema is not empty (shown in the DROP SCHEMA topic).

### The `public` schema (my addition, Postgres angle)

- Every new database has a schema named **`public`**. If you create a table without a schema name, it usually lands there.
- Since **PostgreSQL 15**, `public` is owned by the role **`pg_database_owner`** (= whoever owns the database), and ordinary users **can no longer create** objects in it by default. They can still **use** (read through) it. Older versions let everyone create there.
- You may drop or rename `public`; it is just a normal schema made for convenience.

```sql
SELECT n.nspname AS schema,
       pg_get_userbyid(n.nspowner) AS owner,
       has_schema_privilege('public', n.oid, 'USAGE')  AS everyone_can_use,
       has_schema_privilege('public', n.oid, 'CREATE') AS everyone_can_create
FROM pg_namespace n
WHERE n.nspname = 'public';
-- result:
--  schema |       owner       | everyone_can_use | everyone_can_create
-- --------+-------------------+------------------+---------------------
--  public | pg_database_owner | t                | f
```

Here `has_schema_privilege('public', ...)` asks about the special pseudo-role **PUBLIC** (= every role).

### search_path: how Postgres finds an unqualified name (my addition)

When you write `SELECT * FROM orders` with **no** schema, Postgres looks through the **`search_path`**, a list of schemas, **in order**, and uses the first `orders` it finds.

- Default: `"$user", public`. `"$user"` means "a schema with the same name as my role, if it exists".
- `pg_catalog` (system objects) is always searched first, even though it is not shown.
- New objects created without a schema go into the **first schema in the path that exists** (this is `current_schema()`).
- `SET search_path TO ...` changes it for the current session. `ALTER ROLE ... SET search_path` or `ALTER DATABASE ... SET search_path` make it the default for new sessions.

```sql
DROP SCHEMA IF EXISTS term1 CASCADE;
DROP SCHEMA IF EXISTS term2 CASCADE;
CREATE SCHEMA term1;
CREATE SCHEMA term2;
CREATE TABLE term1.timetable (subject TEXT);
CREATE TABLE term2.timetable (subject TEXT);
INSERT INTO term1.timetable VALUES ('Maths');
INSERT INTO term2.timetable VALUES ('Physics');

SHOW search_path;
-- result: "$user", public

SET search_path TO term1, public;
SELECT current_schema(), subject FROM timetable;      -- finds term1.timetable
-- result:
--  current_schema | subject
-- ----------------+---------
--  term1          | Maths

SET search_path TO term2, term1, public;
SELECT subject FROM timetable;                         -- term2 comes first now
-- result: Physics

CREATE TABLE notes_tmp (x INT);                        -- lands in term2 (first in path)
SELECT schemaname FROM pg_tables WHERE tablename = 'notes_tmp';
-- result: term2

RESET search_path;                                     -- back to the default
DROP SCHEMA term1 CASCADE;
DROP SCHEMA term2 CASCADE;
```

Security tip (my addition): never put a schema that untrusted users can write to **before** your own schemas in `search_path`. They could create a fake table or function with the same name and your queries would use it. Functions marked `SECURITY DEFINER` should always set their own `search_path`.

### Listing schemas: `\dn` (my addition)

In psql:

| Command | Shows |
|---|---|
| `\dn` | All user schemas with owner |
| `\dn+` | Same plus access privileges and description |
| `\dn pattern` | Only schemas matching the pattern, e.g. `\dn hr*` |
| `\dt schema.*` | Tables inside one schema |
| `\dt *.*` | Tables in all schemas (including system ones) |

```sql
DROP SCHEMA IF EXISTS lab_a CASCADE;
DROP SCHEMA IF EXISTS lab_b CASCADE;
CREATE SCHEMA lab_a;
CREATE SCHEMA lab_b;
CREATE TABLE lab_a.kits (kit TEXT);

\dn lab_*
-- result:
--    List of schemas
--  Name  | Owner
-- -------+-------
--  lab_a | apple
--  lab_b | apple
-- (Owner is the role that ran CREATE SCHEMA; yours will differ.)

\dt lab_a.*
-- result:
--         List of relations
--  Schema | Name | Type  | Owner
-- --------+------+-------+-------
--  lab_a  | kits | table | apple

-- Same information with plain SQL (works in any client):
SELECT schema_name
FROM information_schema.schemata
WHERE schema_name LIKE 'lab\_%'
ORDER BY schema_name;
-- result: lab_a, lab_b

DROP SCHEMA lab_a CASCADE;
DROP SCHEMA lab_b;
```

**In short:** a schema is a folder inside a database; write `schema.table`, or let `search_path` find it; `public` is the default folder.

---

## ===== CREATE SCHEMA =====

`CREATE SCHEMA` makes a new schema **in the database you are connected to**. It gives related objects their own namespace.

### Syntax

```sql
-- no-run
-- syntax templates
CREATE SCHEMA schema_name;
CREATE SCHEMA schema_name AUTHORIZATION role_name;     -- owner is role_name
CREATE SCHEMA AUTHORIZATION role_name;                 -- schema named after the role (my addition)
CREATE SCHEMA IF NOT EXISTS schema_name;               -- no error if it exists (my addition)
```

| Part | Meaning |
|---|---|
| `schema_name` | Name of the new schema (must not start with `pg_`) |
| `role_name` | The role that will **own** the schema |

Who may run it: a role with the **CREATE** privilege on the current database (database owners and superusers have it). To give the schema to another role with `AUTHORIZATION`, you must be a **member** of that role (or superuser).

### Examples 1 to 3: create, add a table, read

```sql
DROP SCHEMA IF EXISTS admissions CASCADE;

-- Example 1
CREATE SCHEMA admissions;

-- Example 2
CREATE TABLE admissions.applicants (
    applicant_id INT PRIMARY KEY,
    full_name    VARCHAR(50),
    city         VARCHAR(50)
);
INSERT INTO admissions.applicants VALUES
    (101, 'Asha Patil',  'Pune'),
    (102, 'Ravi Verma',  'Indore'),
    (103, 'Neha Sharma', 'Jaipur');

-- Example 3
SELECT * FROM admissions.applicants ORDER BY applicant_id;
-- result:
--  applicant_id |  full_name  |  city
-- --------------+-------------+--------
--           101 | Asha Patil  | Pune
--           102 | Ravi Verma  | Indore
--           103 | Neha Sharma | Jaipur

-- IF NOT EXISTS (my addition): just a notice, no error
CREATE SCHEMA IF NOT EXISTS admissions;
-- NOTICE:  schema "admissions" already exists, skipping

DROP SCHEMA admissions CASCADE;
```

### Example 4: CREATE SCHEMA ... AUTHORIZATION

The owner of a schema can create, alter and drop objects in it and can grant access to others. I use a throwaway role (roles are cluster-wide, so the block cleans it up).

```sql
DROP SCHEMA IF EXISTS hr CASCADE;
DROP ROLE IF EXISTS pgnotes_role_hr_lead;

CREATE ROLE pgnotes_role_hr_lead;                    -- no login, just an owner
CREATE SCHEMA hr AUTHORIZATION pgnotes_role_hr_lead;

SELECT nspname AS schema, pg_get_userbyid(nspowner) AS owner
FROM pg_namespace WHERE nspname = 'hr';
-- result:
--  schema |        owner
-- --------+----------------------
--  hr     | pgnotes_role_hr_lead

-- Short form: schema named after the role
CREATE SCHEMA AUTHORIZATION pgnotes_role_hr_lead;
SELECT nspname FROM pg_namespace WHERE nspname LIKE 'pgnotes_role_%';
-- result: pgnotes_role_hr_lead

-- clean up (schemas first, then the role)
DROP SCHEMA hr CASCADE;
DROP SCHEMA pgnotes_role_hr_lead CASCADE;
DROP ROLE pgnotes_role_hr_lead;
```

Note: a schema named after your role is picked up automatically by the `"$user"` entry of the default `search_path` (my addition).

### Create a schema and its objects in one statement (my addition)

`CREATE SCHEMA` can contain `CREATE TABLE`, `CREATE VIEW`, `CREATE INDEX`, `CREATE SEQUENCE`, `CREATE TRIGGER` and `GRANT` sub-commands. They are created inside the new schema.

```sql
DROP SCHEMA IF EXISTS sports CASCADE;

CREATE SCHEMA sports
    CREATE TABLE teams (team TEXT PRIMARY KEY, captain TEXT)
    CREATE VIEW captains AS SELECT captain FROM teams;

INSERT INTO sports.teams VALUES ('Cricket', 'Karan'), ('Football', 'Asha');
SELECT * FROM sports.captains ORDER BY captain;
-- result: Asha, Karan

DROP SCHEMA sports CASCADE;
```

**In short:** `CREATE SCHEMA name [AUTHORIZATION owner]` makes a new folder in the current database.

---

## ===== DROP SCHEMA =====

`DROP SCHEMA` removes a schema. By default it works **only if the schema is empty**. Three behaviours:
- **Default / RESTRICT**: refuse if anything is inside (protects you from deleting by accident).
- **CASCADE**: drop the schema **and everything inside it** (and anything elsewhere that depends on those objects, such as views or foreign keys in other schemas).

### Syntax

```sql
-- no-run
-- syntax templates
DROP SCHEMA schema_name;               -- empty schemas only (same as RESTRICT)
DROP SCHEMA schema_name CASCADE;       -- schema + all its objects
DROP SCHEMA schema_name RESTRICT;      -- explicit "only if empty"
DROP SCHEMA IF EXISTS schema_name;     -- no error if missing (my addition)
DROP SCHEMA s1, s2, s3 CASCADE;        -- several at once (my addition)
```

| Option | Meaning |
|---|---|
| `schema_name` | Schema to remove |
| `CASCADE` | Also remove all contained objects |
| `RESTRICT` | Refuse if it contains anything (this is the default) |

Only the **owner** of the schema (or a superuser) can drop it.

### Examples 1 to 4

```sql
DROP SCHEMA IF EXISTS canteen CASCADE;
DROP SCHEMA IF EXISTS sports_club CASCADE;

-- setup: one empty schema, one with a table
CREATE SCHEMA sports_club;
CREATE SCHEMA canteen;
CREATE TABLE canteen.menu (item TEXT PRIMARY KEY, price INT);

-- Example 1: empty schema drops fine
DROP SCHEMA sports_club;

-- Example 2: non-empty schema, no option -> error
DO $$
BEGIN
    DROP SCHEMA canteen;
EXCEPTION WHEN dependent_objects_still_exist THEN
    RAISE NOTICE '%', SQLERRM;
END $$;
-- NOTICE:  cannot drop schema canteen because other objects depend on it

-- Example 4: RESTRICT -> same error, schema untouched
DO $$
BEGIN
    DROP SCHEMA canteen RESTRICT;
EXCEPTION WHEN dependent_objects_still_exist THEN
    RAISE NOTICE 'RESTRICT: %', SQLERRM;
END $$;
-- NOTICE:  RESTRICT: cannot drop schema canteen because other objects depend on it

-- Example 3: CASCADE removes the schema and the menu table
DROP SCHEMA canteen CASCADE;
-- NOTICE:  drop cascades to table canteen.menu

SELECT count(*) AS left_over
FROM pg_namespace WHERE nspname IN ('canteen', 'sports_club');
-- result: 0
```

In psql (outside the `DO` wrapper) Example 2 prints:

```
ERROR:  cannot drop schema canteen because other objects depend on it
DETAIL:  table canteen.menu depends on schema canteen
HINT:  Use DROP ... CASCADE to drop the dependent objects too.
```

(my addition) `DROP SCHEMA` is **transactional** in Postgres. Inside `BEGIN ... ROLLBACK` you can drop with CASCADE and undo it.

**In short:** `DROP SCHEMA` refuses non-empty schemas unless you say `CASCADE`; `RESTRICT` makes that safety explicit.

---

## ===== ALTER SCHEMA =====

`ALTER SCHEMA` changes a schema's **name** or **owner** without touching the objects inside it.

What you can do:
- rename a schema,
- give it a new owner,
- change these properties without recreating anything,
- keep admin work simple.

### Syntax

```sql
-- no-run
-- syntax templates
ALTER SCHEMA old_schema_name RENAME TO new_schema_name;
ALTER SCHEMA schema_name OWNER TO new_owner;      -- new_owner can be CURRENT_USER / CURRENT_ROLE / SESSION_USER
```

| Part | Meaning |
|---|---|
| `old_schema_name` | Current name |
| `new_schema_name` | New name |
| `schema_name` | Schema whose owner changes |
| `new_owner` | Role that becomes the owner |

Privileges needed: to **rename**, you must own the schema and have CREATE on the database. To **change owner**, you must own the schema, be a member of the new owner role, and that role needs CREATE on the database (superusers skip all of this).

### Examples 1 to 4

```sql
DROP SCHEMA IF EXISTS store CASCADE;
DROP SCHEMA IF EXISTS sales CASCADE;
DROP ROLE IF EXISTS pgnotes_role_store_admin;

CREATE SCHEMA sales;
CREATE TABLE sales.invoices (invoice_id INT PRIMARY KEY, amount NUMERIC);
INSERT INTO sales.invoices VALUES (1, 500);

-- Example 1: rename sales -> store
ALTER SCHEMA sales RENAME TO store;

-- Example 2: check the list of schemas
SELECT schema_name
FROM information_schema.schemata
WHERE schema_name IN ('sales', 'store');
-- result: store         (sales is gone)

SELECT * FROM store.invoices;           -- the table moved with the schema
-- result:
--  invoice_id | amount
-- ------------+--------
--           1 |    500

-- Example 3: change the owner (throwaway role)
CREATE ROLE pgnotes_role_store_admin;
ALTER SCHEMA store OWNER TO pgnotes_role_store_admin;
SELECT nspname, pg_get_userbyid(nspowner) AS owner FROM pg_namespace WHERE nspname = 'store';
-- result:
--  nspname |          owner
-- ---------+--------------------------
--  store   | pgnotes_role_store_admin

-- Example 4: the renamed schema still holds new objects
CREATE TABLE store.products (
    product_id INT PRIMARY KEY,
    name       TEXT,
    price      NUMERIC
);
INSERT INTO store.products VALUES (1, 'Notebook', 60);
SELECT count(*) FROM store.products;
-- result: 1

-- clean up
ALTER SCHEMA store OWNER TO CURRENT_USER;
DROP SCHEMA store CASCADE;
DROP ROLE pgnotes_role_store_admin;
```

Note (my addition): changing a schema's owner does **not** change the owners of the tables inside it. Each table keeps its own owner. Also, renaming a schema breaks any SQL text that hard-codes the old name (app queries, `search_path` settings), but views and foreign keys keep working because Postgres stores them by internal id (OID), not by name.

**In short:** `ALTER SCHEMA ... RENAME TO` and `ALTER SCHEMA ... OWNER TO` change the folder's label and owner; the contents stay as they are.

---

## ===== Mini project: Multi-schema College Database =====

My own small project. One database, four schemas, each owned by a "department":

```
 college database
 ├── academics : students, courses, enrollments
 ├── finance   : fee_payments          (FK -> academics.students)
 ├── hostel    : rooms, allotments     (FK -> academics.students)
 └── reports   : views that join across all three
```

```sql
DROP SCHEMA IF EXISTS reports, hostel, finance, academics CASCADE;

CREATE SCHEMA academics;
CREATE SCHEMA finance;
CREATE SCHEMA hostel;
CREATE SCHEMA reports;

CREATE TABLE academics.students (
    student_id INT PRIMARY KEY,
    name       TEXT NOT NULL,
    branch     TEXT NOT NULL
);
CREATE TABLE academics.courses (
    course_id TEXT PRIMARY KEY,
    title     TEXT NOT NULL,
    fee       NUMERIC(8,2) NOT NULL
);
CREATE TABLE academics.enrollments (
    student_id INT  REFERENCES academics.students,
    course_id  TEXT REFERENCES academics.courses,
    PRIMARY KEY (student_id, course_id)
);
CREATE TABLE finance.fee_payments (
    payment_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    student_id INT REFERENCES academics.students,     -- FK across schemas
    amount     NUMERIC(8,2) NOT NULL CHECK (amount > 0),
    paid_on    DATE NOT NULL
);
CREATE TABLE hostel.rooms (
    room_no  TEXT PRIMARY KEY,
    capacity INT NOT NULL
);
CREATE TABLE hostel.allotments (
    student_id INT PRIMARY KEY REFERENCES academics.students,
    room_no    TEXT NOT NULL REFERENCES hostel.rooms
);

INSERT INTO academics.students VALUES
    (1, 'Asha', 'CSE'), (2, 'Ravi', 'ECE'), (3, 'Neha', 'CSE'),
    (4, 'Karan', 'ME'), (5, 'Dev', 'CSE');
INSERT INTO academics.courses VALUES
    ('DB101', 'Databases', 15000), ('OS201', 'Operating Systems', 12000), ('CN301', 'Networks', 10000);
INSERT INTO academics.enrollments VALUES
    (1,'DB101'), (1,'OS201'), (2,'CN301'), (3,'DB101'), (4,'OS201'), (5,'DB101'), (5,'CN301');
INSERT INTO finance.fee_payments (student_id, amount, paid_on) VALUES
    (1, 27000, '2026-07-01'), (2, 5000, '2026-07-03'), (3, 15000, '2026-07-05'),
    (5, 20000, '2026-07-09');
INSERT INTO hostel.rooms VALUES ('A-101', 2), ('A-102', 2), ('B-201', 1);
INSERT INTO hostel.allotments VALUES (1, 'A-101'), (3, 'A-101'), (4, 'B-201');

-- Q1. Fee due per student = course fees - paid (cross-schema join, LEFT JOIN for no payments)
WITH due AS (
    SELECT e.student_id, sum(c.fee) AS total_fee
    FROM academics.enrollments e JOIN academics.courses c USING (course_id)
    GROUP BY e.student_id
), paid AS (
    SELECT student_id, sum(amount) AS paid FROM finance.fee_payments GROUP BY student_id
)
SELECT s.name, d.total_fee, coalesce(p.paid, 0) AS paid,
       d.total_fee - coalesce(p.paid, 0) AS balance
FROM academics.students s
JOIN due d USING (student_id)
LEFT JOIN paid p USING (student_id)
ORDER BY balance DESC, s.name;
-- result:
--  name  | total_fee |   paid   | balance
-- -------+-----------+----------+----------
--  Karan |  12000.00 |        0 | 12000.00
--  Dev   |  25000.00 | 20000.00 |  5000.00
--  Ravi  |  10000.00 |  5000.00 |  5000.00
--  Asha  |  27000.00 | 27000.00 |     0.00
--  Neha  |  15000.00 | 15000.00 |     0.00

-- Q2. Who lives where (LEFT JOIN keeps day scholars)
SELECT s.name, coalesce(a.room_no, 'day scholar') AS room
FROM academics.students s
LEFT JOIN hostel.allotments a USING (student_id)
ORDER BY s.student_id;
-- result:
--  name  |    room
-- -------+-------------
--  Asha  | A-101
--  Ravi  | day scholar
--  Neha  | A-101
--  Karan | B-201
--  Dev   | day scholar

-- Q3. Room occupancy, including empty rooms
SELECT r.room_no, r.capacity, count(a.student_id) AS occupied,
       r.capacity - count(a.student_id) AS free_beds
FROM hostel.rooms r
LEFT JOIN hostel.allotments a USING (room_no)
GROUP BY r.room_no, r.capacity
ORDER BY r.room_no;
-- result:
--  room_no | capacity | occupied | free_beds
-- ---------+----------+----------+-----------
--  A-101   |        2 |        2 |         0
--  A-102   |        2 |        0 |         2
--  B-201   |        1 |        1 |         0

-- Q4. Roommates (self join on allotments)
SELECT a1.room_no, s1.name AS student_1, s2.name AS student_2
FROM hostel.allotments a1
JOIN hostel.allotments a2 ON a1.room_no = a2.room_no AND a1.student_id < a2.student_id
JOIN academics.students s1 ON s1.student_id = a1.student_id
JOIN academics.students s2 ON s2.student_id = a2.student_id;
-- result:
--  room_no | student_1 | student_2
-- ---------+-----------+-----------
--  A-101   | Asha      | Neha

-- Q5. A report view in its own schema, read through search_path
CREATE VIEW reports.branch_summary AS
SELECT s.branch,
       count(DISTINCT s.student_id)            AS students,
       count(DISTINCT a.student_id)            AS in_hostel,
       coalesce(sum(DISTINCT p.amount), 0)     AS fees_collected
FROM academics.students s
LEFT JOIN hostel.allotments a  USING (student_id)
LEFT JOIN finance.fee_payments p USING (student_id)
GROUP BY s.branch;

SET search_path TO reports, public;
SELECT * FROM branch_summary ORDER BY branch;   -- no schema prefix needed
-- result:
--  branch | students | in_hostel | fees_collected
-- --------+----------+-----------+----------------
--  CSE    |        3 |         2 |       62000.00
--  ECE    |        1 |         0 |        5000.00
--  ME     |        1 |         1 |              0
RESET search_path;

-- Q6. How many students in each course have paid something (chain of LEFT JOINs)
SELECT c.course_id, count(DISTINCT p.student_id) AS paying_students
FROM academics.courses c
LEFT JOIN academics.enrollments e USING (course_id)
LEFT JOIN finance.fee_payments p USING (student_id)
GROUP BY c.course_id
ORDER BY c.course_id;
-- result:
--  course_id | paying_students
-- -----------+-----------------
--  CN301     |               2
--  DB101     |               3
--  OS201     |               1

-- Q7. Inventory of the project: tables per schema from the catalog
SELECT table_schema, count(*) AS tables
FROM information_schema.tables
WHERE table_schema IN ('academics', 'finance', 'hostel', 'reports')
GROUP BY table_schema
ORDER BY table_schema;
-- result:
--  table_schema | tables
-- --------------+--------
--  academics    |      3
--  finance      |      1
--  hostel       |      2
--  reports      |      1      (views count as tables here)

-- Q8. Move the old fee table to an archive schema without copying data
CREATE SCHEMA IF NOT EXISTS archive;
ALTER TABLE finance.fee_payments SET SCHEMA archive;
SELECT count(*) AS archived_rows FROM archive.fee_payments;
-- result: 4

-- clean up
DROP SCHEMA reports, hostel, finance, archive, academics CASCADE;
```

Note on Q5: `sum(DISTINCT p.amount)` works here only because no two payments in the same branch have the same amount. In real reports, aggregate each table first (as in Q1) to avoid double counting after joins.

---

### Practice questions

1. Table `a` has 4 rows, table `b` has 3 rows, and exactly 2 rows match one-to-one. How many rows do INNER, LEFT, RIGHT and FULL joins return?
<details><summary>Answer</summary>

- INNER: 2 (only matches)
- LEFT: 4 (2 matches + 2 unmatched from `a`)
- RIGHT: 3 (2 matches + 1 unmatched from `b`)
- FULL: 5 (2 matches + 2 from `a` + 1 from `b`)
</details>

2. Write a query that lists students who have **no** enrollment, using a LEFT JOIN.
<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS enrollments CASCADE;
DROP TABLE IF EXISTS students CASCADE;
CREATE TABLE students (student_id INT PRIMARY KEY, student_name TEXT);
CREATE TABLE enrollments (enroll_id INT PRIMARY KEY, student_id INT, course_id TEXT);
INSERT INTO students VALUES (1,'Asha'), (2,'Ravi'), (3,'Neha');
INSERT INTO enrollments VALUES (11,1,'DBMS');

SELECT s.student_name
FROM students s
LEFT JOIN enrollments e ON e.student_id = s.student_id
WHERE e.enroll_id IS NULL
ORDER BY s.student_name;
-- result: Neha, Ravi
```
</details>

3. `search_path` is `term2, term1, public`. Both `term1` and `term2` have a table `timetable`. Which one does `SELECT * FROM timetable` read, and where does `CREATE TABLE x (...)` put the new table?
<details><summary>Answer</summary>

Both go to `term2`, the first schema in the path. The lookup picks the first schema that has a `timetable`, and new objects go into the first existing schema in the path (`current_schema()`).
</details>

4. `DROP SCHEMA shop;` fails. Give two ways to remove it and say which one is safer.
<details><summary>Answer</summary>

(a) Drop or move the objects inside first, then `DROP SCHEMA shop;` (safer, you see exactly what goes). (b) `DROP SCHEMA shop CASCADE;` removes everything inside and anything that depends on it, in one go. Run `\dt shop.*` before using CASCADE.
</details>

### One line to remember
**Joins put related rows side by side (INNER = matches only, LEFT/RIGHT/FULL = keep the unmatched side(s), SELF = a table with itself), and schemas are folders inside a database that Postgres searches in `search_path` order, starting with `public` by default.**

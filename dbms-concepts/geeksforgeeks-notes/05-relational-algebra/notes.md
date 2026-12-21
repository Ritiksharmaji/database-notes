# Relational Algebra and Calculus
> Source topics: GeeksforGeeks DBMS tutorial, section 5. Notes are in my own words.

## ===== Introduction to Relational Algebra =====
**Relational algebra** is a formal, mathematical **query language** for relational databases. You give it one or two tables (relations) as input, and you get **a new table** as output.

- It is the **theory behind SQL**. Most SQL queries can be translated into relational algebra steps.
- It is **procedural**: you say **which operations to apply and in what order**.
- Knowing it helps you **understand and optimize** queries. The query optimizer inside a DBMS works on a relational-algebra-like tree. (my addition: this tree is what `EXPLAIN` shows you in Postgres.)

### Key terms
| Term | Meaning | Example (my own) |
|---|---|---|
| **Relation** | A table with a unique name, made of rows and columns | `student` |
| **Tuple** | One row = one record, one value per attribute | `(1, Asha, Pune, 20)` |
| **Attribute** | One column = one property | `name`, `city`, `age` |
| **Domain** | The set of allowed values for an attribute | `age` is a positive integer, `city` is text |

### Groups of operators
| Group | Operators | Note |
|---|---|---|
| **Basic (fundamental)** | Selection σ, Projection π, Union ∪, Set difference −, Cartesian product ×, Rename ρ | Cannot be built from the others |
| **Derived (extended)** | Join ⋈ (theta, equi, natural, outer), Intersection ∩, Division ÷ | Can be written using the basic ones |

**Unary** operators work on one relation (σ, π, ρ). **Binary** operators work on two relations (∪, −, ×, ⋈, ∩, ÷).

### My sample tables for this file
```
student                                 staff
+------+-------+--------+-----+         +--------+-------+--------+-----+
| roll | name  | city   | age |         | emp_no | name  | city   | age |
+------+-------+--------+-----+         +--------+-------+--------+-----+
|  1   | Asha  | Pune   | 20  |         |   1    | Asha  | Pune   | 20  |
|  2   | Ravi  | Delhi  | 18  |         |   5    | Meera | Pune   | 35  |
|  3   | Neha  | Pune   | 22  |         |   4    | Karan | Mumbai | 21  |
|  4   | Karan | Mumbai | 21  |         +--------+-------+--------+-----+
+------+-------+--------+-----+
```
(Asha and Karan are students who also work part-time as staff.)

**In short:** relational algebra = a small set of table-in, table-out operators. SQL is built on top of it.

## ===== Basic Operators in Relational Algebra =====

### 1. Selection (σ) — pick rows
- **Selection** keeps only the **rows (tuples)** that satisfy a condition.
- It does **not** change the columns. All columns stay.
- Notation: `σ condition (Relation)`.
- The condition can use `=, ≠, <, >, ≤, ≥` and join conditions with `∧` (AND), `∨` (OR), `¬` (NOT).
- If you only want some columns of the selected rows, wrap it in a projection: `π name, age (σ age > 18 (student))`.

```
σ age > 18 (student)

Result:
roll | name  | city   | age
  1  | Asha  | Pune   | 20
  3  | Neha  | Pune   | 22
  4  | Karan | Mumbai | 21        (Ravi, age 18, is dropped)
```

Same thing in SQL — selection is the `WHERE` clause:
```sql
DROP TABLE IF EXISTS student CASCADE;
CREATE TABLE student (roll int PRIMARY KEY, name text, city text, age int);
INSERT INTO student VALUES
  (1,'Asha','Pune',20), (2,'Ravi','Delhi',18), (3,'Neha','Pune',22), (4,'Karan','Mumbai',21);

-- σ age > 18 (student)
SELECT * FROM student WHERE age > 18 ORDER BY roll;
-- result:
--  roll | name  |  city  | age
--     1 | Asha  | Pune   |  20
--     3 | Neha  | Pune   |  22
--     4 | Karan | Mumbai |  21

-- π name, age (σ age > 18 ∧ city = 'Pune' (student))
SELECT name, age FROM student WHERE age > 18 AND city = 'Pune' ORDER BY name;
-- result:
--  name | age
--  Asha |  20
--  Neha |  22
```
(my addition) Selection is **commutative**: `σ c1 (σ c2 (R)) = σ c2 (σ c1 (R)) = σ c1 ∧ c2 (R)`. The optimizer uses this to push filters down early.

### 2. Projection (π) — pick columns
- **Projection** keeps only the **columns** you list and drops the rest.
- Because a relation is a **set**, projection **removes duplicate rows** automatically.
- Notation: `π col1, col2, ... (Relation)`.

```
π roll, name (student)          π city (student)

roll | name                     city
  1  | Asha                     Pune
  2  | Ravi                     Delhi
  3  | Neha                     Mumbai        (Pune appears only once)
  4  | Karan
```

```sql
DROP TABLE IF EXISTS student CASCADE;
CREATE TABLE student (roll int PRIMARY KEY, name text, city text, age int);
INSERT INTO student VALUES
  (1,'Asha','Pune',20), (2,'Ravi','Delhi',18), (3,'Neha','Pune',22), (4,'Karan','Mumbai',21);

-- π roll, name (student)
SELECT roll, name FROM student ORDER BY roll;
-- result: (1,Asha) (2,Ravi) (3,Neha) (4,Karan)

-- π city (student): SQL keeps duplicates unless you write DISTINCT
SELECT city FROM student ORDER BY city;           -- Delhi, Mumbai, Pune, Pune   (4 rows)
SELECT DISTINCT city FROM student ORDER BY city;  -- Delhi, Mumbai, Pune         (3 rows)
```
(my addition) **SQL works on bags (multisets), not sets.** So a plain `SELECT col` can return duplicates. To get true relational projection, use `SELECT DISTINCT`.

### 3. Union (∪)
- `R ∪ S` returns every tuple that is in R **or** in S (or both). Common tuples appear **only once**.
- **Union compatibility** is required:
  1. R and S have the **same number of attributes**.
  2. The matching attributes come from the **same domain** (same type).
- Example question: *"Who is a student or a staff member?"* The column names differ (`roll` vs `emp_no`), so we first **rename** staff's column to line them up.

```
student ∪ ρ (roll, name, city, age) (staff)

roll | name  | city   | age
  1  | Asha  | Pune   | 20        (in both, shown once)
  2  | Ravi  | Delhi  | 18
  3  | Neha  | Pune   | 22
  4  | Karan | Mumbai | 21        (in both, shown once)
  5  | Meera | Pune   | 35
```

```sql
DROP TABLE IF EXISTS student CASCADE;
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE student (roll int PRIMARY KEY, name text, city text, age int);
CREATE TABLE staff   (emp_no int PRIMARY KEY, name text, city text, age int);
INSERT INTO student VALUES
  (1,'Asha','Pune',20), (2,'Ravi','Delhi',18), (3,'Neha','Pune',22), (4,'Karan','Mumbai',21);
INSERT INTO staff VALUES (1,'Asha','Pune',20), (5,'Meera','Pune',35), (4,'Karan','Mumbai',21);

-- student ∪ staff   (UNION removes duplicates, like ∪)
SELECT roll, name, city, age FROM student
UNION
SELECT emp_no AS roll, name, city, age FROM staff
ORDER BY roll;
-- result:
--  roll | name  |  city  | age
--     1 | Asha  | Pune   |  20
--     2 | Ravi  | Delhi  |  18
--     3 | Neha  | Pune   |  22
--     4 | Karan | Mumbai |  21
--     5 | Meera | Pune   |  35
```
(my addition) `UNION ALL` keeps duplicates and is faster because it skips the duplicate check.

### 4. Set Difference (−)
- `R − S` returns tuples that are in R but **not** in S.
- Needs **union compatibility**, the same as union.
- **Order matters**: `R − S` is usually **not** equal to `S − R`.

```
student − ρ (roll, name, city, age) (staff)        "students who are not staff"

roll | name | city  | age
  2  | Ravi | Delhi | 18
  3  | Neha | Pune  | 22

ρ (roll, name, city, age) (staff) − student        "staff who are not students"

roll | name  | city | age
  5  | Meera | Pune | 35
```

```sql
DROP TABLE IF EXISTS student CASCADE;
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE student (roll int PRIMARY KEY, name text, city text, age int);
CREATE TABLE staff   (emp_no int PRIMARY KEY, name text, city text, age int);
INSERT INTO student VALUES
  (1,'Asha','Pune',20), (2,'Ravi','Delhi',18), (3,'Neha','Pune',22), (4,'Karan','Mumbai',21);
INSERT INTO staff VALUES (1,'Asha','Pune',20), (5,'Meera','Pune',35), (4,'Karan','Mumbai',21);

-- student − staff   (SQL keyword: EXCEPT; Oracle calls it MINUS)
SELECT roll, name, city, age FROM student
EXCEPT
SELECT emp_no, name, city, age FROM staff
ORDER BY roll;
-- result: (2,Ravi,Delhi,18) (3,Neha,Pune,22)

-- staff − student
SELECT emp_no, name, city, age FROM staff
EXCEPT
SELECT roll, name, city, age FROM student;
-- result: (5,Meera,Pune,35)
```

### 5. Cartesian Product (×)
- `R × S` pairs **every row of R with every row of S**.
- Result columns = columns of R **followed by** columns of S.
- If R has **n** rows and S has **m** rows, `R × S` has **n × m** rows.
- If both tables have a column with the same name, we tell them apart with the table name (`student.roll`, `sport.roll`).
- On its own it is rarely useful. It is the **base of every join**: join = product + selection.

My extra table:
```
sport
roll | game
  1  | Chess
  2  | Cricket
  2  | Tennis
```

```
student × sport   →  4 rows × 3 rows = 12 rows

student.roll | name | ... | sport.roll | game
     1       | Asha | ... |     1      | Chess
     1       | Asha | ... |     2      | Cricket
     1       | Asha | ... |     2      | Tennis
     2       | Ravi | ... |     1      | Chess
    ...  (12 rows in total)
```

```sql
DROP TABLE IF EXISTS student CASCADE;
DROP TABLE IF EXISTS sport CASCADE;
CREATE TABLE student (roll int PRIMARY KEY, name text, city text, age int);
CREATE TABLE sport (roll int, game text);
INSERT INTO student VALUES
  (1,'Asha','Pune',20), (2,'Ravi','Delhi',18), (3,'Neha','Pune',22), (4,'Karan','Mumbai',21);
INSERT INTO sport VALUES (1,'Chess'), (2,'Cricket'), (2,'Tennis');

-- student × sport
SELECT count(*) FROM student CROSS JOIN sport;
-- result: 12

-- first few rows; note both roll columns are kept
SELECT s.roll AS s_roll, s.name, sp.roll AS sp_roll, sp.game
FROM student s CROSS JOIN sport sp
ORDER BY s.roll, sp.game
LIMIT 4;
-- result:
--  s_roll | name | sp_roll |  game
--       1 | Asha |       1 | Chess
--       1 | Asha |       2 | Cricket
--       1 | Asha |       2 | Tennis
--       2 | Ravi |       1 | Chess
```

### 6. Rename (ρ)
- **Rename** gives a new (temporary) name to a **relation**, to its **attributes**, or to the **result of an expression**.
- It is unary. It is used to avoid name clashes (for example, joining a table with itself) and to save a result for later steps.
- Common notations:
  - `ρ new_name (R)` — rename the relation.
  - `ρ new_name (A1, A2, ...) (R)` — rename the relation and its attributes.
  - `ρ new/old (R)` — rename one attribute, e.g. `ρ student_name/name (student)`.

```
ρ pune_kids (π roll, name (σ city = 'Pune' (student)))

pune_kids
roll | name
  1  | Asha
  3  | Neha
```

```sql
DROP TABLE IF EXISTS student CASCADE;
CREATE TABLE student (roll int PRIMARY KEY, name text, city text, age int);
INSERT INTO student VALUES
  (1,'Asha','Pune',20), (2,'Ravi','Delhi',18), (3,'Neha','Pune',22), (4,'Karan','Mumbai',21);

-- ρ pune_kids (π roll, name (σ city='Pune' (student)))  → a named subquery / CTE
WITH pune_kids AS (
  SELECT roll, name FROM student WHERE city = 'Pune'
)
SELECT * FROM pune_kids ORDER BY roll;
-- result: (1,Asha) (3,Neha)

-- ρ student_name/name (student) → column alias; ρ s1, s2 → table aliases for a self-join
SELECT s1.name AS student_name, s2.name AS same_city_friend
FROM student s1 JOIN student s2 ON s1.city = s2.city AND s1.roll < s2.roll;
-- result:
--  student_name | same_city_friend
--  Asha         | Neha
```

**In short:** σ filters rows, π keeps columns, ∪ and − are set operations that need union compatibility, × pairs everything, ρ renames.

## ===== Extended (Derived) Operators =====
These operators are called **derived** because each one can be rewritten using only the basic operators. They exist because they make common queries short.

My two small tables for this part (shape: `R(A, B)` and `S(B, C)`):
```
emp                          dept
+--------+-------+------+    +------+-----------+
| emp_id | name  | dept |    | dept | dept_name |
+--------+-------+------+    +------+-----------+
|   1    | Asha  |  10  |    |  10  | Sales     |
|   2    | Ravi  |  20  |    |  20  | IT        |
|   3    | Neha  |  40  |    |  30  | HR        |
+--------+-------+------+    +------+-----------+
```
Neha's dept 40 does not exist in `dept`. Dept 30 (HR) has no employee.

### Join (⋈)
A **join** combines rows from two tables using a related column. There are two families: **inner** and **outer**.

#### Inner joins — only matching rows survive
**1. Theta (conditional) join `R ⋈θ S`**
- Joins on **any condition** θ using `<, >, ≤, ≥, =, ≠`.
- Definition: `R ⋈θ S = σ θ (R × S)`.

```
emp ⋈ (emp.dept = dept.dept ∧ emp.emp_id > 1) dept

emp_id | name | emp.dept | dept.dept | dept_name
   2   | Ravi |    20    |    20     | IT
```

**2. Equi join**
- A theta join where the condition uses **only `=`**.
- Both join columns appear in the result (they hold equal values).

```
emp ⋈ (emp.dept = dept.dept) dept

emp_id | name | emp.dept | dept.dept | dept_name
   1   | Asha |    10    |    10     | Sales
   2   | Ravi |    20    |    20     | IT
```

**3. Natural join `R ⋈ S`**
- Joins automatically on **all columns with the same name** (here `dept`).
- No condition is written.
- The common column appears **only once**.
- Definition: `R ⋈ S = π (all distinct columns) (σ R.dept = S.dept (R × S))`.

```
emp ⋈ dept

emp_id | name | dept | dept_name
   1   | Asha |  10  | Sales
   2   | Ravi |  20  | IT
```

```sql
DROP TABLE IF EXISTS emp CASCADE;
DROP TABLE IF EXISTS dept CASCADE;
CREATE TABLE dept (dept int PRIMARY KEY, dept_name text);
CREATE TABLE emp  (emp_id int PRIMARY KEY, name text, dept int);
INSERT INTO dept VALUES (10,'Sales'), (20,'IT'), (30,'HR');
INSERT INTO emp  VALUES (1,'Asha',10), (2,'Ravi',20), (3,'Neha',40);

-- Theta join: emp ⋈ (emp.dept = dept.dept ∧ emp.emp_id > 1) dept
SELECT e.emp_id, e.name, e.dept AS e_dept, d.dept AS d_dept, d.dept_name
FROM emp e JOIN dept d ON e.dept = d.dept AND e.emp_id > 1;
-- result:
--  emp_id | name | e_dept | d_dept | dept_name
--       2 | Ravi |     20 |     20 | IT

-- Equi join: emp ⋈ (emp.dept = dept.dept) dept   (both dept columns kept)
SELECT e.emp_id, e.name, e.dept AS e_dept, d.dept AS d_dept, d.dept_name
FROM emp e JOIN dept d ON e.dept = d.dept
ORDER BY e.emp_id;
-- result:
--  emp_id | name | e_dept | d_dept | dept_name
--       1 | Asha |     10 |     10 | Sales
--       2 | Ravi |     20 |     20 | IT

-- Natural join: emp ⋈ dept   (dept column appears once, listed first)
SELECT * FROM emp NATURAL JOIN dept ORDER BY emp_id;
-- result:
--  dept | emp_id | name | dept_name
--    10 |      1 | Asha | Sales
--    20 |      2 | Ravi | IT
```
(my addition) In real code, avoid `NATURAL JOIN`. If someone later adds a column with the same name (like `created_at`) to both tables, the join silently changes. Prefer `JOIN ... USING (dept)` or `ON`.

#### Outer joins — keep unmatched rows, fill with NULL
| Operator | Symbol | Keeps all rows of |
|---|---|---|
| **Left outer join** | `R ⟕ S` | the left table |
| **Right outer join** | `R ⟖ S` | the right table |
| **Full outer join** | `R ⟗ S` | both tables |

```
emp ⟕ dept                         emp ⟖ dept                          emp ⟗ dept
emp_id|name|dept|dept_name         emp_id|name|dept|dept_name          emp_id|name|dept|dept_name
  1   |Asha| 10 |Sales               1   |Asha| 10 |Sales                1   |Asha| 10 |Sales
  2   |Ravi| 20 |IT                  2   |Ravi| 20 |IT                   2   |Ravi| 20 |IT
  3   |Neha| 40 |NULL              NULL  |NULL| 30 |HR                   3   |Neha| 40 |NULL
                                                                       NULL  |NULL| 30 |HR
```

```sql
DROP TABLE IF EXISTS emp CASCADE;
DROP TABLE IF EXISTS dept CASCADE;
CREATE TABLE dept (dept int PRIMARY KEY, dept_name text);
CREATE TABLE emp  (emp_id int PRIMARY KEY, name text, dept int);
INSERT INTO dept VALUES (10,'Sales'), (20,'IT'), (30,'HR');
INSERT INTO emp  VALUES (1,'Asha',10), (2,'Ravi',20), (3,'Neha',40);

-- emp ⟕ dept
SELECT e.emp_id, e.name, e.dept, d.dept_name
FROM emp e LEFT JOIN dept d ON e.dept = d.dept ORDER BY e.emp_id;
-- result:
--  emp_id | name | dept | dept_name
--       1 | Asha |   10 | Sales
--       2 | Ravi |   20 | IT
--       3 | Neha |   40 |              <- NULL dept_name

-- emp ⟖ dept
SELECT e.emp_id, e.name, d.dept, d.dept_name
FROM emp e RIGHT JOIN dept d ON e.dept = d.dept ORDER BY d.dept;
-- result:
--  emp_id | name | dept | dept_name
--       1 | Asha |   10 | Sales
--       2 | Ravi |   20 | IT
--         |      |   30 | HR           <- NULL emp_id, name

-- emp ⟗ dept
SELECT e.emp_id, e.name, COALESCE(e.dept, d.dept) AS dept, d.dept_name
FROM emp e FULL JOIN dept d ON e.dept = d.dept ORDER BY 3;
-- result:
--  emp_id | name | dept | dept_name
--       1 | Asha |   10 | Sales
--       2 | Ravi |   20 | IT
--         |      |   30 | HR
--       3 | Neha |   40 |
```

### Intersection (∩)
- `R ∩ S` returns tuples that are in **both** R and S.
- Needs **union compatibility** (same number of attributes, same domains — in practice the same schema).
- It is derived: `R ∩ S = R − (R − S)`.

```
π name (student) ∩ π name (staff)

name
Asha
Karan
```

```sql
DROP TABLE IF EXISTS student CASCADE;
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE student (roll int PRIMARY KEY, name text, city text, age int);
CREATE TABLE staff   (emp_no int PRIMARY KEY, name text, city text, age int);
INSERT INTO student VALUES
  (1,'Asha','Pune',20), (2,'Ravi','Delhi',18), (3,'Neha','Pune',22), (4,'Karan','Mumbai',21);
INSERT INTO staff VALUES (1,'Asha','Pune',20), (5,'Meera','Pune',35), (4,'Karan','Mumbai',21);

-- π name (student) ∩ π name (staff)
SELECT name FROM student
INTERSECT
SELECT name FROM staff
ORDER BY name;
-- result: Asha, Karan

-- same answer using only "minus": R − (R − S)
SELECT name FROM student
EXCEPT
(SELECT name FROM student EXCEPT SELECT name FROM staff)
ORDER BY name;
-- result: Asha, Karan
```

### Division (÷)
- Division answers **"for all"** questions: *"Which students are enrolled in **every** course?"*
- For `R ÷ S`:
  1. The attributes of S must be a **proper subset** of the attributes of R.
  2. The result has the attributes of R that are **not** in S.
  3. A value is in the result if it is paired in R with **every** tuple of S.

```
enrolled (student, course)          course (course)
Asha  | DBMS                        DBMS
Asha  | OS                          OS
Ravi  | DBMS
Neha  | DBMS
Neha  | OS
Neha  | CN
Karan | OS

enrolled ÷ course  =  { Asha, Neha }
```
Ravi misses OS, Karan misses DBMS. Neha also has CN, but that does not matter — she covers **all** courses in `course`.

**How to build ÷ from basic operators** (let X = the result attributes, here `student`):
```
Step 1:  all_pairs  = π student (enrolled) × course          every student paired with every course
Step 2:  missing    = all_pairs − enrolled                    pairs that SHOULD exist but do not
Step 3:  failed     = π student (missing)                     students who miss at least one course
Step 4:  answer     = π student (enrolled) − failed

enrolled ÷ course = π student (enrolled) − π student ((π student (enrolled) × course) − enrolled)
```

Worked:
```
Step 1 all_pairs: Asha-DBMS, Asha-OS, Ravi-DBMS, Ravi-OS, Neha-DBMS, Neha-OS, Karan-DBMS, Karan-OS
Step 2 missing:   Ravi-OS, Karan-DBMS
Step 3 failed:    Ravi, Karan
Step 4 answer:    {Asha, Ravi, Neha, Karan} − {Ravi, Karan} = {Asha, Neha}
```

SQL has no `DIVIDE` keyword. The classic way is a **double NOT EXISTS**: *"find students for whom there is **no** course that they are **not** enrolled in"*.
```sql
DROP TABLE IF EXISTS enrolled CASCADE;
DROP TABLE IF EXISTS course CASCADE;
CREATE TABLE course   (course text PRIMARY KEY);
CREATE TABLE enrolled (student text, course text);
INSERT INTO course VALUES ('DBMS'), ('OS');
INSERT INTO enrolled VALUES
  ('Asha','DBMS'), ('Asha','OS'), ('Ravi','DBMS'),
  ('Neha','DBMS'), ('Neha','OS'), ('Neha','CN'), ('Karan','OS');

-- enrolled ÷ course  using NOT EXISTS ... NOT EXISTS
SELECT DISTINCT e.student
FROM enrolled e
WHERE NOT EXISTS (                 -- there is no course c ...
  SELECT 1 FROM course c
  WHERE NOT EXISTS (               -- ... that this student is NOT enrolled in
    SELECT 1 FROM enrolled e2
    WHERE e2.student = e.student AND e2.course = c.course
  )
)
ORDER BY e.student;
-- result: Asha, Neha

-- the 4-step algebra version, written with EXCEPT and CROSS JOIN
SELECT student FROM enrolled
EXCEPT
SELECT student FROM (
  SELECT e.student, c.course FROM (SELECT DISTINCT student FROM enrolled) e CROSS JOIN course c
  EXCEPT
  SELECT student, course FROM enrolled
) AS missing
ORDER BY student;
-- result: Asha, Neha

-- (my addition) counting version: student's matching-course count = total course count
SELECT e.student
FROM enrolled e JOIN course c ON c.course = e.course
GROUP BY e.student
HAVING count(DISTINCT e.course) = (SELECT count(*) FROM course)
ORDER BY e.student;
-- result: Asha, Neha
```

**In short:** joins = product + selection (+ projection for natural join); outer joins keep unmatched rows with NULL; ∩ = common rows; ÷ = "related to **all**".

## ===== Inner Join vs Outer Join =====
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

### Inner Join (also called simple join)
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

### Outer Join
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

### How to use outer joins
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

### Comparison table
| Point | Inner Join | Outer Join |
|---|---|---|
| Rows returned | Only rows that match in both tables | Matching rows + unmatched rows |
| When to use | You need only related data | You need all data, matched or not |
| Types | One kind | Three: LEFT, RIGHT, FULL |
| Unmatched data | Dropped | Kept, with NULLs filled in |

**One line to remember:** inner = intersection of matches; outer = matches **plus** the leftovers, padded with NULL.

## ===== Join Operation vs Nested Query =====
Normalization splits data across many tables. To get useful answers, we must bring the data back together. SQL gives two tools: **joins** and **nested queries (subqueries)**. Both can combine and filter data, but they differ in **speed, readability and best use**.

### Why each is used
**Joins**
- Combine rows of several tables on a shared key column.
- Return **one result set** with columns from all the tables.
- Work best when the relationships are clear and the join columns are **indexed**.

**Nested queries (subqueries)**
- A query **inside** another query.
- Logically, the **inner query runs first** and the outer query uses its result.
- Good for filtering on **computed values** (like an average) or conditions that are awkward as a join.

### Performance comparison
| Point | Joins | Subqueries |
|---|---|---|
| Local (single-server) DB | About the same speed | About the same speed |
| Distributed DB | Can be slow if whole tables must be shipped between nodes | Often better: each node sends back only what is needed |
| MySQL (older versions) | Uses indexes well; fast on big data | A correlated inner query may run once **per outer row** → slow |
| Optimizer support | Very well optimized in almost every RDBMS | Many optimizers **rewrite subqueries into joins** internally |
| Predictability | More predictable speed | Speed depends more on the query and the engine |

### Readability and design
- **Joins**: fast on large data, natural for indexed relational data, but hard to read when many tables are chained.
- **Subqueries**: easier to read and maintain. They allow **bottom-up design**: write the inner query (a small data set) first, then refine it with the outer query.

### Example
Tables (my own):
```
person                  address
id | name               id | city
 1 | Asha                1 | Pune
 2 | Ravi                2 | Delhi
 3 | Neha                4 | Goa
```

```sql
DROP TABLE IF EXISTS person CASCADE;
DROP TABLE IF EXISTS address CASCADE;
CREATE TABLE person  (id int PRIMARY KEY, name text);
CREATE TABLE address (id int PRIMARY KEY, city text);
INSERT INTO person  VALUES (1,'Asha'), (2,'Ravi'), (3,'Neha');
INSERT INTO address VALUES (1,'Pune'), (2,'Delhi'), (4,'Goa');

-- JOIN: name + city of people who have an address
SELECT p.name, a.city
FROM person p JOIN address a ON p.id = a.id
ORDER BY p.id;
-- result:
--  name | city
--  Asha | Pune
--  Ravi | Delhi
-- Neha (id 3) has no address and id 4 has no person, so both are left out.

-- NESTED QUERY: names of people who have an address
SELECT name FROM person
WHERE id IN (SELECT id FROM address)
ORDER BY id;
-- result: Asha, Ravi
-- Step 1: inner query gives ids {1, 2, 4}
-- Step 2: outer query keeps persons whose id is in that set → Asha, Ravi
```
Note: the join can show columns from **both** tables (city). The subquery version can only show columns of the **outer** table.

(my addition) In Postgres, `WHERE id IN (subquery)` is planned as a **semi-join**, so it is usually as fast as the join. Run `EXPLAIN` to see "Hash Semi Join" or similar.

### When to use which
| Use a **join** when | Use a **subquery** when |
|---|---|
| You combine several tables by their relationships | You filter on a calculated value or on another query's result |
| You need columns from more than one table | Nesting makes the logic easier to read |
| Performance on large data matters | You only need a small subset from remote/distributed nodes |
| The DBMS has good join algorithms | The condition is like "greater than the average" |

**Rule of thumb:** joins are usually faster on big data; subqueries are more flexible for complex conditions and small data.

## ===== Relational Calculus and Tuple Relational Calculus (TRC) =====
**Relational calculus** is a **non-procedural (declarative)** query language. You describe **what** you want, not **how** to get it. Queries are written as **logical formulas** (first-order predicate logic).

| | Relational Algebra | Relational Calculus |
|---|---|---|
| Style | Procedural — "how" | Non-procedural — "what" |
| Written as | Sequence of operators | Logical formula |

Two kinds of relational calculus:
1. **Tuple Relational Calculus (TRC)** — variables stand for **whole rows (tuples)**.
2. **Domain Relational Calculus (DRC)** — variables stand for **single column values (domains)**.

### TRC syntax
```
{ t | P(t) }

t    = tuple variable (a placeholder for one row)
P(t) = predicate: the condition the row must satisfy
{ }  = "the set of all t such that P(t) is true"
```
- `t ∈ R` or `R(t)` means "t is a row of relation R".
- `t.A` or `t[A]` means "the value of attribute A in row t".

**Logical connectives:** `∧` (AND), `∨` (OR), `¬` (NOT), and `⇒` (implies, my addition).

**Quantifiers:**
| Quantifier | Written | Meaning |
|---|---|---|
| **Existential** | `∃ t ∈ r (Q(t))` | there is **at least one** row t in r for which Q(t) is true |
| **Universal** | `∀ t ∈ r (Q(t))` | Q(t) is true for **every** row t in r |

A variable bound by ∃ or ∀ is a **bound variable**; the result variable t is **free** (my addition).

### Simple example
```
employee(emp_id, name, salary, dept_id)

Names of employees earning more than 60000:
{ t.name | employee(t) ∧ t.salary > 60000 }
```
Read it as: *"give me t.name for every row t of employee where salary > 60000."*

### DRC form (for contrast)
```
{ <a1, a2, ..., an> | P(a1, a2, ..., an) }

Same query in DRC:
{ <n> | ∃ i, s, d ( <i, n, s, d> ∈ employee ∧ s > 60000 ) }
```
In DRC you list the **column values** you return, one variable per column.

### Worked examples on a bank database (my own data)
```
customer(cname, city)          loan(loan_no, branch, amount)       borrower(cname, loan_no)
Asha   | Pune                  L1 | Andheri | 15000                Asha  | L1
Ravi   | Delhi                 L2 | Kothrud |  8000                Ravi  | L2
Neha   | Pune                  L3 | Andheri | 25000                Neha  | L3
Karan  | Mumbai                L4 | Kothrud | 12000                Asha  | L4

account(acc_no, branch, balance)     depositor(cname, acc_no)
A1 | Andheri | 5000                  Asha  | A1
A2 | Kothrud | 9000                  Karan | A2
A3 | Andheri | 2000                  Neha  | A3
```

**Example 1 — full rows of loans of 10000 or more**
```
{ t | t ∈ loan ∧ t[amount] ≥ 10000 }
→ (L1, Andheri, 15000), (L3, Andheri, 25000), (L4, Kothrud, 12000)
```

**Example 2 — only the loan numbers**
```
{ t | ∃ s ∈ loan ( t[loan_no] = s[loan_no] ∧ s[amount] ≥ 10000 ) }
short form often seen:  { t[loan_no] | t ∈ loan ∧ t[amount] ≥ 10000 }
→ L1, L3, L4
```

**Example 3 — customers who have both a loan and an account**
```
{ t | ∃ b ∈ borrower ( t[cname] = b[cname] )
    ∧ ∃ d ∈ depositor ( t[cname] = d[cname] ) }
→ Asha, Neha
```

**Example 4 — customers with a loan at the Andheri branch** (needs a join between borrower and loan inside ∃)
```
{ t | ∃ b ∈ borrower ( t[cname] = b[cname]
        ∧ ∃ l ∈ loan ( l[loan_no] = b[loan_no] ∧ l[branch] = 'Andheri' ) ) }
→ Asha (L1), Neha (L3)
```

**Example 5 (my addition) — universal quantifier: borrowers whose loans are ALL 10000 or more**
```
{ t | t ∈ customer ∧ ∃ b ∈ borrower ( b[cname] = t[cname] )
    ∧ ∀ b ∈ borrower ( b[cname] = t[cname] ⇒ ∃ l ∈ loan ( l[loan_no] = b[loan_no] ∧ l[amount] ≥ 10000 ) ) }
→ Asha (L1, L4 both ≥ 10000), Neha (L3).   Ravi fails (L2 = 8000).
```
SQL has no `∀`, so we write `∀ x (P)` as `¬ ∃ x (¬ P)` → `NOT EXISTS (... NOT ...)`.

The same five queries in SQL (SQL is closest to TRC: `FROM loan t` declares a tuple variable):
```sql
DROP TABLE IF EXISTS customer CASCADE;
DROP TABLE IF EXISTS loan CASCADE;
DROP TABLE IF EXISTS borrower CASCADE;
DROP TABLE IF EXISTS account CASCADE;
DROP TABLE IF EXISTS depositor CASCADE;
CREATE TABLE customer  (cname text PRIMARY KEY, city text);
CREATE TABLE loan      (loan_no text PRIMARY KEY, branch text, amount int);
CREATE TABLE borrower  (cname text, loan_no text);
CREATE TABLE account   (acc_no text PRIMARY KEY, branch text, balance int);
CREATE TABLE depositor (cname text, acc_no text);
INSERT INTO customer  VALUES ('Asha','Pune'), ('Ravi','Delhi'), ('Neha','Pune'), ('Karan','Mumbai');
INSERT INTO loan      VALUES ('L1','Andheri',15000), ('L2','Kothrud',8000), ('L3','Andheri',25000), ('L4','Kothrud',12000);
INSERT INTO borrower  VALUES ('Asha','L1'), ('Ravi','L2'), ('Neha','L3'), ('Asha','L4');
INSERT INTO account   VALUES ('A1','Andheri',5000), ('A2','Kothrud',9000), ('A3','Andheri',2000);
INSERT INTO depositor VALUES ('Asha','A1'), ('Karan','A2'), ('Neha','A3');

-- Ex 1: { t | t ∈ loan ∧ t[amount] ≥ 10000 }
SELECT * FROM loan t WHERE t.amount >= 10000 ORDER BY loan_no;
-- result: (L1,Andheri,15000) (L3,Andheri,25000) (L4,Kothrud,12000)

-- Ex 2: loan numbers only
SELECT t.loan_no FROM loan t WHERE t.amount >= 10000 ORDER BY 1;
-- result: L1, L3, L4

-- Ex 3: has a loan AND an account (two ∃)
SELECT c.cname FROM customer c
WHERE EXISTS (SELECT 1 FROM borrower b  WHERE b.cname = c.cname)
  AND EXISTS (SELECT 1 FROM depositor d WHERE d.cname = c.cname)
ORDER BY 1;
-- result: Asha, Neha

-- Ex 4: has a loan at Andheri (nested ∃)
SELECT c.cname FROM customer c
WHERE EXISTS (SELECT 1 FROM borrower b
              WHERE b.cname = c.cname
                AND EXISTS (SELECT 1 FROM loan l
                            WHERE l.loan_no = b.loan_no AND l.branch = 'Andheri'))
ORDER BY 1;
-- result: Asha, Neha

-- Ex 5: borrowers ALL of whose loans are >= 10000  (∀ = NOT EXISTS ... NOT)
SELECT c.cname FROM customer c
WHERE EXISTS (SELECT 1 FROM borrower b WHERE b.cname = c.cname)
  AND NOT EXISTS (SELECT 1 FROM borrower b JOIN loan l ON l.loan_no = b.loan_no
                  WHERE b.cname = c.cname AND NOT (l.amount >= 10000))
ORDER BY 1;
-- result: Asha, Neha
```

### TRC vs Relational Algebra
| Point | TRC | Relational Algebra |
|---|---|---|
| Type | Non-procedural (declarative) | Procedural |
| Focus | **What** to get | **How** to get it |
| Written with | Logic formulas, quantifiers | Set-based operators (σ, π, ⋈ ...) |
| Execution | Abstract, not run directly | Maps directly to an execution plan |
| Role in DBMS | Theory base for query languages (SQL) | Base for query execution / optimization |

(my addition) **Codd's theorem:** safe relational calculus and relational algebra have **the same expressive power** — any query in one can be written in the other. A language with this power is called **relationally complete**.

### Important points
- TRC is **declarative**; tuple variables stand for **rows**.
- Logical connectives + quantifiers make it flexible.
- It looks like **set-builder notation** from maths.
- It has **no built-in operators** like join or division — everything is a formula.
- Each query defines **a set of tuples** that make the predicate true.
- **Safe queries** (domain-independent) always give a **finite, meaningful** answer, whatever data is in the database. Example of an **unsafe** query (my addition): `{ t | ¬ (t ∈ loan) }` — "every tuple that is not a loan" is infinite.
- TRC is mostly used in **theory, formal methods and exams (GATE)**, not typed into real systems.

**In short:** TRC = "give me every row t such that P(t)". ∃ becomes `EXISTS`, ∀ becomes `NOT EXISTS (... NOT ...)`.

## ===== Row-Oriented vs Column-Oriented Data Stores =====
How data is laid out on disk has a big effect on speed. Databases use two main layouts.

Sample data (my own):
```
id | name  | age | dept
 1 | Asha  | 25  | IT
 2 | Ravi  | 31  | HR
 3 | Neha  | 28  | Sales
```

### Row-oriented store
- All the values of **one row** are stored **together** in the same disk block.
- Data is read **row by row**.

```
Disk block (row store):
[1, Asha, 25, IT] [2, Ravi, 31, HR] [3, Neha, 28, Sales]
```
- Reading a whole row is fast — one place on disk.
- But `SELECT avg(age)` still reads **every column** of every row, even though it needs only `age`.
- Used by traditional RDBMS for **OLTP** (online transaction processing: many small inserts/updates).

**Advantages**
1. Great for **OLTP**: frequent inserts, updates, deletes.
2. Efficient when the **whole row** is needed (e.g. "show order #123").
3. **Simple and familiar** to anyone who knows relational databases.

**Disadvantages**
1. **Slow analytics** that touch only a few columns over many rows.
2. **More storage**, less chance to compress (neighbouring values have different types).
3. Performance can **drop as data grows** very large.

### Column-oriented store
- All the values of **one column** are stored **together**.

```
id   block: [1, 2, 3]
name block: [Asha, Ravi, Neha]
age  block: [25, 31, 28]
dept block: [IT, HR, Sales]
```
- `SELECT avg(age)` reads **only the age block**.
- Similar values sit next to each other → **compression** works very well (e.g. run-length encoding, my addition).
- Rebuilding a full row means **stitching** values from many blocks → more work.
- Used for **OLAP** (online analytical processing) and **data warehouses**.

**Advantages**
1. Very strong for **analytics on huge data**.
2. **Faster column queries** — only the needed columns are scanned.
3. **Better storage efficiency** through compression.

**Disadvantages**
1. **Full-row reads** need extra processing.
2. **Not good for OLTP** — many small writes are slow (one insert touches every column block).
3. Queries can be **more complex** and may need special tuning or languages.

### Comparison table
| Point | Row-oriented | Column-oriented |
|---|---|---|
| Storage | Row by row | Column by column |
| Optimized for | Transactions (**OLTP**) | Analytics (**OLAP**) |
| Examples | MySQL, PostgreSQL, Oracle, SQL Server | Amazon Redshift, HBase, Cassandra (as listed by the source) |
| Query speed | Fast for whole rows | Fast for a few columns |
| Storage efficiency | Lower, less compression | High compression |
| Scaling | Traditional (vertical) scaling; can slow with growth | Designed for horizontal scaling and partitioning |
| Full-row retrieval | Simple | More complex |
| Schema | Fixed schema | Flexible / schema-less (e.g. HBase) |
| Table shape | Narrow ("thin") tables | Wide, sparse tables |

(my addition) Careful in interviews: **HBase and Cassandra** are better called **wide-column stores** (column-*family* NoSQL). They group columns into families but are still row-key based. **Pure analytic column stores** are things like **Amazon Redshift, ClickHouse, Google BigQuery, Snowflake, DuckDB**. Postgres is row-oriented, but extensions (e.g. Citus columnar) add column storage.

**Key takeaway:** many writes, whole-row reads → **row store**. Big scans over a few columns → **column store**.

### One line to remember
Relational algebra says **how** (σ, π, ∪, −, ×, ρ, plus derived ⋈, ∩, ÷); relational calculus says **what** ({t | P(t)}, ∃, ∀); SQL borrows from both — and joins, subqueries and storage layout decide how fast it runs.

## Practice questions

**Q1.** Relations `R(A, B)` has 5 tuples and `S(C, D)` has 4 tuples. How many tuples are in `R × S`? What is the maximum number of tuples in `R ⋈ (R.B = S.C) S`?
<details><summary>Answer</summary>

`R × S` has 5 × 4 = **20** tuples. A theta/equi join is `σ (R × S)`, so it can never be larger than the product: maximum **20** (when every B value equals every C value, e.g. all B = all C = 7). Minimum is 0.
</details>

**Q2.** Write relational algebra for: "names of students enrolled in **every** course taught by Prof. Rao", given `enrolled(sid, cid)`, `course(cid, prof)`, `student(sid, name)`.
<details><summary>Answer</summary>

```
rao_courses = π cid (σ prof = 'Rao' (course))
rao_all     = enrolled ÷ rao_courses                 -- gives sid
answer      = π name (student ⋈ rao_all)
```
In SQL use `NOT EXISTS (rao course c WHERE NOT EXISTS (enrolled row for this student and c))`.
</details>

**Q3.** `R = {(1), (2), (3)}` and `S = {(2), (3), (4)}`, both on attribute A. Find `R ∪ S`, `R − S`, `S − R`, `R ∩ S`, and check that `R ∩ S = R − (R − S)`.
<details><summary>Answer</summary>

- `R ∪ S = {1, 2, 3, 4}`
- `R − S = {1}`, `S − R = {4}` (different, so − is not commutative)
- `R ∩ S = {2, 3}`
- `R − (R − S) = {1,2,3} − {1} = {2, 3}` ✔
</details>

**Q4.** Convert to SQL: `{ t | t ∈ customer ∧ ¬ ∃ d ∈ depositor ( d[cname] = t[cname] ) }`. What does it mean?
<details><summary>Answer</summary>

"Customers who have **no** account."
```
SELECT * FROM customer t
WHERE NOT EXISTS (SELECT 1 FROM depositor d WHERE d.cname = t.cname);
```
With the bank data above, the answer is **Ravi**. Same result: `customer LEFT JOIN depositor ... WHERE d.cname IS NULL`.
</details>

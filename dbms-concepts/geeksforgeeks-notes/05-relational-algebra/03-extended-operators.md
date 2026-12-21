# Extended (Derived) Operators
> Part of **Relational Algebra and Calculus** (GeeksforGeeks DBMS tutorial, section 5). Notes are in my own words.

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

## Join (⋈)
A **join** combines rows from two tables using a related column. There are two families: **inner** and **outer**.

### Inner joins — only matching rows survive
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

### Outer joins — keep unmatched rows, fill with NULL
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

## Intersection (∩)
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

## Division (÷)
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

---
← [Basic Operators in Relational Algebra](02-basic-operators-in-relational-algebra.md) | [Section overview](README.md) · [Quick view](notes.md) | [Inner Join vs Outer Join](04-inner-join-vs-outer-join.md) →

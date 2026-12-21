# Basic Operators in Relational Algebra
> Part of **Relational Algebra and Calculus** (GeeksforGeeks DBMS tutorial, section 5). Notes are in my own words.


## 1. Selection (σ) — pick rows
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

## 2. Projection (π) — pick columns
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

## 3. Union (∪)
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

## 4. Set Difference (−)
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

## 5. Cartesian Product (×)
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

## 6. Rename (ρ)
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

---
← [Introduction to Relational Algebra](01-introduction-to-relational-algebra.md) | [Section overview](README.md) · [Quick view](notes.md) | [Extended (Derived) Operators](03-extended-operators.md) →

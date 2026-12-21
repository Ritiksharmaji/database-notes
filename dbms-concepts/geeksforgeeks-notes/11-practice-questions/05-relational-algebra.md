# Relational Algebra
> Part of **DBMS Practice Questions** (GeeksforGeeks DBMS tutorial, section 11). Notes are in my own words.


**Q18.** R has 4 tuples and 3 attributes; S has 3 tuples and 2 attributes. How many tuples and attributes are in R × S?
<details><summary>Answer</summary>

Tuples = 4 × 3 = **12**. Attributes = 3 + 2 = **5**.
</details>

**Q19.** Using the tables below, how many rows do these return: (a) Emp ⋈ Dept (natural join on did), (b) Emp ⟕ Dept (left outer), (c) Emp ⟗ Dept (full outer)?
```
Emp(eid, name, did): (1,Asha,10) (2,Ravi,20) (3,Neha,10) (4,Karan,40)
Dept(did, dname):    (10,CSE) (20,ECE) (30,ME)
```
<details><summary>Answer</summary>

(a) Matches on did: Asha-CSE, Ravi-ECE, Neha-CSE → **3**.
(b) 3 matches + Karan with NULL dname → **4**.
(c) 4 + ME with NULL employee → **5**.

```sql
DROP TABLE IF EXISTS emp CASCADE;
DROP TABLE IF EXISTS dept CASCADE;
CREATE TABLE emp (eid INT, name VARCHAR(10), did INT);
CREATE TABLE dept (did INT, dname VARCHAR(10));
INSERT INTO emp VALUES (1,'Asha',10), (2,'Ravi',20), (3,'Neha',10), (4,'Karan',40);
INSERT INTO dept VALUES (10,'CSE'), (20,'ECE'), (30,'ME');

SELECT (SELECT COUNT(*) FROM emp NATURAL JOIN dept)            AS natural_join,
       (SELECT COUNT(*) FROM emp NATURAL LEFT JOIN dept)       AS left_outer,
       (SELECT COUNT(*) FROM emp NATURAL FULL JOIN dept)       AS full_outer;
-- result:
--  natural_join | left_outer | full_outer
--  3            | 4          | 5
```
</details>

**Q20.** Write a relational algebra expression and an SQL query for: "students who have taken **every** course in `Course`".
<details><summary>Answer</summary>

Relational algebra uses **division**:
```
π student, code (Takes)  ÷  π code (Course)
```
SQL has no division operator, so use "there is no course that this student has not taken" (double NOT EXISTS):
```sql
DROP TABLE IF EXISTS takes CASCADE;
DROP TABLE IF EXISTS course CASCADE;
CREATE TABLE course (code VARCHAR(10) PRIMARY KEY);
CREATE TABLE takes (student VARCHAR(10), code VARCHAR(10));
INSERT INTO course VALUES ('DBMS'), ('OS'), ('CN');
INSERT INTO takes VALUES
  ('Asha','DBMS'), ('Asha','OS'), ('Asha','CN'),
  ('Ravi','DBMS'), ('Ravi','OS'),
  ('Neha','DBMS'), ('Neha','OS'), ('Neha','CN');

SELECT DISTINCT t.student
FROM takes t
WHERE NOT EXISTS (
  SELECT 1 FROM course c
  WHERE NOT EXISTS (
    SELECT 1 FROM takes t2 WHERE t2.student = t.student AND t2.code = c.code))
ORDER BY t.student;
-- result:
--  student
--  Asha
--  Neha
```
</details>

**Q21.** `Employee` has 6 rows; the `dept` column holds CSE, CSE, ECE, ECE, ECE, ME. How many tuples are in π dept (Employee)? How many rows does `SELECT dept FROM employee` return?
<details><summary>Answer</summary>

Relational algebra works on **sets**, so π removes duplicates → **3** tuples. SQL works on **bags (multisets)**, so it returns **6** rows unless you write `DISTINCT`.
```sql
DROP TABLE IF EXISTS employee CASCADE;
CREATE TABLE employee (name VARCHAR(10), dept VARCHAR(5));
INSERT INTO employee VALUES ('Asha','CSE'), ('Ravi','CSE'), ('Neha','ECE'),
                            ('Karan','ECE'), ('Meera','ECE'), ('Arjun','ME');

SELECT (SELECT COUNT(*) FROM (SELECT dept FROM employee) x)          AS sql_rows,
       (SELECT COUNT(*) FROM (SELECT DISTINCT dept FROM employee) y) AS ra_projection;
-- result:
--  sql_rows | ra_projection
--  6        | 3
```
</details>

**Q22.** R(A, B) has 50 tuples, S(B, C) has 20 tuples. B is the primary key of S, and R.B is a NOT NULL foreign key referencing S.B. How many tuples are in R ⋈ S?
<details><summary>Answer</summary>

Every R tuple matches **exactly one** S tuple (FK guarantees at least one, PK guarantees at most one). So the result has **exactly 50** tuples, i.e., |R|.
</details>

---
← [Normalization](04-normalization.md) | [Section overview](README.md) · [Quick view](notes.md) | [SQL](06-sql.md) →

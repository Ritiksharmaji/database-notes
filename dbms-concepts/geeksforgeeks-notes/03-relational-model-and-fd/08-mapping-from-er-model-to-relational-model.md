# Mapping from ER Model to Relational Model
> Part of **Relational Model and Functional Dependencies** (GeeksforGeeks DBMS tutorial, section 3). Notes are in my own words.

The ER model is a **conceptual** picture; the relational model can be **built directly** in an RDBMS. Converting one to the other is a key design step. The idea in every case: first make one table per entity and one per relationship, then **merge tables that have the same key**.

## Case 1 – 1:1, total participation on one side
Example: a **Citizen** has 0 or 1 **Passport**; every Passport belongs to exactly 1 Citizen (Passport side is total).
1. Tables: `Citizen(cit_id, ...)`, `Passport(pass_no, ...)`, `Has(cit_id, pass_no)`.
2. Each key appears only once in `Has` → all three can merge into **one table**.
3. Key of the merged table = **cit_id** (always present, never NULL). pass_no can't be the key because citizens without a passport have NULL there.

```
Citizen_Passport(cit_id PK, name, pass_no UNIQUE NULL, issue_date NULL)
```

```sql
-- Case 1: 1:1 with total participation on one side -> one merged table
DROP TABLE IF EXISTS citizen_passport CASCADE;
CREATE TABLE citizen_passport (
  cit_id     INT PRIMARY KEY,
  name       VARCHAR(30) NOT NULL,
  pass_no    VARCHAR(10) UNIQUE,      -- NULL when the citizen has no passport
  issue_date DATE
);
INSERT INTO citizen_passport VALUES
  (1, 'Asha', 'P1001', '2024-03-10'),
  (2, 'Ravi', NULL, NULL),
  (3, 'Neha', 'P1002', '2025-01-05');
SELECT name, COALESCE(pass_no, '-') AS pass_no FROM citizen_passport ORDER BY cit_id;
-- name | pass_no
-- Asha | P1001
-- Ravi | -
-- Neha | P1002
```

## Case 2 – 1:1, partial participation on both sides
Example: a **Mentor** guides 0 or 1 **Intern**, an Intern has 0 or 1 Mentor.
1. Tables: `Mentor`, `Intern`, `Guides`.
2. Merging into one table fails: unpaired mentors and unpaired interns both exist, so **no column is always non-NULL** to be the key.
3. Result: **2 tables** – put a **nullable, UNIQUE foreign key** in one of them.
- Rule of thumb: **partial on both sides → 2 tables; total on at least one side → 1 table.**

```sql
-- Case 2: 1:1, partial on both sides -> 2 tables, FK is UNIQUE and nullable
DROP TABLE IF EXISTS mentor CASCADE;
DROP TABLE IF EXISTS intern CASCADE;
CREATE TABLE intern (intern_id INT PRIMARY KEY, name VARCHAR(30));
CREATE TABLE mentor (
  mentor_id INT PRIMARY KEY,
  name      VARCHAR(30),
  intern_id INT UNIQUE REFERENCES intern(intern_id)   -- UNIQUE keeps it 1:1
);
INSERT INTO intern VALUES (11, 'Karan'), (12, 'Neha');
INSERT INTO mentor VALUES (1, 'Asha', 11), (2, 'Ravi', NULL);   -- Ravi has no intern, Neha has no mentor
SELECT m.name AS mentor, i.name AS intern
FROM mentor m FULL JOIN intern i ON i.intern_id = m.intern_id
ORDER BY m.mentor_id NULLS LAST;
-- mentor | intern
-- Asha   | Karan
-- Ravi   |
--        | Neha
```

## Case 3 – N:1 (many-to-one)
Example: each **Student** takes exactly one **Elective**, an Elective has many students.
1. Tables: `Student`, `Elective`, `Takes(s_id, e_id)`.
2. In `Takes`, s_id never repeats → s_id is its key → same key as Student → merge.
3. Result: **2 tables** – `Student(s_id, ..., e_id FK)` and `Elective(e_id, ...)`.

```sql
-- Case 3: N:1 -> FK goes in the "many" side table
DROP TABLE IF EXISTS student CASCADE;
DROP TABLE IF EXISTS elective CASCADE;
CREATE TABLE elective (e_id INT PRIMARY KEY, title VARCHAR(30));
CREATE TABLE student (
  s_id INT PRIMARY KEY,
  name VARCHAR(30),
  e_id INT REFERENCES elective(e_id)
);
INSERT INTO elective VALUES (1, 'Cloud'), (2, 'AI');
INSERT INTO student VALUES (101, 'Asha', 2), (102, 'Ravi', 1), (103, 'Neha', 2);
SELECT e.title, STRING_AGG(s.name, ', ' ORDER BY s.name) AS students
FROM elective e JOIN student s ON s.e_id = e.e_id
GROUP BY e.title ORDER BY e.title;
-- title | students
-- AI    | Asha, Neha
-- Cloud | Ravi
```

## Case 4 – M:N (many-to-many)
Example: each Student takes many compulsory Courses, each Course has many Students.
1. Tables: `Student`, `Course`, `Enrols`.
2. Neither s_id nor c_id is unique alone in `Enrols`; the pair is → key = **(s_id, c_id)**.
3. All three keys differ → **3 tables**.

```sql
-- Case 4: M:N -> separate junction table with a composite key
DROP TABLE IF EXISTS enrols CASCADE;
DROP TABLE IF EXISTS student CASCADE;
DROP TABLE IF EXISTS course CASCADE;
CREATE TABLE student (s_id INT PRIMARY KEY, name VARCHAR(30));
CREATE TABLE course  (c_id VARCHAR(10) PRIMARY KEY, title VARCHAR(30));
CREATE TABLE enrols (
  s_id  INT REFERENCES student(s_id),
  c_id  VARCHAR(10) REFERENCES course(c_id),
  grade CHAR(1),                              -- attribute of the relationship
  PRIMARY KEY (s_id, c_id)
);
INSERT INTO student VALUES (101, 'Asha'), (102, 'Ravi');
INSERT INTO course VALUES ('DB101', 'Databases'), ('OS101', 'Operating Systems');
INSERT INTO enrols VALUES (101, 'DB101', 'A'), (101, 'OS101', 'B'), (102, 'DB101', 'A');
SELECT c.title, COUNT(*) AS students
FROM enrols e JOIN course c ON c.c_id = e.c_id
GROUP BY c.title ORDER BY c.title;
-- title             | students
-- Databases         |        2
-- Operating Systems |        1
```

## Case 5 – weak entity
Example: an Employee has many Dependents; each Dependent belongs to one Employee.
- A weak entity has **no key of its own**.
- It needs its owner to exist → participation is **always total**.
- Its key = **owner key (emp_id) + partial key (dep_name)**.
1. Tables: `Employee`, `Dependent`, `Has`.
2. `Has` and `Dependent` have the same key (emp_id, dep_name) → merge.
3. Result: **2 tables** – `Employee(emp_id, ...)`, `Dependent(emp_id, dep_name, ...)`.

```sql
-- Case 5: weak entity -> owner PK + partial key, delete cascades from owner
DROP TABLE IF EXISTS dependent CASCADE;
DROP TABLE IF EXISTS employee CASCADE;
CREATE TABLE employee (emp_id INT PRIMARY KEY, name VARCHAR(30));
CREATE TABLE dependent (
  emp_id   INT NOT NULL REFERENCES employee(emp_id) ON DELETE CASCADE,
  dep_name VARCHAR(30) NOT NULL,
  relation VARCHAR(15),
  PRIMARY KEY (emp_id, dep_name)
);
INSERT INTO employee VALUES (1, 'Karan'), (2, 'Asha');
INSERT INTO dependent VALUES (1, 'Riya', 'daughter'), (1, 'Meena', 'wife'), (2, 'Riya', 'niece');
DELETE FROM employee WHERE emp_id = 1;          -- dependents of Karan go too
SELECT emp_id, dep_name FROM dependent;
-- emp_id | dep_name
--      2 | Riya
```

## Extra cases (my addition)
The source page covers only the five binary cases above. Two more common rules:
- **Composite attribute** → store only the simple parts as columns (street, city, pin).
- **Derived attribute** → usually not stored; compute it in a query or a view (age from dob).
- **Multivalued attribute** → a **separate table** with (owner PK, value) as the composite key.

```sql
-- (my addition) multivalued attribute PhoneNo -> its own table; derived Age -> computed
DROP TABLE IF EXISTS student_phone CASCADE;
DROP TABLE IF EXISTS student CASCADE;
CREATE TABLE student (
  roll_no INT PRIMARY KEY,
  name    VARCHAR(30),
  street  VARCHAR(40),          -- composite Address split into simple parts
  city    VARCHAR(30),
  dob     DATE
);
CREATE TABLE student_phone (
  roll_no INT REFERENCES student(roll_no) ON DELETE CASCADE,
  phone   VARCHAR(15),
  PRIMARY KEY (roll_no, phone)
);
INSERT INTO student VALUES (101, 'Asha', 'MG Road', 'Pune', '2005-04-01'),
                           (102, 'Ravi', 'Lake Rd', 'Indore', '2004-09-20');
INSERT INTO student_phone VALUES (101, '9800000001'), (101, '9800000011'), (102, '9800000002');
SELECT s.name, COUNT(p.phone) AS phones,
       EXTRACT(YEAR FROM AGE(DATE '2026-12-21', s.dob))::int AS age_on_2026_12_21
FROM student s LEFT JOIN student_phone p ON p.roll_no = s.roll_no
GROUP BY s.roll_no, s.name, s.dob ORDER BY s.roll_no;
-- name | phones | age_on_2026_12_21
-- Asha |      2 |                21
-- Ravi |      1 |                22
```

| ER construct | Tables |
|---|---|
| Strong entity | 1 table, its key = PK |
| 1:1 (total on one side) | 1 merged table |
| 1:1 (partial both) | 2 tables, UNIQUE nullable FK |
| 1:N / N:1 | 2 tables, FK on the "many" side |
| M:N | 3 tables, junction PK = both FKs |
| Weak entity | own table, PK = owner PK + partial key |
| Multivalued attribute (my addition) | own table, PK = owner PK + value |

**One line to remember:** make tables, then merge the ones with the same key; M:N always keeps its junction table.

---
← [Anomalies in the Relational Model](07-anomalies-in-the-relational-model.md) | [Section overview](README.md) · [Quick view](notes.md) | [Strategies for Schema Design](09-strategies-for-schema-design.md) →

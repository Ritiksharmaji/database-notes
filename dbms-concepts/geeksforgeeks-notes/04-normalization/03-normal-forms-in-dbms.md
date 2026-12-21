# Normal Forms in DBMS
> Part of **Normalization** (GeeksforGeeks DBMS tutorial, section 4). Notes are in my own words.


Normal forms are **step-by-step checkpoints** for a schema. Each level is **stricter** than the previous one, so a table in a higher form is automatically in all lower forms.

## Benefits of normalization
- Less duplicate data and less wasted storage.
- No insert, update and delete anomalies.
- Better consistency and integrity.
- Easier maintenance and easier schema changes later.

## Hierarchy

```
+---------------------------------------------------+
| 1NF  (basic structure: atomic values)             |
|  +---------------------------------------------+  |
|  | 2NF  (no partial dependency)                |  |
|  |  +---------------------------------------+  |  |
|  |  | 3NF  (no transitive dependency)       |  |  |
|  |  |  +---------------------------------+  |  |  |
|  |  |  | BCNF (every determinant = key)  |  |  |  |
|  |  |  |  +---------------------------+  |  |  |  |
|  |  |  |  | 4NF (no multivalued dep.) |  |  |  |  |
|  |  |  |  |  +---------------------+  |  |  |  |  |
|  |  |  |  |  | 5NF (no join dep.)  |  |  |  |  |  |
|  |  |  |  |  +---------------------+  |  |  |  |  |
|  |  |  |  +---------------------------+  |  |  |  |
|  |  |  +---------------------------------+  |  |  |
|  |  +---------------------------------------+  |  |
|  +---------------------------------------------+  |
+---------------------------------------------------+
  deeper level = less redundancy, more integrity
```

---

## 1NF - First Normal Form (atomic values)

**Rules:**
1. Every column holds **atomic** (indivisible) values - no lists, no sets, no repeating groups.
2. Every row is **unique** (there is a key).
3. Every column has a **unique name**.
4. The **order of rows** (and columns) does not matter.

### Step 1 - unnormalized table (UNF)

| student_id | name | phones                  |
|------------|------|-------------------------|
| 1          | Asha | 9810000001, 9810000011  |
| 2          | Ravi | 9810000002              |
| 3          | Neha | 9810000003, 9810000033  |

`phones` holds **more than one value** in one cell -> not in 1NF. You cannot easily search "who has phone 9810000033", and you cannot put a key on a single phone.

### Step 2 - convert to 1NF
Give each phone its **own row**. Split the table into a student table and a phone table so `name` is not repeated per phone.

**STUDENT**

| student_id (PK) | name |
|---|---|
| 1 | Asha |
| 2 | Ravi |
| 3 | Neha |

**STUDENT_PHONE**

| student_id (FK) | phone (PK together) |
|---|---|
| 1 | 9810000001 |
| 1 | 9810000011 |
| 2 | 9810000002 |
| 3 | 9810000003 |
| 3 | 9810000033 |

(A single flat table `(student_id, name, phone)` with one phone per row is also in 1NF, but it repeats `name`; splitting is the cleaner version.)

```sql
DROP TABLE IF EXISTS student_unf, student_1nf, student_phone_1nf CASCADE;

-- UNF: a comma-separated list inside one cell
CREATE TABLE student_unf (student_id INT, name TEXT, phones TEXT);
INSERT INTO student_unf VALUES
 (1,'Asha','9810000001, 9810000011'),
 (2,'Ravi','9810000002'),
 (3,'Neha','9810000003, 9810000033');

-- 1NF tables
CREATE TABLE student_1nf (student_id INT PRIMARY KEY, name TEXT NOT NULL);
CREATE TABLE student_phone_1nf (
  student_id INT REFERENCES student_1nf(student_id),
  phone      TEXT,
  PRIMARY KEY (student_id, phone)
);

-- Decompose: one atomic phone per row
INSERT INTO student_1nf SELECT student_id, name FROM student_unf;
INSERT INTO student_phone_1nf
SELECT student_id, trim(p) FROM student_unf, string_to_table(phones, ',') AS p;

-- Now searching one phone is easy
SELECT s.name FROM student_1nf s JOIN student_phone_1nf p USING (student_id)
WHERE p.phone = '9810000033';
-- result: Neha

-- Lossless proof: join back + re-group, compare with the original
WITH rebuilt AS (
  SELECT s.student_id, s.name, string_agg(p.phone, ', ' ORDER BY p.phone) AS phones
  FROM student_1nf s JOIN student_phone_1nf p USING (student_id)
  GROUP BY s.student_id, s.name
)
SELECT (SELECT COUNT(*) FROM (TABLE student_unf EXCEPT TABLE rebuilt) x) AS missing_rows,
       (SELECT COUNT(*) FROM (TABLE rebuilt EXCEPT TABLE student_unf) y) AS extra_rows;
-- result:
--  missing_rows | extra_rows
-- --------------+------------
--             0 |          0
```

**One line to remember:** 1NF = one value per cell, one row per fact, and a key.

---

## 2NF - Second Normal Form (no partial dependency)

**Rules:**
1. The table is in **1NF**.
2. Every **non-prime** attribute depends on the **whole** candidate key, not on just a part of it.

A **partial dependency** can only happen when the key is **composite** (two or more columns). If the key is a single column, a 1NF table is automatically in 2NF.

### Step 1 - the 1NF table

ENROLLMENT(student_id, course_id, student_name, course_title, grade)

| student_id | course_id | student_name | course_title | grade |
|---|---|---|---|---|
| 1 | C1 | Asha | Databases | A |
| 1 | C2 | Asha | Networks  | B |
| 2 | C1 | Ravi | Databases | B |
| 3 | C2 | Neha | Networks  | A |

FDs:
- `{student_id, course_id} -> grade` (full dependency, good)
- `student_id -> student_name` (**partial**: depends on part of the key)
- `course_id -> course_title` (**partial**)

Candidate key: `{student_id, course_id}`. Non-prime: `student_name, course_title, grade`.

Problems: "Asha" and "Databases" repeat; a new course with no students cannot be stored (insertion anomaly).

### Step 2 - remove partial dependencies
Move each partial dependency into its own table, keyed by the part of the key it depends on.

**STUDENT(student_id PK, student_name)**

| student_id | student_name |
|---|---|
| 1 | Asha |
| 2 | Ravi |
| 3 | Neha |

**COURSE(course_id PK, course_title)**

| course_id | course_title |
|---|---|
| C1 | Databases |
| C2 | Networks |

**ENROLL(student_id FK, course_id FK, grade)**, PK = (student_id, course_id)

| student_id | course_id | grade |
|---|---|---|
| 1 | C1 | A |
| 1 | C2 | B |
| 2 | C1 | B |
| 3 | C2 | A |

Now every non-prime attribute depends on the whole key of its own table -> **2NF**.

```sql
DROP TABLE IF EXISTS enrollment_1nf, student_2nf, course_2nf, enroll_2nf CASCADE;

CREATE TABLE enrollment_1nf (
  student_id INT, course_id TEXT, student_name TEXT, course_title TEXT, grade CHAR(1),
  PRIMARY KEY (student_id, course_id)
);
INSERT INTO enrollment_1nf VALUES
 (1,'C1','Asha','Databases','A'),
 (1,'C2','Asha','Networks','B'),
 (2,'C1','Ravi','Databases','B'),
 (3,'C2','Neha','Networks','A');

CREATE TABLE student_2nf (student_id INT PRIMARY KEY, student_name TEXT);
CREATE TABLE course_2nf  (course_id TEXT PRIMARY KEY, course_title TEXT);
CREATE TABLE enroll_2nf (
  student_id INT  REFERENCES student_2nf,
  course_id  TEXT REFERENCES course_2nf,
  grade CHAR(1),
  PRIMARY KEY (student_id, course_id)
);

INSERT INTO student_2nf SELECT DISTINCT student_id, student_name FROM enrollment_1nf;
INSERT INTO course_2nf  SELECT DISTINCT course_id, course_title FROM enrollment_1nf;
INSERT INTO enroll_2nf  SELECT student_id, course_id, grade FROM enrollment_1nf;

-- Lossless proof
WITH rebuilt AS (
  SELECT e.student_id, e.course_id, s.student_name, c.course_title, e.grade
  FROM enroll_2nf e
  JOIN student_2nf s USING (student_id)
  JOIN course_2nf  c USING (course_id)
)
SELECT (SELECT COUNT(*) FROM rebuilt) AS rebuilt_rows,
       (SELECT COUNT(*) FROM (TABLE enrollment_1nf EXCEPT TABLE rebuilt) x) AS missing_rows,
       (SELECT COUNT(*) FROM (TABLE rebuilt EXCEPT TABLE enrollment_1nf) y) AS extra_rows;
-- result:
--  rebuilt_rows | missing_rows | extra_rows
-- --------------+--------------+------------
--             4 |            0 |          0

-- Insertion anomaly is gone: a course with no students can now be stored
INSERT INTO course_2nf VALUES ('C3','Operating Systems');
SELECT COUNT(*) AS courses FROM course_2nf;
-- result: 3
```

**One line to remember:** 2NF = no non-key column depends on only **part** of a composite key.

---

## 3NF - Third Normal Form (no transitive dependency)

**Rules:**
1. The table is in **2NF**.
2. No non-prime attribute depends on another non-prime attribute (**no transitive dependency**).

Formal test (used later for "highest normal form"): for every non-trivial FD **X -> Y**, at least one is true:
- **X is a superkey**, or
- **Y is a prime attribute** (part of some candidate key).

### Step 1 - the 2NF table

EMPLOYEE(emp_id, emp_name, dept_id, dept_name, dept_city)

| emp_id | emp_name | dept_id | dept_name | dept_city |
|---|---|---|---|---|
| E1 | Asha  | D1 | Sales | Pune  |
| E2 | Ravi  | D1 | Sales | Pune  |
| E3 | Neha  | D2 | HR    | Delhi |
| E4 | Karan | D2 | HR    | Delhi |

FDs: `emp_id -> emp_name, dept_id` and `dept_id -> dept_name, dept_city`.

Key is `emp_id` (single column), so it is already in 2NF. But:
`emp_id -> dept_id -> dept_name` - `dept_name` depends on the key **through** the non-key `dept_id`. That is a **transitive dependency**.

Problems: department info repeats; if all HR employees leave, we lose "HR is in Delhi" (deletion anomaly).

### Step 2 - remove the transitive dependency

**DEPARTMENT(dept_id PK, dept_name, dept_city)**

| dept_id | dept_name | dept_city |
|---|---|---|
| D1 | Sales | Pune |
| D2 | HR | Delhi |

**EMP(emp_id PK, emp_name, dept_id FK)**

| emp_id | emp_name | dept_id |
|---|---|---|
| E1 | Asha | D1 |
| E2 | Ravi | D1 |
| E3 | Neha | D2 |
| E4 | Karan | D2 |

```sql
DROP TABLE IF EXISTS employee_2nf, department_3nf, emp_3nf CASCADE;

CREATE TABLE employee_2nf (
  emp_id TEXT PRIMARY KEY, emp_name TEXT, dept_id TEXT, dept_name TEXT, dept_city TEXT
);
INSERT INTO employee_2nf VALUES
 ('E1','Asha','D1','Sales','Pune'),
 ('E2','Ravi','D1','Sales','Pune'),
 ('E3','Neha','D2','HR','Delhi'),
 ('E4','Karan','D2','HR','Delhi');

CREATE TABLE department_3nf (dept_id TEXT PRIMARY KEY, dept_name TEXT, dept_city TEXT);
CREATE TABLE emp_3nf (emp_id TEXT PRIMARY KEY, emp_name TEXT,
                      dept_id TEXT REFERENCES department_3nf);

INSERT INTO department_3nf SELECT DISTINCT dept_id, dept_name, dept_city FROM employee_2nf;
INSERT INTO emp_3nf SELECT emp_id, emp_name, dept_id FROM employee_2nf;

-- Lossless proof
WITH rebuilt AS (
  SELECT e.emp_id, e.emp_name, e.dept_id, d.dept_name, d.dept_city
  FROM emp_3nf e JOIN department_3nf d USING (dept_id)
)
SELECT (SELECT COUNT(*) FROM (TABLE employee_2nf EXCEPT TABLE rebuilt) x) AS missing_rows,
       (SELECT COUNT(*) FROM (TABLE rebuilt EXCEPT TABLE employee_2nf) y) AS extra_rows;
-- result:
--  missing_rows | extra_rows
-- --------------+------------
--             0 |          0

-- Deletion anomaly is gone: HR survives even with no employees
DELETE FROM emp_3nf WHERE dept_id = 'D2';
SELECT dept_name, dept_city FROM department_3nf WHERE dept_id = 'D2';
-- result: HR | Delhi
```

**One line to remember:** 3NF = non-key columns depend on "the key, the whole key, and nothing but the key".

---

## BCNF - Boyce-Codd Normal Form (stricter 3NF)

**Rule:** for **every** non-trivial FD **X -> Y**, **X must be a superkey**.

Difference from 3NF: 3NF allows X -> Y when Y is prime. BCNF does **not** allow that exception. So a table can be in 3NF but not BCNF when a **non-key attribute determines part of a key**.

### Step 1 - a 3NF table that is not BCNF

TEACHING(student, subject, teacher). Business rules:
- Each teacher teaches **only one** subject: `teacher -> subject`.
- For a given subject, a student has **one** teacher: `{student, subject} -> teacher`.

| student | subject | teacher |
|---|---|---|
| Asha  | DBMS | Mr. Rao |
| Ravi  | DBMS | Ms. Iyer |
| Neha  | DBMS | Mr. Rao |
| Asha  | Java | Ms. Sen |
| Karan | Java | Ms. Sen |

Candidate keys: `{student, subject}` and `{student, teacher}`. So **all three** attributes are prime.
- 3NF check of `teacher -> subject`: `teacher` is not a superkey, but `subject` is prime -> allowed in 3NF. So the table **is in 3NF**.
- BCNF check of `teacher -> subject`: `teacher` is **not a superkey** -> **violates BCNF**.

Problem: "Mr. Rao teaches DBMS" is stored twice. A new teacher with no students cannot be stored.

### Step 2 - decompose on the violating FD
Take the violating FD `teacher -> subject`:
- R1 = (teacher, subject) - the FD itself, key `teacher`.
- R2 = (student, teacher) - the rest + the determinant, key `{student, teacher}`.

**TEACHER_SUBJECT(teacher PK, subject)**

| teacher | subject |
|---|---|
| Mr. Rao | DBMS |
| Ms. Iyer | DBMS |
| Ms. Sen | Java |

**STUDENT_TEACHER(student, teacher)**, PK = (student, teacher)

| student | teacher |
|---|---|
| Asha | Mr. Rao |
| Ravi | Ms. Iyer |
| Neha | Mr. Rao |
| Asha | Ms. Sen |
| Karan | Ms. Sen |

Lossless? Common attribute = `teacher`, and `teacher` is the key of R1 -> **yes**.
Dependency preserving? `{student, subject} -> teacher` spans both tables -> **lost**. (BCNF does not always preserve dependencies; 3NF always can.)

```sql
DROP TABLE IF EXISTS teaching_3nf, teacher_subject_bcnf, student_teacher_bcnf CASCADE;

CREATE TABLE teaching_3nf (student TEXT, subject TEXT, teacher TEXT,
                           PRIMARY KEY (student, subject));
INSERT INTO teaching_3nf VALUES
 ('Asha','DBMS','Mr. Rao'),
 ('Ravi','DBMS','Ms. Iyer'),
 ('Neha','DBMS','Mr. Rao'),
 ('Asha','Java','Ms. Sen'),
 ('Karan','Java','Ms. Sen');

CREATE TABLE teacher_subject_bcnf (teacher TEXT PRIMARY KEY, subject TEXT NOT NULL);
CREATE TABLE student_teacher_bcnf (
  student TEXT, teacher TEXT REFERENCES teacher_subject_bcnf,
  PRIMARY KEY (student, teacher)
);

INSERT INTO teacher_subject_bcnf SELECT DISTINCT teacher, subject FROM teaching_3nf;
INSERT INTO student_teacher_bcnf SELECT student, teacher FROM teaching_3nf;

-- Lossless proof
WITH rebuilt AS (
  SELECT st.student, ts.subject, st.teacher
  FROM student_teacher_bcnf st JOIN teacher_subject_bcnf ts USING (teacher)
)
SELECT (SELECT COUNT(*) FROM (TABLE teaching_3nf EXCEPT TABLE rebuilt) x) AS missing_rows,
       (SELECT COUNT(*) FROM (TABLE rebuilt EXCEPT TABLE teaching_3nf) y) AS extra_rows;
-- result:
--  missing_rows | extra_rows
-- --------------+------------
--             0 |          0

-- Cost of BCNF: {student, subject} -> teacher is no longer enforced by any key.
-- Ravi gets a second DBMS teacher and no constraint stops it:
INSERT INTO student_teacher_bcnf VALUES ('Ravi','Mr. Rao');
SELECT st.student, ts.subject, COUNT(*) AS teachers
FROM student_teacher_bcnf st JOIN teacher_subject_bcnf ts USING (teacher)
GROUP BY st.student, ts.subject HAVING COUNT(*) > 1;
-- result:
--  student | subject | teachers
-- ---------+---------+----------
--  Ravi    | DBMS    |        2
```

**One line to remember:** BCNF = the left side of every FD must be a superkey, no exceptions.

---

## 4NF - Fourth Normal Form (no multivalued dependency)

**Rules:**
1. The table is in **BCNF**.
2. It has **no non-trivial multivalued dependency** X ->> Y unless X is a superkey.

**Multivalued dependency (MVD) X ->> Y:** one value of X decides a **set** of Y values, and that set is **independent** of the other columns. When a table holds two independent multi-valued facts about the same thing, you are forced to store **every combination**.

### Step 1 - a BCNF table with two independent MVDs

STUDENT_SKILL(student, language, hobby). A student speaks many languages and has many hobbies, and these two facts have **nothing to do with each other**.

| student | language | hobby |
|---|---|---|
| Asha | English | Chess |
| Asha | English | Music |
| Asha | Hindi   | Chess |
| Asha | Hindi   | Music |
| Ravi | Tamil   | Cricket |

MVDs: `student ->> language` and `student ->> hobby`.
The only key is all three columns, so there is no FD violation -> it **is in BCNF**. But `student` is not a superkey -> **not in 4NF**.

Problem: if Asha picks up a new hobby "Dance", we must add **two** rows (one per language). Forget one and the data says something false.

### Step 2 - split each MVD into its own table

**STUDENT_LANGUAGE**

| student | language |
|---|---|
| Asha | English |
| Asha | Hindi |
| Ravi | Tamil |

**STUDENT_HOBBY**

| student | hobby |
|---|---|
| Asha | Chess |
| Asha | Music |
| Ravi | Cricket |

```sql
DROP TABLE IF EXISTS student_skill_bcnf, student_language_4nf, student_hobby_4nf CASCADE;

CREATE TABLE student_skill_bcnf (student TEXT, language TEXT, hobby TEXT,
                                 PRIMARY KEY (student, language, hobby));
INSERT INTO student_skill_bcnf VALUES
 ('Asha','English','Chess'),
 ('Asha','English','Music'),
 ('Asha','Hindi','Chess'),
 ('Asha','Hindi','Music'),
 ('Ravi','Tamil','Cricket');

CREATE TABLE student_language_4nf (student TEXT, language TEXT, PRIMARY KEY (student, language));
CREATE TABLE student_hobby_4nf    (student TEXT, hobby TEXT,    PRIMARY KEY (student, hobby));

INSERT INTO student_language_4nf SELECT DISTINCT student, language FROM student_skill_bcnf;
INSERT INTO student_hobby_4nf    SELECT DISTINCT student, hobby    FROM student_skill_bcnf;

-- Lossless proof: 5 rows become 3 + 3, and the join gives back exactly the 5
WITH rebuilt AS (
  SELECT l.student, l.language, h.hobby
  FROM student_language_4nf l JOIN student_hobby_4nf h USING (student)
)
SELECT (SELECT COUNT(*) FROM rebuilt) AS rebuilt_rows,
       (SELECT COUNT(*) FROM (TABLE student_skill_bcnf EXCEPT TABLE rebuilt) x) AS missing_rows,
       (SELECT COUNT(*) FROM (TABLE rebuilt EXCEPT TABLE student_skill_bcnf) y) AS extra_rows;
-- result:
--  rebuilt_rows | missing_rows | extra_rows
-- --------------+--------------+------------
--             5 |            0 |          0

-- New hobby = one row now, not one row per language
INSERT INTO student_hobby_4nf VALUES ('Asha','Dance');
SELECT COUNT(*) AS asha_combinations
FROM student_language_4nf l JOIN student_hobby_4nf h USING (student)
WHERE student = 'Asha';
-- result: 6   (2 languages x 3 hobbies, all correct automatically)
```

**One line to remember:** 4NF = don't keep two independent lists about the same thing in one table.

---

## 5NF - Fifth Normal Form (no join dependency)

Also called **PJNF (Project-Join Normal Form)** (my addition: other name).

**Rules:**
1. The table is in **4NF**.
2. It has **no non-trivial join dependency** - it cannot be broken into smaller tables and rebuilt by joins, except in ways implied by its candidate keys.

**Join dependency (JD):** a table R satisfies JD *(R1, R2, ..., Rn) when R is always exactly the join of its projections R1...Rn. An MVD is a JD with only **two** parts; 5NF handles cases that need **three or more** parts.

### Step 1 - a 4NF table with a 3-way join dependency

AGENT_COMPANY_PRODUCT(agent, company, product). Business rule (a "cyclic" rule):
> If an agent represents a company, **and** the company makes a product, **and** the agent sells that kind of product, **then** the agent sells that product for that company.

| agent | company | product |
|---|---|---|
| Ravi | Acme | Bag |
| Ravi | Zen  | Pen |
| Neha | Acme | Pen |
| Ravi | Acme | Pen |

- Key: all three columns. No FDs, no MVDs (check: Ravi's companies {Acme, Zen} and products {Bag, Pen} do **not** appear in every combination - `Ravi, Zen, Bag` is missing). So it is in **4NF**.
- But the rule above means: R = (agent, company) JOIN (company, product) JOIN (agent, product). That is a join dependency with **three** parts -> **not in 5NF**.

### Step 2 - decompose into three projections

**AGENT_COMPANY**

| agent | company |
|---|---|
| Ravi | Acme |
| Ravi | Zen |
| Neha | Acme |

**COMPANY_PRODUCT**

| company | product |
|---|---|
| Acme | Bag |
| Zen | Pen |
| Acme | Pen |

**AGENT_PRODUCT**

| agent | product |
|---|---|
| Ravi | Bag |
| Ravi | Pen |
| Neha | Pen |

Important: joining **any two** of these gives an extra (false) row. Only the join of **all three** gives back the original. That is exactly why no 2-way split (and so no MVD) was possible, but a 3-way split is.

```sql
DROP TABLE IF EXISTS acp_4nf, agent_company_5nf, company_product_5nf, agent_product_5nf CASCADE;

CREATE TABLE acp_4nf (agent TEXT, company TEXT, product TEXT,
                      PRIMARY KEY (agent, company, product));
INSERT INTO acp_4nf VALUES
 ('Ravi','Acme','Bag'),
 ('Ravi','Zen','Pen'),
 ('Neha','Acme','Pen'),
 ('Ravi','Acme','Pen');

CREATE TABLE agent_company_5nf   (agent TEXT, company TEXT, PRIMARY KEY (agent, company));
CREATE TABLE company_product_5nf (company TEXT, product TEXT, PRIMARY KEY (company, product));
CREATE TABLE agent_product_5nf   (agent TEXT, product TEXT, PRIMARY KEY (agent, product));

INSERT INTO agent_company_5nf   SELECT DISTINCT agent, company   FROM acp_4nf;
INSERT INTO company_product_5nf SELECT DISTINCT company, product FROM acp_4nf;
INSERT INTO agent_product_5nf   SELECT DISTINCT agent, product   FROM acp_4nf;

-- Join of only TWO projections -> a spurious row appears
SELECT ac.agent, ac.company, cp.product
FROM agent_company_5nf ac JOIN company_product_5nf cp USING (company)
EXCEPT TABLE acp_4nf;
-- result:
--  agent | company | product
-- -------+---------+---------
--  Neha  | Acme    | Bag
-- (Neha does not sell bags - false information)

-- Join of all THREE projections -> exactly the original (lossless)
WITH rebuilt AS (
  SELECT ac.agent, ac.company, cp.product
  FROM agent_company_5nf ac
  JOIN company_product_5nf cp ON cp.company = ac.company
  JOIN agent_product_5nf  ap ON ap.agent = ac.agent AND ap.product = cp.product
)
SELECT (SELECT COUNT(*) FROM rebuilt) AS rebuilt_rows,
       (SELECT COUNT(*) FROM (TABLE acp_4nf EXCEPT TABLE rebuilt) x) AS missing_rows,
       (SELECT COUNT(*) FROM (TABLE rebuilt EXCEPT TABLE acp_4nf) y) AS extra_rows;
-- result:
--  rebuilt_rows | missing_rows | extra_rows
-- --------------+--------------+------------
--             4 |            0 |          0
```

**One line to remember:** 5NF = the table can't be split any further without losing information; any 3-way (or more) split rule is already split out.

---

## Over-normalization

Splitting **too much** also hurts:
- **Complex queries** - many joins for simple questions; harder to write and maintain.
- **Performance overhead** - joins cost CPU and I/O, especially on big data.

**Remedy:** use **denormalization** (merge some tables back / add copies) in selected places, for example **reporting** systems.

## When to normalize vs denormalize

| Situation | Choose | Why |
|---|---|---|
| Transactional systems (banking, enterprise apps, OLTP) | **Normalize** | Integrity and correct updates matter most |
| Read-heavy systems (data warehouse, reports, analytics) | **Denormalize** | Query speed matters more than avoiding copies |

## Applications and advantages of normal forms
- **Consistency** - each fact is stored in one place.
- **Less redundancy** - less storage, fewer update and delete errors.
- **Query performance** - smaller tables can be faster to scan.
- **Easier maintenance** - change a fact in one place.
- **Better data modeling** - relationships between tables are clear.
- **Storage efficiency** - less overhead in large databases.

**In short:** 1NF atomic -> 2NF no partial -> 3NF no transitive -> BCNF every determinant is a key -> 4NF no independent multi-valued facts -> 5NF no join dependency.

---

---
← [Introduction to Database Normalization](02-introduction-to-database-normalization.md) | [Section overview](README.md) · [Quick view](notes.md) | [Domain-Key Normal Form (DKNF)](04-domain-key-normal-form.md) →

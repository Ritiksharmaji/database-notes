# Normalization
> Source topics: GeeksforGeeks DBMS tutorial, section 4. Notes are in my own words.

How to read the SQL in this file:
- Every ```sql block runs alone on PostgreSQL 17 in a fresh database. It drops and creates its own tables.
- For each normal form I keep the **original (bad) table** and the **decomposed (good) tables** side by side, then run a **lossless-join proof**: join the small tables back and compare with the original using `EXCEPT` in both directions. **0 extra rows and 0 missing rows = lossless.** (my addition: this proof style)

---

## ===== The Problem of Redundancy =====

**Redundancy** means the **same fact is stored more than once** in a database. It mostly happens when tables are **not normalized** (one table holds facts about many different things).

### Example table (not normalized)

A single table keeps student facts **and** college facts together:

| roll_no | name  | phone      | college       | college_rank | course |
|---------|-------|------------|---------------|--------------|--------|
| 201     | Asha  | 9810000001 | Lakeview Inst | 4            | BCA    |
| 202     | Ravi  | 9810000002 | Lakeview Inst | 4            | BCA    |
| 203     | Neha  | 9810000003 | Lakeview Inst | 4            | BCA    |
| 204     | Karan | 9810000004 | Lakeview Inst | 4            | BCA    |

`Lakeview Inst`, its rank `4` and the course `BCA` are repeated in every row. That repeated data is the redundancy.

### Anomalies (problems caused by redundancy)

An **anomaly** is a bad side effect when we insert, delete or update data in a badly designed table.

```
            Redundancy
                |
   +------------+-------------+
   |            |             |
Insertion    Deletion      Update
anomaly      anomaly       anomaly
```

#### 1. Insertion anomaly
We **cannot add one fact** without also adding some **other, unrelated fact**.
- A new student Meera has joined, but her course is not decided yet. If `course` must be filled (part of the key, or NOT NULL), we cannot store Meera at all.
- A new college cannot be stored until at least one student joins it.
- Cause: poor design, many entities in one table.

#### 2. Deletion anomaly
Deleting one fact **also deletes another fact we wanted to keep**.
- If all four students leave and we delete their rows, the fact "Lakeview Inst has rank 4" is gone too.
- Cause: students and colleges live in the same table.

#### 3. Update (updation) anomaly
One fact is stored in many rows, so a change must be made **in every one of those rows**.
- If Lakeview's rank becomes 3, all four rows must change.
- It is slow and costly for big tables.
- If we miss even one row, the data becomes **inconsistent** (two different ranks for the same college).

```sql
DROP TABLE IF EXISTS student_college CASCADE;
CREATE TABLE student_college (
  roll_no      INT PRIMARY KEY,
  name         TEXT,
  college      TEXT,
  college_rank INT,
  course       TEXT
);
INSERT INTO student_college VALUES
 (201,'Asha','Lakeview Inst',4,'BCA'),
 (202,'Ravi','Lakeview Inst',4,'BCA'),
 (203,'Neha','Lakeview Inst',4,'BCA'),
 (204,'Karan','Lakeview Inst',4,'BCA');

-- Update anomaly: someone updates only one row
UPDATE student_college SET college_rank = 3 WHERE roll_no = 201;

SELECT college, college_rank, COUNT(*) AS students
FROM student_college
GROUP BY college, college_rank
ORDER BY college_rank;
-- result:
--    college     | college_rank | students
-- ---------------+--------------+----------
--  Lakeview Inst |            3 |        1
--  Lakeview Inst |            4 |        3
-- The same college now has two ranks -> inconsistent data.
```

### Problems caused by redundancy

| Problem | What it means |
|---|---|
| **Inconsistency / integrity issues** | Copies are not updated together, so the data cannot be trusted |
| **More storage** | Duplicate values waste disk space and money |
| **Update anomalies and slow operations** | One change has to be repeated in many places; more chance of error |
| **Maintenance complexity** | Keeping many copies in sync takes time and is error-prone |
| **Security and privacy risk** | More copies = more places where data can leak |
| **Usability issues** | Users don't know which copy is correct or latest |
| **Slower retrieval** | Bigger tables with repeated data make queries less efficient |

### Solution
The fix is **normalization**: split the table so each fact is stored in one place (students in one table, colleges in another).

**In short:** Redundancy = same fact stored many times. It causes insertion, deletion and update anomalies. Normalization removes it.

---

## ===== Introduction to Database Normalization =====

**Normalization** is the process of organizing data into **well-structured tables** so that:
- **redundancy** (repeated data) is reduced,
- **anomalies** (insert, update, delete problems) are prevented.

It does this by **splitting a large table into smaller related tables** and linking them with keys (foreign keys).

### Before and after

```
BEFORE (one big table)                     AFTER (related tables)
+------------------------------------+     +-------------------+     +--------------------------+
| roll | name | college | rank | ... |     | STUDENT           |     | COLLEGE                  |
| repeated college + rank per row    | --> | roll | name |  cid | --> | cid | college_name | rank |
| -> redundancy + anomalies          |     +-------------------+     +--------------------------+
+------------------------------------+       each fact stored once, linked by cid
```

### Why we need normalization
It solves the problems caused by storing the same data again and again:
1. **Insertion anomaly** - cannot add a fact without unrelated data.
2. **Update anomaly** - one fact lives in many rows, so many rows must change.
3. **Deletion anomaly** - removing one record loses other important information.

### Features of normalization
- **Reduces redundancy** - less repeated data.
- **Improves consistency** - a fact has one value across the database.
- **Reduces anomalies** in insert, update and delete.
- **Improves structure** - easier to maintain.
- **Maintains integrity** - keeps relationships and dependencies between data correct.

### Normal forms at a glance

| Normal form | Rule (in my words) |
|---|---|
| **1NF** | Every cell holds a single (atomic) value; no repeating groups |
| **2NF** | 1NF + every non-prime attribute depends on the **whole** candidate key (no partial dependency) |
| **3NF** | 2NF + no non-prime attribute depends on a candidate key **through another non-key attribute** (no transitive dependency) |
| **BCNF** | For every non-trivial FD X -> Y, **X is a superkey** |
| **4NF** | BCNF + no non-trivial **multivalued dependency** X ->> Y unless X is a superkey |
| **5NF** | 4NF + no non-trivial **join dependency** (the table cannot be split further losslessly except by keys) |

Terms used again and again (my addition, quick recap):
- **Functional dependency (FD) X -> Y**: if two rows have the same X, they must have the same Y.
- **Candidate key**: minimal set of attributes that determines all attributes.
- **Prime attribute**: an attribute that is part of **some** candidate key. **Non-prime**: part of no candidate key.
- **Superkey**: any set of attributes that contains a candidate key.

**In short:** Normalization = split big tables into smaller linked tables so each fact is stored once and anomalies disappear.

---

## ===== Normal Forms in DBMS =====

Normal forms are **step-by-step checkpoints** for a schema. Each level is **stricter** than the previous one, so a table in a higher form is automatically in all lower forms.

### Benefits of normalization
- Less duplicate data and less wasted storage.
- No insert, update and delete anomalies.
- Better consistency and integrity.
- Easier maintenance and easier schema changes later.

### Hierarchy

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

### 1NF - First Normal Form (atomic values)

**Rules:**
1. Every column holds **atomic** (indivisible) values - no lists, no sets, no repeating groups.
2. Every row is **unique** (there is a key).
3. Every column has a **unique name**.
4. The **order of rows** (and columns) does not matter.

#### Step 1 - unnormalized table (UNF)

| student_id | name | phones                  |
|------------|------|-------------------------|
| 1          | Asha | 9810000001, 9810000011  |
| 2          | Ravi | 9810000002              |
| 3          | Neha | 9810000003, 9810000033  |

`phones` holds **more than one value** in one cell -> not in 1NF. You cannot easily search "who has phone 9810000033", and you cannot put a key on a single phone.

#### Step 2 - convert to 1NF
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

### 2NF - Second Normal Form (no partial dependency)

**Rules:**
1. The table is in **1NF**.
2. Every **non-prime** attribute depends on the **whole** candidate key, not on just a part of it.

A **partial dependency** can only happen when the key is **composite** (two or more columns). If the key is a single column, a 1NF table is automatically in 2NF.

#### Step 1 - the 1NF table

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

#### Step 2 - remove partial dependencies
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

### 3NF - Third Normal Form (no transitive dependency)

**Rules:**
1. The table is in **2NF**.
2. No non-prime attribute depends on another non-prime attribute (**no transitive dependency**).

Formal test (used later for "highest normal form"): for every non-trivial FD **X -> Y**, at least one is true:
- **X is a superkey**, or
- **Y is a prime attribute** (part of some candidate key).

#### Step 1 - the 2NF table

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

#### Step 2 - remove the transitive dependency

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

### BCNF - Boyce-Codd Normal Form (stricter 3NF)

**Rule:** for **every** non-trivial FD **X -> Y**, **X must be a superkey**.

Difference from 3NF: 3NF allows X -> Y when Y is prime. BCNF does **not** allow that exception. So a table can be in 3NF but not BCNF when a **non-key attribute determines part of a key**.

#### Step 1 - a 3NF table that is not BCNF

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

#### Step 2 - decompose on the violating FD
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

### 4NF - Fourth Normal Form (no multivalued dependency)

**Rules:**
1. The table is in **BCNF**.
2. It has **no non-trivial multivalued dependency** X ->> Y unless X is a superkey.

**Multivalued dependency (MVD) X ->> Y:** one value of X decides a **set** of Y values, and that set is **independent** of the other columns. When a table holds two independent multi-valued facts about the same thing, you are forced to store **every combination**.

#### Step 1 - a BCNF table with two independent MVDs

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

#### Step 2 - split each MVD into its own table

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

### 5NF - Fifth Normal Form (no join dependency)

Also called **PJNF (Project-Join Normal Form)** (my addition: other name).

**Rules:**
1. The table is in **4NF**.
2. It has **no non-trivial join dependency** - it cannot be broken into smaller tables and rebuilt by joins, except in ways implied by its candidate keys.

**Join dependency (JD):** a table R satisfies JD *(R1, R2, ..., Rn) when R is always exactly the join of its projections R1...Rn. An MVD is a JD with only **two** parts; 5NF handles cases that need **three or more** parts.

#### Step 1 - a 4NF table with a 3-way join dependency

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

#### Step 2 - decompose into three projections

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

### Over-normalization

Splitting **too much** also hurts:
- **Complex queries** - many joins for simple questions; harder to write and maintain.
- **Performance overhead** - joins cost CPU and I/O, especially on big data.

**Remedy:** use **denormalization** (merge some tables back / add copies) in selected places, for example **reporting** systems.

### When to normalize vs denormalize

| Situation | Choose | Why |
|---|---|---|
| Transactional systems (banking, enterprise apps, OLTP) | **Normalize** | Integrity and correct updates matter most |
| Read-heavy systems (data warehouse, reports, analytics) | **Denormalize** | Query speed matters more than avoiding copies |

### Applications and advantages of normal forms
- **Consistency** - each fact is stored in one place.
- **Less redundancy** - less storage, fewer update and delete errors.
- **Query performance** - smaller tables can be faster to scan.
- **Easier maintenance** - change a fact in one place.
- **Better data modeling** - relationships between tables are clear.
- **Storage efficiency** - less overhead in large databases.

**In short:** 1NF atomic -> 2NF no partial -> 3NF no transitive -> BCNF every determinant is a key -> 4NF no independent multi-valued facts -> 5NF no join dependency.

---

## ===== Domain-Key Normal Form (DKNF) =====

**DKNF** is described as the **highest** normal form.

Two kinds of constraints are allowed:
- **Domain constraint** - which values a column may take (type, range, allowed list). Example: `marks BETWEEN 0 AND 100`.
- **Key constraint** - which column(s) uniquely identify a row. Example: `roll_no PRIMARY KEY`.

**Definition:** a relation is in DKNF when **every** constraint and dependency on it can be enforced **only** by domain constraints and key constraints. Then no insert/update/delete anomaly is possible.

Any other rule is a **general constraint** - a rule that needs triggers, assertions or application code. If a design needs one, it is **not** in DKNF.

### Example - a rule that breaks DKNF

Tables: `BUS(maker, reg_no)` and `REGISTRATION(reg_no, state)`.
Business rules:
1. If the maker is **Tata** or **Ashok**, and the state is **Karnataka**, the `reg_no` must **start with 'KA'**.
2. If the maker is **Volvo** or **Eicher**, and the state is **Karnataka**, the **third character** of `reg_no` must be 'X'.

These rules mix columns from two tables and look inside a value. They are **general constraints**, not domain or key constraints, so this design is **not in DKNF**. They need procedural checks (triggers/assertions).

Note: DKNF gives the strongest integrity, but many real rules simply cannot be written as domain + key rules, so DKNF is hard to reach in practice.

### Example - reaching DKNF step by step

#### Step 1 - table with a general constraint
STUDENT_RESULT(roll_no, marks, band). Rule: `band = 'Distinction'` when `marks >= 75`, else `band = 'Regular'`.

| roll_no | marks | band |
|---|---|---|
| 1 | 88 | Distinction |
| 2 | 62 | Regular |
| 3 | 79 | Distinction |
| 4 | 45 | Regular |

The rule links `band` to a **range** of `marks`. It is not a key rule (marks does not determine band as a key) and not a simple domain rule on one column. A row `(5, 40, 'Distinction')` would be accepted by keys and types alone -> anomaly possible -> **not DKNF**.

#### Step 2 - turn the rule into domains
Split by band. Each table's **domain** (CHECK on one column) now carries the rule, and `band` itself disappears (the table name says it).

**DISTINCTION_STUDENT(roll_no PK, marks CHECK 75..100)**

| roll_no | marks |
|---|---|
| 1 | 88 |
| 3 | 79 |

**REGULAR_STUDENT(roll_no PK, marks CHECK 0..74)**

| roll_no | marks |
|---|---|
| 2 | 62 |
| 4 | 45 |

```sql
DROP TABLE IF EXISTS student_result, distinction_student, regular_student CASCADE;

CREATE TABLE student_result (roll_no INT PRIMARY KEY, marks INT, band TEXT);
INSERT INTO student_result VALUES
 (1,88,'Distinction'),(2,62,'Regular'),(3,79,'Distinction'),(4,45,'Regular');

-- DKNF: only key + domain constraints
CREATE TABLE distinction_student (roll_no INT PRIMARY KEY,
                                  marks INT NOT NULL CHECK (marks BETWEEN 75 AND 100));
CREATE TABLE regular_student     (roll_no INT PRIMARY KEY,
                                  marks INT NOT NULL CHECK (marks BETWEEN 0 AND 74));

INSERT INTO distinction_student SELECT roll_no, marks FROM student_result WHERE band = 'Distinction';
INSERT INTO regular_student     SELECT roll_no, marks FROM student_result WHERE band = 'Regular';

-- Lossless proof: UNION the pieces, add the band back from the table name
WITH rebuilt AS (
  SELECT roll_no, marks, 'Distinction' AS band FROM distinction_student
  UNION ALL
  SELECT roll_no, marks, 'Regular' FROM regular_student
)
SELECT (SELECT COUNT(*) FROM (TABLE student_result EXCEPT TABLE rebuilt) x) AS missing_rows,
       (SELECT COUNT(*) FROM (TABLE rebuilt EXCEPT TABLE student_result) y) AS extra_rows;
-- result:
--  missing_rows | extra_rows
-- --------------+------------
--             0 |          0
-- A wrong row like (5, 40) in distinction_student is now rejected by the domain CHECK:
--   ERROR:  new row for relation "distinction_student" violates check constraint ...
```

(my addition) Note: this is a horizontal split (rows, rebuilt by `UNION`), not a vertical split (columns, rebuilt by `JOIN`) like the other normal forms. Also, "a roll_no is in only one of the two tables" would itself be a cross-table rule - a small sign of why full DKNF is rarely practical.

### Why DKNF is rarely used
- Most business rules can't be reduced to domain or key rules.
- Real databases usually stop at **BCNF, 4NF or 5NF** to balance integrity and performance.

### Key points

| Aspect | DKNF |
|---|---|
| Definition | All constraints expressible by domain + key constraints only |
| Goal | Remove every possible anomaly and irregular dependency |
| Allowed dependencies | Only domain and key constraints |
| Practical use | Very limited (too complex) |
| Advantage | Maximum integrity |
| Disadvantage | Hard to implement and maintain |

### Advantages
- **Better integrity** - all constraints and dependencies are preserved.
- **Less redundancy** - small focused relations.
- **Faster queries** on smaller tables.
- **Easier maintenance** - small independent relations are easy to change.
- **Flexibility** - clear constraints make schema changes easier.

### Disadvantages
- **More complexity** - hard to design and understand.
- **High cost** - converting a large database takes time, hardware and people.
- **Poor scalability** - many tiny relations become hard to handle as data grows.
- **Hard to implement** - complex rules don't fit into domains and keys.

**One line to remember:** DKNF = if keys and allowed-value rules alone can enforce everything, no anomaly can ever happen.

---

## ===== Dependency Preserving Decomposition =====

When we split R into R1, R2, ..., Rn, each FD should still be **checkable inside a single small table**. If it is, we never need a costly join just to check a rule.

**Definition:** let F be the FDs on R, and Fi = the FDs of F+ that use **only** attributes of Ri (the **projection** of F on Ri). The decomposition is **dependency preserving** if

```
(F1 ∪ F2 ∪ ... ∪ Fn)+  =  F+
```

Important: Fi is taken from **F+** (all implied FDs), not just from the FDs written in F.

### Benefits
- Original FDs can be enforced **without joins**.
- Usually combined with **lossless join**, so data can also be rebuilt exactly.
- Supports normalization to **3NF** (always possible with both properties) and **BCNF** (sometimes loses dependencies).
- Less redundancy, fewer anomalies, better performance and integrity.

### Three possible outcomes (two-table case)
R split into R1 (FDs F1) and R2 (FDs F2):

| Result | Meaning |
|---|---|
| (F1 ∪ F2)+ = F+ | **Dependency preserving** |
| (F1 ∪ F2)+ ⊂ F+ (proper subset) | **Not** dependency preserving - some FD is lost |
| (F1 ∪ F2)+ ⊃ F+ (proper superset) | **Impossible** - projections can't create new FDs |

### How to test (procedure)
1. For each Ri, find Fi: for every subset X of Ri, compute X+ (using F) and keep X -> (X+ ∩ Ri).
2. Take G = F1 ∪ F2 ∪ ... ∪ Fn.
3. For every FD X -> Y in the **original** F, compute X+ using **G**. If Y ⊆ X+ for all of them, the decomposition is preserving. If any fails, that FD is lost.

(my addition) A shortcut for step 3 that avoids listing every Fi: start `result = X`; repeat over each Ri: `result = result ∪ ((result ∩ Ri)+ ∩ Ri)` (closure using F) until nothing changes. If Y ⊆ result, the FD X -> Y is preserved.

### Worked example 1 - preserving
R(A, B, C, D), F = {A -> B, B -> C, C -> D}. Decompose into R1(A, B), R2(B, C), R3(C, D).

1. Project:
   - F1 on (A, B): A+ = ABCD -> keep **A -> B**. B+ = BCD -> B -> (nothing new in R1).
   - F2 on (B, C): B+ = BCD -> **B -> C**. C+ = CD -> nothing in R2.
   - F3 on (C, D): C+ = CD -> **C -> D**.
2. G = {A -> B, B -> C, C -> D}.
3. Each FD of F is directly in G -> **dependency preserving**. (A -> C and A -> D also follow by transitivity from G, same as from F.)

### Worked example 2 - looks lost, but is preserved (trap)
R(A, B, C), F = {A -> B, B -> C, C -> A}. Decompose into R1(A, B), R2(B, C).

At first sight `C -> A` is "lost" because no table has both C and A. Project **F+**:
1. F1 on (A, B): A+ = ABC -> **A -> B**; B+ = ABC -> **B -> A**.
2. F2 on (B, C): B+ = ABC -> **B -> C**; C+ = ABC -> **C -> B**.
3. G = {A -> B, B -> A, B -> C, C -> B}. Check C -> A with G: C+ = {C, B, A} -> contains A.

-> **Preserved.** Lesson: always project the **closure**, not only the written FDs.

### Worked example 3 - not preserving
R(A, B, C, D), F = {AB -> C, C -> D, D -> A}. Decompose into R1(A, B, C), R2(C, D).

1. Project:
   - F1 on (A, B, C): AB+ = ABCD -> **AB -> C**. C+ = {C, D, A} -> **C -> A** (derived via C -> D -> A). A+ = A, B+ = B.
   - F2 on (C, D): **C -> D**. D+ = {D, A} -> nothing in R2.
2. G = {AB -> C, C -> A, C -> D}.
3. Check `D -> A` with G: D+ = {D}. A is not in it -> **D -> A is lost** -> **not dependency preserving**.

### Worked example 4 - with real data (BCNF loses an FD)
R(A, B, C) = (student, subject, teacher), F = {AB -> C, C -> B}. Decompose into R1(C, B) and R2(A, C).
- F1 on (teacher, subject): **C -> B**.
- F2 on (student, teacher): A+ = A, C+ = CB -> nothing new in R2.
- Check AB -> C with G = {C -> B}: AB+ = AB. **Lost.**

The BCNF SQL block above already showed the effect: Ravi got two DBMS teachers and no single-table constraint could stop it. Checking that rule needs a **join** (or a trigger).

**One line to remember:** Dependency preserving = every original FD can still be checked inside one table, without joins.

---

## ===== Lossless Decomposition =====

A decomposition of R is **lossless** (lossless-join) when joining the pieces gives back **exactly** R:
- **no rows missing**, and
- **no extra (spurious) rows**.

If extra rows appear, the decomposition is **lossy** - we "lose" information because we can no longer tell real rows from fake ones.

```
         R                    R1 = πX(R)      R2 = πY(R)
  +-------------+   split   +---------+     +---------+
  |  original   |  ------>  |  part1  |     |  part2  |
  +-------------+           +---------+     +---------+
        ^                          \           /
        |       lossless:           \  JOIN   /
        +------- R1 ⋈ R2 = R  --------+------+
```

### Conditions (binary split of R into R1 and R2)
1. **Attribute coverage:** attributes(R1) ∪ attributes(R2) = attributes(R).
2. **Common attribute:** attributes(R1) ∩ attributes(R2) ≠ ∅.
3. **Key condition:** the common attributes are a **superkey of R1 or of R2**, i.e.
   `(R1 ∩ R2) -> R1` **or** `(R1 ∩ R2) -> R2` (check with the closure of R1 ∩ R2).

Caution: just "moving to 1NF/2NF/3NF/BCNF" does not automatically make a split lossless. You must **check** it (or use the standard 3NF / BCNF decomposition algorithms, which are designed to be lossless).

### How to check - worked example 1 (lossless)
R(A, B, C, D), F = {A -> B, B -> C, C -> D}. Split into R1(A, B, C), R2(C, D).
1. R1 ∪ R2 = ABCD = R. ✓
2. R1 ∩ R2 = {C} ≠ ∅. ✓
3. C+ = {C, D} ⊇ R2. ✓ So C is a key of R2.

-> **Lossless.**

### Worked example 2 (lossy)
R(A, B, C), F = {A -> B}. Split into R1(A, B), R2(B, C).
1. Union = ABC ✓. 2. Intersection = {B} ✓.
3. B+ = {B}. It covers neither R1 (needs A) nor R2 (needs C). ✗

-> **Lossy.** Data example below.

### Employee example (lossless)
EMPLOYEE(emp_id, ename, salary, dept_id, dname), FDs: emp_id -> ename, salary, dept_id; dept_id -> dname.
- R1 = EMP_DESC(emp_id, ename, salary, dept_id)
- R2 = DEPT_DESC(dept_id, dname)
- Common attribute: `dept_id`. dept_id+ = {dept_id, dname} = R2 -> it is a key of R2 -> **lossless**.

```sql
DROP TABLE IF EXISTS employee_full, emp_desc, dept_desc, order_ship, order_city, city_courier CASCADE;

-- Lossless split (common attribute dept_id is a key of dept_desc)
CREATE TABLE employee_full (emp_id INT PRIMARY KEY, ename TEXT, salary INT, dept_id INT, dname TEXT);
INSERT INTO employee_full VALUES
 (1,'Asha',50000,10,'Sales'),
 (2,'Ravi',42000,10,'Sales'),
 (3,'Neha',61000,20,'HR');

CREATE TABLE emp_desc  AS SELECT emp_id, ename, salary, dept_id FROM employee_full;
CREATE TABLE dept_desc AS SELECT DISTINCT dept_id, dname FROM employee_full;

SELECT 'employee' AS test,
       (SELECT COUNT(*) FROM (TABLE employee_full EXCEPT
          SELECT e.emp_id, e.ename, e.salary, e.dept_id, d.dname
          FROM emp_desc e JOIN dept_desc d USING (dept_id)) x) AS missing_rows,
       (SELECT COUNT(*) FROM (
          SELECT e.emp_id, e.ename, e.salary, e.dept_id, d.dname
          FROM emp_desc e JOIN dept_desc d USING (dept_id)
          EXCEPT TABLE employee_full) y) AS extra_rows;
-- result:
--    test   | missing_rows | extra_rows
-- ----------+--------------+------------
--  employee |            0 |          0

-- Lossy split: ORDER_SHIP(order_id, city, courier) with only order_id -> city.
-- Split on city, which is a key of neither part.
CREATE TABLE order_ship (order_id INT, city TEXT, courier TEXT);
INSERT INTO order_ship VALUES
 (101,'Pune','BlueDart'),
 (102,'Pune','DTDC');

CREATE TABLE order_city   AS SELECT DISTINCT order_id, city FROM order_ship;
CREATE TABLE city_courier AS SELECT DISTINCT city, courier FROM order_ship;

SELECT oc.order_id, oc.city, cc.courier
FROM order_city oc JOIN city_courier cc USING (city)
ORDER BY 1, 3;
-- result: 4 rows instead of 2
--  order_id | city | courier
-- ----------+------+----------
--       101 | Pune | BlueDart
--       101 | Pune | DTDC      <- spurious
--       102 | Pune | BlueDart  <- spurious
--       102 | Pune | DTDC
```

### Armstrong's axioms and lossless join
Armstrong's axioms don't prove losslessness by themselves. They are the rules used to compute **closures**, and the closure of (R1 ∩ R2) is what tells us if the split is lossless.

| Axiom | Rule |
|---|---|
| **Reflexivity** | If Y ⊆ X then X -> Y |
| **Augmentation** | If X -> Y then XZ -> YZ |
| **Transitivity** | If X -> Y and Y -> Z then X -> Z |

### Splitting into 3 or more tables (my addition)
The binary test works step by step: if R is split losslessly into R1 and R2, and R2 is then split losslessly into R3 and R4, then {R1, R3, R4} is lossless. For a split given all at once, use the **chase (tableau) test**:

1. Make a table with one row per Ri and one column per attribute of R.
2. In row i, write `a` (distinguished) in the columns of Ri, and `b_i` in the others.
3. For each FD X -> Y: if two rows agree on all X columns, make them agree on Y (prefer `a`).
4. Repeat until nothing changes. If some row becomes **all `a`**, the split is **lossless**.

Example: R(A, B, C, D), F = {A -> B, B -> C, C -> D}, split into (A, B), (B, C), (C, D).

```
start:              A    B    C    D
  R1 (A,B)          a    a    b1   b1
  R2 (B,C)          b2   a    a    b2
  R3 (C,D)          b3   b3   a    a

B -> C: rows R1, R2 agree on B (a)  -> R1.C becomes a
  R1                a    a    a    b1
C -> D: rows R1, R2, R3 agree on C (a) -> D becomes a for all
  R1                a    a    a    a     <- all a  => LOSSLESS
```

### Algorithms that give lossless results
- **BCNF decomposition** - always lossless (may lose dependencies).
- **3NF synthesis** - always lossless **and** dependency preserving.

### Advantages of lossless decomposition
- **Less redundancy** - repeated data removed, storage saved.
- **Easier maintenance** - small tables are simpler to update.
- **Better integrity** - only related attributes stay together.
- **Flexibility** - one relation can change without touching the others.

(The page lists no disadvantages. My addition: more tables means more joins at read time.)

**One line to remember:** Lossless = join the pieces and you get exactly the original - the common columns must be a key of at least one piece.

---

## ===== How to Find the Highest Normal Form of a Relation =====

Goal: find the **highest** of 1NF, 2NF, 3NF, BCNF that the relation satisfies. We assume every relation is at least in **1NF** (all values atomic).

Prerequisites: functional dependencies, attribute closure, candidate keys.

### Steps

1. **Find all candidate keys.** Use closures. Tip (my addition): attributes that never appear on the right side of any FD must be in **every** key - start from them.
2. **Mark prime and non-prime attributes.** Prime = in at least one candidate key.
3. **Check 1NF.** All values atomic? A cell like `{Math, Science}` breaks 1NF.
4. **Check 2NF.** No non-prime attribute depends on a **proper part** of a candidate key. Any partial dependency -> not 2NF.
5. **Check 3NF.** For every FD X -> Y: X is a superkey **or** Y is prime. Otherwise -> not 3NF (transitive dependency).
6. **Check BCNF.** For every FD X -> Y: X is a superkey. Otherwise -> not BCNF.

The **first** test that fails tells you the answer: the highest normal form is the one **just before** it.

```
 1NF? --no--> not even 1NF
  | yes
 2NF? --no--> answer 1NF
  | yes
 3NF? --no--> answer 2NF
  | yes
 BCNF? --no--> answer 3NF
  | yes
 answer BCNF
```

### Worked example 1 -> answer 1NF
R(A, B, C, D, E), F = {AB -> C, C -> D, B -> E}

1. Keys: A and B never appear on a right side, so both are in every key. AB+ = {A, B} -> C -> D, B -> E = **ABCDE**. Candidate key = **AB** (only one, since every key must contain AB).
2. Prime = {A, B}; non-prime = {C, D, E}.
3. 1NF: yes (atomic).
4. 2NF: `B -> E` - B is a proper part of key AB, E is non-prime -> **partial dependency**. ✗

**Highest normal form = 1NF.**

### Worked example 2 -> answer 2NF
R(A, B, C, D), F = {A -> B, B -> C, A -> D}

1. Keys: A+ = {A, B, C, D} -> key **A**. A is on no right side, so every key has A; A is already a key -> only key.
2. Prime = {A}; non-prime = {B, C, D}.
3. 1NF ✓.
4. 2NF: the key has one attribute, so no partial dependency is possible ✓.
5. 3NF: `B -> C` - B is not a superkey, C is not prime ✗ (A -> B -> C is transitive).

**Highest normal form = 2NF.**

### Worked example 3 -> answer 3NF
R(A, B, C), F = {AB -> C, C -> B}

1. Keys: A is on no right side -> in every key. A+ = A. AB+ = ABC -> key **AB**. AC+ = {A, C, B} -> key **AC**.
2. Prime = {A, B, C}; non-prime = none.
3. 1NF ✓. 4. 2NF ✓ (no non-prime attributes at all).
5. 3NF: AB -> C (AB superkey ✓); C -> B (C not superkey, but B is prime ✓). In 3NF.
6. BCNF: C -> B, C is not a superkey ✗.

**Highest normal form = 3NF.** (This is the student/subject/teacher table from the BCNF section.)

### Worked example 4 -> answer BCNF
R(A, B, C, D), F = {A -> BCD, BC -> A}

1. Keys: A+ = ABCD -> key **A**. BC+ = {B, C, A, D} -> key **BC**. (B+ = B, C+ = C, so BC is minimal.)
2. Prime = {A, B, C}; non-prime = {D}.
3-5. 1NF ✓, 2NF ✓ (D depends on whole keys), 3NF ✓.
6. BCNF: left sides are A and BC - both superkeys ✓.

**Highest normal form = BCNF.**

### Key points
- Always check in order: 1NF -> 2NF -> 3NF -> BCNF.
- 1NF: no multi-valued cells.
- 2NF: no partial dependency.
- 3NF: no transitive dependency.
- BCNF: every determinant is a superkey.
- The first form that fails decides the answer.

**One line to remember:** Find keys -> mark prime -> test 2NF, 3NF, BCNF in order -> stop at the first failure.

---

## ===== Denormalization =====

**Denormalization** is an **optimization**: we **deliberately add redundant or precomputed data** to an already **normalized** database so that **reads become faster**.
- Fewer expensive **joins**.
- Fewer repeated **calculations**.
- Used in **read-heavy** apps, **reporting** and **data warehouses**.
- Cost: **more storage** and the job of keeping copies **in sync**.

### How it works
You start from a normalized design and then **selectively combine or copy** data for the queries that run most often.

### Example - normalized vs denormalized

**Normalized:** customers and orders in separate tables. Showing an order with the customer's name needs a JOIN.

**Denormalized:** copy `customer_name` and `city` into the orders table. The same report is a single-table query - but if a customer's city changes, many order rows may need updating.

```sql
DROP TABLE IF EXISTS customers, orders, orders_denorm, daily_sales CASCADE;
DROP MATERIALIZED VIEW IF EXISTS mv_city_sales;

-- Normalized design
CREATE TABLE customers (customer_id INT PRIMARY KEY, name TEXT, city TEXT);
CREATE TABLE orders (order_id INT PRIMARY KEY, customer_id INT REFERENCES customers,
                     order_date DATE, amount NUMERIC(8,2));
INSERT INTO customers VALUES (1,'Asha','Pune'),(2,'Karan','Delhi');
INSERT INTO orders VALUES
 (501,1,'2026-12-01',1200.00),
 (502,2,'2026-12-01', 800.00),
 (503,1,'2026-12-02', 450.00);

-- Read needs a JOIN
SELECT o.order_id, c.name, c.city, o.amount
FROM orders o JOIN customers c USING (customer_id) ORDER BY o.order_id;
-- result:
--  order_id | name  | city  | amount
-- ----------+-------+-------+---------
--       501 | Asha  | Pune  | 1200.00
--       502 | Karan | Delhi |  800.00
--       503 | Asha  | Pune  |  450.00

-- Technique 1: duplicate fields (customer name/city copied into orders)
CREATE TABLE orders_denorm AS
SELECT o.order_id, o.customer_id, c.name AS customer_name, c.city, o.order_date, o.amount
FROM orders o JOIN customers c USING (customer_id);

SELECT order_id, customer_name, city, amount FROM orders_denorm ORDER BY order_id;  -- no JOIN
-- result: same 3 rows as above

-- The price: Asha moves to Mumbai -> every copy must be updated
UPDATE customers SET city = 'Mumbai' WHERE customer_id = 1;
UPDATE orders_denorm SET city = 'Mumbai' WHERE customer_id = 1;
-- (UPDATE 2 - two rows had to change for one real-world fact)

-- Technique 2: summary table with precomputed aggregates
CREATE TABLE daily_sales AS
SELECT order_date, COUNT(*) AS orders, SUM(amount) AS total
FROM orders GROUP BY order_date;
SELECT * FROM daily_sales ORDER BY order_date;
-- result:
--  order_date | orders |  total
-- ------------+--------+---------
--  2026-12-01 |      2 | 2000.00
--  2026-12-02 |      1 |  450.00

-- Technique 3: materialized view (stored query result, refreshed when needed)
CREATE MATERIALIZED VIEW mv_city_sales AS
SELECT c.city, SUM(o.amount) AS total
FROM orders o JOIN customers c USING (customer_id) GROUP BY c.city;
INSERT INTO orders VALUES (504,2,'2026-12-03',300.00);
REFRESH MATERIALIZED VIEW mv_city_sales;
SELECT * FROM mv_city_sales ORDER BY city;
-- result:
--   city  |  total
-- --------+---------
--  Delhi  | 1100.00
--  Mumbai | 1650.00
```

### Common techniques

| Technique | Example |
|---|---|
| **Duplicate selected fields** | Store customer name inside orders |
| **Store precomputed values** | Keep `order_total` instead of summing items every time |
| **Summary / aggregate tables** | Daily or monthly sales totals |
| **Merge frequently joined tables** | Product + product_details as one table |
| **Materialized views** | Store a query's result on disk, refresh when needed |

### When to use vs avoid

| Use denormalization when | Avoid it when |
|---|---|
| The app is **read-heavy** | The app is **write-heavy** with frequent updates |
| Joins are **expensive and frequent** | Normalized queries are **already fast enough** |
| Workload is **reporting / analytics** | **Sync cost** is more than the read gain |
| The same **aggregations repeat** often | **Strict consistency** is hard to keep |

Rule: denormalize **only after** you have measured a real bottleneck (query analysis, benchmarks).

### Limitations
- **More storage** for copies and precomputed data.
- **Inconsistency risk** - copies that are not updated together become stale.
- **Costlier updates** - one change touches many rows.
- **More maintenance** - extra code/triggers/jobs to keep copies in sync.

### Normalization vs denormalization

| Point | Normalization | Denormalization |
|---|---|---|
| Data | Each fact stored once | Facts copied / precomputed |
| Reads | Often need joins | Fewer joins, faster |
| Writes | Simple, one place | Must update every copy |
| Consistency | Easy | Harder |
| Storage | Less | More |
| Best for | Write-heavy, OLTP, consistency-critical | Read-heavy, reports, analytics, warehouses |

**One line to remember:** Denormalization = trade extra storage and harder writes for faster reads, done on purpose after measuring.

---

## ===== Data Replication =====

**Data replication** = keeping **copies of the same data at several sites/nodes** of a distributed database.

Goals: better **availability**, **reliability**, **performance** and **fault tolerance**.
- Users read from a **local** copy.
- The system keeps working when some sites **fail**.
- Load is **spread** across servers.

Terms: data is copied from a **source** (also called **publisher**) to a **replica** (also called **subscriber** or **target**), so users everywhere see consistent, up-to-date data.

(my addition) Link to this section: normalization removes *unplanned* redundancy inside one database; replication and denormalization add *planned, controlled* redundancy for speed and safety.

### Why we need it
- Data stays available if one server fails.
- Faster access through local copies.
- More reliability and fault tolerance.
- **Load balancing** - reads spread over replicas.
- Easier **disaster recovery** and backups.

### Types of replication

| Type | How it works | Good for |
|---|---|---|
| **Transactional** | Full copy first, then every change sent **in real time and in the same order** -> transactional consistency | Server-to-server needing accuracy: banking, e-commerce |
| **Snapshot** | Sends the whole data **as it is at one moment**, periodically; does not track single changes | Data that changes rarely. Slow because the full set is resent |
| **Merge** | Publisher **and** subscribers change data independently; changes are **merged** later | Mobile / offline users who sync later, field data apps. Complex |
| **Master-slave** | One **master** takes all writes; **slaves** have read-only copies | Simple sync, high consistency |
| **Multi-master** | **Every** node accepts writes and passes them to the others | Large high-availability systems; needs **conflict detection and resolution** |
| **Peer-to-peer** | Each node is both master and slave, handles reads and writes | Redundancy, high availability |
| **Single source** | One source feeds many targets | Central control, distributed reads; adds load on the source |

```
Master-slave                      Multi-master / peer-to-peer
                                     
   writes                            writes      writes
     |                                 |            |
  [MASTER] ---copy---> [SLAVE 1]    [NODE A] <---> [NODE B]
     |                 (reads)          ^ \        / ^
     +-------copy----> [SLAVE 2]        |  \      /  |
                       (reads)          |   [NODE C] |
                                        +-- writes --+
```

### Replication schemes

#### 1. Full replication
The **whole database** is copied to **every** site.
- Advantages: very high availability; fast local queries; good performance for global queries.
- Disadvantages: hard concurrency control; updates are slow because every site must change; consistency is complex; much more storage.

```
 users --> [central server] --> original DB ==full copy==> replica DB (at every site)
```

#### 2. No replication
Each data item is stored at **exactly one** site.
- Advantages: few concurrency problems; simple recovery and management.
- Disadvantages: poor availability (single point of failure); slower responses because access is centralized.

#### 3. Partial replication
Only **some fragments** are copied, chosen by importance or how often they are read.
- Advantages: saves storage; flexible; good performance for critical data.
- Disadvantages: complex setup; different sites may see different data.

### Advantages
- **Better performance** - read from a nearby replica.
- **Higher availability** - copies keep serving during failures.
- **Scalability** - reads spread out, less load on the primary.
- **Faster responses** - nearby copies answer quickly.
- **Reliability** - many copies protect against loss or corruption.

### Disadvantages
- **Complexity** - careful setup and synchronization needed.
- **Inconsistency risk** - simultaneous updates at different sites can conflict.
- **More storage and bandwidth**.
- **Maintenance overhead** - monitoring and admin work.
- **Update conflicts** - need resolution rules.

### Applications
- **OLTP** (online transaction processing)
- **Data warehousing and analytics**
- **Distributed database systems**
- **CDNs** (content delivery networks)
- **Cloud and high-availability systems**

(my addition) In PostgreSQL, built-in **streaming replication** is master-slave style (primary + read-only standbys), and **logical replication** works like publisher/subscriber:

```sql
-- no-run
-- needs two separate servers; shown only for the shape of the commands
-- on the publisher (source):
CREATE PUBLICATION shop_pub FOR TABLE orders, customers;
-- on the subscriber (replica):
CREATE SUBSCRIPTION shop_sub
  CONNECTION 'host=primary.example dbname=shop user=replicator'
  PUBLICATION shop_pub;
```

**One line to remember:** Replication = same data on many sites for availability and speed, paid for with sync complexity and possible conflicts.

---

### One line to remember
Normalization splits tables so every fact lives in one place (1NF -> 2NF -> 3NF -> BCNF -> 4NF -> 5NF -> DKNF), each split must be **lossless** and ideally **dependency preserving**, and denormalization/replication add redundancy back only on purpose.

---

## Practice questions

**Practice question 1.** R(W, X, Y, Z), F = {W -> X, X -> Y, Y -> X, X -> Z}. R is split into R1(W, X), R2(X, Y), R3(Y, Z). Is the split lossless? Is it dependency preserving?

<details><summary>Answer</summary>

**Lossless:** join the pieces two at a time.
- R2(X, Y) and R3(Y, Z): common = Y. Y+ = {Y, X, Z} covers R2 and R3 -> lossless, giving (X, Y, Z).
- R1(W, X) and (X, Y, Z): common = X. X+ = {X, Y, Z} covers (X, Y, Z) -> lossless.
So the whole split is **lossless**.

**Dependency preserving:** project the closure on each table.
- R1(W, X): W+ = WXYZ -> **W -> X**. X+ = XYZ -> nothing new inside R1.
- R2(X, Y): **X -> Y**, **Y -> X**.
- R3(Y, Z): Y+ = {Y, X, Z} -> **Y -> Z**. Z+ = Z.
- G = {W -> X, X -> Y, Y -> X, Y -> Z}.
- The only FD of F not written in G is `X -> Z` (no table has both X and Z). Check it with G: X+ = {X, Y, Z} -> contains Z ✓.

So it is **dependency preserving** too. Answer: **lossless and dependency preserving**. (Trap: `X -> Z` looks lost, but it comes back through `X -> Y -> Z`.)
</details>

**Practice question 2.** Find the highest normal form of R(P, Q, R, S, T) with F = {P -> Q, Q -> R, PS -> T}.

<details><summary>Answer</summary>

- P and S are on no right side -> in every key. PS+ = {P, S, Q, R, T} = all -> key **PS** (only key).
- Prime = {P, S}; non-prime = {Q, R, T}.
- 2NF: P -> Q, P is a proper part of PS, Q non-prime -> **partial dependency**. ✗

**Highest normal form = 1NF.**
Decomposition to fix it (3NF): (P, Q), (Q, R), (P, S, T).
</details>

**Practice question 3.** R(E, F, G, H), FDs = {EF -> G, G -> F, G -> H}. Find the candidate keys. Is R in BCNF? Can R be split into BCNF tables that are **both** lossless and dependency preserving? If not, give a 3NF design that is.

<details><summary>Answer</summary>

**Keys:** E is on no right side -> in every key. E+ = E. EF+ = {E, F, G, H} -> key **EF**. EG+ = {E, G, F, H} -> key **EG**. (EH+ = EH, not a key.)
Prime = {E, F, G}; non-prime = {H}.

**BCNF?** `G -> F` and `G -> H`: G is not a superkey -> **not BCNF**. (Also `G -> H` has a non-prime right side and G is a part of key EG -> partial dependency, so R is only in **1NF**.)

**BCNF split on G -> FH:** R1(G, F, H) with key G, R2(E, G) with key EG.
- Lossless: common = G, G+ = {G, F, H} = R1 -> ✓.
- Preserved? R1 gives G -> F, G -> H. R2 gives nothing (E+ = E, G+ inside R2 = G). Check `EF -> G` using only the projected FDs {G -> F, G -> H}: EF+ = {E, F}. ✗ **Lost.**
- Any BCNF design must separate G from F (because `G -> F` with G not a key), so `EF -> G` (which needs E, F and G together) always spans tables. So **no** BCNF split is both lossless and dependency preserving.

**3NF design (synthesis):** one table per FD group of the canonical cover {EF -> G, G -> FH}:
- T1(E, F, G) - contains key EF, so the split is lossless.
- T2(G, F, H) - key G.
- Preserves `EF -> G` (in T1) and `G -> F`, `G -> H` (in T2).
- T1 is in 3NF but not BCNF (`G -> F`, F is prime). This is the usual trade-off: 3NF keeps every dependency, BCNF may not.
</details>

**Practice question 4.** A table STUDENT_CLUB(student, club, sport) stores each student's clubs and sports, and clubs and sports are unrelated. It holds every club × sport combination per student. Which normal form does it break, and what is the fix?

<details><summary>Answer</summary>

It has two independent multivalued dependencies: `student ->> club` and `student ->> sport`. The only key is all three columns, so it is in BCNF, but `student` is not a superkey, so it **breaks 4NF**.
Fix: split into STUDENT_CLUB(student, club) and STUDENT_SPORT(student, sport). The split is lossless because joining on `student` rebuilds all the combinations.
</details>

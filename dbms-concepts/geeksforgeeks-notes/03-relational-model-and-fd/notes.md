# Relational Model and Functional Dependencies
> Source topics: GeeksforGeeks DBMS tutorial, section 3. Notes are in my own words.

## ===== Relational Model =====
The **relational model** keeps data in **tables**, called **relations**. A table has **rows** and **columns**.
- A **row** = one record / one entity (one student).
- A **column** = one attribute of that entity (name, age).

It is the step that turns an **ER design** into something a real RDBMS (PostgreSQL, MySQL, Oracle) can build.

Example relation `STUDENT` (my data):
```
STUDENT
+---------+-------+-----------+------------+-----+
| roll_no | name  | city      | phone      | age |
+---------+-------+-----------+------------+-----+
| 101     | Asha  | Pune      | 9800000001 | 20  |
| 102     | Ravi  | Indore    | 9800000002 | 21  |
| 103     | Neha  | Pune      | NULL       | 20  |
| 104     | Karan | Bhopal    | 9800000004 | 22  |
+---------+-------+-----------+------------+-----+
```

### Key terms
| Term | Meaning | In STUDENT |
|---|---|---|
| **Attribute** | a property (column) | roll_no, name ... |
| **Relation schema** | relation name + its attributes. Many relation schemas together = a **relational (database) schema** | STUDENT(roll_no, name, city, phone, age) |
| **Tuple** | one row | (101, Asha, Pune, ...) |
| **Relation instance** | the set of tuples **at one moment**; changes with insert/update/delete | the 4 rows above |
| **Degree** | number of attributes (columns) | 5 |
| **Cardinality** | number of tuples (rows) | 4 |
| **NULL** | value unknown / not available | Neha's phone |

### Types of keys (short list – details in the next topic)
1. **Primary key** – the chosen unique, non-NULL identifier.
2. **Candidate key** – any minimal set of attributes that can identify a row.
3. **Super key** – any set that identifies a row, minimal or not.
4. **Foreign key** – an attribute that refers to the primary key of another (or the same) relation.
5. **Composite key** – a key made of 2+ attributes.

### Relational model notation
```
R(A1, A2, ..., An)        a relation schema R of degree n
Q, R, S                   relation names (uppercase)
q, r, s                   relation states / instances (lowercase)
t, u, v                   tuples
STUDENT                   the name also means "the current set of tuples in STUDENT"
STUDENT.name  (R.A)       attribute A qualified with its relation
t[Ai]  or  t.Ai           the value of attribute Ai in tuple t
```

### Characteristics of the relational model
- **Data as tables** – rows = records, columns = fields.
- **Atomic values** – each cell holds **one** value; no lists or nested data.
- **Unique keys** – each table has a primary key, so no duplicate rows.
- **Attribute domain** – each column has a set of allowed values.
- **Data independence** – logical and physical schema can change without breaking applications.
- **Relational operations** – selection, projection, join, union, intersection.
- **Consistency** – constraints reduce redundancy and anomalies.
- **Set-based** – a table is treated as a **set** of tuples (set theory).

### Constraints
**Constraints** are conditions the data must always satisfy. The DBMS checks them **before** insert, update or delete. If a change breaks a constraint, the operation **fails**.

#### 1. Domain constraints
Each value must be **atomic** and must come from the attribute's **domain** (its data type and allowed values).

| Category | Types |
|---|---|
| Numeric | integers (SMALLINT, INT, BIGINT), reals (REAL, DOUBLE PRECISION) |
| Character | fixed length CHAR(n), variable VARCHAR(n), TEXT |
| Boolean | TRUE / FALSE |
| Special | DATE, TIME, TIMESTAMP, MONEY |

```sql
-- Domain constraints come from data types (and CHECK, my addition)
DROP TABLE IF EXISTS student CASCADE;
CREATE TABLE student (
  roll_no   INT PRIMARY KEY,
  name      VARCHAR(30) NOT NULL,
  is_hostel BOOLEAN,
  joined_on DATE,
  fee       MONEY,
  age       SMALLINT CHECK (age BETWEEN 15 AND 60)
);
INSERT INTO student VALUES (101, 'Asha', TRUE, '2025-07-15', 45000, 20);
SELECT roll_no, name, is_hostel, joined_on, age FROM student;
-- roll_no | name | is_hostel | joined_on  | age
--     101 | Asha | t         | 2025-07-15 |  20
```

```sql
-- no-run (deliberate domain errors)
INSERT INTO student VALUES ('abc', 'Ravi', FALSE, '2025-07-15', 40000, 21);
-- ERROR:  invalid input syntax for type integer: "abc"
INSERT INTO student VALUES (102, 'Ravi', FALSE, '2025-07-15', 40000, 5);
-- ERROR:  new row for relation "student" violates check constraint "student_age_check"
```

#### 2. Key integrity
- Every relation must have **at least one key** that identifies each tuple.
- Key values must be **unique** and **not NULL**.
- Example: `roll_no` in STUDENT – no two students share a roll number.

#### 3. Referential integrity
- Values of an attribute in one relation must **match existing values** of an attribute in another relation (or the same one).
- Example: `STUDENT.branch_code` must exist in `BRANCH.branch_code`.
- **Referencing relation** = STUDENT (holds the foreign key). **Referenced relation** = BRANCH.

```
 STUDENT (referencing)                 BRANCH (referenced)
 roll_no | name | branch_code  ---->   branch_code | branch_name
 101     | Asha | CS                   CS          | Computer Science
 102     | Ravi | EE                   EE          | Electrical
 103     | Neha | CS                   CV          | Civil       <- no student uses CV
```

### Anomalies under referential integrity
An **anomaly** is an irregular result when we change data. With the two tables above:
- **Insertion anomaly (in the referencing table):** inserting a student with branch `ME` fails, because `ME` is not in BRANCH.
- **Deletion / update anomaly (in the referenced table):** deleting or changing branch `CS` fails, because students still use it. Deleting `CV` is fine – nobody refers to it.

```sql
-- Referential integrity: the allowed operations
DROP TABLE IF EXISTS student CASCADE;
DROP TABLE IF EXISTS branch CASCADE;
CREATE TABLE branch (branch_code CHAR(2) PRIMARY KEY, branch_name VARCHAR(30));
CREATE TABLE student (
  roll_no INT PRIMARY KEY,
  name VARCHAR(30),
  branch_code CHAR(2) REFERENCES branch(branch_code)
);
INSERT INTO branch VALUES ('CS','Computer Science'), ('EE','Electrical'), ('CV','Civil');
INSERT INTO student VALUES (101,'Asha','CS'), (102,'Ravi','EE'), (103,'Neha','CS');

DELETE FROM branch WHERE branch_code = 'CV';   -- OK: nobody refers to CV
SELECT branch_code FROM branch ORDER BY branch_code;
-- branch_code
-- CS
-- EE
```

```sql
-- no-run (deliberate errors, continue from the block above)
INSERT INTO student VALUES (104, 'Karan', 'ME');
-- ERROR:  insert or update on table "student" violates foreign key constraint "student_branch_code_fkey"
-- DETAIL:  Key (branch_code)=(ME) is not present in table "branch".
DELETE FROM branch WHERE branch_code = 'CS';
-- ERROR:  update or delete on table "branch" violates foreign key constraint "student_branch_code_fkey" on table "student"
-- DETAIL:  Key (branch_code)=(CS) is still referenced from table "student".
```

### Codd's rules
E. F. Codd gave **12 rules** (numbered 0–12 in many books, my addition) that a system must follow to be truly relational. They stress data independence, consistency and structure. The three discussed here:

| Rule | Name | Meaning |
|---|---|---|
| 1 | **Information rule** | All information is stored as values in **tables**. |
| 2 | **Guaranteed access rule** | Every single value can be reached using **table name + primary key + column name**. |
| 5 | **Comprehensive data sub-language rule** | There must be a language (like SQL) that can express **all** relational work: define, query, update, constraints. |

### Advantages
- **Simple** – tables are easy to understand.
- **Flexible** – fits many kinds of data needs.
- **Secure** – good access control features.
- **Accurate data** and **data integrity** – constraints keep data correct.
- **Easy operations** – querying and changing data is simple.

### Disadvantages
- **Performance** can drop with very large databases.
- **Complex data** (deep hierarchies, highly connected data) may fit better in **graph or document** databases.
- **Normalization overhead** – many small tables mean more joins and slower, more complex queries.

**In short:** relational model = data in tables with atomic values, protected by domain, key and referential-integrity constraints.

## ===== Types of Keys in the Relational Model =====
Keys give **uniqueness**, **integrity** and **fast access**. They:
1. identify each row,
2. stop duplicates and keep data consistent,
3. link tables together.

### Why keys matter
- **Uniqueness** – every record can be told apart.
- **Data integrity** – no duplicate or inconsistent data.
- **Efficient retrieval** – keys connect tables and help queries run faster.
- Without keys, large databases become slow and error-prone.

Running example (my data): `STUDENT(stud_no, name, phone, email, city)` and `STUDENT_COURSE(stud_no, course_no)`.

```
            Super keys  (any set that identifies a row)
        +------------------------------------------+
        |   Candidate keys (minimal super keys)    |
        |   +----------------------------------+   |
        |   |  Primary key (the chosen one)    |   |
        |   +----------------------------------+   |
        |   other candidate keys = Alternate keys  |
        +------------------------------------------+
```

### 1. Candidate key
- A **minimal** set of attributes that uniquely identifies a tuple = a **minimal super key** (no extra attribute).
- Values are unique. Every table has **at least one** candidate key. A table can have **many** candidate keys but only **one** primary key.
- Example: `stud_no` in STUDENT; `phone` too (if phones are unique).
- Composite candidate key: `{stud_no, course_no}` in STUDENT_COURSE.

### 2. Super key
- Any set of one or more attributes that uniquely identifies a tuple, **even with extra attributes**.
- Adding any column to a unique column still gives a super key.
- Examples: `{stud_no}`, `{stud_no, name}`, `{stud_no, phone}`, `{phone, city}`.
- (my addition) If a relation has n attributes and one candidate key of size 1, it has 2^(n-1) super keys (every set containing that key).

### 3. Alternate key
- A candidate key **not chosen** as the primary key. Sometimes also called a **secondary key** in this sense.
- Can have one or more columns.
- Example: `stud_no` and `phone` are both candidate keys. Pick `stud_no` as primary → `phone` is the alternate key.

### 4. Foreign key
- An attribute in one table that refers to the **primary key of another** table.
- **Referencing table** = holds the FK. **Referenced table** = the one whose PK is pointed to.
- It links tables, acts as a cross-reference and protects integrity.
- Unlike a PK, an FK **can repeat** and **can be NULL**.
- Example: `STUDENT_COURSE.stud_no` → `STUDENT.stud_no`. It repeats because one student takes many courses.

### 5. Partial key
- Part of a **weak entity's** identifier. It **cannot identify a row alone**.
- It identifies rows only when combined with the owner (strong entity) key.
- Cannot be NULL; can be one or more columns.
- Example: in `DEPENDENT(emp_no, dep_name)`, `dep_name` is the partial key – two employees can both have a child named "Riya", but (emp_no, dep_name) is unique.

### 6. Primary key
- The candidate key **chosen** to identify each row.
- **Never NULL**, always unique. Can be single or composite.
- The DB uses it to organise data and search fast (an index is built on it).
- Every primary key is a candidate key, but not every candidate key becomes the primary key.

### 7. Secondary key
- Attribute(s) used for **searching**, which do **not** guarantee uniqueness.
- Many rows can share the value. Usually backed by an **index** to speed up lookups.
- Example: `name` – there can be two students called "Asha", but we still search by name.

### 8. Unique key
- A **constraint** that keeps values in one column (or a group of columns) **unique**.
- Allows NULL. (The source says only one NULL; **in PostgreSQL, standard SQL and MySQL, many NULLs are allowed** in a UNIQUE column because NULL is not equal to NULL; SQL Server allows one – my addition. PostgreSQL 15+ can block repeated NULLs with `UNIQUE NULLS NOT DISTINCT`.)
- Example: `UNIQUE (email, name)`.
- Unique key **enforces** uniqueness; a secondary key only helps **search**.

### 9. Composite key
- A key made of **two or more** attributes used **together**.
- Used as the primary key when no single column is unique.
- Example: `{stud_no, course_no}` in STUDENT_COURSE.

### 10. Surrogate key
- An **artificial**, system-generated key (usually an auto-increment number).
- Used when no good natural key exists, or the natural/composite key is clumsy.
- Single attribute, **no business meaning** – only for identification.
- Example: `enrol_id` 1, 2, 3 ... in STUDENT_COURSE instead of using names or emails.

### Comparison
| Pair | Difference |
|---|---|
| Candidate vs Primary | primary is **chosen from** the candidate keys |
| Candidate vs Super | candidate is **minimal**, super may have extra columns |
| Candidate vs Alternate | alternate = candidate keys **not chosen** as primary |
| Primary vs Foreign | PK unique and NOT NULL; FK can repeat and can be NULL |
| Secondary vs Unique | secondary only helps search; unique **enforces** no duplicates |

### Keys in SQL
```sql
-- Primary, alternate (UNIQUE), composite, foreign, surrogate and secondary keys
DROP TABLE IF EXISTS student_course CASCADE;
DROP TABLE IF EXISTS student CASCADE;
DROP TABLE IF EXISTS course CASCADE;

CREATE TABLE student (
  stud_no INT PRIMARY KEY,                 -- primary key (chosen candidate key)
  name    VARCHAR(30) NOT NULL,
  phone   VARCHAR(15) UNIQUE NOT NULL,     -- alternate key (other candidate key)
  email   VARCHAR(50) UNIQUE,              -- unique key (NULL allowed)
  city    VARCHAR(30)
);
CREATE TABLE course (
  course_no VARCHAR(10) PRIMARY KEY,
  title     VARCHAR(40)
);
CREATE TABLE student_course (
  enrol_id  INT GENERATED ALWAYS AS IDENTITY UNIQUE,      -- surrogate key
  stud_no   INT NOT NULL REFERENCES student(stud_no),     -- foreign key
  course_no VARCHAR(10) NOT NULL REFERENCES course(course_no),
  PRIMARY KEY (stud_no, course_no)                        -- composite key
);
CREATE INDEX idx_student_name ON student(name);           -- secondary key (search only)

INSERT INTO student VALUES
  (101, 'Asha', '9800000001', 'asha@uni.edu', 'Pune'),
  (102, 'Ravi', '9800000002', NULL,           'Indore'),
  (103, 'Asha', '9800000003', NULL,           'Bhopal');   -- same name: fine; two NULL emails: fine
INSERT INTO course VALUES ('DB101', 'Databases'), ('JV101', 'Java');
INSERT INTO student_course (stud_no, course_no) VALUES
  (101, 'DB101'), (101, 'JV101'), (102, 'DB101');          -- FK value 101 repeats

SELECT sc.enrol_id, s.name, sc.course_no
FROM student_course sc JOIN student s ON s.stud_no = sc.stud_no
ORDER BY sc.enrol_id;
-- enrol_id | name | course_no
--        1 | Asha | DB101
--        2 | Asha | JV101
--        3 | Ravi | DB101
```

```sql
-- no-run (each statement fails; run after the block above)
INSERT INTO student VALUES (101, 'Neha', '9800000009', NULL, 'Pune');
-- ERROR:  duplicate key value violates unique constraint "student_pkey"
-- DETAIL:  Key (stud_no)=(101) already exists.
INSERT INTO student VALUES (NULL, 'Neha', '9800000009', NULL, 'Pune');
-- ERROR:  null value in column "stud_no" of relation "student" violates not-null constraint
INSERT INTO student VALUES (104, 'Neha', '9800000001', NULL, 'Pune');
-- ERROR:  duplicate key value violates unique constraint "student_phone_key"
-- DETAIL:  Key (phone)=(9800000001) already exists.
INSERT INTO student_course (stud_no, course_no) VALUES (999, 'DB101');
-- ERROR:  insert or update on table "student_course" violates foreign key constraint "student_course_stud_no_fkey"
-- DETAIL:  Key (stud_no)=(999) is not present in table "student".
INSERT INTO student_course (stud_no, course_no) VALUES (101, 'DB101');
-- ERROR:  duplicate key value violates unique constraint "student_course_pkey"
-- DETAIL:  Key (stud_no, course_no)=(101, DB101) already exists.
```

```sql
-- Partial key of a weak entity: dep_name is unique only together with emp_no
DROP TABLE IF EXISTS dependent CASCADE;
DROP TABLE IF EXISTS employee CASCADE;
CREATE TABLE employee (emp_no INT PRIMARY KEY, name VARCHAR(30));
CREATE TABLE dependent (
  emp_no   INT REFERENCES employee(emp_no) ON DELETE CASCADE,
  dep_name VARCHAR(30) NOT NULL,        -- partial key
  relation VARCHAR(15),
  PRIMARY KEY (emp_no, dep_name)
);
INSERT INTO employee VALUES (1, 'Karan'), (2, 'Ravi');
INSERT INTO dependent VALUES (1, 'Riya', 'daughter'), (2, 'Riya', 'sister');  -- same name, different owner
SELECT emp_no, dep_name, relation FROM dependent ORDER BY emp_no;
-- emp_no | dep_name | relation
--      1 | Riya     | daughter
--      2 | Riya     | sister
```

**One line to remember:** Super ⊇ Candidate ⊇ Primary; the leftover candidates are alternate keys; FK links tables and may repeat or be NULL.

## ===== Functional Dependency =====
A **functional dependency (FD)** `X → Y` means: **the value of X fixes the value of Y**. For each value of X there is **exactly one** value of Y.
- **X** = **determinant** (left-hand side, LHS)
- **Y** = **dependent** (right-hand side, RHS)

### Example
```
STUDENTS
+-----------+-------+-----+
| student_id| name  | age |
+-----------+-------+-----+
| 1         | Asha  | 20  |
| 2         | Ravi  | 21  |
| 3         | Neha  | 20  |
| 4         | Asha  | 22  |
| 5         | Karan | 21  |
+-----------+-------+-----+
```
Holds:
- `student_id → name` and `student_id → age` (each id appears once, so it fixes both).

Does **not** hold:
- `name → age` – "Asha" has age 20 and 22.
- `age → name` – age 20 belongs to Asha and Neha.

```
   determinant           dependent
   student_id  ------->  name, age
```

```sql
-- Test an FD on data: X -> Y fails if one X value has more than one Y value
DROP TABLE IF EXISTS students CASCADE;
CREATE TABLE students (student_id INT PRIMARY KEY, name VARCHAR(20), age INT);
INSERT INTO students VALUES (1,'Asha',20),(2,'Ravi',21),(3,'Neha',20),(4,'Asha',22),(5,'Karan',21);

-- does name -> age hold?  rows returned = violations
SELECT name, COUNT(DISTINCT age) AS ages FROM students
GROUP BY name HAVING COUNT(DISTINCT age) > 1;
-- name | ages
-- Asha |    2

-- does student_id -> name hold?  no rows = holds
SELECT student_id FROM students
GROUP BY student_id HAVING COUNT(DISTINCT name) > 1;
-- (0 rows)
```
(my addition) Data can only **disprove** an FD. An FD is really a rule about **all possible** data, decided from the meaning of the attributes.

### How FDs are written
- `emp_id → first_name, last_name` – the employee id fixes both name parts.
- `X → Y, Z` – knowing X gives Y and Z.

### Why FDs matter
- **Normalization is built on FDs.**
- Splitting a table along its FDs removes **duplicate data**.
- Result: better data quality, fewer errors, stronger design.

(The types of FDs – trivial, non-trivial, etc. – and Armstrong's axioms are separate topics, linked from this page.)

**In short:** X → Y = "same X, always same Y".

## ===== Attribute Closure =====
The **closure** of an attribute set X, written **X⁺**, is the set of **all attributes that X functionally determines** (using the given FDs).
- Shows everything derivable from X.
- Can be costly to compute for very large FD sets.
- Helps understand how attributes relate, and helps design and querying.
- Gets harder to manage as the number of attributes/tables grows.

### Algorithm
1. Start: `result = X`.
2. Repeat: for every FD `A → B`, if **A ⊆ result**, add B to result.
3. Stop when a full pass adds nothing new. `X⁺ = result`.

### Example
`STUDENT(stud_no, name, phone, state, country, age)` with FDs (my set):
```
F = { stud_no → name, stud_no → phone, stud_no → state, stud_no → age,
      state → country }
```
**(stud_no)⁺**
1. result = {stud_no}
2. stud_no → name, phone, state, age → result = {stud_no, name, phone, state, age}
3. state → country (state is in result) → add country
4. nothing new → **(stud_no)⁺ = {stud_no, name, phone, state, country, age}** (all attributes)

**(state)⁺**
1. result = {state}; state → country → {state, country}; nothing new.
2. **(state)⁺ = {state, country}**

### Candidate key and super key using closure
- **Super key**: X is a super key if **X⁺ = all attributes**.
- **Candidate key**: a super key where **no proper subset** is also a super key (minimal).

Check:
- (stud_no, name)⁺ = all → super key.
- (stud_no)⁺ = all → so (stud_no, name) is **not minimal** → not a candidate key.
- **stud_no is the candidate key.**

### Prime and non-prime attributes
- **Prime attribute** – part of **at least one** candidate key.
- **Non-prime attribute** – part of **no** candidate key.
- Here: stud_no is prime; name, phone, state, country, age are non-prime.

### Worked problem 1 – which set is the key?
R = {A, B, C, D, E, F, G, H, I, J}
```
F = { AB → C,  B → DE,  AF → GH,  G → I,  H → J }
```
Options: (a) {A, B}  (b) {A, B, F}  (c) {A, B, F, G, H}  (d) {A}

1. {A,B}⁺: start AB; AB→C → ABC; B→DE → ABCDE; AF needs F → stop. = {A,B,C,D,E} → not all.
2. {A,B,F}⁺: ABF; AB→C → ABCF; B→DE → ABCDEF; AF→GH → ABCDEFGH; G→I, H→J → **all 10**.
3. {A,B,F,G,H}⁺ = all too, but it contains {A,B,F} → **not minimal**.
4. {A}⁺ = {A}.

**Answer: (b) {A, B, F}.**
Shortcut (my addition): A, B, F never appear on any RHS, so they **must** be in every key.

### Worked problem 2 – does an FD follow from F?
Method to test whether `X → Y` follows from F:
1. Compute X⁺ using F.
2. If **Y ⊆ X⁺**, the FD holds; otherwise it does not.

### Worked problem 3 – which FD is NOT implied?
Attributes P, Q, R, S, T:
```
F = { P → Q,  P → R,  RS → T,  Q → S,  T → P }
```
Options: (a) RS → PR  (b) QS → RS  (c) QR → RS  (d) PR → QR

1. (RS)⁺: RS; RS→T → RST; T→P → PRST; P→Q → PQRST. Contains P, R → (a) holds.
2. (QS)⁺: QS; Q→S adds nothing; no other LHS fits → {Q, S}. R missing → (b) **does not hold**.
3. (QR)⁺: QR; Q→S → QRS; RS→T → QRST; T→P → all. Contains R, S → (c) holds.
4. (PR)⁺: P→Q, P→R → PQR; Q→S → PQRS; RS→T → all. Contains Q, R → (d) holds.

**Answer: (b) QS → RS.**

### Worked problem 4 – find all candidate keys
R(A, B, C, D, E, G):
```
F = { AB → C,  C → D,  D → A,  E → G }
```
1. Attributes **never on a RHS**: B, E → must be in every key.
2. {B,E}⁺ = {B, E, G} → not all. We must add something from {A, C, D}.
3. {A,B,E}⁺: ABE; AB→C → ABCE; C→D → ABCDE; E→G → **all**. Key.
4. {B,C,E}⁺: BCE; C→D → BCDE; D→A → ABCDE; E→G → **all**. Key.
5. {B,D,E}⁺: BDE; D→A → ABDE; AB→C → ABCDE; E→G → **all**. Key.
6. Each is minimal (removing any one attribute breaks it, since {B,E} alone fails and A/C/D alone can't replace B or E).

**Candidate keys: ABE, BCE, BDE.** Prime: A, B, C, D, E. Non-prime: G.

**One line to remember:** X⁺ = all attributes ⇒ X is a super key; minimal ⇒ candidate key.

## ===== Equivalence of Functional Dependency Sets =====
Two FD sets are **equivalent** when they put **the same constraints** on a relation: every FD of one set can be **derived** from the other (using closure / Armstrong's axioms).
- Equivalent sets allow exactly the same valid relations and keep the same integrity.
- Checking equivalence helps normalization and optimization without losing any rule.

### Relationship between two FD sets
Let F1 and F2 be FD sets on R. "F2 covers F1" is written **F2 ⊇ F1** (also read "F2 ⊃ F1").
| Case | Condition | Result |
|---|---|---|
| 1 | every FD of F1 can be derived from F2 | F2 ⊇ F1 |
| 2 | every FD of F2 can be derived from F1 | F1 ⊇ F2 |
| 3 | both 1 and 2 | **F1 = F2** (equivalent) |

```
  Case 1            Case 2            Case 3
 +--------+        +--------+        +--------+
 |  F2    |        |  F1    |        | F1=F2  |
 | +----+ |        | +----+ |        |        |
 | | F1 | |        | | F2 | |        |        |
 | +----+ |        | +----+ |        |        |
 +--------+        +--------+        +--------+
```

### Why compare?
Two designers may convert the same ER diagram into **different** FD sets. The DBA must check that both describe the same rules.

### Advantages
- Finds **redundant FDs** that can be removed → less redundancy, better performance.
- Lets us pick a **simpler equivalent** set and use them interchangeably.
- Keeps consistency by showing which attribute combinations are allowed.

### Disadvantages
- Can be **expensive** to compute for big FD sets.
- May need testing many candidate sets – slow and complex.
- Two sets can be logically equivalent and still not show the **real meaning** of the data.

### Method (my steps)
1. For each FD `X → Y` in F1, compute X⁺ **under F2**. If Y ⊆ X⁺ for all → F2 ⊇ F1.
2. For each FD `X → Y` in F2, compute X⁺ **under F1**. If Y ⊆ X⁺ for all → F1 ⊇ F2.
3. Both true → equivalent.

### Worked example 1
R(A, B, C, D)
```
F1 = { A → B,  B → C,  C → D }
F2 = { A → B,  B → C,  C → D,  A → D,  B → D }
```
**Step 1 – F1 from F2:** every FD of F1 is literally in F2 → **F2 ⊇ F1**.
**Step 2 – F2 from F1:**
- A → B, B → C, C → D are in F1.
- A → D: A⁺ under F1 = {A, B, C, D} → D ∈ A⁺ ✓
- B → D: B⁺ under F1 = {B, C, D} → D ∈ B⁺ ✓
- → **F1 ⊇ F2**.
**Step 3:** both hold → **F1 = F2 (equivalent)**. A → D and B → D in F2 are just redundant.

### Worked example 2
R(A, B, C, D)
```
F1 = { A → B,  A → C,  C → D }
F2 = { A → B,  B → C,  C → D }
```
**Step 1 – F1 from F2:**
- A → B, C → D in F2.
- A → C: A⁺ under F2 = {A, B, C, D} ✓ → **F2 ⊇ F1**.
**Step 2 – F2 from F1:**
- B → C: B⁺ under F1 = {B} (no FD in F1 starts with B alone) → C ∉ B⁺ ✗
- → F1 does **not** cover F2.
**Step 3:** only one direction holds → **not equivalent**. F2 is stronger: F1 ⊂ F2.

**One line to remember:** check both directions with closures; equal only if each set derives the other.

## ===== Canonical Cover of Functional Dependencies =====
Large FD sets are costly to check on every update. A **canonical cover (Fc)** is a **minimal set of FDs equivalent to the original set F**.
- No **redundant FDs**, no **extraneous attributes**.
- Other names: **minimal cover**, **irreducible set**.
- An attribute is **extraneous** if removing it does **not change the closure** of the FD set.

### Steps to find a canonical cover
1. **Split the RHS** – make every FD have one attribute on the right. `X → AB` ⇒ `X → A`, `X → B`.
2. **Remove extraneous attributes**
   - **LHS:** in `X → Y`, try removing attribute A from X (call it X'). If X'⁺ (with the original F) still contains Y, A is extraneous → replace with `X' → Y`.
   - **RHS:** in `X → Y`, try removing B from Y. If B can still be derived from X using the other FDs, B is extraneous.
3. **Remove redundant FDs** – take one FD `X → Y` out, compute X⁺ with the rest. If Y ⊆ X⁺, the FD was redundant → delete it.
4. **Combine** FDs with the same LHS: `A → B`, `A → C` ⇒ `A → BC` (optional, for neat writing).
5. **Verify** – no extraneous LHS attributes, single-attribute RHS (before step 4), and Fc⁺ = F⁺.

### Checking whether F "covers" G
1. Compute closures under both sets.
2. They must be equivalent: each FD of one must be derivable from the other.
3. **G from F:** for each `X → Y` in G, compute X⁺ under F, check Y ⊆ X⁺.
4. **F from G:** for each `X → Y` in F, compute X⁺ under G, check Y ⊆ X⁺.
5. (Optional) If F is also minimal and passes, F is a canonical cover of G.

Example: F = {A → B, B → C}, G = {A → BC}.
- G from F: A⁺ under F = {A, B, C} ⊇ BC ✓ → F covers G.
- F from G: B⁺ under G = {B} → B → C **cannot** be derived ✗.
- (my addition, careful) So F **implies** G, but G does not imply F – they are **not equivalent**, and F is **not** a canonical cover of G. To be a canonical cover, **both** directions must hold.

### Features of a canonical cover
- **Minimal** – fewest FDs that express the same rules.
- **Preserves all rules** – it is equivalent to F (nothing lost).
- **No redundancy** – no FD can be inferred from the others; no extra attributes.
- **Faster checks** – fewer FDs to test on each insert/update.
- **Easier maintenance** – fewer rules to think about when changing data.

### Worked example 1
```
F = { P → QR,  Q → R,  PQ → R,  R → S,  P → S }
```
**Step 1 – split RHS:**
`P → Q, P → R, Q → R, PQ → R, R → S, P → S`

**Step 2 – extraneous LHS attributes** (only PQ → R has 2 attributes):
- Remove Q: is R ∈ P⁺? P⁺ = {P, Q, R, S} ✓ → Q is extraneous → PQ → R becomes **P → R** (already present, so it is a duplicate).
- Now: `P → Q, P → R, Q → R, R → S, P → S`

**Step 3 – redundant FDs** (remove one, compute closure with the rest):
| FD tested | Closure without it | Redundant? |
|---|---|---|
| P → Q | P⁺ = {P, R, S} | no (Q missing) |
| P → R | P⁺ = {P, Q, R, S} (via Q → R) | **yes** → delete |
| Q → R | Q⁺ = {Q} | no |
| R → S | R⁺ = {R} | no |
| P → S | P⁺ = {P, Q, R, S} (via Q → R → S) | **yes** → delete |

**Step 4 – combine:** nothing shares a LHS.

**Fc = { P → Q,  Q → R,  R → S }**

### Worked example 2
```
F = { X → YZ,  YW → V,  Z → W,  V → X }
```
**Step 1 – split:** `X → Y, X → Z, YW → V, Z → W, V → X`
**Step 2 – LHS of YW → V:** Y⁺ = {Y} (no V), W⁺ = {W} (no V) → nothing extraneous.
**Step 3 – redundancy:**
| FD tested | Closure without it | Redundant? |
|---|---|---|
| X → Y | X⁺ = {X, Z, W} | no |
| X → Z | X⁺ = {X, Y} | no |
| YW → V | (YW)⁺ = {Y, W} | no |
| Z → W | Z⁺ = {Z} | no |
| V → X | V⁺ = {V} | no |

Already minimal. **Fc = { X → Y, X → Z, YW → V, Z → W, V → X }**, written combined as **{ X → YZ, YW → V, Z → W, V → X }**.

**One line to remember:** split RHS → drop extra LHS attributes → drop redundant FDs → combine.

## ===== Anomalies in the Relational Model =====
**Anomalies** are problems that appear when we insert, update or delete data in a **badly designed** database.

Causes:
- keeping **everything in one flat table**,
- **no normalization**,
- **data redundancy** (same fact stored many times),
- wrong use of **primary / foreign keys**.

Effect: data becomes **inconsistent**, integrity is lost.

### Types of anomalies
| Anomaly | What goes wrong | Example (my data) |
|---|---|---|
| **Insertion** | can't add a record because some required data is missing | a new course "Python" can't be added in a flat `student_course` table until some student joins it (the student id is part of the key and can't be NULL) |
| **Deletion** | deleting one fact also deletes other useful facts | deleting the only student in "Java" also deletes the fact that Java's teacher is Karan |
| **Update** | the same fact is stored in many rows; updating some rows but not all leaves contradictions | Karan's phone is stored in every row of his course; changing only one row gives two different phones |

```sql
-- Update anomaly in a flat (unnormalized) table
DROP TABLE IF EXISTS flat_enrolment CASCADE;
CREATE TABLE flat_enrolment (
  stud_no      INT,
  stud_name    VARCHAR(20),
  course_no    VARCHAR(10),
  teacher      VARCHAR(20),
  teacher_phone VARCHAR(15),
  PRIMARY KEY (stud_no, course_no)
);
INSERT INTO flat_enrolment VALUES
  (101, 'Asha', 'JV101', 'Karan', '9000000001'),
  (102, 'Ravi', 'JV101', 'Karan', '9000000001'),
  (103, 'Neha', 'DB101', 'Ravi S', '9000000002');

-- Karan changes his phone, but only one row is updated
UPDATE flat_enrolment SET teacher_phone = '9111111111'
WHERE stud_no = 101 AND course_no = 'JV101';

SELECT DISTINCT teacher, teacher_phone FROM flat_enrolment
WHERE teacher = 'Karan' ORDER BY teacher_phone;
-- teacher | teacher_phone
-- Karan   | 9000000001
-- Karan   | 9111111111      <- two phones for one teacher = inconsistent
```

### Example tables and FK protection
With `STUDENT(stud_no, name, phone, state, country, age)` and `STUDENT_COURSE(stud_no, course_no, course_name)` linked by stud_no, deleting a student who still has course rows would break the **foreign key**. The DBMS blocks it, which keeps the two tables consistent (see the referential-integrity error demo in the Relational Model topic).

```sql
-- (my addition) foreign-key actions decide what happens to child rows
DROP TABLE IF EXISTS student_course CASCADE;
DROP TABLE IF EXISTS mentor_note CASCADE;
DROP TABLE IF EXISTS student CASCADE;
CREATE TABLE student (stud_no INT PRIMARY KEY, name VARCHAR(20));
CREATE TABLE student_course (
  stud_no   INT REFERENCES student(stud_no) ON DELETE CASCADE,   -- child rows deleted too
  course_no VARCHAR(10),
  PRIMARY KEY (stud_no, course_no)
);
CREATE TABLE mentor_note (
  note_id INT PRIMARY KEY,
  stud_no INT REFERENCES student(stud_no) ON DELETE SET NULL,    -- child keeps row, FK becomes NULL
  note    TEXT
);
INSERT INTO student VALUES (101, 'Asha'), (102, 'Ravi');
INSERT INTO student_course VALUES (101, 'DB101'), (101, 'JV101'), (102, 'DB101');
INSERT INTO mentor_note VALUES (1, 101, 'good in SQL');

DELETE FROM student WHERE stud_no = 101;

SELECT COUNT(*) AS courses_left FROM student_course;
-- courses_left
--            1
SELECT note_id, stud_no, note FROM mentor_note;
-- note_id | stud_no | note
--       1 |         | good in SQL
```
Default (`NO ACTION` / `RESTRICT`) = block the delete, as shown earlier.

### Removing anomalies
- **Normalization**: split data into well-structured tables to **reduce redundancy** and **keep integrity**.
- As Codd described, normalization:
  - removes repeated data,
  - removes insertion, deletion and update anomalies,
  - sets up proper relationships between tables.

**In short:** one big table with repeated facts ⇒ anomalies; normalize into linked tables ⇒ anomalies go away.

## ===== Mapping from ER Model to Relational Model =====
The ER model is a **conceptual** picture; the relational model can be **built directly** in an RDBMS. Converting one to the other is a key design step. The idea in every case: first make one table per entity and one per relationship, then **merge tables that have the same key**.

### Case 1 – 1:1, total participation on one side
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

### Case 2 – 1:1, partial participation on both sides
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

### Case 3 – N:1 (many-to-one)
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

### Case 4 – M:N (many-to-many)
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

### Case 5 – weak entity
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

### Extra cases (my addition)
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

## ===== Strategies for Schema Design =====
**Schema design** = planning how tables, columns, relationships and rules are organised, so the database is **robust, scalable and efficient**.

### Design strategies
| Strategy | Idea | Example (college system) |
|---|---|---|
| **Top-down** | start with a high-level view, refine step by step | start with `Person`, `Course`; add attributes; split `Person` into `Student`, `Teacher` (specialization) |
| **Bottom-up** | start with basic pieces (attributes), build up | group roll_no, name into `Student`; emp_no, name into `Teacher`; then generalize both into `Person` |
| **Inside-out** | a kind of bottom-up: start with the **most central** concepts and grow outward | start with `Student`, then add `Course`, `Enrolment`, `Fee`, `Hostel` around it |
| **Mixed** | split requirements top-down into parts, design each part bottom-up, then **merge** the part-schemas | academics team and hostel team design separately, then integrate |

### Steps to create a database
1. **Define purpose and scope** – what data, how it is used, which queries will run.
2. **Normalize** – organise into tables to cut redundancy, protect integrity, avoid anomalies.
3. **Choose data types carefully** – numbers for calculations, DATE/TIMESTAMP for dates and sorting.
4. **Set up relationships** – foreign keys link related rows and keep tables consistent.
5. **Apply constraints** – uniqueness, valid values, etc.
6. **Optimize for performance** – indexes, partitioning, right data types.
7. Good design needs you to understand the **data**, its **use** and **best practices**.

### Design techniques compared
| Technique | Advantages | Disadvantages |
|---|---|---|
| **Normalization** | less redundancy, better consistency, fewer anomalies, fewer updates needed | more tables, more joins, can be slower |
| **Denormalization** | fewer joins, simpler reads, often faster queries | risk of inconsistent data, more storage |
| **Vertical partitioning** (split **columns**) | less disk I/O (read only needed columns), simpler tables | more tables; queries needing many columns get slower |
| **Horizontal partitioning** (split **rows**) | less data scanned, big tables easier to manage, scales better | more complex schema; queries across partitions slower |

```
Vertical partitioning                    Horizontal partitioning
student(roll, name, city, photo, bio)    orders (all years)
   -> student_core(roll, name, city)        -> orders_2025  (rows of 2025)
   -> student_media(roll, photo, bio)       -> orders_2026  (rows of 2026)
```

```sql
-- (my addition) horizontal partitioning in PostgreSQL by year
DROP TABLE IF EXISTS orders CASCADE;
CREATE TABLE orders (
  order_id   INT,
  order_date DATE NOT NULL,
  amount     NUMERIC(8,2)
) PARTITION BY RANGE (order_date);
CREATE TABLE orders_2025 PARTITION OF orders FOR VALUES FROM ('2025-01-01') TO ('2026-01-01');
CREATE TABLE orders_2026 PARTITION OF orders FOR VALUES FROM ('2026-01-01') TO ('2027-01-01');
INSERT INTO orders VALUES (1, '2025-05-10', 500), (2, '2026-02-01', 750), (3, '2026-08-15', 250);
SELECT tableoid::regclass AS partition, COUNT(*) AS rows
FROM orders GROUP BY 1 ORDER BY 1;
-- partition   | rows
-- orders_2025 |    1
-- orders_2026 |    2
```

### Constraints used in design
| Constraint | Guarantees | Example |
|---|---|---|
| **PRIMARY KEY** | every row is uniquely identifiable | unique student id |
| **FOREIGN KEY** | value must exist in another table | an order item must point to a real order |
| **UNIQUE** | no duplicate values | one account per email |
| **NOT NULL** | value must be given | every employee has a last name |
| **CHECK** | value meets a condition | age at least 18 |
| **DEFAULT** | value used when none is given | new order status = 'PLACED' |

```sql
-- All six constraints together
DROP TABLE IF EXISTS order_item CASCADE;
DROP TABLE IF EXISTS customer_order CASCADE;
DROP TABLE IF EXISTS customer CASCADE;
CREATE TABLE customer (
  cust_id   INT PRIMARY KEY,                          -- PRIMARY KEY
  email     VARCHAR(50) UNIQUE NOT NULL,              -- UNIQUE + NOT NULL
  last_name VARCHAR(30) NOT NULL,
  age       INT CHECK (age >= 18)                     -- CHECK
);
CREATE TABLE customer_order (
  order_id INT PRIMARY KEY,
  cust_id  INT NOT NULL REFERENCES customer(cust_id), -- FOREIGN KEY
  status   VARCHAR(15) NOT NULL DEFAULT 'PLACED'      -- DEFAULT
);
CREATE TABLE order_item (
  order_id INT REFERENCES customer_order(order_id),
  item     VARCHAR(30),
  qty      INT CHECK (qty > 0),
  PRIMARY KEY (order_id, item)
);
INSERT INTO customer VALUES (1, 'asha@mail.com', 'Patil', 24);
INSERT INTO customer_order (order_id, cust_id) VALUES (5001, 1);   -- status not given
INSERT INTO order_item VALUES (5001, 'Notebook', 3);
SELECT o.order_id, c.last_name, o.status, i.item, i.qty
FROM customer_order o
JOIN customer c ON c.cust_id = o.cust_id
JOIN order_item i ON i.order_id = o.order_id;
-- order_id | last_name | status | item     | qty
--     5001 | Patil     | PLACED | Notebook |   3
```

```sql
-- no-run (each fails against the tables above)
INSERT INTO customer VALUES (2, 'ravi@mail.com', 'Shah', 15);
-- ERROR:  new row for relation "customer" violates check constraint "customer_age_check"
INSERT INTO customer VALUES (3, 'asha@mail.com', 'Rao', 30);
-- ERROR:  duplicate key value violates unique constraint "customer_email_key"
INSERT INTO customer_order (order_id, cust_id) VALUES (5002, 99);
-- ERROR:  insert or update on table "customer_order" violates foreign key constraint "customer_order_cust_id_fkey"
```

**In short:** pick a strategy (top-down, bottom-up, inside-out, mixed), follow the 6 steps, balance normalization vs speed, and enforce rules with constraints.

## ===== Schema Integration =====
**Schema integration** = combining two or more schemas into **one unified (global) schema**, so users can access all the data in a **consistent** way.
- Most useful for **large databases**, systems used by **many applications**, and **data warehouses**.
- Usually each part is designed separately, then they are merged.
- Goal: simpler management, data sharing, consistency.

### Steps
1. **Find correspondences and conflicts** – which constructs mean the same real-world thing, and where the schemas disagree.
2. **Modify views to conform** – change some schemas so they line up and the conflicts are resolved.
3. **Merge and restructure**
   - merge into a **global conceptual schema**,
   - define **mappings** from each source schema to the global one,
   - expect a lot of **human judgment** for conflicts,
   - restructuring is optional – to remove redundancy or simplify.
4. **Practical checklist**
   1. Identify the source schemas.
   2. Analyse them for common attributes and structures.
   3. Define a target schema that meets the application needs.
   4. Map source attributes to the target.
   5. Merge into one schema.
   6. Resolve naming, type, domain and constraint conflicts.
   7. Test – does it meet requirements and return correct query results?

### Types of conflicts
| Conflict | Meaning | Example (my own) |
|---|---|---|
| **Naming – synonyms** | different names, same concept | `CUSTOMER` in sales schema, `BUYER` in billing schema |
| **Naming – homonyms** | same name, different concepts | `COURSE` = a subject in the college schema, a meal course in the canteen schema |
| **Type** | same concept modelled differently | `HOSTEL` is an entity in one schema, just an attribute `hostel_name` of Student in another |
| **Domain** | different data types or units | phone stored as BIGINT in one, VARCHAR in other; height in cm vs inches |
| **Constraint** | different keys / rules | one schema keys students by roll_no, another by email |

```sql
-- (my addition) resolving a synonym + domain conflict while merging two sources
DROP TABLE IF EXISTS sales_customer CASCADE;
DROP TABLE IF EXISTS billing_buyer CASCADE;
DROP TABLE IF EXISTS customer_global CASCADE;
CREATE TABLE sales_customer (cust_id INT PRIMARY KEY, name VARCHAR(30), height_cm INT);
CREATE TABLE billing_buyer  (buyer_code VARCHAR(10) PRIMARY KEY, full_name VARCHAR(30), height_in NUMERIC(5,1));
INSERT INTO sales_customer VALUES (1, 'Asha', 160);
INSERT INTO billing_buyer  VALUES ('B7', 'Ravi', 70.0);

-- global schema: one name, one unit (cm), source-tagged key
CREATE TABLE customer_global (src VARCHAR(10), src_key VARCHAR(10), name VARCHAR(30), height_cm INT,
                              PRIMARY KEY (src, src_key));
INSERT INTO customer_global
  SELECT 'sales', cust_id::text, name, height_cm FROM sales_customer
  UNION ALL
  SELECT 'billing', buyer_code, full_name, ROUND(height_in * 2.54)::int FROM billing_buyer;
SELECT * FROM customer_global ORDER BY name;
-- src     | src_key | name | height_cm
-- sales   | 1       | Asha |       160
-- billing | B7      | Ravi |       178
```

### Advantages
- **Unified view** of data from many sources.
- **Less redundancy** – better storage use and consistency.
- **Higher productivity** – simpler management, faster development and access.
- **Better analysis** – combined data gives better reports and patterns.

### Disadvantages
- **Complex** – slow work, needs deep knowledge of every source.
- **Inconsistencies** – a poor merge gives wrong data and query errors.
- **Performance** – an unoptimized global schema can slow queries.
- **Security** – controlling access across many sources is harder.

**In short:** find conflicts → make schemas conform → merge + map → test.

### One line to remember
**Relations are tables of atomic values guarded by domain, key and referential constraints; keys go super ⊇ candidate ⊇ primary; FDs (X → Y) and closures find keys, test equivalence and build the canonical cover; bad design causes anomalies; ER maps to tables by merging same-key tables (M:N keeps a junction table); design with a clear strategy and integrate schemas by resolving naming, type, domain and constraint conflicts.**

## Practice questions

**Q1.** R(A, B, C, D, E) with F = { A → B, B → C, C → D, D → E }. Find A⁺ and all candidate keys.
<details><summary>Answer</summary>

A⁺: A → B → C → D → E, so **A⁺ = {A, B, C, D, E}**. A never appears on a RHS, so every key contains A; A alone works → the only candidate key is **A**. Prime: A. Non-prime: B, C, D, E.
</details>

**Q2.** Find the canonical cover of F = { A → BC, B → C, AB → D }.
<details><summary>Answer</summary>

1. Split: A → B, A → C, B → C, AB → D.
2. LHS of AB → D: A⁺ = {A, B, C, D} contains D → B is extraneous → **A → D**.
3. Redundancy: A → C is implied by A → B, B → C → delete. Others are needed.
4. Combine: **Fc = { A → BD, B → C }**.
</details>

**Q3.** Are F1 = { A → B, B → C } and F2 = { A → B, A → C } equivalent?
<details><summary>Answer</summary>

F2 from F1: A⁺ under F1 = {A, B, C} → A → C holds → F1 ⊇ F2.
F1 from F2: B⁺ under F2 = {B} → B → C fails.
**Not equivalent.**
</details>

**Q4.** A `Doctor` treats many `Patients`, and a `Patient` can see many `Doctors`. Each visit has a date. How many tables, and what is the key of the relationship table?
<details><summary>Answer</summary>

It is **M:N**, so **3 tables**: Doctor, Patient and Visit. Visit's key is (doctor_id, patient_id), with visit_date as an attribute. If the same pair can meet on several dates, add the date to the key: (doctor_id, patient_id, visit_date).
</details>

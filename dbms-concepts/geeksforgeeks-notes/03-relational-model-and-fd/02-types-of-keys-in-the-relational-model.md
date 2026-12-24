# Types of Keys in the Relational Model
> Part of **Relational Model and Functional Dependencies** (GeeksforGeeks DBMS tutorial, section 3). Notes are in my own words.

Keys give **uniqueness**, **integrity** and **fast access**. They:
1. identify each row,
2. stop duplicates and keep data consistent,
3. link tables together.

## Why keys matter
- **Uniqueness** – every record can be told apart.
- **Data integrity** – no duplicate or inconsistent data.
- **Efficient retrieval** – keys connect tables and help queries run faster.
- Without keys, large databases become slow and error-prone.

## The example tables (my data)
Every example below uses these tables.

**STUDENT**

| stud_no | name | phone | email | city |
|---|---|---|---|---|
| 101 | Asha | 9800000001 | asha@uni.edu | Pune |
| 102 | Ravi | 9800000002 | NULL | Indore |
| 103 | Asha | 9800000003 | NULL | Bhopal |

**STUDENT_COURSE** (which student takes which course)

| enrol_id | stud_no | course_no |
|---|---|---|
| 1 | 101 | DB101 |
| 2 | 101 | JV101 |
| 3 | 102 | DB101 |

**DEPENDENT** (family members of employees)

| emp_no | dep_name | relation |
|---|---|---|
| 1 | Riya | daughter |
| 2 | Riya | sister |

Rules we assume: every student has a phone, and no two students share one. A key comes from **rules** like these, not only from the rows you see today.

## How the keys fit together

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

## 1. Candidate key
- A **minimal** set of attributes that uniquely identifies a tuple = a **minimal super key** (no extra attribute).
- Values are unique. Every table has **at least one** candidate key. A table can have **many** candidate keys but only **one** primary key.

**Example** – which columns of STUDENT can be a candidate key?

| Columns | Candidate key? | Why |
|---|---|---|
| `{stud_no}` | Yes | Unique, and nothing can be removed |
| `{phone}` | Yes | Unique, and every student has one |
| `{name}` | No | Asha appears twice |
| `{email}` | No | It can be NULL |
| `{stud_no, name}` | No | Not minimal: `stud_no` alone is enough |

## 2. Super key
- Any set of one or more attributes that uniquely identifies a tuple, **even with extra attributes**.
- Adding any column to a unique column still gives a super key.
- (my addition) If a relation has n attributes and one candidate key of size 1, it has 2^(n-1) super keys (every set containing that key).

**Example** – super keys of STUDENT:

| Columns | Super key? | Why |
|---|---|---|
| `{stud_no}` | Yes | Unique alone (also a candidate key) |
| `{stud_no, name}` | Yes | Contains `stud_no`; `name` is extra |
| `{phone, city}` | Yes | Contains `phone`; `city` is extra |
| `{name, city}` | No | Unique in these three rows, but a second Asha from Pune may join tomorrow |

## 3. Alternate key
- A candidate key **not chosen** as the primary key. Sometimes also called a **secondary key** in this sense.
- Can have one or more columns.

**Example** – STUDENT has two candidate keys, `stud_no` and `phone`:

| Candidate key | Chosen as primary? | So it is the |
|---|---|---|
| `stud_no` | Yes | Primary key |
| `phone` | No | **Alternate key** |

In SQL: `phone VARCHAR(15) UNIQUE NOT NULL`

## 4. Foreign key
- An attribute in one table that refers to the **primary key of another** table.
- **Referencing table** = holds the FK. **Referenced table** = the one whose PK is pointed to.
- It links tables, acts as a cross-reference and protects integrity.
- Unlike a PK, an FK **can repeat** and **can be NULL**.

**Example** – `STUDENT_COURSE.stud_no` refers to `STUDENT.stud_no`:

| STUDENT_COURSE row | Points to | Result |
|---|---|---|
| (101, DB101) | Asha | OK |
| (101, JV101) | Asha | OK: a foreign key may repeat |
| (999, DB101) | Nobody | **Rejected**: there is no student 999 |

Here `stud_no` can't be NULL, only because it is also part of this table's primary key.

In SQL: `stud_no INT NOT NULL REFERENCES student(stud_no)`

## 5. Partial key
- Part of a **weak entity's** identifier. It **cannot identify a row alone**.
- It identifies rows only when combined with the owner (strong entity) key.
- Cannot be NULL; can be one or more columns.

**Example** – `dep_name` in DEPENDENT:

| Search by | Rows found | Enough? |
|---|---|---|
| `dep_name = 'Riya'` | 2 | No: whose Riya? |
| `emp_no = 1` and `dep_name = 'Riya'` | 1 | Yes: the daughter of employee 1 |

`dep_name` is the **partial key**. The full key is `{emp_no, dep_name}`.

In SQL: `PRIMARY KEY (emp_no, dep_name)`

## 6. Primary key
- The candidate key **chosen** to identify each row.
- **Never NULL**, always unique. Can be single or composite.
- The DB uses it to organise data and search fast (an index is built on it).
- Every primary key is a candidate key, but not every candidate key becomes the primary key.

**Example** – choosing the primary key of STUDENT:

| Candidate key | Good choice? | Why |
|---|---|---|
| `stud_no` | **Yes, chosen** | Short, and never changes |
| `phone` | No | People change their number |

New rows are then checked against it:

| New row | Result |
|---|---|
| (104, Neha, …) | OK |
| (101, Neha, …) | **Rejected**: 101 already exists |
| (NULL, Neha, …) | **Rejected**: a primary key can't be NULL |

In SQL: `stud_no INT PRIMARY KEY`

## 7. Secondary key
- Attribute(s) used for **searching**, which do **not** guarantee uniqueness.
- Many rows can share the value. Usually backed by an **index** to speed up lookups.

**Example** – the office searches students by name:

| Search | Rows found |
|---|---|
| `name = 'Asha'` | 2 (101 and 103) |
| `name = 'Ravi'` | 1 (102) |

`name` is useful for searching, but it doesn't identify one student.

In SQL: `CREATE INDEX idx_student_name ON student(name);`

## 8. Unique key
- A **constraint** that keeps values in one column (or a group of columns) **unique**.
- Allows NULL. (The source says only one NULL; **in PostgreSQL, standard SQL and MySQL, many NULLs are allowed** in a UNIQUE column because NULL is not equal to NULL; SQL Server allows one – my addition. PostgreSQL 15+ can block repeated NULLs with `UNIQUE NULLS NOT DISTINCT`.)
- Unique key **enforces** uniqueness; a secondary key only helps **search**.

**Example** – `email` in STUDENT is `UNIQUE`:

| New student's email | Result |
|---|---|
| `neha@uni.edu` | OK |
| `asha@uni.edu` | **Rejected**: Asha already has it |
| NULL | OK, although 102 and 103 have NULL too (PostgreSQL) |

In SQL: `email VARCHAR(50) UNIQUE`, or for a group of columns `UNIQUE (email, name)`

## 9. Composite key
- A key made of **two or more** attributes used **together**.
- Used as the primary key when no single column is unique.

**Example** – STUDENT_COURSE needs two columns:

| Columns | Unique? | Why |
|---|---|---|
| `stud_no` | No | 101 appears twice |
| `course_no` | No | DB101 appears twice |
| `{stud_no, course_no}` | **Yes** | A student joins the same course only once |

In SQL: `PRIMARY KEY (stud_no, course_no)`

## 10. Surrogate key
- An **artificial**, system-generated key (usually an auto-increment number).
- Used when no good natural key exists, or the natural/composite key is clumsy.
- Single attribute, **no business meaning** – only for identification.

**Example** – two ways to point to "Asha takes Java" in STUDENT_COURSE:

| Kind of key | Value | Meaning |
|---|---|---|
| Natural (composite) | `(101, JV101)` | Real data: the student and the course |
| **Surrogate** | `enrol_id = 2` | Only a number made by the database |

Keep a `UNIQUE` or primary key on `(stud_no, course_no)` as well. Without it, the same enrolment could be saved twice with two different numbers.

In SQL: `enrol_id INT GENERATED ALWAYS AS IDENTITY UNIQUE`

## Comparison
| Pair | Difference |
|---|---|
| Candidate vs Primary | primary is **chosen from** the candidate keys |
| Candidate vs Super | candidate is **minimal**, super may have extra columns |
| Candidate vs Alternate | alternate = candidate keys **not chosen** as primary |
| Primary vs Foreign | PK unique and NOT NULL; FK can repeat and can be NULL |
| Secondary vs Unique | secondary only helps search; unique **enforces** no duplicates |

## Keys in SQL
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

---
← [Relational Model](01-relational-model.md) | [Section overview](README.md) · [Quick view](notes.md) | [Functional Dependency](03-functional-dependency.md) →

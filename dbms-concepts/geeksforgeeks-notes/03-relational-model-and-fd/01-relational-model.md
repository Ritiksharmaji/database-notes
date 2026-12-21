# Relational Model
> Part of **Relational Model and Functional Dependencies** (GeeksforGeeks DBMS tutorial, section 3). Notes are in my own words.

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

## Key terms
| Term | Meaning | In STUDENT |
|---|---|---|
| **Attribute** | a property (column) | roll_no, name ... |
| **Relation schema** | relation name + its attributes. Many relation schemas together = a **relational (database) schema** | STUDENT(roll_no, name, city, phone, age) |
| **Tuple** | one row | (101, Asha, Pune, ...) |
| **Relation instance** | the set of tuples **at one moment**; changes with insert/update/delete | the 4 rows above |
| **Degree** | number of attributes (columns) | 5 |
| **Cardinality** | number of tuples (rows) | 4 |
| **NULL** | value unknown / not available | Neha's phone |

## Types of keys (short list – details in the next topic)
1. **Primary key** – the chosen unique, non-NULL identifier.
2. **Candidate key** – any minimal set of attributes that can identify a row.
3. **Super key** – any set that identifies a row, minimal or not.
4. **Foreign key** – an attribute that refers to the primary key of another (or the same) relation.
5. **Composite key** – a key made of 2+ attributes.

## Relational model notation
```
R(A1, A2, ..., An)        a relation schema R of degree n
Q, R, S                   relation names (uppercase)
q, r, s                   relation states / instances (lowercase)
t, u, v                   tuples
STUDENT                   the name also means "the current set of tuples in STUDENT"
STUDENT.name  (R.A)       attribute A qualified with its relation
t[Ai]  or  t.Ai           the value of attribute Ai in tuple t
```

## Characteristics of the relational model
- **Data as tables** – rows = records, columns = fields.
- **Atomic values** – each cell holds **one** value; no lists or nested data.
- **Unique keys** – each table has a primary key, so no duplicate rows.
- **Attribute domain** – each column has a set of allowed values.
- **Data independence** – logical and physical schema can change without breaking applications.
- **Relational operations** – selection, projection, join, union, intersection.
- **Consistency** – constraints reduce redundancy and anomalies.
- **Set-based** – a table is treated as a **set** of tuples (set theory).

## Constraints
**Constraints** are conditions the data must always satisfy. The DBMS checks them **before** insert, update or delete. If a change breaks a constraint, the operation **fails**.

### 1. Domain constraints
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

### 2. Key integrity
- Every relation must have **at least one key** that identifies each tuple.
- Key values must be **unique** and **not NULL**.
- Example: `roll_no` in STUDENT – no two students share a roll number.

### 3. Referential integrity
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

## Anomalies under referential integrity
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

## Codd's rules
E. F. Codd gave **12 rules** (numbered 0–12 in many books, my addition) that a system must follow to be truly relational. They stress data independence, consistency and structure. The three discussed here:

| Rule | Name | Meaning |
|---|---|---|
| 1 | **Information rule** | All information is stored as values in **tables**. |
| 2 | **Guaranteed access rule** | Every single value can be reached using **table name + primary key + column name**. |
| 5 | **Comprehensive data sub-language rule** | There must be a language (like SQL) that can express **all** relational work: define, query, update, constraints. |

## Advantages
- **Simple** – tables are easy to understand.
- **Flexible** – fits many kinds of data needs.
- **Secure** – good access control features.
- **Accurate data** and **data integrity** – constraints keep data correct.
- **Easy operations** – querying and changing data is simple.

## Disadvantages
- **Performance** can drop with very large databases.
- **Complex data** (deep hierarchies, highly connected data) may fit better in **graph or document** databases.
- **Normalization overhead** – many small tables mean more joins and slower, more complex queries.

**In short:** relational model = data in tables with atomic values, protected by domain, key and referential-integrity constraints.

---
[Section overview](README.md) · [Quick view](notes.md) | [Types of Keys in the Relational Model](02-types-of-keys-in-the-relational-model.md) →

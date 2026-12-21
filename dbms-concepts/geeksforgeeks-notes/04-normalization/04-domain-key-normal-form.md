# Domain-Key Normal Form (DKNF)
> Part of **Normalization** (GeeksforGeeks DBMS tutorial, section 4). Notes are in my own words.


**DKNF** is described as the **highest** normal form.

Two kinds of constraints are allowed:
- **Domain constraint** - which values a column may take (type, range, allowed list). Example: `marks BETWEEN 0 AND 100`.
- **Key constraint** - which column(s) uniquely identify a row. Example: `roll_no PRIMARY KEY`.

**Definition:** a relation is in DKNF when **every** constraint and dependency on it can be enforced **only** by domain constraints and key constraints. Then no insert/update/delete anomaly is possible.

Any other rule is a **general constraint** - a rule that needs triggers, assertions or application code. If a design needs one, it is **not** in DKNF.

## Example - a rule that breaks DKNF

Tables: `BUS(maker, reg_no)` and `REGISTRATION(reg_no, state)`.
Business rules:
1. If the maker is **Tata** or **Ashok**, and the state is **Karnataka**, the `reg_no` must **start with 'KA'**.
2. If the maker is **Volvo** or **Eicher**, and the state is **Karnataka**, the **third character** of `reg_no` must be 'X'.

These rules mix columns from two tables and look inside a value. They are **general constraints**, not domain or key constraints, so this design is **not in DKNF**. They need procedural checks (triggers/assertions).

Note: DKNF gives the strongest integrity, but many real rules simply cannot be written as domain + key rules, so DKNF is hard to reach in practice.

## Example - reaching DKNF step by step

### Step 1 - table with a general constraint
STUDENT_RESULT(roll_no, marks, band). Rule: `band = 'Distinction'` when `marks >= 75`, else `band = 'Regular'`.

| roll_no | marks | band |
|---|---|---|
| 1 | 88 | Distinction |
| 2 | 62 | Regular |
| 3 | 79 | Distinction |
| 4 | 45 | Regular |

The rule links `band` to a **range** of `marks`. It is not a key rule (marks does not determine band as a key) and not a simple domain rule on one column. A row `(5, 40, 'Distinction')` would be accepted by keys and types alone -> anomaly possible -> **not DKNF**.

### Step 2 - turn the rule into domains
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

## Why DKNF is rarely used
- Most business rules can't be reduced to domain or key rules.
- Real databases usually stop at **BCNF, 4NF or 5NF** to balance integrity and performance.

## Key points

| Aspect | DKNF |
|---|---|
| Definition | All constraints expressible by domain + key constraints only |
| Goal | Remove every possible anomaly and irregular dependency |
| Allowed dependencies | Only domain and key constraints |
| Practical use | Very limited (too complex) |
| Advantage | Maximum integrity |
| Disadvantage | Hard to implement and maintain |

## Advantages
- **Better integrity** - all constraints and dependencies are preserved.
- **Less redundancy** - small focused relations.
- **Faster queries** on smaller tables.
- **Easier maintenance** - small independent relations are easy to change.
- **Flexibility** - clear constraints make schema changes easier.

## Disadvantages
- **More complexity** - hard to design and understand.
- **High cost** - converting a large database takes time, hardware and people.
- **Poor scalability** - many tiny relations become hard to handle as data grows.
- **Hard to implement** - complex rules don't fit into domains and keys.

**One line to remember:** DKNF = if keys and allowed-value rules alone can enforce everything, no anomaly can ever happen.

---

---
← [Normal Forms in DBMS](03-normal-forms-in-dbms.md) | [Section overview](README.md) · [Quick view](notes.md) | [Dependency Preserving Decomposition](05-dependency-preserving-decomposition.md) →

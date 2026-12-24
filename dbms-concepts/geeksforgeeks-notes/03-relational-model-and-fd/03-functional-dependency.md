# Functional Dependency
> Part of **Relational Model and Functional Dependencies** (GeeksforGeeks DBMS tutorial, section 3). Notes are in my own words.

A **functional dependency (FD)** means: **if you know one value, you know the other for certain.**

It is written **X → Y** and read "X determines Y".

> **The rule:** whenever two rows have the **same X**, they must have the **same Y**.

- **X** = the **determinant** (left side). It is the value you know.
- **Y** = the **dependent** (right side). It is the value you find.

Everyday example: a student number gives you one name. So `stud_no → name`.

## The example table (my data)
This table stores marks. It is used on the whole page.

**ENROLMENT**

| stud_no | name | course_no | title | marks |
|---|---|---|---|---|
| 101 | Asha | DB101 | Databases | 80 |
| 101 | Asha | JV101 | Java | 75 |
| 102 | Ravi | DB101 | Databases | 90 |
| 103 | Asha | DB101 | Databases | 80 |

## Does the FD hold?
Take one value of X, look at all its rows, and ask: **is Y always the same?**

| FD | Holds? | Why |
|---|---|---|
| `stud_no → name` | Yes | 101 is always Asha |
| `name → stud_no` | **No** | Asha is both 101 and 103 |
| `course_no → title` | Yes | DB101 is always Databases |
| `stud_no → marks` | **No** | 101 has both 80 and 75 |
| `{stud_no, course_no} → marks` | Yes | One student has one mark per course |

**The direction matters.** `stud_no → name` is true, but `name → stud_no` is not.

**Y may repeat.** 101 and 103 are both called Asha, and `stud_no → name` still holds. The rule only talks about rows with the **same X**.

## Rows can only prove an FD wrong
An FD is a **rule about the real world**, not something you read from a few rows.

Example: delete the row of student 103. Now every name has one number, so `name → stud_no` *looks* true. But it breaks again as soon as a second Asha joins.

- One bad pair of rows → the FD is **false**.
- No bad pair → the FD is only **possible**. The meaning of the data decides.

## Types of functional dependency

| Type | Meaning | Example |
|---|---|---|
| **Trivial** | Y is already inside X, so it is always true | `{stud_no, name} → name` |
| **Non-trivial** | Y is not inside X, so it tells you something new | `stud_no → name` |
| **Full** | All of X is needed | `{stud_no, course_no} → marks` |
| **Partial** | Only a part of the key is enough | `{stud_no, course_no} → name` (`stud_no` is enough) |
| **Transitive** | X reaches Y through a middle column | see below |

**Transitive example**

| emp_id | emp_name | dept_id | dept_name |
|---|---|---|---|
| 1 | Karan | D1 | Sales |
| 2 | Neha | D1 | Sales |
| 3 | Ravi | D2 | HR |

```
emp_id  ──►  dept_id  ──►  dept_name
   └──────── transitive ───────►
```

- `emp_id → dept_id`: each employee works in one department.
- `dept_id → dept_name`: each department has one name.
- So `emp_id → dept_name`, but only **through** `dept_id`.

## Why FDs are useful

### 1. They find the keys
If X determines **every** column, X is a **super key**. If you also can't remove anything from X, it is a **candidate key**.

| Columns | Determines | Key of ENROLMENT? |
|---|---|---|
| `stud_no` | name | No: not title or marks |
| `course_no` | title | No: not name or marks |
| `{stud_no, course_no}` | name, title, marks | **Yes**: everything |

### 2. They show repeated data
"Databases" is stored **three times** in ENROLMENT, because `title` depends only on `course_no`, not on the whole key. If the title changes, three rows must change.

Split the table along its FDs, and every fact is stored once:

| New table | Columns | FD |
|---|---|---|
| STUDENT | **stud_no**, name | `stud_no → name` |
| COURSE | **course_no**, title | `course_no → title` |
| MARKS | **stud_no, course_no**, marks | `{stud_no, course_no} → marks` |

This is **normalization**:
- **2NF** removes **partial** dependencies.
- **3NF** removes **transitive** dependencies.

## Check an FD with SQL
To test X → Y, group by X and count the different Y values. **More than one = the FD is broken.**

```sql
DROP TABLE IF EXISTS enrolment CASCADE;
CREATE TABLE enrolment (
  stud_no   INT,
  name      VARCHAR(20),
  course_no VARCHAR(10),
  title     VARCHAR(20),
  marks     INT,
  PRIMARY KEY (stud_no, course_no)
);
INSERT INTO enrolment VALUES
  (101, 'Asha', 'DB101', 'Databases', 80),
  (101, 'Asha', 'JV101', 'Java',      75),
  (102, 'Ravi', 'DB101', 'Databases', 90),
  (103, 'Asha', 'DB101', 'Databases', 80);

-- stud_no -> name ?   no rows = nothing breaks it
SELECT stud_no, COUNT(DISTINCT name) AS names
FROM enrolment GROUP BY stud_no HAVING COUNT(DISTINCT name) > 1;
-- (0 rows)

-- name -> stud_no ?   Asha has two numbers = broken
SELECT name, COUNT(DISTINCT stud_no) AS numbers
FROM enrolment GROUP BY name HAVING COUNT(DISTINCT stud_no) > 1;
-- name | numbers
-- Asha |       2
```

## Common mistakes
- Reading the arrow backwards: `X → Y` does not mean `Y → X`.
- Thinking Y must be unique. It may repeat.
- Deciding from a few rows that an FD is always true.

## Quick practice
In the employee table above:

1. Which FD is transitive?
2. Does `dept_id → emp_id` hold?
3. What is the candidate key?

<details><summary>Answers</summary>

1. `emp_id → dept_name`, through `dept_id`.
2. No. D1 has employees 1 and 2.
3. `emp_id`. It determines all the other columns.

</details>

**One line to remember:** same X, always same Y.

---
← [Types of Keys in the Relational Model](02-types-of-keys-in-the-relational-model.md) | [Section overview](README.md) · [Quick view](notes.md) | [Attribute Closure](04-attribute-closure.md) →

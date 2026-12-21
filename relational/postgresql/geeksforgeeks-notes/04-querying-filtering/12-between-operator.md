# BETWEEN Operator
> Part of **Querying and Filtering Data** (GeeksforGeeks PostgreSQL tutorial, section 4). Notes are in my own words.

**BETWEEN** keeps rows whose value is inside a range. Both ends are **included**: `x BETWEEN a AND b` is the same as `x >= a AND x <= b`.

Key points:
- Works with **numbers**, **text** and **dates**.
- Can be combined with **WHERE**, **ORDER BY** and **LIMIT**.
- The **lower value must come first** (`BETWEEN 10 AND 1` matches nothing).

## Syntax
```sql
-- no-run
SELECT column_1, column_2, ...
FROM   table_name
WHERE  column_name BETWEEN low_value AND high_value;
```
- `column_1, column_2, ...` - columns to return.
- `table_name` - the table.
- `column_name` - the column tested.
- `low_value` - the lower end (included).
- `high_value` - the upper end (included).

## Examples
```sql
DROP TABLE IF EXISTS student CASCADE;
CREATE TABLE student (student_id int PRIMARY KEY, first_name text, last_name text, course text, age int);
INSERT INTO student VALUES
  (101, 'Asha',   'Verma', 'CS',      19),
  (102, 'Farhan', 'Ali',   'Maths',   20),
  (103, 'Ishaan', 'Gupta', 'Physics', 21),
  (104, 'Neha',   'Singh', 'CS',      22),
  (105, 'Om',     'Joshi', 'Biology', 23),
  (106, 'Ravi',   'Kumar', 'Maths',   24);

-- Example 1: numbers, both ends included
SELECT first_name, age FROM student WHERE age BETWEEN 20 AND 22;
--  first_name | age
-- ------------+-----
--  Farhan     |  20
--  Ishaan     |  21
--  Neha       |  22

-- Example 2: NOT BETWEEN - outside the range
SELECT first_name, age FROM student WHERE age NOT BETWEEN 20 AND 22;
--  first_name | age
-- ------------+-----
--  Asha       |  19
--  Om         |  23
--  Ravi       |  24

-- Example 3: text - alphabetical range from 'E' to 'O'
SELECT first_name FROM student WHERE first_name BETWEEN 'E' AND 'O';
--  first_name
-- ------------
--  Farhan
--  Ishaan
--  Neha

-- Example 5: BETWEEN + ORDER BY
SELECT first_name, age FROM student WHERE age BETWEEN 20 AND 23 ORDER BY age DESC;
--  first_name | age
-- ------------+-----
--  Om         |  23
--  Neha       |  22
--  Ishaan     |  21
--  Farhan     |  20
```
Why is **Om** missing in Example 3? `'Om'` is **greater than** `'O'` (it is longer and starts the same), so it falls just outside the upper end. For "names starting with E to O" write `first_name >= 'E' AND first_name < 'P'`.

```sql
DROP TABLE IF EXISTS employee CASCADE;
CREATE TABLE employee (emp_id int PRIMARY KEY, emp_name text, hire_date date);
INSERT INTO employee VALUES
  (1, 'Asha',  '2021-11-30'),
  (2, 'Ravi',  '2022-01-01'),
  (3, 'Neha',  '2022-07-15'),
  (4, 'Karan', '2022-12-31'),
  (5, 'Diya',  '2023-01-02');

-- Example 4: dates - everyone hired in 2022
SELECT emp_name, hire_date FROM employee
WHERE hire_date BETWEEN '2022-01-01' AND '2022-12-31';
--  emp_name | hire_date
-- ----------+------------
--  Ravi     | 2022-01-01
--  Neha     | 2022-07-15
--  Karan    | 2022-12-31
```

## The timestamp trap (my addition)
With a **timestamp** column, `'2022-12-31'` means **midnight at the start** of 31 Dec. Anything later that day is **outside** the range. Use a **half-open range** (`>=` start AND `<` next day) instead.

```sql
DROP TABLE IF EXISTS logins CASCADE;
CREATE TABLE logins (login_id int PRIMARY KEY, at timestamp);
INSERT INTO logins VALUES (1, '2022-12-30 09:00'), (2, '2022-12-31 00:00'), (3, '2022-12-31 18:45');

SELECT login_id FROM logins WHERE at BETWEEN '2022-12-30' AND '2022-12-31';
--  login_id
-- ----------
--         1
--         2

SELECT login_id FROM logins WHERE at >= '2022-12-30' AND at < '2023-01-01';
--  login_id
-- ----------
--         1
--         2
--         3
```

## BETWEEN SYMMETRIC (my addition)
Postgres has `BETWEEN SYMMETRIC`, which swaps the two ends for you if they are in the wrong order.
```sql
SELECT 21 BETWEEN 24 AND 20           AS normal,
       21 BETWEEN SYMMETRIC 24 AND 20 AS symmetric;
--  normal | symmetric
-- --------+-----------
--  f      | t
```

One line to remember: BETWEEN includes both ends; for timestamps use `>= start AND < next_start`.

See also: [SQL clauses](../../../sql/geeksforgeeks-notes/06-sql-clauses/notes.md) and [SQL operators](../../../sql/geeksforgeeks-notes/07-sql-operators/notes.md) (the general SQL view of the same topics).

---
← [NOT LIKE Operator](11-not-like-operator.md) | [Section overview](README.md) · [Quick view](notes.md) | [Mini project: Cafe orders analysis](13-mini-project-cafe-orders-analysis.md) →

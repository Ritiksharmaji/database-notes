# ANY Operator
> Part of **Subqueries** (GeeksforGeeks PostgreSQL tutorial, section 6). Notes are in my own words.

**ANY** compares one value with **a set of values** (from a subquery or an array). The result is TRUE if the comparison is TRUE for **at least one** value in the set.

Key points:
- Works with `=`, `>`, `<`, `>=`, `<=`, `<>`.
- Most often used with a **subquery**; in Postgres it also works with an **array**.
- `SOME` is a synonym of `ANY` (my addition).

## Syntax
```sql
-- no-run
SELECT columns
FROM   table_name
WHERE  expression comparison_operator ANY (subquery);    -- or ANY (array)
```
- `expression` - the value being compared.
- `comparison_operator` - one of `=`, `>`, `<`, `>=`, `<=`, `<>`.
- `ANY` - TRUE when **at least one** comparison is TRUE.
- `subquery` - must return **exactly one column**.

## What each form means
| Condition | Same as | Plain words |
|---|---|---|
| `x = ANY (set)` | `x IN (set)` | x equals some value |
| `x > ANY (set)` | `x > MIN(set)` | x is bigger than the smallest |
| `x < ANY (set)` | `x < MAX(set)` | x is smaller than the biggest |
| `x <> ANY (set)` | - | x differs from at least one value (true for almost everything, rarely what you want) |

## Examples
```sql
DROP TABLE IF EXISTS employee CASCADE;
DROP TABLE IF EXISTS department CASCADE;
CREATE TABLE department (dept_id int PRIMARY KEY, dept_name text);
CREATE TABLE employee (employee_id int PRIMARY KEY, name text, salary int, dept_id int);
INSERT INTO department VALUES (1, 'IT'), (2, 'Sales'), (3, 'HR');
INSERT INTO employee VALUES
  (101, 'Asha',  45000, 1),
  (102, 'Ravi',  65000, 1),
  (103, 'Neha',  52000, 2),
  (104, 'Karan', 38000, 2),
  (105, 'Diya',  65000, 3),
  (106, 'Om',    41000, 3);

-- Example 1: ANY with an array - salary is 45000 or 65000
SELECT * FROM employee WHERE salary = ANY (ARRAY[45000, 65000]);
--  employee_id | name | salary | dept_id
-- -------------+------+--------+---------
--          101 | Asha |  45000 |       1
--          102 | Ravi |  65000 |       1
--          105 | Diya |  65000 |       3

-- Example 2: ANY with a subquery - salary above the lowest salary of at least one department
--   department minimums: IT 45000, Sales 38000, HR 41000  ->  "> ANY" = "> 38000"
SELECT name, salary
FROM employee
WHERE salary > ANY (SELECT MIN(salary) FROM employee GROUP BY dept_id)
ORDER BY employee_id;
--  name | salary
-- ------+--------
--  Asha |  45000
--  Ravi |  65000
--  Neha |  52000
--  Diya |  65000
--  Om   |  41000

-- Example 3: NOT ( ... = ANY ...) - salary is neither 45000 nor 65000
SELECT name, salary FROM employee WHERE NOT (salary = ANY (ARRAY[45000, 65000]));
--  name  | salary
-- -------+--------
--  Neha  |  52000
--  Karan |  38000
--  Om    |  41000

-- Example 4: ANY combined with another condition
SELECT name, salary
FROM employee
WHERE salary > ANY (ARRAY[40000, 60000])      -- i.e. salary > 40000
  AND employee_id > 101;
--  name | salary
-- ------+--------
--  Ravi |  65000
--  Neha |  52000
--  Diya |  65000
--  Om   |  41000
```
Note on Example 3: `NOT (x = ANY (set))` is the same as `x <> ALL (set)`, which is the same as `NOT IN`.

## ANY with an empty set (my addition)
If the subquery returns **no rows**, `x op ANY (...)` is **FALSE** (there is no value that makes it true).
```sql
SELECT 5 = ANY (SELECT 1 WHERE false) AS any_empty;
--  any_empty
-- -----------
--  f
```

One line to remember: ANY = "true for at least one"; `= ANY` is IN, `> ANY` is "bigger than the minimum".

---
← [EXISTS Operator](05-exists-operator.md) | [Section overview](README.md) · [Quick view](notes.md) | [ALL Operator](07-all-operator.md) →

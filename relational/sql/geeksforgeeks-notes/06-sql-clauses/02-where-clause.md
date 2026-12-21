# WHERE Clause
> Part of **SQL Clauses** (GeeksforGeeks SQL tutorial, section 6). Notes are in my own words.

The **WHERE** clause **filters rows**. Only rows for which the condition is **true** are kept. It works with `SELECT`, `UPDATE` and `DELETE`, and it supports comparison operators and logical operators (`AND`, `OR`, `NOT`).

## Syntax
```sql
-- no-run
SELECT column1, column2
FROM table_name
WHERE column operator value;
```
- **column list** – the columns you want to see.
- **table_name** – where the rows come from.
- **operator** – a comparison (`=`, `>`, ...) or a special one (`BETWEEN`, `LIKE`, `IN`).
- **value** – the value or pattern to compare with.

## Examples
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (id int PRIMARY KEY, name text, dept text, city text, age int, salary int);
INSERT INTO employees VALUES
 (1,'Asha','IT','Pune',24,52000),(2,'Ravi','HR','Delhi',29,41000),
 (3,'Neha','IT','Mumbai',31,68000),(4,'Karan','Sales','Pune',22,35000),
 (5,'Meera','HR','Pune',27,45000),(6,'Arjun','Sales','Delhi',35,60000);

-- 1) Numeric comparison: salary above 50000
SELECT name, dept, salary FROM employees WHERE salary > 50000 ORDER BY id;
--  name  | dept  | salary
--  Asha  | IT    |  52000
--  Neha  | IT    |  68000
--  Arjun | Sales |  60000

-- 2) Equality: exactly 24 years old
SELECT * FROM employees WHERE age = 24;
--  1 | Asha | IT | Pune | 24 | 52000

-- 3) Greater than, with only some columns
SELECT id, name, city FROM employees WHERE age > 30 ORDER BY id;
--  3 | Neha  | Mumbai
--  6 | Arjun | Delhi

-- 4) BETWEEN: inclusive range 22..27
SELECT * FROM employees WHERE age BETWEEN 22 AND 27 ORDER BY id;
--  1 | Asha  | IT    | Pune | 24 | 52000
--  4 | Karan | Sales | Pune | 22 | 35000
--  5 | Meera | HR    | Pune | 27 | 45000

-- 5) LIKE: names starting with A  (% = any number of characters, _ = exactly one)
SELECT name FROM employees WHERE name LIKE 'A%' ORDER BY id;
--  Asha
--  Arjun

-- 6) IN: age is 22 or 29
SELECT name FROM employees WHERE age IN (22, 29) ORDER BY id;
--  Ravi
--  Karan
```

## WHERE with UPDATE and DELETE
Without `WHERE`, `UPDATE` and `DELETE` touch **every row**. With `WHERE`, only matching rows change.

```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (id int PRIMARY KEY, name text, dept text, city text, age int, salary int);
INSERT INTO employees VALUES
 (1,'Asha','IT','Pune',24,52000),(2,'Ravi','HR','Delhi',29,41000),
 (3,'Neha','IT','Mumbai',31,68000),(4,'Karan','Sales','Pune',22,35000),
 (5,'Meera','HR','Pune',27,45000),(6,'Arjun','Sales','Delhi',35,60000);

UPDATE employees SET salary = salary + 1000 WHERE dept = 'HR';
SELECT name, salary FROM employees WHERE dept = 'HR' ORDER BY id;
--  Ravi  | 42000
--  Meera | 46000

DELETE FROM employees WHERE city = 'Mumbai';
SELECT count(*) FROM employees;
--  5
```

## Operators you can use in WHERE
| Operator | Meaning |
|---|---|
| `>` | greater than |
| `>=` | greater than or equal |
| `<` | less than |
| `<=` | less than or equal |
| `=` | equal |
| `<>` | not equal (some databases also allow `!=`) |
| `BETWEEN` | inside an inclusive range |
| `LIKE` | matches a text pattern |
| `IN` | equal to any value in a list |

**In short:** `WHERE` decides **which rows** take part in the query.

---
← [Logical order of execution (my addition)](01-logical-order-of-execution.md) | [Section overview](README.md) · [Quick view](notes.md) | [WITH Clause (CTE)](03-with-clause.md) →

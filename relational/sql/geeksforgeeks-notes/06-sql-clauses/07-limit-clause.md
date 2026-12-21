# LIMIT Clause
> Part of **SQL Clauses** (GeeksforGeeks SQL tutorial, section 6). Notes are in my own words.

**LIMIT** returns only **some** of the rows. It is useful for big tables, "top N" lists and paging.

## Syntax
```sql
-- no-run
SELECT columns
FROM table_name
WHERE condition
ORDER BY column
LIMIT row_count OFFSET skip_count;
```
- **row_count** – how many rows to return.
- **offset** – how many rows to skip first (default 0).

## Example 1: basic LIMIT (no ORDER BY)
Without `ORDER BY`, **which** rows you get is not guaranteed. On a fresh small table it is often insertion order, but never rely on it.
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (id int PRIMARY KEY, name text, dept text, city text, age int, salary int);
INSERT INTO employees VALUES
 (1,'Asha','IT','Pune',24,52000),(2,'Ravi','HR','Delhi',29,41000),
 (3,'Neha','IT','Mumbai',31,68000),(4,'Karan','Sales','Pune',22,35000),
 (5,'Meera','HR','Pune',27,45000),(6,'Arjun','Sales','Delhi',35,60000);

SELECT id, name FROM employees LIMIT 3;
--  1 | Asha
--  2 | Ravi
--  3 | Neha     (any 3 rows are allowed here)
```

## Example 2: LIMIT with ORDER BY (top N)
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (id int PRIMARY KEY, name text, dept text, city text, age int, salary int);
INSERT INTO employees VALUES
 (1,'Asha','IT','Pune',24,52000),(2,'Ravi','HR','Delhi',29,41000),
 (3,'Neha','IT','Mumbai',31,68000),(4,'Karan','Sales','Pune',22,35000),
 (5,'Meera','HR','Pune',27,45000),(6,'Arjun','Sales','Delhi',35,60000);

-- the 3 oldest employees
SELECT name, age FROM employees ORDER BY age DESC LIMIT 3;
--  Arjun | 35
--  Neha  | 31
--  Ravi  | 29
```

## LIMIT with OFFSET
Skip some rows, then return a fixed number. This is simple **paging**.
```
 sorted by age:  Karan 22 | Asha 24 | Meera 27 | Ravi 29 | Neha 31 | Arjun 35
                 \___ OFFSET 2 ___/   \__ LIMIT 2 __/
                     (skipped)          (returned)
```
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (id int PRIMARY KEY, name text, dept text, city text, age int, salary int);
INSERT INTO employees VALUES
 (1,'Asha','IT','Pune',24,52000),(2,'Ravi','HR','Delhi',29,41000),
 (3,'Neha','IT','Mumbai',31,68000),(4,'Karan','Sales','Pune',22,35000),
 (5,'Meera','HR','Pune',27,45000),(6,'Arjun','Sales','Delhi',35,60000);

SELECT name, age FROM employees ORDER BY age LIMIT 2 OFFSET 2;
--  Meera | 27
--  Ravi  | 29
```
MySQL also has a short comma form. Watch the order: **offset first, then count**.
```sql
-- no-run
-- MySQL only: LIMIT offset, count
SELECT name, age FROM employees ORDER BY age LIMIT 2, 2;   -- skip 2, return 2
```

## Nth highest or lowest value
To get the **Nth** value: sort, skip **N-1** rows, take **1** row. The correct order of words is `ORDER BY age DESC` (column first, then direction).
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (id int PRIMARY KEY, name text, dept text, city text, age int, salary int);
INSERT INTO employees VALUES
 (1,'Asha','IT','Pune',24,52000),(2,'Ravi','HR','Delhi',29,41000),
 (3,'Neha','IT','Mumbai',31,68000),(4,'Karan','Sales','Pune',22,35000),
 (5,'Meera','HR','Pune',27,45000),(6,'Arjun','Sales','Delhi',35,60000);

-- 3rd highest age: skip 2, take 1
SELECT name, age FROM employees ORDER BY age DESC LIMIT 1 OFFSET 2;
--  Ravi | 29

-- (my addition) if values can repeat, take DISTINCT values first
SELECT DISTINCT salary FROM employees ORDER BY salary DESC LIMIT 1 OFFSET 2;
--  52000
```

## LIMIT with WHERE
Order of work: **filter → sort → limit**. Example: the youngest employee among ids below 4.
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (id int PRIMARY KEY, name text, dept text, city text, age int, salary int);
INSERT INTO employees VALUES
 (1,'Asha','IT','Pune',24,52000),(2,'Ravi','HR','Delhi',29,41000),
 (3,'Neha','IT','Mumbai',31,68000),(4,'Karan','Sales','Pune',22,35000),
 (5,'Meera','HR','Pune',27,45000),(6,'Arjun','Sales','Delhi',35,60000);

SELECT id, name, age FROM employees WHERE id < 4 ORDER BY age LIMIT 1;
--  1 | Asha | 24
-- (LIMIT 1 OFFSET 1 would give the SECOND youngest, Ravi - be careful with offsets)
```

## Restrictions on LIMIT
Some database systems put limits on where `LIMIT` may appear:
- not inside a **view definition**;
- not inside **nested `SELECT`s**, except a subquery used as a table in `FROM`;
- not inside a `SELECT` used as an expression in a single-row `SELECT` inside stored procedure code (this rule comes from Informix's SPL language).

PostgreSQL does **not** have these limits (my addition): `LIMIT` works in views and in subqueries.
```sql
DROP VIEW IF EXISTS top_two CASCADE;
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (id int PRIMARY KEY, name text, dept text, city text, age int, salary int);
INSERT INTO employees VALUES
 (1,'Asha','IT','Pune',24,52000),(2,'Ravi','HR','Delhi',29,41000),
 (3,'Neha','IT','Mumbai',31,68000),(4,'Karan','Sales','Pune',22,35000),
 (5,'Meera','HR','Pune',27,45000),(6,'Arjun','Sales','Delhi',35,60000);

CREATE VIEW top_two AS SELECT name, salary FROM employees ORDER BY salary DESC LIMIT 2;
SELECT * FROM top_two;
--  Neha  | 68000
--  Arjun | 60000

SELECT name FROM employees
WHERE id IN (SELECT id FROM employees ORDER BY age LIMIT 2)
ORDER BY name;
--  Asha
--  Karan
```

**In short:** always pair `LIMIT` with `ORDER BY` if you care which rows you get.

---
← [GROUP BY Clause](06-group-by-clause.md) | [Section overview](README.md) · [Quick view](notes.md) | [DISTINCT Clause](08-distinct-clause.md) →

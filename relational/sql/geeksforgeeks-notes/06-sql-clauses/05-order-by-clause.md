# ORDER BY Clause
> Part of **SQL Clauses** (GeeksforGeeks SQL tutorial, section 6). Notes are in my own words.

**ORDER BY** sorts the result. `ASC` = ascending (small → big, A → Z). `DESC` = descending. **ASC is the default.** You can sort on one column or several.

## Syntax
```sql
-- no-run
SELECT columns FROM table_name
ORDER BY column1 [ASC | DESC], column2 [ASC | DESC];
```

## Example 1: one column
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (id int PRIMARY KEY, name text, dept text, city text, age int, salary int);
INSERT INTO employees VALUES
 (1,'Asha','IT','Pune',24,52000),(2,'Ravi','HR','Delhi',29,41000),
 (3,'Neha','IT','Mumbai',31,68000),(4,'Karan','Sales','Pune',22,35000),
 (5,'Meera','HR','Pune',27,45000),(6,'Arjun','Sales','Delhi',35,60000);

SELECT name, salary FROM employees ORDER BY salary DESC;
--  Neha  | 68000
--  Arjun | 60000
--  Asha  | 52000
--  Meera | 45000
--  Ravi  | 41000
--  Karan | 35000

SELECT name, salary FROM employees ORDER BY salary ASC LIMIT 2;   -- ASC (default)
--  Karan | 35000
--  Ravi  | 41000
```

## Example 2: several columns
The second column is used only to **break ties** in the first column.
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (id int PRIMARY KEY, name text, dept text, city text, age int, salary int);
INSERT INTO employees VALUES
 (1,'Asha','IT','Pune',24,52000),(2,'Ravi','HR','Delhi',29,41000),
 (3,'Neha','IT','Mumbai',31,68000),(4,'Karan','Sales','Pune',22,35000),
 (5,'Meera','HR','Pune',27,45000),(6,'Arjun','Sales','Delhi',35,60000);

SELECT dept, name, salary
FROM employees
ORDER BY dept ASC, salary DESC;
--  dept  | name  | salary
--  HR    | Meera |  45000
--  HR    | Ravi  |  41000
--  IT    | Neha  |  68000
--  IT    | Asha  |  52000
--  Sales | Arjun |  60000
--  Sales | Karan |  35000
```

## Sorting by column number
You can write the **position** of a column in the `SELECT` list instead of its name. `ORDER BY 1` = sort by the first selected column. It is short, but it breaks easily if someone changes the `SELECT` list.
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (id int PRIMARY KEY, name text, dept text, city text, age int, salary int);
INSERT INTO employees VALUES
 (1,'Asha','IT','Pune',24,52000),(2,'Ravi','HR','Delhi',29,41000),
 (3,'Neha','IT','Mumbai',31,68000),(4,'Karan','Sales','Pune',22,35000),
 (5,'Meera','HR','Pune',27,45000),(6,'Arjun','Sales','Delhi',35,60000);

SELECT name, age FROM employees ORDER BY 2 DESC LIMIT 3;   -- 2 = age
--  Arjun | 35
--  Neha  | 31
--  Ravi  | 29
```

## NULLs in ORDER BY (my addition)
In PostgreSQL, `NULL` counts as **larger** than every value: it comes **last** in `ASC` and **first** in `DESC`. Change it with `NULLS FIRST` / `NULLS LAST`.
```sql
DROP TABLE IF EXISTS scores CASCADE;
CREATE TABLE scores (name text, marks int);
INSERT INTO scores VALUES ('Asha', 80), ('Ravi', NULL), ('Neha', 95);

SELECT name, marks FROM scores ORDER BY marks DESC;
--  Ravi |
--  Neha | 95
--  Asha | 80

SELECT name, marks FROM scores ORDER BY marks DESC NULLS LAST;
--  Neha | 95
--  Asha | 80
--  Ravi |
```

**In short:** without `ORDER BY`, the row order is **not guaranteed**.

---
← [HAVING Clause](04-having-clause.md) | [Section overview](README.md) · [Quick view](notes.md) | [GROUP BY Clause](06-group-by-clause.md) →

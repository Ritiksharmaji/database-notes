# TOP, LIMIT and FETCH FIRST
> Part of **SQL Clauses** (GeeksforGeeks SQL tutorial, section 6). Notes are in my own words.

All three **limit the number of rows** returned. Each database uses a different keyword.

| Keyword | Databases |
|---|---|
| `TOP` | SQL Server, Sybase, MS Access |
| `LIMIT` | MySQL, PostgreSQL, SQLite |
| `FETCH FIRST` | Oracle, DB2, PostgreSQL (it is the SQL standard form) |

## SELECT TOP (SQL Server / MS Access)
```sql
-- no-run
-- SQL Server syntax
SELECT TOP number | percent column_list
FROM table_name
WHERE condition
ORDER BY column ASC | DESC;
```
- **column_list** – columns to return.
- **number** – how many rows. With `PERCENT`, a share of all rows.
- `WHERE` and `ORDER BY` are optional.

```sql
-- no-run
-- SQL Server examples
SELECT TOP 4 * FROM employees;                                -- 1) any 4 rows (no order)
SELECT TOP 3 * FROM employees ORDER BY salary DESC;           -- 2) 3 highest salaries
SELECT TOP 2 * FROM employees WHERE city = 'Pune' ORDER BY age;  -- 3) filter, then limit
SELECT TOP 50 PERCENT * FROM employees;                       -- 4) half of the rows
```

## LIMIT (MySQL, PostgreSQL, SQLite)
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (id int PRIMARY KEY, name text, dept text, city text, age int, salary int);
INSERT INTO employees VALUES
 (1,'Asha','IT','Pune',24,52000),(2,'Ravi','HR','Delhi',29,41000),
 (3,'Neha','IT','Mumbai',31,68000),(4,'Karan','Sales','Pune',22,35000),
 (5,'Meera','HR','Pune',27,45000),(6,'Arjun','Sales','Delhi',35,60000);

-- 1) basic: 3 highest salaries
SELECT name, salary FROM employees ORDER BY salary DESC LIMIT 3;
--  Neha  | 68000
--  Arjun | 60000
--  Asha  | 52000

-- 2) with WHERE: 2 youngest people in Pune
SELECT name, age FROM employees WHERE city = 'Pune' ORDER BY age LIMIT 2;
--  Karan | 22
--  Asha  | 24

-- 3) with OFFSET: page 2 when each page has 2 rows
SELECT id, name FROM employees ORDER BY id LIMIT 2 OFFSET 2;
--  3 | Neha
--  4 | Karan
```

## FETCH FIRST (Oracle, DB2, PostgreSQL)
It comes after `ORDER BY` (and after `WHERE`): `FETCH FIRST n ROWS ONLY`. `ROW` and `ROWS` mean the same thing.
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (id int PRIMARY KEY, name text, dept text, city text, age int, salary int);
INSERT INTO employees VALUES
 (1,'Asha','IT','Pune',24,52000),(2,'Ravi','HR','Delhi',29,41000),
 (3,'Neha','IT','Mumbai',31,68000),(4,'Karan','Sales','Pune',22,35000),
 (5,'Meera','HR','Pune',27,45000),(6,'Arjun','Sales','Delhi',35,60000);

-- 1) first 3 rows
SELECT id, name FROM employees ORDER BY id FETCH FIRST 3 ROWS ONLY;
--  1 | Asha
--  2 | Ravi
--  3 | Neha

-- 3) with WHERE, a single row: highest-paid person in Delhi
SELECT name, salary FROM employees WHERE city = 'Delhi'
ORDER BY salary DESC FETCH FIRST 1 ROW ONLY;
--  Arjun | 60000

-- (my addition) paging in standard form
SELECT id, name FROM employees ORDER BY id OFFSET 2 ROWS FETCH NEXT 2 ROWS ONLY;
--  3 | Neha
--  4 | Karan
```

**2) FETCH FIRST ... PERCENT** – Oracle can return a percentage of rows. PostgreSQL has no `PERCENT` option, so compute the count yourself:
```sql
-- no-run
-- Oracle syntax
SELECT * FROM employees ORDER BY salary DESC FETCH FIRST 50 PERCENT ROWS ONLY;
```
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (id int PRIMARY KEY, name text, dept text, city text, age int, salary int);
INSERT INTO employees VALUES
 (1,'Asha','IT','Pune',24,52000),(2,'Ravi','HR','Delhi',29,41000),
 (3,'Neha','IT','Mumbai',31,68000),(4,'Karan','Sales','Pune',22,35000),
 (5,'Meera','HR','Pune',27,45000),(6,'Arjun','Sales','Delhi',35,60000);

-- PostgreSQL: top 50% by salary (6 rows -> 3 rows)
SELECT name, salary FROM employees
ORDER BY salary DESC
LIMIT (SELECT CEIL(COUNT(*) * 0.5) FROM employees);
--  Neha  | 68000
--  Arjun | 60000
--  Asha  | 52000
```
MySQL does **not** support `FETCH FIRST`; use `LIMIT` there.

## WITH TIES (my addition)
`FETCH FIRST n ROWS WITH TIES` also returns rows that **tie** with the last one. Needs `ORDER BY`.
```sql
DROP TABLE IF EXISTS marks CASCADE;
CREATE TABLE marks (name text, score int);
INSERT INTO marks VALUES ('Asha',90),('Ravi',85),('Neha',85),('Karan',70);

SELECT name, score FROM marks ORDER BY score DESC FETCH FIRST 2 ROWS WITH TIES;
--  Asha  | 90
--  Ravi  | 85
--  Neha  | 85     <- included because it ties with row 2
```

## Same thing in SQL Server / MySQL / PostgreSQL / Oracle
| Task | SQL Server | MySQL | PostgreSQL | Oracle 12c+ |
|---|---|---|---|---|
| first 3 rows | `SELECT TOP 3 ...` | `... LIMIT 3` | `... LIMIT 3` or `FETCH FIRST 3 ROWS ONLY` | `FETCH FIRST 3 ROWS ONLY` |
| skip 2, take 3 | `OFFSET 2 ROWS FETCH NEXT 3 ROWS ONLY` | `LIMIT 2, 3` or `LIMIT 3 OFFSET 2` | `LIMIT 3 OFFSET 2` | `OFFSET 2 ROWS FETCH NEXT 3 ROWS ONLY` |
| top 50 % | `TOP 50 PERCENT` | not built in | not built in (compute count) | `FETCH FIRST 50 PERCENT ROWS ONLY` |

**In short:** same idea, three spellings; `FETCH FIRST` is the standard one.

---
← [DISTINCT Clause](08-distinct-clause.md) | [Section overview](README.md) · [Quick view](notes.md) | [SQL Aliases](10-sql-aliases.md) →

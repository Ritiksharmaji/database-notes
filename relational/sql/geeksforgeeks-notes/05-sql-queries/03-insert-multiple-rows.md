# Insert Multiple Rows
> Part of **SQL Queries** (GeeksforGeeks SQL tutorial, section 5). Notes are in my own words.

`INSERT INTO` (a DML command) can add **several rows in one statement**. This is shorter and faster than one INSERT per row (one round trip to the server instead of many).

## Way 1: many tuples in one VALUES list
```sql
-- no-run
INSERT INTO table_name (col1, col2, col3)
VALUES (v1, v2, v3),
       (v1, v2, v3),
       (v1, v2, v3);
```
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (
    employee_id   INT PRIMARY KEY,
    employee_name VARCHAR(40),
    age           INT,
    department    VARCHAR(30)
);
INSERT INTO employees (employee_id, employee_name, age, department) VALUES
    (1, 'Asha',  27, 'Engineering'),
    (2, 'Ravi',  33, 'Marketing'),
    (3, 'Neha',  41, 'Sales'),
    (4, 'Karan', 36, 'Human Resources');

SELECT * FROM employees ORDER BY employee_id;
--  employee_id | employee_name | age |   department
-- -------------+---------------+-----+-----------------
--            1 | Asha          |  27 | Engineering
--            2 | Ravi          |  33 | Marketing
--            3 | Neha          |  41 | Sales
--            4 | Karan         |  36 | Human Resources
```

## Way 2: INSERT INTO ... SELECT (many rows from a query)
Useful to **copy**, **filter** or **transform** data while inserting:
- no need to type the values by hand,
- you can insert **only rows that match a condition**.
```sql
DROP TABLE IF EXISTS employees, new_employees CASCADE;
CREATE TABLE employees     (employee_id INT PRIMARY KEY, employee_name VARCHAR(40), age INT, department VARCHAR(30));
CREATE TABLE new_employees (employee_id INT PRIMARY KEY, employee_name VARCHAR(40), age INT, department VARCHAR(30));
INSERT INTO new_employees VALUES
    (10, 'Meera',  28, 'Sales'),
    (11, 'Vikram', 39, 'Engineering'),
    (12, 'Pooja',  45, 'Finance');

INSERT INTO employees (employee_id, employee_name, age, department)
SELECT employee_id, upper(employee_name), age, department    -- transform while copying
FROM new_employees
WHERE age > 30;

SELECT * FROM employees ORDER BY employee_id;
--  employee_id | employee_name | age | department
-- -------------+---------------+-----+-------------
--           11 | VIKRAM        |  39 | Engineering
--           12 | POOJA         |  45 | Finance
```

## Rule: the number of values must match the number of columns
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (employee_id INT PRIMARY KEY, employee_name VARCHAR(40), age INT);

DO $$
BEGIN
    INSERT INTO employees (employee_id, employee_name, age) VALUES (1, 'Asha', 27), (2, 'Ravi');
EXCEPTION WHEN syntax_error THEN
    RAISE NOTICE '%', SQLERRM;
END $$;
-- NOTICE:  VALUES lists must all be the same length

DO $$
BEGIN
    INSERT INTO employees (employee_id, employee_name) VALUES (1, 'Asha', 27);
EXCEPTION WHEN syntax_error THEN
    RAISE NOTICE '%', SQLERRM;
END $$;
-- NOTICE:  INSERT has more expressions than target columns
```

## More ways (my addition)
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (employee_id INT PRIMARY KEY, employee_name VARCHAR(40));

-- generate many rows with generate_series
INSERT INTO employees
SELECT n, 'Emp ' || n FROM generate_series(1, 5) AS n;

-- RETURNING shows what was inserted
INSERT INTO employees VALUES (6, 'Asha'), (7, 'Ravi') RETURNING employee_id;
--  employee_id
-- -------------
--            6
--            7

SELECT count(*) FROM employees;
-- result: 7
```
For very large files, PostgreSQL has `COPY table FROM 'file.csv' WITH (FORMAT csv)` (or `\copy` in psql); MySQL has `LOAD DATA INFILE`.

## In short
One INSERT can carry many rows: list many `(...)` tuples, or use `INSERT ... SELECT`.

---
← [INSERT INTO Statement](02-insert-into-statement.md) | [Section overview](README.md) · [Quick view](notes.md) | [UPDATE Statement](04-update-statement.md) →

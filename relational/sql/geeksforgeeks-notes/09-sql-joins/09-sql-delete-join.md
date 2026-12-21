# SQL DELETE JOIN
> Part of **SQL Joins** (GeeksforGeeks SQL tutorial, section 9). Notes are in my own words.

**DELETE JOIN** removes rows from one table based on matching rows in another table — e.g. "delete all employees of the HR department" when the department name is only in `departments`. It helps keep linked data consistent.
- The join type allowed (INNER, LEFT) depends on the DBMS.
- `WHERE` decides which matched rows are deleted.

The page's syntax is the **MySQL / SQL Server** form:
```sql
-- no-run
-- MySQL / SQL Server
DELETE t1
FROM   t1
JOIN   t2 ON t1.col = t2.col
WHERE  condition;

DELETE employees
FROM   employees
JOIN   departments ON employees.dept_id = departments.dept_id
WHERE  departments.dept_name = 'HR';
```
| Part | Meaning |
|---|---|
| `t1` | the table rows are deleted **from** |
| `t2` | the table used only to **check/filter** |
| `ON` | how they match |
| `WHERE` | which matched rows go |

## PostgreSQL: `DELETE ... USING`
Steps:
1. Join `staff_list` to `depts` on `dept_id`.
2. Keep the rows where the department is HR.
3. Delete those rows from `staff_list` only.
```sql
DROP TABLE IF EXISTS staff_list, depts CASCADE;
CREATE TABLE depts (dept_id int PRIMARY KEY, dept_name text);
CREATE TABLE staff_list (emp_id int PRIMARY KEY, name text, dept_id int);
INSERT INTO depts VALUES (1,'IT'), (2,'HR'), (3,'Sales');
INSERT INTO staff_list VALUES (101,'Asha',1), (102,'Ravi',2), (103,'Neha',2), (104,'Karan',3);

DELETE FROM staff_list s
USING depts d
WHERE s.dept_id = d.dept_id
  AND d.dept_name = 'HR';

SELECT * FROM staff_list ORDER BY emp_id;
--  emp_id | name  | dept_id
-- --------+-------+---------
--     101 | Asha  |       1
--     104 | Karan |       3
```

## Example 2: delete orders of inactive customers
```sql
DROP TABLE IF EXISTS orders, customers CASCADE;
CREATE TABLE customers (customer_id int PRIMARY KEY, name text, status text);
CREATE TABLE orders (order_id int PRIMARY KEY, customer_id int, amount int);
INSERT INTO customers VALUES (1,'Asha','active'), (2,'Ravi','inactive'), (3,'Neha','active'), (4,'Karan','inactive');
INSERT INTO orders VALUES (501,1,1200), (502,2,800), (503,2,450), (504,3,300), (505,4,999);

DELETE FROM orders o
USING customers c
WHERE o.customer_id = c.customer_id
  AND c.status = 'inactive'
RETURNING o.order_id, o.customer_id;    -- RETURNING shows what was deleted (my addition)
--  order_id | customer_id
-- ----------+-------------
--       502 |           2
--       503 |           2
--       505 |           4

SELECT * FROM orders ORDER BY order_id;   -- check what is left
--  order_id | customer_id | amount
-- ----------+-------------+--------
--       501 |           1 |   1200
--       504 |           3 |    300
```

## "Delete rows with NO match" (LEFT JOIN idea) in Postgres (my addition)
MySQL can write `DELETE o FROM orders o LEFT JOIN customers c ... WHERE c.customer_id IS NULL`. In Postgres use `NOT EXISTS`:
```sql
DROP TABLE IF EXISTS orders, customers CASCADE;
CREATE TABLE customers (customer_id int PRIMARY KEY, name text);
CREATE TABLE orders (order_id int PRIMARY KEY, customer_id int);
INSERT INTO customers VALUES (1,'Asha'), (2,'Ravi');
INSERT INTO orders VALUES (601,1), (602,7), (603,2), (604,8);   -- 7 and 8 are orphans

DELETE FROM orders o
WHERE NOT EXISTS (SELECT 1 FROM customers c WHERE c.customer_id = o.customer_id);

SELECT * FROM orders ORDER BY order_id;
--  order_id | customer_id
-- ----------+-------------
--       601 |           1
--       603 |           2
```

| Task | MySQL | SQL Server | PostgreSQL |
|---|---|---|---|
| update from other table | `UPDATE a JOIN b ON .. SET ..` | `UPDATE a SET .. FROM a JOIN b ON ..` | `UPDATE a SET .. FROM b WHERE ..` |
| delete using other table | `DELETE a FROM a JOIN b ON ..` | `DELETE a FROM a JOIN b ON ..` | `DELETE FROM a USING b WHERE ..` |

**In short:** in Postgres, UPDATE uses **FROM**, DELETE uses **USING**, and the join condition goes in **WHERE**.

---
← [SQL UPDATE with JOIN](08-sql-update-with-join.md) | [Section overview](README.md) · [Quick view](notes.md) | [Recursive Join in SQL](10-recursive-join-in-sql.md) →

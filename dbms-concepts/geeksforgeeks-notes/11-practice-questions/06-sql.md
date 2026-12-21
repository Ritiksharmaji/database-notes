# SQL
> Part of **DBMS Practice Questions** (GeeksforGeeks DBMS tutorial, section 11). Notes are in my own words.


**Q23.** Find the second-highest **distinct** salary. Salaries: 90000, 80000, 80000, 70000.
<details><summary>Answer</summary>

Answer: **80000**. Two common ways:
```sql
DROP TABLE IF EXISTS pay CASCADE;
CREATE TABLE pay (name VARCHAR(10), salary INT);
INSERT INTO pay VALUES ('Asha',90000), ('Ravi',80000), ('Neha',80000), ('Karan',70000);

-- way 1: max below the max
SELECT MAX(salary) AS second_highest FROM pay
WHERE salary < (SELECT MAX(salary) FROM pay);
-- result: second_highest = 80000

-- way 2: DENSE_RANK (also gives the people)
SELECT name, salary FROM (
  SELECT name, salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS rnk FROM pay) t
WHERE rnk = 2 ORDER BY name;
-- result:
--  name | salary
--  Neha | 80000
--  Ravi | 80000
```
`RANK()` would also work here, but `ROW_NUMBER()` would wrongly pick only one of the tied people.
</details>

**Q24.** List departments whose **average** salary is above 60000, only counting employees who joined after 2020. Which clause filters rows and which filters groups?
<details><summary>Answer</summary>

`WHERE` filters **rows** before grouping; `HAVING` filters **groups** after aggregation.
```sql
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (name VARCHAR(10), dept VARCHAR(5), salary INT, joined INT);
INSERT INTO staff VALUES
  ('Asha','CSE',70000,2022), ('Ravi','CSE',65000,2021), ('Neha','CSE',90000,2019),
  ('Karan','ECE',50000,2023), ('Meera','ECE',55000,2022);

SELECT dept, AVG(salary)::INT AS avg_salary
FROM staff
WHERE joined > 2020            -- rows: Neha (2019) is removed first
GROUP BY dept
HAVING AVG(salary) > 60000     -- groups: ECE (52500) is removed
ORDER BY dept;
-- result:
--  dept | avg_salary
--  CSE  | 67500
```
</details>

**Q25.** Table `bonus` has 5 rows; 2 of them have `amount` = NULL. What do `COUNT(*)`, `COUNT(amount)`, `SUM(amount)` and `AVG(amount)` return?
<details><summary>Answer</summary>

Aggregates (except `COUNT(*)`) **skip NULLs**. `AVG` = SUM / non-null count, not / 5.
```sql
DROP TABLE IF EXISTS bonus CASCADE;
CREATE TABLE bonus (name VARCHAR(10), amount INT);
INSERT INTO bonus VALUES ('Asha',100), ('Ravi',200), ('Neha',300), ('Karan',NULL), ('Meera',NULL);

SELECT COUNT(*) AS all_rows, COUNT(amount) AS non_null,
       SUM(amount) AS total, AVG(amount)::INT AS average
FROM bonus;
-- result:
--  all_rows | non_null | total | average
--  5        | 3        | 600   | 200
```
</details>

**Q26.** Why does this query return **no rows**, and how do you fix it?
`SELECT name FROM student WHERE id NOT IN (SELECT student_id FROM fine);` where `fine.student_id` contains a NULL.
<details><summary>Answer</summary>

`id NOT IN (1, NULL)` means `id <> 1 AND id <> NULL`. `id <> NULL` is **UNKNOWN**, so the whole condition is never TRUE → no rows. Use `NOT EXISTS` (NULL-safe).
```sql
DROP TABLE IF EXISTS fine CASCADE;
DROP TABLE IF EXISTS student CASCADE;
CREATE TABLE student (id INT, name VARCHAR(10));
CREATE TABLE fine (student_id INT, amount INT);
INSERT INTO student VALUES (1,'Asha'), (2,'Ravi'), (3,'Neha');
INSERT INTO fine VALUES (1, 50), (NULL, 20);

SELECT COUNT(*) AS not_in_rows FROM student
WHERE id NOT IN (SELECT student_id FROM fine);
-- result: not_in_rows = 0     <- the trap

SELECT name FROM student s
WHERE NOT EXISTS (SELECT 1 FROM fine f WHERE f.student_id = s.id)
ORDER BY name;
-- result:
--  name
--  Neha
--  Ravi
```
</details>

**Q27.** Find customers who have **never** placed an order, using a join.
<details><summary>Answer</summary>

LEFT JOIN keeps every customer; customers with no match get NULLs on the order side. Keep only those (an **anti-join**).
```sql
DROP TABLE IF EXISTS orders CASCADE;
DROP TABLE IF EXISTS customers CASCADE;
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(10));
CREATE TABLE orders (order_id INT, customer_id INT REFERENCES customers(id));
INSERT INTO customers VALUES (1,'Asha'), (2,'Ravi'), (3,'Neha'), (4,'Karan');
INSERT INTO orders VALUES (101,1), (102,1), (103,3);

SELECT c.name
FROM customers c LEFT JOIN orders o ON o.customer_id = c.id
WHERE o.order_id IS NULL
ORDER BY c.name;
-- result:
--  name
--  Karan
--  Ravi
```
</details>

**Q28.** List employees who earn **more than the average of their own department** (correlated subquery).
<details><summary>Answer</summary>

The inner query runs once per outer row and uses the outer row's dept.
```sql
DROP TABLE IF EXISTS worker CASCADE;
CREATE TABLE worker (name VARCHAR(10), dept VARCHAR(5), salary INT);
INSERT INTO worker VALUES
  ('Asha','CSE',80000), ('Ravi','CSE',60000), ('Neha','ECE',55000),
  ('Karan','ECE',45000), ('Meera','ECE',50000);

SELECT w.name, w.dept, w.salary
FROM worker w
WHERE w.salary > (SELECT AVG(salary) FROM worker x WHERE x.dept = w.dept)
ORDER BY w.name;
-- result:
--  name | dept | salary
--  Asha | CSE  | 80000      (CSE avg 70000)
--  Neha | ECE  | 55000      (ECE avg 50000)
```
</details>

**Q29.** Find email addresses used by **more than one** account (ignoring upper/lower case).
<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS accounts CASCADE;
CREATE TABLE accounts (id INT, email VARCHAR(40));
INSERT INTO accounts VALUES
  (1,'asha@mail.com'), (2,'Asha@Mail.com'), (3,'ravi@mail.com'),
  (4,'neha@mail.com'), (5,'neha@mail.com'), (6,'neha@mail.com');

SELECT LOWER(email) AS email, COUNT(*) AS accounts
FROM accounts
GROUP BY LOWER(email)
HAVING COUNT(*) > 1
ORDER BY email;
-- result:
--  email         | accounts
--  asha@mail.com | 2
--  neha@mail.com | 3
```
</details>

---
← [Relational Algebra](05-relational-algebra.md) | [Section overview](README.md) · [Quick view](notes.md) | [Transactions and Concurrency](07-transactions-and-concurrency.md) →

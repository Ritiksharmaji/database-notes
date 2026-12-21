# SQL Aliases
> Part of **SQL Clauses** (GeeksforGeeks SQL tutorial, section 6). Notes are in my own words.

An **alias** is a **temporary name** for a column or a table. It exists only while the query runs. Aliases make long names short and output headings readable.

## Column aliases
A column alias renames a column **in the output only**; the real table does not change. Good for aggregate results, calculated columns and nicer headings. The word `AS` is **optional**.
```sql
-- no-run
SELECT column_name AS alias_name FROM table_name;
SELECT column_name alias_name FROM table_name;     -- AS left out
```
```sql
DROP TABLE IF EXISTS customers CASCADE;
CREATE TABLE customers (id int PRIMARY KEY, name text, age int, city text);
INSERT INTO customers VALUES
 (1,'Asha',24,'Pune'),(2,'Ravi',29,'Delhi'),(3,'Neha',24,'Pune'),
 (4,'Karan',22,'Mumbai'),(5,'Meera',29,'Delhi'),(6,'Arjun',21,'Pune');

SELECT id AS customer_no, name FROM customers ORDER BY id LIMIT 2;
--  customer_no | name
--            1 | Asha
--            2 | Ravi

-- alias on a calculation, AS left out, and an alias with a space (double quotes) (my addition)
SELECT COUNT(*) total, ROUND(AVG(age), 1) AS "Average Age" FROM customers;
--  total | Average Age
--      6 |        24.8
```

## Table aliases
A table alias gives a table a **short name** for one query. It is needed when the **same table appears twice** (a **self join**).

Example: find customers who have the **same age and city** as another customer (different id).
```sql
DROP TABLE IF EXISTS customers CASCADE;
CREATE TABLE customers (id int PRIMARY KEY, name text, age int, city text);
INSERT INTO customers VALUES
 (1,'Asha',24,'Pune'),(2,'Ravi',29,'Delhi'),(3,'Neha',24,'Pune'),
 (4,'Karan',22,'Mumbai'),(5,'Meera',29,'Delhi'),(6,'Arjun',21,'Pune');

SELECT DISTINCT c1.name, c1.age, c1.city
FROM customers AS c1
JOIN customers AS c2
  ON c1.age = c2.age AND c1.city = c2.city AND c1.id <> c2.id
ORDER BY c1.name;
--  Asha  | 24 | Pune
--  Meera | 29 | Delhi
--  Neha  | 24 | Pune
--  Ravi  | 29 | Delhi
```
`c1` and `c2` are two "copies" of the same table. `c1.id <> c2.id` stops a row from matching itself.

## Column and table aliases together
```sql
DROP TABLE IF EXISTS customers CASCADE;
CREATE TABLE customers (id int PRIMARY KEY, name text, age int, city text);
INSERT INTO customers VALUES
 (1,'Asha',24,'Pune'),(2,'Ravi',29,'Delhi'),(3,'Neha',24,'Pune'),
 (4,'Karan',22,'Mumbai'),(5,'Meera',29,'Delhi'),(6,'Arjun',21,'Pune');

SELECT c.name AS customer, c.city AS location
FROM customers AS c
WHERE c.age >= 24
ORDER BY c.id;
--  customer | location
--  Asha     | Pune
--  Ravi     | Delhi
--  Neha     | Pune
--  Meera    | Delhi
```

Remember (my addition): a column alias **cannot** be used in `WHERE` (and in PostgreSQL not in `HAVING` either), but it **can** be used in `ORDER BY` (see the execution order at the top). PostgreSQL also accepts an output alias in `GROUP BY`; that is a convenience, not standard SQL.

**In short:** aliases are nicknames that live only inside one query.

---
← [TOP, LIMIT and FETCH FIRST](09-top-limit-and-fetch-first.md) | [Section overview](README.md) · [Quick view](notes.md) | [Mini project: Social Media Data Analysis](11-mini-project-social-media-data-analysis.md) →

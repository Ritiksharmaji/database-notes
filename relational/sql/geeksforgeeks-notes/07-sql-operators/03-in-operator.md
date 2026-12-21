# IN Operator
> Part of **SQL Operators** (GeeksforGeeks SQL tutorial, section 7). Notes are in my own words.

**IN** keeps rows whose value matches **any item in a list** (or in the result of a subquery). It is a short way to write many `OR` conditions:
`city IN ('Pune', 'Delhi')` = `city = 'Pune' OR city = 'Delhi'`.

## Syntax
```sql
-- no-run
SELECT column_name FROM table_name
WHERE column_name IN (value1, value2, ..., valueN);
```

## Examples
```sql
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (id int PRIMARY KEY, first_name text, last_name text, city text);
INSERT INTO staff VALUES
 (1,'Asha','Rao','Pune'),(2,'Ravi','Shah','Delhi'),(3,'Neha','Iyer','Chennai'),
 (4,'Karan','Mehta','Pune'),(5,'Meera','Das','Kolkata');

-- 1) IN: city is Pune or Delhi
SELECT first_name, last_name FROM staff WHERE city IN ('Pune', 'Delhi') ORDER BY id;
--  Asha  | Rao
--  Ravi  | Shah
--  Karan | Mehta

-- 2) NOT IN: city is neither Pune nor Delhi
SELECT first_name, last_name FROM staff WHERE city NOT IN ('Pune', 'Delhi') ORDER BY id;
--  Neha  | Iyer
--  Meera | Das

-- IN with a subquery: staff who work in a city that has an office
DROP TABLE IF EXISTS offices CASCADE;
CREATE TABLE offices (city text);
INSERT INTO offices VALUES ('Pune'), ('Chennai');
SELECT first_name FROM staff WHERE city IN (SELECT city FROM offices) ORDER BY id;
--  Asha
--  Neha
--  Karan
```
Note: `IN` returns TRUE if the value matches **any** item of the list or subquery. Careful with `NOT IN` and NULLs — see the NULL traps section below.

**In short:** `IN (...)` = a neat list of `OR`s.

---
← [LIKE Operator](02-like-operator.md) | [Section overview](README.md) · [Quick view](notes.md) | [NOT Operator](04-not-operator.md) →

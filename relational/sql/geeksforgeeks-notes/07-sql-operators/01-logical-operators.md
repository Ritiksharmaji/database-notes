# Logical Operators
> Part of **SQL Operators** (GeeksforGeeks SQL tutorial, section 7). Notes are in my own words.

A **logical operator** checks a condition and gives **TRUE**, **FALSE** or **UNKNOWN** (UNKNOWN appears when a `NULL` is involved). They let you **combine**, **negate** and **compare** conditions, so you can write detailed filters.

Sample table used in this topic:
```
employee
+--------+-------+------------+-----------+
| emp_id | name  | city       | country   |
+--------+-------+------------+-----------+
|    101 | Asha  | Pune       | India     |
|    102 | Ravi  | London     | UK        |
|    103 | Neha  | Mumbai     | India     |
|    104 | Karan | London     | UK        |
|    105 | Meera | Rome       | Italy     |
|    106 | Arjun | Sydney     | Australia |
|    107 | Zoya  | Manchester | UK        |
+--------+-------+------------+-----------+
```

| Operator | TRUE when ... |
|---|---|
| `AND` | **all** conditions are true |
| `OR` | **at least one** condition is true |
| `NOT` | the condition is false (it flips the result) |
| `IN` | the value equals **any value in a list** (short form of many `OR`s) |
| `LIKE` | the text matches a pattern (`%` = any characters, `_` = one character) |
| `BETWEEN` | the value is inside a range, **both ends included** |
| `ALL` | the comparison is true for **every** value from a subquery |
| `ANY` / `SOME` | the comparison is true for **at least one** value from a subquery |
| `EXISTS` | the subquery returns **at least one row** |

```sql
DROP TABLE IF EXISTS employee CASCADE;
CREATE TABLE employee (emp_id int PRIMARY KEY, name text, city text, country text);
INSERT INTO employee VALUES
 (101,'Asha','Pune','India'),(102,'Ravi','London','UK'),(103,'Neha','Mumbai','India'),
 (104,'Karan','London','UK'),(105,'Meera','Rome','Italy'),(106,'Arjun','Sydney','Australia'),
 (107,'Zoya','Manchester','UK');

-- AND: both must be true
SELECT name FROM employee WHERE city = 'London' AND country = 'UK' ORDER BY emp_id;
--  Ravi
--  Karan

-- IN: city is one of the list
SELECT name FROM employee WHERE city IN ('London', 'Rome') ORDER BY emp_id;
--  Ravi
--  Karan
--  Meera

-- NOT: city does NOT start with S
SELECT name FROM employee WHERE city NOT LIKE 'S%' ORDER BY emp_id;
--  Asha, Ravi, Neha, Karan, Meera, Zoya   (6 rows, Arjun/Sydney removed)

-- OR: at least one is true
SELECT name FROM employee WHERE country = 'UK' OR country = 'Italy' ORDER BY emp_id;
--  Ravi
--  Karan
--  Meera
--  Zoya

-- LIKE: city starts with M
SELECT name, city FROM employee WHERE city LIKE 'M%' ORDER BY emp_id;
--  Neha | Mumbai
--  Zoya | Manchester

-- BETWEEN: inclusive range
SELECT emp_id, name FROM employee WHERE emp_id BETWEEN 102 AND 105 ORDER BY emp_id;
--  102 | Ravi
--  103 | Neha
--  104 | Karan
--  105 | Meera
```

## ALL, ANY, SOME, EXISTS (operators with a subquery)
```sql
DROP TABLE IF EXISTS employee CASCADE;
CREATE TABLE employee (emp_id int PRIMARY KEY, name text, city text, country text);
INSERT INTO employee VALUES
 (101,'Asha','Pune','India'),(102,'Ravi','London','UK'),(103,'Neha','Mumbai','India'),
 (104,'Karan','London','UK'),(105,'Meera','Rome','Italy'),(106,'Arjun','Sydney','Australia'),
 (107,'Zoya','Manchester','UK');

-- ALL with "=": the id must equal 102 AND 104 at the same time -> impossible
SELECT name FROM employee
WHERE emp_id = ALL (SELECT emp_id FROM employee WHERE city = 'London');
-- (0 rows)

-- ALL with ">=": id must be >= every London id (102, 104), so >= 104
SELECT emp_id, name FROM employee
WHERE emp_id >= ALL (SELECT emp_id FROM employee WHERE city = 'London')
ORDER BY emp_id;
--  104 | Karan
--  105 | Meera
--  106 | Arjun
--  107 | Zoya

-- ANY: id equals at least one Rome id
SELECT name FROM employee
WHERE emp_id = ANY (SELECT emp_id FROM employee WHERE city = 'Rome');
--  Meera

-- SOME (same as ANY): id smaller than at least one London id (so < 104)
SELECT emp_id, name FROM employee
WHERE emp_id < SOME (SELECT emp_id FROM employee WHERE city = 'London')
ORDER BY emp_id;
--  101 | Asha
--  102 | Ravi
--  103 | Neha

-- EXISTS (not linked to the outer row): if ANY London employee exists,
-- the condition is TRUE for every row, so all 7 names come back
SELECT COUNT(*) FROM employee
WHERE EXISTS (SELECT 1 FROM employee WHERE city = 'London');
--  7
```

**In short:** `AND` = all, `OR` = any, `NOT` = flip; the others are shortcuts for common filters.

---
[Section overview](README.md) · [Quick view](notes.md) | [LIKE Operator](02-like-operator.md) →

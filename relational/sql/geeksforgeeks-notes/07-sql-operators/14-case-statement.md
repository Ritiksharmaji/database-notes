# CASE Statement
> Part of **SQL Operators** (GeeksforGeeks SQL tutorial, section 7). Notes are in my own words.

**CASE** adds **if-then-else logic** inside a query. It checks conditions **in order** and returns the result of the **first** one that is true. Use it to **label** data, **transform** values, or build custom sort orders. It works in `SELECT`, `WHERE`, `ORDER BY`, `UPDATE` and more.

## Two forms
```sql
-- no-run
-- Simple CASE: compare ONE expression with fixed values
CASE expression
    WHEN value1 THEN result1
    WHEN value2 THEN result2
    ELSE default_result
END

-- Searched CASE: each WHEN has its own condition
CASE
    WHEN condition1 THEN result1
    WHEN condition2 THEN result2
    ELSE default_result
END
```
- The **first** matching `WHEN` wins; later ones are not checked.
- `ELSE` is optional. If nothing matches and there is no `ELSE`, the result is **NULL**.

## Examples
```sql
DROP TABLE IF EXISTS customers CASCADE;
CREATE TABLE customers (id int PRIMARY KEY, name text, age int, country text);
INSERT INTO customers VALUES
 (1,'Asha',22,'India'),(2,'Ravi',35,'Japan'),(3,'Neha',22,'Nepal'),
 (4,'Karan',60,'India'),(5,'Meera',45,'Kenya');

-- intro: simple CASE on exact ages
SELECT name, age,
       CASE age
           WHEN 22 THEN 'Young Adult'
           WHEN 35 THEN 'Adult'
           WHEN 60 THEN 'Senior Adult'
           ELSE 'Other'
       END AS age_group
FROM customers ORDER BY id;
--  Asha  | 22 | Young Adult
--  Ravi  | 35 | Adult
--  Neha  | 22 | Young Adult
--  Karan | 60 | Senior Adult
--  Meera | 45 | Other

-- 1) country -> nationality
SELECT name,
       CASE
           WHEN country = 'India' THEN 'Indian'
           WHEN country = 'Japan' THEN 'Japanese'
           WHEN country = 'Nepal' THEN 'Nepali'
           ELSE 'Other'
       END AS nationality
FROM customers ORDER BY id;
--  Asha  | Indian
--  Ravi  | Japanese
--  Neha  | Nepali
--  Karan | Indian
--  Meera | Other

-- 2) several conditions: order matters, first TRUE wins
SELECT name, age,
       CASE
           WHEN age = 22 THEN 'Exactly 22'
           WHEN age > 40 THEN 'Above 40'
           ELSE 'Between'
       END AS description
FROM customers ORDER BY id;
--  Asha  | 22 | Exactly 22
--  Ravi  | 35 | Between
--  Neha  | 22 | Exactly 22
--  Karan | 60 | Above 40
--  Meera | 45 | Above 40

-- 3) CASE in ORDER BY: India first, then the rest, each part sorted by country
SELECT name, country FROM customers
ORDER BY CASE WHEN country = 'India' THEN 0 ELSE 1 END, country, name;
--  Asha  | India
--  Karan | India
--  Ravi  | Japan
--  Meera | Kenya
--  Neha  | Nepal

-- no ELSE and no match -> NULL
SELECT CASE WHEN 1 = 2 THEN 'yes' END IS NULL AS gives_null;
--  t

-- CASE in UPDATE (my addition): give a discount band
ALTER TABLE customers ADD COLUMN discount int;
UPDATE customers SET discount = CASE WHEN age >= 60 THEN 20 WHEN age < 25 THEN 10 ELSE 0 END;
SELECT name, discount FROM customers ORDER BY id;
--  Asha  | 10
--  Ravi  |  0
--  Neha  | 10
--  Karan | 20
--  Meera |  0
```

**In short:** `CASE` = if/else inside SQL; first true `WHEN` wins, no match and no `ELSE` gives NULL.

---
← [EXISTS Operator](13-exists-operator.md) | [Section overview](README.md) · [Quick view](notes.md) | [NULL traps (my addition)](15-null-traps.md) →

# SQL Wildcard Characters
> Part of **SQL Basics** (GeeksforGeeks SQL tutorial, section 1). Notes are in my own words.

A **wildcard** is a special symbol that stands for **unknown characters** in text. You use wildcards with **`LIKE`** and **`NOT LIKE`** to search by **pattern** instead of an exact value.

General shape:
```sql
-- no-run
SELECT column_1, column_2
FROM table_name
WHERE column LIKE 'pattern';
```

## Types of wildcard characters
| Wildcard | Matches | Works in |
|---|---|---|
| `%` | **zero or more** characters | every database |
| `_` | **exactly one** character | every database |
| `[ ]` | **one** character from a set/range, e.g. `[A-C]` | SQL Server (and MS Access) only |
| `[^ ]` | **one** character **not** in the set/range | SQL Server only |

All examples use this table:
```
 client
 +----+-------------+---------+-----------+-------------+
 | id | client_name | country | last_name | phone       |
 +----+-------------+---------+-----------+-------------+
 | 1  | Asha        | India   | Bhat      | 8125550101  |
 | 2  | Ravikumar   | Ukraine | Iyer      | 9876543210  |
 | 3  | Neil        | Brazil  | Anand     | 8435551234  |
 | 4  | Daniel      | Austria | Cooper    | 8995557777  |
 | 5  | Danish      | Germany | Yadav     | 7005559999  |
 | 6  | Kamal       | France  | Zaveri    | 8205553333  |
 +----+-------------+---------+-----------+-------------+
```

## 1. The `%` wildcard
Flexible matching of a **part** of a string.
```sql
DROP TABLE IF EXISTS client CASCADE;
CREATE TABLE client (id INT, client_name TEXT, country TEXT, last_name TEXT, phone TEXT);
INSERT INTO client VALUES
 (1,'Asha','India','Bhat','8125550101'), (2,'Ravikumar','Ukraine','Iyer','9876543210'),
 (3,'Neil','Brazil','Anand','8435551234'), (4,'Daniel','Austria','Cooper','8995557777'),
 (5,'Danish','Germany','Yadav','7005559999'), (6,'Kamal','France','Zaveri','8205553333');

-- starts with 'A'
SELECT client_name FROM client WHERE client_name LIKE 'A%';
-- result: Asha

-- ends with 'l'
SELECT client_name FROM client WHERE client_name LIKE '%l' ORDER BY id;
-- result: Neil, Daniel, Kamal

-- contains 'a' anywhere (LIKE is case-sensitive in Postgres)
SELECT client_name FROM client WHERE client_name LIKE '%a%' ORDER BY id;
-- result: Asha, Ravikumar, Daniel, Danish, Kamal

-- my addition: ILIKE = case-insensitive LIKE (Postgres only)
SELECT client_name FROM client WHERE client_name ILIKE 'a%';
-- result: Asha

-- country contains 'ra', DISTINCT removes duplicate rows
SELECT DISTINCT country FROM client WHERE country LIKE '%ra%' ORDER BY country;
-- result: Brazil, France, Ukraine
```
Whether `'%A%'` also matches lowercase `a` depends on the database **collation**. MySQL is usually case-insensitive; Postgres `LIKE` is case-sensitive.

## 2. The `_` wildcard
Stands for **exactly one** character. Good when you know the length or part of the text.
```sql
DROP TABLE IF EXISTS client CASCADE;
CREATE TABLE client (id INT, client_name TEXT, country TEXT, last_name TEXT, phone TEXT);
INSERT INTO client VALUES
 (1,'Asha','India','Bhat','8125550101'), (2,'Ravikumar','Ukraine','Iyer','9876543210'),
 (3,'Neil','Brazil','Anand','8435551234'), (4,'Daniel','Austria','Cooper','8995557777'),
 (5,'Danish','Germany','Yadav','7005559999'), (6,'Kamal','France','Zaveri','8205553333');

-- 'Dan' followed by exactly 3 more characters
SELECT client_name FROM client WHERE client_name LIKE 'Dan___' ORDER BY id;
-- result: Daniel, Danish

-- country name exactly 7 characters long (7 underscores)
SELECT country FROM client WHERE country LIKE '_______' ORDER BY id;
-- result: Ukraine, Austria, Germany
```

## 3. The `[ ]` wildcard (set / range)
Matches **one** character from a set or range. This is **not** standard `LIKE`:

```sql
-- no-run
-- SQL Server: last name starts with A, B or C
SELECT * FROM client WHERE last_name LIKE '[A-C]%';
-- SQL Server: last name has no 'y' or 'z' anywhere
SELECT * FROM client WHERE last_name NOT LIKE '%[y-z]%';
-- MySQL: no [ ] in LIKE, use a regular expression
SELECT * FROM client WHERE last_name REGEXP '^[A-C]';
```

Postgres has two ways: **`SIMILAR TO`** (SQL-standard, understands `[ ]`) and the regex operator **`~`** (`~*` = case-insensitive).
```sql
DROP TABLE IF EXISTS client CASCADE;
CREATE TABLE client (id INT, client_name TEXT, country TEXT, last_name TEXT, phone TEXT);
INSERT INTO client VALUES
 (1,'Asha','India','Bhat','8125550101'), (2,'Ravikumar','Ukraine','Iyer','9876543210'),
 (3,'Neil','Brazil','Anand','8435551234'), (4,'Daniel','Austria','Cooper','8995557777'),
 (5,'Danish','Germany','Yadav','7005559999'), (6,'Kamal','France','Zaveri','8205553333');

-- last name starts with A, B or C
SELECT last_name FROM client WHERE last_name SIMILAR TO '[A-C]%' ORDER BY id;
-- result: Bhat, Anand, Cooper

SELECT last_name FROM client WHERE last_name ~ '^[A-C]' ORDER BY id;   -- same, using regex
-- result: Bhat, Anand, Cooper

-- last name does NOT contain y or z (case-insensitive, so Zaveri is out too)
SELECT last_name FROM client WHERE last_name !~* '[y-z]' ORDER BY id;
-- result: Bhat, Anand, Cooper
```

## 4. Combining `%` and `_`
Phone starts with `8`, then any two characters, then `5` in the 4th place, then anything:
```sql
DROP TABLE IF EXISTS client CASCADE;
CREATE TABLE client (id INT, client_name TEXT, country TEXT, last_name TEXT, phone TEXT);
INSERT INTO client VALUES
 (1,'Asha','India','Bhat','8125550101'), (2,'Ravikumar','Ukraine','Iyer','9876543210'),
 (3,'Neil','Brazil','Anand','8435551234'), (4,'Daniel','Austria','Cooper','8995557777'),
 (5,'Danish','Germany','Yadav','7005559999'), (6,'Kamal','France','Zaveri','8205553333');

SELECT client_name, phone FROM client WHERE phone LIKE '8__5%' ORDER BY id;
-- result:
--  client_name |   phone
-- -------------+------------
--  Asha        | 8125550101
--  Neil        | 8435551234
--  Daniel      | 8995557777
--  Kamal       | 8205553333
```

Searching for a real `%` or `_` (my addition): escape it with a backslash.
```sql
SELECT '50% off' LIKE '%\%%' AS has_percent, 'ab' LIKE 'a\_' AS literal_underscore;
-- result:
--  has_percent | literal_underscore
-- -------------+--------------------
--  t           | f
```

**In short:** only `%` and `_` are portable; `[ ]` is SQL Server – in Postgres use `SIMILAR TO` or `~`.

---
← [SQL Comments](05-sql-comments.md) | [Section overview](README.md) · [Quick view](notes.md) | [Applications of SQL](07-applications-of-sql.md) →

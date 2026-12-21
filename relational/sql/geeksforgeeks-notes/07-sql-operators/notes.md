# SQL Operators
> Source topics: GeeksforGeeks SQL tutorial, section 7. Notes are in my own words.

An **operator** is a keyword or symbol that compares or combines values: `AND`, `LIKE`, `IN`, `BETWEEN`, `UNION`, `EXISTS`, `CASE` and so on. Most of them live inside a `WHERE` clause. The **set operators** (`UNION`, `INTERSECT`, `EXCEPT`) join whole query results.

All runnable examples are written for **PostgreSQL 17** and create their own tables.

## ===== Logical Operators =====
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

### ALL, ANY, SOME, EXISTS (operators with a subquery)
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

## ===== LIKE Operator =====
**LIKE** checks if text **matches a pattern**. Use it for partial text search ("starts with", "contains", "ends with").

### Syntax
```sql
-- no-run
SELECT column1, column2
FROM table_name
WHERE column_name LIKE pattern;
```
- **column_name** – the text column to search.
- **pattern** – the text to match; it can contain wildcards.

### Wildcards
| Wildcard | Meaning | Works in |
|---|---|---|
| `%` | zero or more characters | all databases |
| `_` | exactly one character | all databases |
| `[abc]` | any one character inside the brackets | SQL Server / MS Access only |
| `[a-f]` | `-` inside brackets = a range of characters | SQL Server / MS Access only |

### Pattern table
| Pattern | Matches values that ... |
|---|---|
| `'a%'` | start with **a** |
| `'%a'` | end with **a** |
| `'a%t'` | start with **a** and end with **t** |
| `'%wow%'` | contain **wow** anywhere |
| `'_wow%'` | have **wow** starting at position 2 |
| `'_a%'` | have **a** at position 2 |
| `'a__%'` | start with **a** and are at least 3 characters long |

Testing each pattern directly (each line returns `t` = true or `f` = false):
```sql
SELECT 'asha'   LIKE 'a%'     AS starts_a,     -- t
       'meera'  LIKE '%a'     AS ends_a,       -- t
       'artist' LIKE 'a%t'    AS a_to_t,       -- t
       'say wow now' LIKE '%wow%' AS has_wow,  -- t
       'xwow!'  LIKE '_wow%'  AS wow_at_2,     -- t
       'karan'  LIKE '_a%'    AS a_at_2,       -- t
       'ab'     LIKE 'a__%'   AS a_3plus;      -- f  (only 2 characters)
--  starts_a | ends_a | a_to_t | has_wow | wow_at_2 | a_at_2 | a_3plus
--  t        | t      | t      | t       | t        | t      | f
```

### Examples
```sql
DROP TABLE IF EXISTS supplier CASCADE;
CREATE TABLE supplier (supplier_id int PRIMARY KEY, name text, city text, address text);
INSERT INTO supplier VALUES
 (1,'Café Aroma','Pune','FC Road 12'),
 (2,'Cotton King','Mumbai','Linking Road 5'),
 (3,'Spice Hub','Delhi','Chandni Chowk 9'),
 (4,'Candle Co','Pune','MG Road 44'),
 (5,'Book Nook','Mumbai','MG Road 7'),
 (6,'Craft Corner','Delhi','Hauz Khas 3');

-- basic: names starting with C
SELECT name FROM supplier WHERE name LIKE 'C%' ORDER BY supplier_id;
--  Café Aroma
--  Cotton King
--  Candle Co
--  Craft Corner

-- 1) prefix with two letters, selected columns only
SELECT supplier_id, name FROM supplier WHERE name LIKE 'Co%';
--  2 | Cotton King

-- 2) text anywhere inside
SELECT name, address FROM supplier WHERE address LIKE '%MG Road%' ORDER BY supplier_id;
--  Candle Co | MG Road 44
--  Book Nook | MG Road 7

-- 3) one unknown first letter, then "afé" (non-English letters work too)
SELECT name FROM supplier WHERE name LIKE '_afé%';
--  Café Aroma

-- 4) two LIKE conditions with AND
SELECT name FROM supplier WHERE address LIKE '%Road%' AND name LIKE 'C%' ORDER BY supplier_id;
--  Café Aroma
--  Cotton King
--  Candle Co

-- 5) NOT LIKE: names that do not contain "Co"
SELECT name FROM supplier WHERE name NOT LIKE '%Co%' ORDER BY supplier_id;
--  Café Aroma
--  Spice Hub
--  Book Nook
```

### Case sensitivity
Whether `LIKE` cares about upper/lower case **depends on the database**:
- **MySQL**: usually case-insensitive (depends on the collation); use `BINARY` or a case-sensitive `COLLATE` to force exact case.
- **SQL Server**: depends on the column's `COLLATE` setting.
- **PostgreSQL**: `LIKE` **is case-sensitive**. Use **`ILIKE`** for case-insensitive matching.

```sql
DROP TABLE IF EXISTS supplier CASCADE;
CREATE TABLE supplier (supplier_id int PRIMARY KEY, name text);
INSERT INTO supplier VALUES (1,'Café Aroma'),(2,'cotton king'),(3,'Spice Hub');

SELECT name FROM supplier WHERE name LIKE 'c%';    -- case-sensitive
--  cotton king

SELECT name FROM supplier WHERE name ILIKE 'c%' ORDER BY supplier_id;   -- ignores case
--  Café Aroma
--  cotton king
```

### Bracket wildcards: SQL Server vs PostgreSQL
```sql
-- no-run
-- SQL Server only: names starting with B or S / with a letter from A to C
SELECT name FROM supplier WHERE name LIKE '[BS]%';
SELECT name FROM supplier WHERE name LIKE '[A-C]%';
```
```sql
DROP TABLE IF EXISTS supplier CASCADE;
CREATE TABLE supplier (supplier_id int PRIMARY KEY, name text);
INSERT INTO supplier VALUES (1,'Café Aroma'),(2,'Book Nook'),(3,'Spice Hub'),(4,'Dosa Den');

-- PostgreSQL: use SIMILAR TO or a regular expression (~)
SELECT name FROM supplier WHERE name SIMILAR TO '[BS]%' ORDER BY supplier_id;
--  Book Nook
--  Spice Hub
SELECT name FROM supplier WHERE name ~ '^[A-C]' ORDER BY supplier_id;
--  Café Aroma
--  Book Nook
```

**In short:** `%` = many characters, `_` = one character; in PostgreSQL use `ILIKE` to ignore case.

## ===== IN Operator =====
**IN** keeps rows whose value matches **any item in a list** (or in the result of a subquery). It is a short way to write many `OR` conditions:
`city IN ('Pune', 'Delhi')` = `city = 'Pune' OR city = 'Delhi'`.

### Syntax
```sql
-- no-run
SELECT column_name FROM table_name
WHERE column_name IN (value1, value2, ..., valueN);
```

### Examples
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

## ===== NOT Operator =====
**NOT** flips a condition: TRUE becomes FALSE and FALSE becomes TRUE. Use it to **exclude** rows.

### Syntax
```sql
-- no-run
SELECT column1, column2 FROM table_name WHERE NOT condition;
```

### Examples
```sql
DROP TABLE IF EXISTS students CASCADE;
CREATE TABLE students (id int PRIMARY KEY, name text, country text, email text);
INSERT INTO students VALUES
 (1,'Asha','India','asha@mail.com'),(2,'Ravi','UK',NULL),(3,'Neha','USA','neha@mail.com'),
 (4,'Karan','India',NULL),(5,'Meera','Canada','meera@mail.com');

-- intro / 1) NOT with "=": everyone not from India
SELECT name, country FROM students WHERE NOT country = 'India' ORDER BY id;
--  Ravi  | UK
--  Neha  | USA
--  Meera | Canada

-- 2) NOT with IN: not from USA and not from UK
SELECT name FROM students WHERE country NOT IN ('USA', 'UK') ORDER BY id;
--  Asha
--  Karan
--  Meera

-- 3) NOT with LIKE: names not starting with K
SELECT name FROM students WHERE name NOT LIKE 'K%' ORDER BY id;
--  Asha
--  Ravi
--  Neha
--  Meera

-- 4) NOT with IS NULL: only students who have an email
SELECT name FROM students WHERE NOT email IS NULL ORDER BY id;   -- same as email IS NOT NULL
--  Asha
--  Neha
--  Meera

-- 5) several NOTs with AND (same meaning as example 2)
SELECT name FROM students WHERE NOT country = 'USA' AND NOT country = 'UK' ORDER BY id;
--  Asha
--  Karan
--  Meera
```

Key notes:
- `NOT` reverses a boolean condition inside `WHERE`.
- It is used to **exclude** data.
- It combines with `LIKE`, `BETWEEN`, `IN` (and `EXISTS`, `IS NULL`).
- (my addition) `NOT` of UNKNOWN is still UNKNOWN, so `NOT` does not bring back rows whose column is NULL.

## ===== NOT EQUAL Operator (<> and !=) =====
`<>` checks that two values are **different**:
- different values → **TRUE**
- equal values → **FALSE**
- either side is NULL → **NULL** (unknown), so the row is **not** returned

`!=` means the same thing. `<>` is the **ISO SQL standard** spelling, so it is the safer choice; `!=` is supported by most databases, including PostgreSQL.

### Syntax
```sql
-- no-run
SELECT * FROM table_name WHERE column_name <> value;
```

### Examples
```sql
DROP TABLE IF EXISTS coders CASCADE;
CREATE TABLE coders (name text, country text, contest_score int, rank_no int, coding_streak int);
INSERT INTO coders VALUES
 ('Asha','India',100,1,30),('Ravi','Japan',85,2,12),('Neha','India',100,1,45),
 ('Karan','Japan',70,3,5),('Meera','Nepal',85,2,20);

-- intro: everyone not from Japan
SELECT name FROM coders WHERE country <> 'Japan' ORDER BY name;
--  Asha
--  Meera
--  Neha

-- 1) != on text
SELECT name FROM coders WHERE name != 'Neha' ORDER BY name;
--  Asha, Karan, Meera, Ravi   (4 rows)

-- 2) several conditions: score not 100, rank not 3, streak at least 10
SELECT name, contest_score, rank_no, coding_streak
FROM coders
WHERE contest_score != 100 AND rank_no != 3 AND coding_streak >= 10
ORDER BY name;
--  Meera | 85 | 2 | 20
--  Ravi  | 85 | 2 | 12

-- 3) filter first, then group and count
SELECT rank_no, COUNT(*) AS coders
FROM coders
WHERE contest_score != 100
GROUP BY rank_no
ORDER BY rank_no;
--  2 | 2
--  3 | 1

-- comparing with NULL gives NULL, not TRUE
SELECT (5 <> NULL) IS NULL AS is_unknown;
--  t
```

**In short:** use `<>`; remember that `<>` never matches NULL.

## ===== IS NULL Operator =====
**IS NULL** checks whether a column has **no value** (missing / unknown). **NULL is not 0 and not an empty string `''`** — it means "nothing was stored".

Common uses:
- check several columns at once with `OR`;
- find rows to fix or remove before an `UPDATE` or `DELETE`.

### Syntax
```sql
-- no-run
SELECT column_name FROM table_name WHERE column_name IS NULL;
```

### Note on COUNT
`COUNT(column)` **skips** NULLs. `COUNT(*)` counts **all rows**, including the ones where the column is NULL.

### Examples
```sql
DROP TABLE IF EXISTS learners CASCADE;
CREATE TABLE learners (id int PRIMARY KEY, name text, email text, coding_score int);
INSERT INTO learners VALUES
 (1,'Asha','asha@mail.com',80),(2,'Ravi',NULL,65),(3,'Neha','neha@mail.com',NULL),
 (4,'Karan',NULL,NULL),(5,'Meera','meera@mail.com',90);

-- basic: no email
SELECT * FROM learners WHERE email IS NULL ORDER BY id;
--  2 | Ravi  |  | 65
--  4 | Karan |  |

-- 1) several columns with OR
SELECT name FROM learners WHERE email IS NULL OR coding_score IS NULL ORDER BY id;
--  Ravi
--  Neha
--  Karan

-- 2) count rows with a missing score, and compare COUNT(*) with COUNT(col)
SELECT COUNT(*) AS missing_score FROM learners WHERE coding_score IS NULL;
--  2
SELECT COUNT(*) AS all_rows, COUNT(coding_score) AS with_score FROM learners;
--  5 | 3

-- 3) UPDATE: give a default email where it is missing
UPDATE learners SET email = 'unknown@mail.com' WHERE email IS NULL;
SELECT name, email FROM learners WHERE id IN (2, 4) ORDER BY id;
--  Ravi  | unknown@mail.com
--  Karan | unknown@mail.com

-- 4) DELETE: remove rows without a score
DELETE FROM learners WHERE coding_score IS NULL;
SELECT name FROM learners ORDER BY id;
--  Asha
--  Ravi
--  Meera
```

NULL vs 0 vs empty string:
```sql
DROP TABLE IF EXISTS vals CASCADE;
CREATE TABLE vals (label text, v text);
INSERT INTO vals VALUES ('null', NULL), ('empty', ''), ('zero', '0');

SELECT label, v IS NULL AS is_null FROM vals;
--  null  | t
--  empty | f
--  zero  | f
```

**In short:** test for missing values with `IS NULL` / `IS NOT NULL`, never with `= NULL`.

## ===== UNION Operator =====
**UNION** puts the results of two (or more) `SELECT`s **one under the other** and **removes duplicate rows**.

Rules:
- Every `SELECT` must return the **same number of columns**.
- Matching columns must have **compatible data types**.
- The column names of the result come from the **first** `SELECT`.
- One `ORDER BY` at the very end sorts the **combined** result.

`UNION ALL` is the version that **keeps** duplicates (next topic).

### Syntax
```sql
-- no-run
SELECT column_list FROM table1
UNION
SELECT column_list FROM table2;
```

```
   table1.city      table2.city           UNION result
   Pune             Delhi                 Chennai
   Delhi            Chennai     ---->     Delhi      (Delhi only once)
   Mumbai                                 Mumbai
                                          Pune
```

### Examples
```sql
DROP TABLE IF EXISTS table1, table2 CASCADE;
CREATE TABLE table1 (city text);
CREATE TABLE table2 (city text);
INSERT INTO table1 VALUES ('Pune'), ('Delhi'), ('Mumbai');
INSERT INTO table2 VALUES ('Delhi'), ('Chennai');

-- 1) one column, duplicates removed
SELECT city FROM table1
UNION
SELECT city FROM table2
ORDER BY city;
--  Chennai
--  Delhi
--  Mumbai
--  Pune
```
```sql
DROP TABLE IF EXISTS emp1, emp2 CASCADE;
CREATE TABLE emp1 (name text, country text);
CREATE TABLE emp2 (name text, country text);
INSERT INTO emp1 VALUES ('Asha','India'),('Ravi','UK'),('Neha','India');
INSERT INTO emp2 VALUES ('Karan','USA'),('Meera','UK');

-- 2) unique countries from both tables, sorted
SELECT country FROM emp1
UNION
SELECT country FROM emp2
ORDER BY country;
--  India
--  UK
--  USA
```

**In short:** UNION = stack two results and remove duplicates.

## ===== UNION ALL =====
**UNION ALL** also stacks results, but it **keeps every row, duplicates included**.
- Same rules: same number of columns, compatible types.
- It is **faster** than `UNION` because it does not need to search for and remove duplicates.

### Syntax
```sql
-- no-run
SELECT columns FROM table1
UNION ALL
SELECT columns FROM table2;
```

### Examples
```sql
DROP TABLE IF EXISTS students, trip_details CASCADE;
CREATE TABLE students (roll_no int, name text, age int);
CREATE TABLE trip_details (roll_no int, name text, age int);
INSERT INTO students VALUES (1,'Asha',17),(2,'Ravi',16),(3,'Neha',18);
INSERT INTO trip_details VALUES (1,'Asha',17),(4,'Karan',19),(3,'Neha',18);

-- intro: two columns, no filter
SELECT roll_no, name FROM students
UNION ALL
SELECT roll_no, name FROM trip_details;
--  1 | Asha
--  2 | Ravi
--  3 | Neha
--  1 | Asha      <- duplicate kept
--  4 | Karan
--  3 | Neha      <- duplicate kept

-- 1) a single column with the same name in both tables
SELECT name FROM students UNION ALL SELECT name FROM trip_details;
--  Asha, Ravi, Neha, Asha, Karan, Neha   (6 rows)

-- 2) alias to give the output column one clear name
SELECT roll_no AS identifier FROM students
UNION ALL
SELECT roll_no FROM trip_details;
--  identifier: 1, 2, 3, 1, 4, 3

-- UNION ALL with WHERE: each SELECT has its own filter, applied before combining
SELECT name, age FROM students WHERE age > 16
UNION ALL
SELECT name, age FROM trip_details WHERE age >= 18;
--  Asha  | 17
--  Neha  | 18
--  Karan | 19
--  Neha  | 18
```

### UNION vs UNION ALL
| | UNION | UNION ALL |
|---|---|---|
| Duplicates | removed | kept |
| Speed | slower (extra sort/hash step) | faster |
| Use when | you need unique rows | you know there are no duplicates, or you want them |

**In short:** if duplicates do not matter, prefer `UNION ALL`.

## ===== EXCEPT Operator =====
**EXCEPT** returns rows from the **first** query that are **not** in the **second** query, like subtraction of sets (A − B).
- Only rows that belong to the first `SELECT` alone are returned.
- Duplicates are **removed** automatically.
- Good for finding **missing or unmatched** records and comparing two data sets.

```
     A (students)            B (teaching assistants)
   +--------------+         +-------------+
   | Asha  Ravi   |         |             |
   |   +---------------------------+      |
   |   | Neha  Karan |  (in both)  |      |
   |   +---------------------------+      |
   +--------------+         +-------------+
   A EXCEPT B = Asha, Ravi
```

### Syntax
```sql
-- no-run
SELECT column_list FROM table_1
EXCEPT
SELECT column_list FROM table_2;
```
Both `SELECT`s must return the **same number of columns** with **compatible types**.

### Examples
```sql
DROP TABLE IF EXISTS students, teaching_assistant CASCADE;
CREATE TABLE students (id int, name text, city text);
CREATE TABLE teaching_assistant (id int, name text);
INSERT INTO students VALUES
 (1,'Asha','Pune'),(2,'Ravi','Delhi'),(3,'Neha','Pune'),(4,'Karan','Mumbai'),(5,'Asha','Delhi');
INSERT INTO teaching_assistant VALUES (3,'Neha'),(4,'Karan');

-- basic, one table: all names except those from Pune
SELECT name FROM students
EXCEPT
SELECT name FROM students WHERE city = 'Pune'
ORDER BY name;
--  Karan
--  Ravi     (Asha is gone: one Asha lives in Pune, so the value 'Asha' is removed)

-- 1) students who are not teaching assistants (duplicates removed)
SELECT name FROM students
EXCEPT
SELECT name FROM teaching_assistant
ORDER BY name;
--  Asha     (only once, even though there are two Ashas)
--  Ravi

-- 2) EXCEPT ALL keeps duplicates
SELECT name FROM students
EXCEPT ALL
SELECT name FROM teaching_assistant
ORDER BY name;
--  Asha
--  Asha
--  Ravi
```
`EXCEPT ALL` works in PostgreSQL, Oracle (21c+) and MySQL 8.0.31+; SQLite does not support it. (Oracle traditionally uses the keyword `MINUS` for `EXCEPT` — my addition.)

### NULLs and blanks in EXCEPT
- For EXCEPT, two NULLs **are treated as the same**, so a NULL in both queries is removed.
- An empty string `''` is **not** NULL. If `''` is only in the first query, it stays in the result.
```sql
DROP TABLE IF EXISTS a_list, b_list CASCADE;
CREATE TABLE a_list (v text);
CREATE TABLE b_list (v text);
INSERT INTO a_list VALUES ('x'), (NULL), ('');
INSERT INTO b_list VALUES (NULL);

SELECT v, v IS NULL AS is_null FROM a_list
EXCEPT
SELECT v, v IS NULL FROM b_list
ORDER BY v;
--  v | is_null
--    | f         <- the empty string '' stays
--  x | f
-- the NULL row was removed because b_list also has NULL
```

### EXCEPT vs NOT IN
| | EXCEPT | NOT IN |
|---|---|---|
| Duplicates | removed | kept |
| Compares | whole rows (all selected columns) | one column against a list |
| Speed on big data | often better | can be slower, esp. with many conditions |
| NULL in the other side | handled (NULLs treated as equal) | **returns nothing** (see NULL traps) |
| Support | PostgreSQL, SQL Server, Oracle (`MINUS`), MySQL 8.0.31+ | almost every database |

**In short:** `A EXCEPT B` = rows of A that B does not have.

## ===== BETWEEN Operator =====
**BETWEEN** keeps rows where a value lies **inside a range**. **Both ends are included**: `x BETWEEN 10 AND 20` = `x >= 10 AND x <= 20`.
- Works on **numbers**, **dates** and **text**.
- Ideal for range filters (price bands, date windows).

### Syntax
```sql
-- no-run
SELECT column_name(s) FROM table_name
WHERE column_name BETWEEN value_1 AND value_2;
```

### Examples
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (first_name text, last_name text, age int, hire_date date, salary int);
INSERT INTO employees VALUES
 ('Asha','Bose',24,'2021-03-15',52000),
 ('Ravi','Kapoor',29,'2022-07-01',41000),
 ('Neha','Mehta',31,'2020-11-20',68000),
 ('Karan','Rao',22,'2023-01-10',35000),
 ('Meera','Shah',27,'2022-02-05',45000);

-- intro: age from 24 to 29 (ends included)
SELECT first_name, age FROM employees WHERE age BETWEEN 24 AND 29 ORDER BY age;
--  Asha  | 24
--  Meera | 27
--  Ravi  | 29

-- 1) NOT BETWEEN on text: last names NOT in the range 'C'..'N'
--    text compares letter by letter: 'Kapoor' and 'Mehta' are inside, 'Bose','Rao','Shah' are outside
SELECT first_name, last_name FROM employees
WHERE last_name NOT BETWEEN 'C' AND 'N'
ORDER BY last_name;
--  Asha  | Bose
--  Karan | Rao
--  Meera | Shah

-- 2) BETWEEN dates: hired in 2021 or 2022
SELECT first_name, hire_date FROM employees
WHERE hire_date BETWEEN '2021-01-01' AND '2022-12-31'
ORDER BY hire_date;
--  Asha  | 2021-03-15
--  Meera | 2022-02-05
--  Ravi  | 2022-07-01

-- 3) NOT BETWEEN on numbers: age outside 23..30
SELECT first_name, age FROM employees WHERE age NOT BETWEEN 23 AND 30 ORDER BY age;
--  Karan | 22
--  Neha  | 31

-- 4) BETWEEN together with IN
SELECT first_name, salary FROM employees
WHERE salary BETWEEN 40000 AND 60000
  AND first_name IN ('Asha', 'Ravi', 'Karan')
ORDER BY salary;
--  Ravi | 41000
--  Asha | 52000
-- (Karan is in the name list but 35000 is outside the range)
```
Text trap (my addition): `last_name BETWEEN 'C' AND 'N'` does **not** include `'Nair'`, because `'Nair'` > `'N'`. Use `< 'O'` if you mean "all names starting with C..N".

**In short:** `BETWEEN a AND b` = `>= a AND <= b`.

## ===== ALL and ANY Operators =====
**ALL** and **ANY** compare one value with **the set of values returned by a subquery**. They are always written after a comparison operator (`=`, `<>`, `>`, `<`, `>=`, `<=`). They can be used in `WHERE` and `HAVING` (and in expressions in `SELECT`).

### ALL
The condition is TRUE only if it holds for **every** value from the subquery.
```sql
-- no-run
column comparison_operator ALL (subquery)
```
### ANY
The condition is TRUE if it holds for **at least one** value. The subquery must return **one column**. `SOME` is another name for `ANY`.
```sql
-- no-run
column comparison_operator ANY (subquery)
```

| Expression | Means |
|---|---|
| `x > ALL (...)` | x is bigger than the **largest** value |
| `x < ALL (...)` | x is smaller than the **smallest** value |
| `x > ANY (...)` | x is bigger than the **smallest** value |
| `x < ANY (...)` | x is smaller than the **largest** value |
| `x = ANY (...)` | same as `x IN (...)` |
| `x <> ALL (...)` | same as `x NOT IN (...)` |

### Examples
```sql
DROP TABLE IF EXISTS order_details, product CASCADE;
CREATE TABLE product (product_id int PRIMARY KEY, product_name text, category_id int, price int);
CREATE TABLE order_details (order_id int, product_id int, quantity int);
INSERT INTO product VALUES
 (1,'Pen',1,10),(2,'Notebook',1,40),(3,'Bag',2,700),(4,'Bottle',2,250),(5,'Lamp',3,900);
INSERT INTO order_details VALUES
 (11,1,6),(11,2,2),(12,3,9),(12,1,6),(13,4,2),(13,5,1),(14,2,9);

-- ALL: products priced above every product that costs under 300
SELECT product_name, price FROM product
WHERE price > ALL (SELECT price FROM product WHERE price < 300)
ORDER BY price;
--  Bag  | 700
--  Lamp | 900

-- ALL 1) WHERE TRUE simply returns every row
SELECT product_name FROM product WHERE TRUE ORDER BY product_id;
--  Pen, Notebook, Bag, Bottle, Lamp   (5 rows)

-- ALL 2) "= ALL": product_id must equal EVERY id in the subquery.
--        Order lines with quantity 6 are (11,1) and (12,1): all have product 1 -> Pen
SELECT product_name FROM product
WHERE product_id = ALL (SELECT product_id FROM order_details WHERE quantity = 6);
--  Pen
--  (with quantity 6 OR 2 the ids are 1,2,1,4 -> not all equal -> 0 rows)

```

**ALL in HAVING** – compare a group's aggregate with the aggregates of all groups:

```sql
DROP TABLE IF EXISTS order_details CASCADE;
CREATE TABLE order_details (order_id int, product_id int, quantity int);
INSERT INTO order_details VALUES
 (11,1,6),(11,2,2),(12,3,9),(12,1,6),(13,4,2),(13,5,1),(14,2,9);

-- average quantity per order
SELECT order_id, AVG(quantity)::numeric(4,1) AS avg_qty, MAX(quantity) AS max_qty
FROM order_details GROUP BY order_id ORDER BY order_id;
--  11 | 4.0 | 6
--  12 | 7.5 | 9
--  13 | 1.5 | 2
--  14 | 9.0 | 9

-- ALL 3) orders whose MAX quantity is greater than EVERY order's average
SELECT order_id FROM order_details
GROUP BY order_id
HAVING MAX(quantity) > ALL (SELECT AVG(quantity) FROM order_details GROUP BY order_id);
-- (0 rows)  : the largest average is 9.0 and no MAX is above 9

-- with >= instead, orders 12 and 14 qualify (9 >= 9.0)
SELECT order_id FROM order_details
GROUP BY order_id
HAVING MAX(quantity) >= ALL (SELECT AVG(quantity) FROM order_details GROUP BY order_id)
ORDER BY order_id;
--  12
--  14
```

```sql
DROP TABLE IF EXISTS order_details, product CASCADE;
CREATE TABLE product (product_id int PRIMARY KEY, product_name text, category_id int, price int);
CREATE TABLE order_details (order_id int, product_id int, quantity int);
INSERT INTO product VALUES
 (1,'Pen',1,10),(2,'Notebook',1,40),(3,'Bag',2,700),(4,'Bottle',2,250),(5,'Lamp',3,900);
INSERT INTO order_details VALUES
 (11,1,6),(11,2,2),(12,3,9),(12,1,6),(13,4,2),(13,5,1),(14,2,9);

-- ANY: products cheaper than at least one product above 500
SELECT product_name, price FROM product
WHERE price < ANY (SELECT price FROM product WHERE price > 500)
ORDER BY price;
--  Pen      |  10
--  Notebook |  40
--  Bottle   | 250
--  Bag      | 700   (700 < 900)

-- ANY 1) distinct categories of products that were ordered at least once
SELECT DISTINCT category_id FROM product
WHERE product_id = ANY (SELECT product_id FROM order_details)
ORDER BY category_id;
--  1
--  2
--  3

-- ANY 2) products ordered with quantity 9 at least once
SELECT product_name FROM product
WHERE product_id = ANY (SELECT product_id FROM order_details WHERE quantity = 9)
ORDER BY product_id;
--  Notebook
--  Bag
```

**In short:** `ALL` = must beat every value; `ANY`/`SOME` = must beat at least one.

## ===== INTERSECT Operator =====
**INTERSECT** returns only rows that appear in **both** query results (set intersection, A ∩ B). Duplicates are removed. It is useful to find **overlap** between two tables or two queries.

```
      A                 B
   +-------+       +-------+
   |  1  2 | 3  4  | 5     |      A = {1,2,3,4}, B = {3,4,5}
   +-------+-------+-------+      A INTERSECT B = {3,4}
           (overlap)
```

### Syntax
```sql
-- no-run
SELECT column1, column2 FROM table1 WHERE condition
INTERSECT
SELECT column1, column2 FROM table2 WHERE condition;
```

### Intro example
```sql
DROP TABLE IF EXISTS emp_1, emp_2 CASCADE;
CREATE TABLE emp_1 (name text);
CREATE TABLE emp_2 (name text);
INSERT INTO emp_1 VALUES ('Asha'),('Ravi'),('Neha');
INSERT INTO emp_2 VALUES ('Neha'),('Karan'),('Asha');

SELECT name FROM emp_1
INTERSECT
SELECT name FROM emp_2
ORDER BY name;
--  Asha
--  Neha
```

### Examples with customers and orders
```sql
DROP TABLE IF EXISTS customers, orders CASCADE;
CREATE TABLE customers (customer_id int PRIMARY KEY, first_name text, city text);
CREATE TABLE orders (order_id int PRIMARY KEY, customer_id int, amount int);
INSERT INTO customers VALUES
 (1,'Asha','Pune'),(2,'Ravi','Delhi'),(3,'Neha','Mumbai'),(4,'Karan','Pune'),(5,'Kavya','Delhi');
INSERT INTO orders VALUES (101,1,500),(102,3,1200),(103,1,300),(104,5,800);

-- 1) customers who also appear in orders
SELECT customer_id FROM customers
INTERSECT
SELECT customer_id FROM orders
ORDER BY customer_id;
--  1
--  3
--  5

-- 2) with BETWEEN: ids 1..4 that placed orders
SELECT customer_id FROM customers WHERE customer_id BETWEEN 1 AND 4
INTERSECT
SELECT customer_id FROM orders
ORDER BY customer_id;
--  1
--  3

-- 3) with LIKE: first name starts with K and placed an order
SELECT customer_id FROM customers WHERE first_name LIKE 'K%'
INTERSECT
SELECT customer_id FROM orders;
--  5      (Kavya; Karan has no orders)
```

### Notes
- Both `SELECT`s need the **same number of columns** with compatible types.
- On very large tables it can be slow; **indexes** on the compared columns help.
- **NULLs are treated as equal** here (a NULL in both sides appears once in the result).
- If a database has no `INTERSECT` (older MySQL before 8.0.31), use an **INNER JOIN** (my addition: add `DISTINCT`, because a join can repeat rows).

```sql
DROP TABLE IF EXISTS customers, orders CASCADE;
CREATE TABLE customers (customer_id int PRIMARY KEY, first_name text);
CREATE TABLE orders (order_id int PRIMARY KEY, customer_id int);
INSERT INTO customers VALUES (1,'Asha'),(2,'Ravi'),(3,'Neha');
INSERT INTO orders VALUES (101,1),(102,3),(103,1);

-- INTERSECT alternative with a join
SELECT DISTINCT c.customer_id
FROM customers AS c
JOIN orders AS o ON o.customer_id = c.customer_id
ORDER BY c.customer_id;
--  1
--  3

-- NULLs match each other in INTERSECT
SELECT NULL::int AS v INTERSECT SELECT NULL::int;
--  (one row containing NULL)
```

**In short:** INTERSECT = rows present in both results.

## ===== EXISTS Operator =====
**EXISTS** checks whether a subquery returns **at least one row**. It returns TRUE or FALSE (never UNKNOWN). It is usually written with a **correlated subquery** — a subquery that refers to the current row of the outer query.

### Syntax
```sql
-- no-run
SELECT column_name(s)
FROM table_name
WHERE EXISTS (SELECT 1 FROM other_table WHERE condition);
```
- **EXISTS** – the boolean check.
- **subquery** – the inner `SELECT`; what it selects does not matter (`SELECT 1` is common), only whether a row exists.
- **condition** – usually links the inner row to the outer row.

```
 for each customer row (outer)
     run the subquery: "is there an order with this customer_id?"
        yes -> keep the customer
        no  -> skip it
```

### Examples
```sql
DROP TABLE IF EXISTS orders, customers CASCADE;
CREATE TABLE customers (customer_id int PRIMARY KEY, fname text, lname text, website text);
CREATE TABLE orders (order_id int PRIMARY KEY, customer_id int, amount int);
INSERT INTO customers VALUES
 (401,'Asha','Rao','abc.com'),(402,'Ravi','Shah','xyz.com'),
 (403,'Neha','Iyer','abc.com'),(404,'Karan','Mehta','pqr.com');
INSERT INTO orders VALUES (1,401,500),(2,403,900),(3,401,200),(4,402,700);

-- basic: customers who placed at least one order
SELECT fname FROM customers AS c
WHERE EXISTS (SELECT 1 FROM orders AS o WHERE o.customer_id = c.customer_id)
ORDER BY customer_id;
--  Asha
--  Ravi
--  Neha

-- 1) EXISTS on the same table: customers whose website is shared with another customer
SELECT c1.* FROM customers AS c1
WHERE EXISTS (SELECT 1 FROM customers AS c2
              WHERE c2.website = c1.website AND c2.customer_id <> c1.customer_id)
ORDER BY customer_id;
--  401 | Asha | Rao  | abc.com
--  403 | Neha | Iyer | abc.com

-- 2) NOT EXISTS: customers with no orders
SELECT lname, fname FROM customers AS c
WHERE NOT EXISTS (SELECT 1 FROM orders AS o WHERE o.customer_id = c.customer_id);
--  Mehta | Karan
```
```sql
DROP TABLE IF EXISTS orders, customers CASCADE;
CREATE TABLE customers (customer_id int PRIMARY KEY, fname text, lname text, website text);
CREATE TABLE orders (order_id int PRIMARY KEY, customer_id int, amount int);
INSERT INTO customers VALUES
 (401,'Asha','Rao','abc.com'),(402,'Ravi','Shah','xyz.com'),
 (403,'Neha','Iyer','abc.com'),(404,'Karan','Mehta','pqr.com');
INSERT INTO orders VALUES (1,401,500),(2,403,900),(3,401,200),(4,402,700);

-- 3) EXISTS in DELETE: remove orders of customers whose website is abc.com
DELETE FROM orders AS o
WHERE EXISTS (SELECT 1 FROM customers AS c
              WHERE c.customer_id = o.customer_id AND c.website = 'abc.com');
SELECT * FROM orders;
--  4 | 402 | 700

-- 4) EXISTS in UPDATE: change the last name of customer 401
UPDATE customers AS c SET lname = 'Rao-Kumar'
WHERE EXISTS (SELECT 1 FROM customers AS c2
              WHERE c2.customer_id = c.customer_id AND c2.customer_id = 401);
SELECT customer_id, fname, lname FROM customers WHERE customer_id = 401;
--  401 | Asha | Rao-Kumar
-- (this subquery only re-checks the same row, so plain WHERE customer_id = 401 does the same job)
```

### EXISTS vs IN (my addition)
| | EXISTS | IN |
|---|---|---|
| Checks | does any matching row exist? | is the value in this list? |
| NULL in subquery | no effect | `NOT IN` breaks (returns nothing) |
| Stops early | yes, at the first match | builds the list |
| Best for | "has related rows" / anti-join with `NOT EXISTS` | short fixed lists |

**In short:** `EXISTS` asks "is there at least one row?"; `NOT EXISTS` is the safe "has none".

## ===== CASE Statement =====
**CASE** adds **if-then-else logic** inside a query. It checks conditions **in order** and returns the result of the **first** one that is true. Use it to **label** data, **transform** values, or build custom sort orders. It works in `SELECT`, `WHERE`, `ORDER BY`, `UPDATE` and more.

### Two forms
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

### Examples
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

## ===== NULL traps (my addition) =====
NULL means "unknown". Any normal comparison with an unknown value gives **UNKNOWN**, not TRUE or FALSE. `WHERE` keeps a row **only if the condition is TRUE**, so UNKNOWN rows are dropped silently.

### Three-valued logic truth tables
```
 AND     | TRUE    FALSE   UNKNOWN        OR      | TRUE   FALSE    UNKNOWN
 --------+-------------------------       --------+-------------------------
 TRUE    | TRUE    FALSE   UNKNOWN        TRUE    | TRUE   TRUE     TRUE
 FALSE   | FALSE   FALSE   FALSE          FALSE   | TRUE   FALSE    UNKNOWN
 UNKNOWN | UNKNOWN FALSE   UNKNOWN        UNKNOWN | TRUE   UNKNOWN  UNKNOWN

 NOT TRUE = FALSE     NOT FALSE = TRUE     NOT UNKNOWN = UNKNOWN
```
Easy rule: **FALSE wins in AND, TRUE wins in OR**; otherwise UNKNOWN spreads.

```sql
-- PostgreSQL shows UNKNOWN as an empty (NULL) boolean
SELECT (TRUE  AND NULL) IS NULL AS t_and_u,   -- t  (UNKNOWN)
       (FALSE AND NULL)         AS f_and_u,   -- f  (FALSE wins)
       (TRUE  OR  NULL)         AS t_or_u,    -- t  (TRUE wins)
       (FALSE OR  NULL) IS NULL AS f_or_u,    -- t  (UNKNOWN)
       (NOT NULL::boolean) IS NULL AS not_u;  -- t  (UNKNOWN)
--  t_and_u | f_and_u | t_or_u | f_or_u | not_u
--  t       | f       | t       | t      | t
```

### Trap 1: `= NULL` vs `IS NULL`
```sql
DROP TABLE IF EXISTS people CASCADE;
CREATE TABLE people (name text, phone text);
INSERT INTO people VALUES ('Asha','98000'),('Ravi',NULL),('Neha',NULL);

SELECT COUNT(*) FROM people WHERE phone = NULL;     -- NULL = NULL is UNKNOWN, never TRUE
--  0
SELECT COUNT(*) FROM people WHERE phone IS NULL;    -- correct test
--  2
SELECT COUNT(*) FROM people WHERE phone <> '98000'; -- NULL rows are NOT counted
--  0
SELECT COUNT(*) FROM people WHERE phone IS DISTINCT FROM '98000';  -- NULL-safe "not equal"
--  2
```

### Trap 2: `NOT IN` with a NULL in the list returns nothing
`x NOT IN (1, 2, NULL)` means `x <> 1 AND x <> 2 AND x <> NULL`. The last part is UNKNOWN, so the whole thing can never be TRUE.
```sql
DROP TABLE IF EXISTS blocked, users CASCADE;
CREATE TABLE users (id int, name text);
CREATE TABLE blocked (user_id int);
INSERT INTO users VALUES (1,'Asha'),(2,'Ravi'),(3,'Neha');
INSERT INTO blocked VALUES (2), (NULL);

-- Expected Asha and Neha, but we get NOTHING
SELECT name FROM users WHERE id NOT IN (SELECT user_id FROM blocked);
-- (0 rows)

-- Fix 1: NOT EXISTS (NULL-safe)
SELECT name FROM users AS u
WHERE NOT EXISTS (SELECT 1 FROM blocked AS b WHERE b.user_id = u.id)
ORDER BY id;
--  Asha
--  Neha

-- Fix 2: remove NULLs inside the subquery
SELECT name FROM users WHERE id NOT IN (SELECT user_id FROM blocked WHERE user_id IS NOT NULL)
ORDER BY id;
--  Asha
--  Neha

-- IN is fine: 2 IN (2, NULL) is TRUE because one match is enough
SELECT name FROM users WHERE id IN (SELECT user_id FROM blocked);
--  Ravi
```

**One line to remember:** NULL compared with anything is UNKNOWN; use `IS NULL`, `IS DISTINCT FROM` and `NOT EXISTS`.

## ===== Mini project: E-Commerce Customer Analysis =====
My own small online-shop schema. Goal: use this section's operators (`CASE`, `IN`, `BETWEEN`, `LIKE`, `IS NULL`, `EXISTS`, `ALL`, `UNION`, `INTERSECT`, `EXCEPT`, `<>`) to understand customers.

```
 customers (customer_id PK, name, city, signup_date, referral_code NULL)
     |1
     +----< orders (order_id PK, customer_id FK, order_date, status, amount)
                    status: delivered | cancelled | returned
```

```sql
DROP TABLE IF EXISTS orders, customers CASCADE;
CREATE TABLE customers (customer_id int PRIMARY KEY, name text, city text,
                        signup_date date, referral_code text);
CREATE TABLE orders (order_id int PRIMARY KEY, customer_id int REFERENCES customers,
                     order_date date, status text, amount int);
INSERT INTO customers VALUES
 (1,'Asha','Pune','2024-01-05','REF10'),(2,'Ravi','Delhi','2024-02-11',NULL),
 (3,'Neha','Mumbai','2024-03-20','REF22'),(4,'Karan','Pune','2024-04-02',NULL),
 (5,'Meera','Delhi','2024-05-15','REF10'),(6,'Arjun','Bengaluru','2024-06-01',NULL);
INSERT INTO orders VALUES
 (1001,1,'2024-06-02','delivered',2500),(1002,1,'2024-06-20','delivered',1200),
 (1003,2,'2024-06-05','cancelled',800), (1004,3,'2024-06-07','delivered',5400),
 (1005,3,'2024-07-01','returned',1500), (1006,3,'2024-07-15','delivered',3200),
 (1007,5,'2024-07-03','delivered',600), (1008,2,'2024-07-18','delivered',950);

-- Q1. Segment customers by delivered spend (CASE + LEFT JOIN)
SELECT c.name,
       COALESCE(SUM(CASE WHEN o.status = 'delivered' THEN o.amount END), 0) AS spend,
       CASE
           WHEN COALESCE(SUM(CASE WHEN o.status = 'delivered' THEN o.amount END), 0) >= 5000 THEN 'Gold'
           WHEN COALESCE(SUM(CASE WHEN o.status = 'delivered' THEN o.amount END), 0) >= 1000 THEN 'Silver'
           WHEN COALESCE(SUM(CASE WHEN o.status = 'delivered' THEN o.amount END), 0) > 0 THEN 'Bronze'
           ELSE 'Inactive'
       END AS segment
FROM customers AS c
LEFT JOIN orders AS o ON o.customer_id = c.customer_id
GROUP BY c.customer_id, c.name
ORDER BY spend DESC, c.name;
--  Neha  | 8600 | Gold
--  Asha  | 3700 | Silver
--  Ravi  |  950 | Bronze
--  Meera |  600 | Bronze
--  Arjun |    0 | Inactive
--  Karan |    0 | Inactive

-- Q2. Customers who never ordered (NOT EXISTS)
SELECT name FROM customers AS c
WHERE NOT EXISTS (SELECT 1 FROM orders AS o WHERE o.customer_id = c.customer_id)
ORDER BY name;
--  Arjun
--  Karan

-- Q3. Mid-size orders in June 2024 (BETWEEN on dates and on amounts)
SELECT order_id, order_date, amount FROM orders
WHERE order_date BETWEEN '2024-06-01' AND '2024-06-30'
  AND amount BETWEEN 1000 AND 3000
ORDER BY order_id;
--  1001 | 2024-06-02 | 2500
--  1002 | 2024-06-20 | 1200

-- Q4. Pune or Delhi customers who joined without a referral (IN + IS NULL)
SELECT name, city FROM customers
WHERE city IN ('Pune', 'Delhi') AND referral_code IS NULL
ORDER BY name;
--  Karan | Pune
--  Ravi  | Delhi

-- Q5. Customers who had BOTH a delivered order AND a problem order (INTERSECT)
SELECT customer_id FROM orders WHERE status = 'delivered'
INTERSECT
SELECT customer_id FROM orders WHERE status IN ('cancelled', 'returned')
ORDER BY customer_id;
--  2      (Ravi)
--  3      (Neha)

-- Q6. Customers who ordered and never had a problem (EXCEPT)
SELECT customer_id FROM orders
EXCEPT
SELECT customer_id FROM orders WHERE status <> 'delivered'
ORDER BY customer_id;
--  1      (Asha)
--  5      (Meera)

-- Q7. Orders bigger than EVERY order placed by a Delhi customer (> ALL)
SELECT order_id, amount FROM orders
WHERE amount > ALL (SELECT o.amount FROM orders AS o
                    JOIN customers AS c ON c.customer_id = o.customer_id
                    WHERE c.city = 'Delhi')
ORDER BY order_id;
-- Delhi amounts: 800, 950, 600 -> must be > 950
--  1001 | 2500
--  1002 | 1200
--  1004 | 5400
--  1005 | 1500
--  1006 | 3200

-- Q8. Marketing list: REF1x referrals OR anyone with an order of 5000+ (LIKE + UNION)
SELECT name FROM customers WHERE referral_code LIKE 'REF1%'
UNION
SELECT c.name FROM customers AS c
WHERE EXISTS (SELECT 1 FROM orders AS o WHERE o.customer_id = c.customer_id AND o.amount >= 5000)
ORDER BY name;
--  Asha
--  Meera
--  Neha

-- Q9. Problem rate per city (CASE inside aggregates)
SELECT c.city,
       COUNT(*) AS orders,
       SUM(CASE WHEN o.status <> 'delivered' THEN 1 ELSE 0 END) AS problems,
       ROUND(100.0 * SUM(CASE WHEN o.status <> 'delivered' THEN 1 ELSE 0 END) / COUNT(*), 2) AS problem_pct
FROM orders AS o
JOIN customers AS c ON c.customer_id = o.customer_id
GROUP BY c.city
ORDER BY problem_pct DESC, c.city;
--  Delhi  | 3 | 1 | 33.33
--  Mumbai | 3 | 1 | 33.33
--  Pune   | 2 | 0 |  0.00
```

What I practised: `CASE` for segments and rates (Q1, Q9), `NOT EXISTS` for "never did X" (Q2), set operators to compare groups of customers (Q5, Q6, Q8), and `> ALL` against a subquery (Q7).

### One line to remember
Operators decide **which rows pass** (`AND/OR/NOT`, `IN`, `LIKE`, `BETWEEN`, `IS NULL`, `EXISTS`, `ANY/ALL`), **how results combine** (`UNION`, `INTERSECT`, `EXCEPT`) and **what a value becomes** (`CASE`) — and every one of them treats NULL as UNKNOWN unless you use `IS NULL`.

## Practice questions

**1.** A table `t(x)` has values 1, 2, 3. What does `SELECT x FROM t WHERE x NOT IN (2, NULL);` return, and how do you fix it?
<details><summary>Answer</summary>

It returns **0 rows**. For x = 1: `1 <> 2 AND 1 <> NULL` = `TRUE AND UNKNOWN` = UNKNOWN, so the row is dropped (same for 3; for 2 it is FALSE). Fix: remove the NULL from the list, or use `NOT EXISTS` with a subquery, or `x IS DISTINCT FROM` checks.
</details>

**2.** What is the difference between `UNION` and `UNION ALL`? Which one is faster and why?
<details><summary>Answer</summary>

`UNION` removes duplicate rows; `UNION ALL` keeps them. `UNION ALL` is faster because it does not sort/hash the combined result to find duplicates.
</details>

**3.** Rewrite `salary > ANY (SELECT salary FROM interns)` and `salary > ALL (SELECT salary FROM interns)` using `MIN`/`MAX`.
<details><summary>Answer</summary>

`> ANY` = bigger than the **smallest** value → `salary > (SELECT MIN(salary) FROM interns)`.
`> ALL` = bigger than the **largest** value → `salary > (SELECT MAX(salary) FROM interns)`.
(Small difference: with an empty subquery, `> ALL` is TRUE and `> ANY` is FALSE, while the MIN/MAX versions give NULL → row dropped.)
</details>

**4.** Write a `CASE` that labels orders as `'small'` (< 1000), `'medium'` (1000–4999) and `'large'` (5000+). Does the order of `WHEN`s matter?
<details><summary>Answer</summary>

```sql
SELECT amount,
       CASE WHEN amount >= 5000 THEN 'large'
            WHEN amount >= 1000 THEN 'medium'
            ELSE 'small'
       END AS size
FROM (VALUES (600), (2500), (5400)) AS o(amount);
--  600  | small
--  2500 | medium
--  5400 | large
```
Yes, order matters: the first TRUE `WHEN` wins. If `amount >= 1000` came first, 5400 would be labelled `'medium'`.
</details>

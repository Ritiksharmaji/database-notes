# SQL Operators
> Part of **SQL Basics** (GeeksforGeeks SQL tutorial, section 1). Notes are in my own words.

An **operator** is a symbol or keyword that does something with values in a query. Operators let you:
- **calculate** (`+`, `*`),
- **compare** (`>`, `=`),
- **combine conditions** (`AND`, `OR`),
- filter, compute and update data, and help the database run correct and efficient queries.

## Arithmetic operators
| Operator | Meaning |
|---|---|
| `+` | add |
| `-` | subtract |
| `*` | multiply |
| `/` | divide |
| `%` | modulus (remainder) |

```sql
SELECT 15 + 4  AS add_result,
       15 - 4  AS sub_result,
       15 * 4  AS mul_result,
       15 / 4  AS div_result,       -- int / int = whole number in Postgres
       15 % 4  AS mod_result,
       15.0 / 4 AS exact_div;       -- my addition: use a decimal to keep the fraction
-- result:
--  add_result | sub_result | mul_result | div_result | mod_result |     exact_div
-- ------------+------------+------------+------------+------------+--------------------
--          19 |         11 |         60 |          3 |          3 | 3.7500000000000000
```
Typical uses: salaries, prices, quantities, discounts, totals.

## Comparison operators
| Operator | Meaning |
|---|---|
| `=` | equal |
| `!=` or `<>` | not equal (both work) |
| `>` | greater than |
| `<` | less than |
| `>=` | greater than or equal |
| `<=` | less than or equal |

They are mostly used in `WHERE` to keep only the rows you want.

All the examples below use this table (each block creates it again so it runs alone):
```
 staff
 +---------+-------+--------+------------+-------------+
 | staff_id| name  | salary | manager_id | permissions |
 +---------+-------+--------+------------+-------------+
 |    1    | Asha  | 82000  |    NULL    |      7      |
 |    2    | Ravi  | 45000  |     1      |      1      |
 |    3    | Neha  | 61000  |     1      |      3      |
 |    4    | Karan | 38000  |     2      |      0      |
 |    5    | Jaya  | 61000  |     2      |      2      |
 +---------+-------+--------+------------+-------------+
```

```sql
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (staff_id INT PRIMARY KEY, name TEXT, salary INT, manager_id INT, permissions INT);
INSERT INTO staff VALUES
 (1,'Asha',82000,NULL,7),(2,'Ravi',45000,1,1),(3,'Neha',61000,1,3),
 (4,'Karan',38000,2,0),(5,'Jaya',61000,2,2);

SELECT name, salary FROM staff WHERE salary > 60000;
-- result:
--  name | salary
-- ------+--------
--  Asha |  82000
--  Neha |  61000
--  Jaya |  61000

SELECT name FROM staff WHERE salary <> 61000;
-- result:
--  name
-- -------
--  Asha
--  Ravi
--  Karan
```

## Logical operators
| Operator | TRUE when... |
|---|---|
| `AND` | **all** conditions are true |
| `OR` | **at least one** condition is true |
| `NOT` | flips the result (true ↔ false) |

```sql
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (staff_id INT PRIMARY KEY, name TEXT, salary INT, manager_id INT, permissions INT);
INSERT INTO staff VALUES
 (1,'Asha',82000,NULL,7),(2,'Ravi',45000,1,1),(3,'Neha',61000,1,3),
 (4,'Karan',38000,2,0),(5,'Jaya',61000,2,2);

-- AND: both must hold
SELECT name FROM staff WHERE salary > 40000 AND salary < 70000;
-- result: Ravi, Neha, Jaya

-- OR: either one is enough
SELECT name FROM staff WHERE salary = 38000 OR salary = 82000;
-- result: Asha, Karan

-- NOT: reverse a condition (my addition – the page gives no example)
SELECT name FROM staff WHERE NOT (salary > 50000);
-- result: Ravi, Karan
```

## Special operators

### BETWEEN
Checks if a value is inside a range. **Both ends are included.**
```sql
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (staff_id INT PRIMARY KEY, name TEXT, salary INT, manager_id INT, permissions INT);
INSERT INTO staff VALUES
 (1,'Asha',82000,NULL,7),(2,'Ravi',45000,1,1),(3,'Neha',61000,1,3),
 (4,'Karan',38000,2,0),(5,'Jaya',61000,2,2);

SELECT name, salary FROM staff WHERE salary BETWEEN 45000 AND 61000;
-- result (45000 and 61000 are included):
--  name | salary
-- ------+--------
--  Ravi |  45000
--  Neha |  61000
--  Jaya |  61000
```

### IN
Checks if a value matches **any value in a list**. Shorter than many `OR`s.
```sql
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (staff_id INT PRIMARY KEY, name TEXT, salary INT, manager_id INT, permissions INT);
INSERT INTO staff VALUES
 (1,'Asha',82000,NULL,7),(2,'Ravi',45000,1,1),(3,'Neha',61000,1,3),
 (4,'Karan',38000,2,0),(5,'Jaya',61000,2,2);

SELECT name, salary FROM staff WHERE salary IN (38000, 82000);
-- result:
--  name  | salary
-- -------+--------
--  Asha  |  82000
--  Karan |  38000
```

### LIKE
Searches text with a **pattern**. `%` means "zero or more characters". (More in the Wildcards topic below.)
```sql
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (staff_id INT PRIMARY KEY, name TEXT, salary INT, manager_id INT, permissions INT);
INSERT INTO staff VALUES
 (1,'Asha',82000,NULL,7),(2,'Ravi',45000,1,1),(3,'Neha',61000,1,3),
 (4,'Karan',38000,2,0),(5,'Jaya',61000,2,2);

SELECT name FROM staff WHERE name LIKE 'K%';
-- result: Karan
```

### EXISTS
TRUE if a **subquery returns at least one row**.

Careful: if the subquery does not use the outer row, it gives the same answer for every row – so you get **all rows or no rows**.
```sql
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (staff_id INT PRIMARY KEY, name TEXT, salary INT, manager_id INT, permissions INT);
INSERT INTO staff VALUES
 (1,'Asha',82000,NULL,7),(2,'Ravi',45000,1,1),(3,'Neha',61000,1,3),
 (4,'Karan',38000,2,0),(5,'Jaya',61000,2,2);

-- not linked to the outer row: "does anybody earn > 80000?" yes -> every row comes back
SELECT count(*) AS rows_returned
FROM staff s
WHERE EXISTS (SELECT 1 FROM staff WHERE salary > 80000);
-- result: 5

-- linked (correlated) version, my addition: "who is a manager of someone?"
SELECT m.name
FROM staff m
WHERE EXISTS (SELECT 1 FROM staff e WHERE e.manager_id = m.staff_id);
-- result: Asha, Ravi
```

### IS NULL / IS NOT NULL
`NULL` means "no value / unknown". You **cannot** test it with `= NULL` (that is never true); use `IS NULL`.
```sql
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (staff_id INT PRIMARY KEY, name TEXT, salary INT, manager_id INT, permissions INT);
INSERT INTO staff VALUES
 (1,'Asha',82000,NULL,7),(2,'Ravi',45000,1,1),(3,'Neha',61000,1,3),
 (4,'Karan',38000,2,0),(5,'Jaya',61000,2,2);

SELECT name FROM staff WHERE manager_id IS NULL;      -- nobody above them
-- result: Asha

SELECT count(*) FROM staff WHERE manager_id IS NOT NULL;
-- result: 4

SELECT count(*) FROM staff WHERE manager_id = NULL;   -- my addition: the classic mistake
-- result: 0
```

## Bitwise operators
These work on the **binary bits** of whole numbers. A common use is packing several yes/no **flags** (permissions, status) into one integer.

| Operator (standard / MySQL / SQL Server) | Postgres | Meaning |
|---|---|---|
| `&` | `&` | bitwise AND |
| `\|` | `\|` | bitwise OR |
| `^` | **`#`** | bitwise XOR (in Postgres `^` means **power**!) |
| `~` | `~` | bitwise NOT |
| `<<` | `<<` | shift left |
| `>>` | `>>` | shift right |

Support and symbols differ between systems – check yours.

Work it out by hand with 12 and 10:
```
12 = 1100
10 = 1010
------------
AND  1000 = 8
OR   1110 = 14
XOR  0110 = 6
NOT 12    = -13      (all bits flipped, two's complement)
12 << 2   = 110000 = 48
12 >> 2   = 11     = 3
```

```sql
SELECT 12 & 10  AS bit_and,
       12 | 10  AS bit_or,
       12 # 10  AS bit_xor,      -- Postgres XOR
       ~12      AS bit_not,
       12 << 2  AS shift_left,
       12 >> 2  AS shift_right,
       2 ^ 3    AS power_not_xor; -- my addition: ^ is "to the power of" in Postgres
-- result:
--  bit_and | bit_or | bit_xor | bit_not | shift_left | shift_right | power_not_xor
-- ---------+--------+---------+---------+------------+-------------+---------------
--        8 |     14 |       6 |     -13 |         48 |           3 |             8
```

Checking a permission flag – is bit 1 ("can read") switched on?
```sql
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (staff_id INT PRIMARY KEY, name TEXT, salary INT, manager_id INT, permissions INT);
INSERT INTO staff VALUES
 (1,'Asha',82000,NULL,7),(2,'Ravi',45000,1,1),(3,'Neha',61000,1,3),
 (4,'Karan',38000,2,0),(5,'Jaya',61000,2,2);

SELECT name, permissions FROM staff WHERE permissions & 1 = 1;
-- result:
--  name | permissions
-- ------+-------------
--  Asha |           7
--  Ravi |           1
--  Neha |           3
```

## Compound operators
A **compound operator** joins an arithmetic or bitwise operator with assignment: `x += 5` means `x = x + 5`.

| Arithmetic | Bitwise |
|---|---|
| `+=`, `-=`, `*=`, `/=`, `%=` | `&=`, `\|=`, `^=` |

These work in **SQL Server (T-SQL)**, not in standard SQL:
```sql
-- no-run
-- SQL Server only: give everybody a raise of 5000
UPDATE staff SET salary += 5000;
```

In PostgreSQL (and MySQL) write the long form:
```sql
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (staff_id INT PRIMARY KEY, name TEXT, salary INT, manager_id INT, permissions INT);
INSERT INTO staff VALUES
 (1,'Asha',82000,NULL,7),(2,'Ravi',45000,1,1),(3,'Neha',61000,1,3),
 (4,'Karan',38000,2,0),(5,'Jaya',61000,2,2);

UPDATE staff SET salary = salary + 5000;
SELECT name, salary FROM staff ORDER BY staff_id;
-- result:
--  name  | salary
-- -------+--------
--  Asha  |  87000
--  Ravi  |  50000
--  Neha  |  66000
--  Karan |  43000
--  Jaya  |  66000
```

**In short:** arithmetic calculates, comparison + logical operators filter, special operators (`BETWEEN`, `IN`, `LIKE`, `EXISTS`, `IS NULL`) cover common checks, bitwise works on bits, and compound operators are a T-SQL shortcut.

---
← [SQL Data Types](02-sql-data-types.md) | [Section overview](README.md) · [Quick view](notes.md) | [SQL Commands: DDL, DQL, DML, DCL, TCL](04-sql-commands-ddl-dql-dml-dcl-tcl.md) →

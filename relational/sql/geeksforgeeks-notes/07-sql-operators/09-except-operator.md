# EXCEPT Operator
> Part of **SQL Operators** (GeeksforGeeks SQL tutorial, section 7). Notes are in my own words.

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

## Syntax
```sql
-- no-run
SELECT column_list FROM table_1
EXCEPT
SELECT column_list FROM table_2;
```
Both `SELECT`s must return the **same number of columns** with **compatible types**.

## Examples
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

## NULLs and blanks in EXCEPT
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

## EXCEPT vs NOT IN
| | EXCEPT | NOT IN |
|---|---|---|
| Duplicates | removed | kept |
| Compares | whole rows (all selected columns) | one column against a list |
| Speed on big data | often better | can be slower, esp. with many conditions |
| NULL in the other side | handled (NULLs treated as equal) | **returns nothing** (see NULL traps) |
| Support | PostgreSQL, SQL Server, Oracle (`MINUS`), MySQL 8.0.31+ | almost every database |

**In short:** `A EXCEPT B` = rows of A that B does not have.

---
← [UNION ALL](08-union-all.md) | [Section overview](README.md) · [Quick view](notes.md) | [BETWEEN Operator](10-between-operator.md) →

# SQL RTRIM() Function
> Part of **SQL Functions** (GeeksforGeeks SQL tutorial, section 8). Notes are in my own words.

`RTRIM()` removes characters from the **right (end)** of a string. It does **not** touch leading spaces. Supported by MySQL, SQL Server, Oracle, Azure SQL and PostgreSQL.

Syntax: `RTRIM(input_text [, trim_characters])` — second argument (a set of characters) is optional; Postgres and Oracle support it.

```sql
SELECT '[' || rtrim('Karan   ') || ']'   AS trimmed,
       '[' || rtrim('  Karan  ') || ']'  AS left_kept,
       rtrim('total!!!', '!')            AS no_bangs,
       rtrim('report.txt.bak', '.bak')   AS careful;
--  trimmed |  left_kept | no_bangs |  careful
-- ---------+------------+----------+-----------
--  [Karan] | [  Karan]  | total    | report.txt
```
`careful` works here by luck: the set {., b, a, k} strips `.bak`, then stops at `t`. Remember it is a **set**, not a suffix.

## RTRIM on a column
```sql
DROP TABLE IF EXISTS staff2 CASCADE;
CREATE TABLE staff2 (id int, name varchar(20));
INSERT INTO staff2 VALUES (1, 'Asha   '), (2, 'Ravi '), (3, 'Neha');

SELECT id, '[' || name || ']' AS raw, '[' || rtrim(name) || ']' AS trimmed
FROM staff2 ORDER BY id;
--  id |    raw    | trimmed
-- ----+-----------+---------
--   1 | [Asha   ] | [Asha]
--   2 | [Ravi ]   | [Ravi]
--   3 | [Neha]    | [Neha]
```

## RTRIM inside a stored routine
The page shows this as a MySQL stored procedure:
```sql
-- no-run
-- MySQL
DELIMITER //
CREATE PROCEDURE greet()
BEGIN
  DECLARE msg VARCHAR(20);
  SET msg = 'Hello     ';
  SELECT CONCAT(RTRIM(msg), ' World') AS greeting;
END //
DELIMITER ;
CALL greet();   -- Hello World
```
Postgres version (a function returns the value):
```sql
DROP FUNCTION IF EXISTS greet();
CREATE FUNCTION greet() RETURNS text LANGUAGE plpgsql AS $$
DECLARE
  msg varchar(20) := 'Hello     ';
BEGIN
  RETURN rtrim(msg) || ' World';
END $$;

SELECT greet() AS greeting;
--   greeting
-- -------------
--  Hello World
```

**In short:** LTRIM = left, RTRIM = right, TRIM = both; the optional argument is a **set of characters**.

---
← [SQL UPPER() Function](08-sql-upper-function.md) | [Section overview](README.md) · [Quick view](notes.md) | [Regular Expressions in SQL](10-regular-expressions-in-sql.md) →

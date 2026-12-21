# IS NULL Operator
> Part of **SQL Operators** (GeeksforGeeks SQL tutorial, section 7). Notes are in my own words.

**IS NULL** checks whether a column has **no value** (missing / unknown). **NULL is not 0 and not an empty string `''`** — it means "nothing was stored".

Common uses:
- check several columns at once with `OR`;
- find rows to fix or remove before an `UPDATE` or `DELETE`.

## Syntax
```sql
-- no-run
SELECT column_name FROM table_name WHERE column_name IS NULL;
```

## Note on COUNT
`COUNT(column)` **skips** NULLs. `COUNT(*)` counts **all rows**, including the ones where the column is NULL.

## Examples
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

---
← [NOT EQUAL Operator (<> and !=)](05-not-equal-operator.md) | [Section overview](README.md) · [Quick view](notes.md) | [UNION Operator](07-union-operator.md) →

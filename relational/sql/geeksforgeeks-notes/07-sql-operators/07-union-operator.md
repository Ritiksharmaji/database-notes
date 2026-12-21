# UNION Operator
> Part of **SQL Operators** (GeeksforGeeks SQL tutorial, section 7). Notes are in my own words.

**UNION** puts the results of two (or more) `SELECT`s **one under the other** and **removes duplicate rows**.

Rules:
- Every `SELECT` must return the **same number of columns**.
- Matching columns must have **compatible data types**.
- The column names of the result come from the **first** `SELECT`.
- One `ORDER BY` at the very end sorts the **combined** result.

`UNION ALL` is the version that **keeps** duplicates (next topic).

## Syntax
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

## Examples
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

---
← [IS NULL Operator](06-is-null-operator.md) | [Section overview](README.md) · [Quick view](notes.md) | [UNION ALL](08-union-all.md) →

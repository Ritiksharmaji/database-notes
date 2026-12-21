# SQL Basics — quick view
> Source topics: GeeksforGeeks SQL tutorial, section 1. Notes are in my own words.

A one-page summary of this section for revision. The full notes, with runnable PostgreSQL examples, are in the topic files listed in [README.md](README.md).

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [What is SQL](01-what-is-sql.md) | The standard language for relational databases; a query goes input → parse → optimize → execute → output. |
| 02 | [SQL data types](02-sql-data-types.md) | Numeric, string, date/time, binary, boolean and special types, and how Postgres names differ. |
| 03 | [SQL operators](03-sql-operators.md) | Arithmetic, comparison, logical, special (`BETWEEN`, `IN`, `LIKE`, `EXISTS`, `IS NULL`), bitwise and compound. |
| 04 | [SQL commands](04-sql-commands-ddl-dql-dml-dcl-tcl.md) | Five families: DDL = shape, DQL = read, DML = change rows, DCL = permissions, TCL = all-or-nothing. |
| 05 | [SQL comments](05-sql-comments.md) | `--` for one line, `/* */` for many lines or the middle of a line. |
| 06 | [Wildcard characters](06-sql-wildcard-characters.md) | `%` = any number of characters, `_` = exactly one; `[ ]` is SQL Server only. |
| 07 | [Applications of SQL](07-applications-of-sql.md) | Wherever there is structured data: DBMS work, BI, web apps, warehouses, banks, hospitals, supply chains. |
| 08 | [SQL career paths](08-sql-career-paths.md) | Analyst, data engineer, QA, DBA, BI analyst, backend developer — SQL plus one more skill decides the role. |

## Syntax cheat sheet (PostgreSQL)

```sql
-- no-run  (templates)
-- DDL: shape
CREATE TABLE t (id INT PRIMARY KEY, name TEXT NOT NULL);
ALTER TABLE t ADD COLUMN c type;      ALTER TABLE t RENAME TO t2;
TRUNCATE TABLE t;                     DROP TABLE t;
-- DQL: read
SELECT DISTINCT col FROM t WHERE ... GROUP BY ... HAVING ... ORDER BY col DESC LIMIT 10;
-- DML: change rows
INSERT INTO t (cols) VALUES (...);
UPDATE t SET col = val WHERE ...;
DELETE FROM t WHERE ...;
-- DCL: permissions
GRANT SELECT ON t TO some_role [WITH GRANT OPTION];
REVOKE SELECT ON t FROM some_role [CASCADE];
-- TCL: transactions
BEGIN;  SAVEPOINT s1;  ROLLBACK TO s1;  COMMIT;   -- or ROLLBACK;

-- operators and patterns
WHERE salary BETWEEN 45000 AND 61000          -- both ends included
WHERE salary IN (38000, 82000)
WHERE name LIKE 'K%'      -- starts with K      ('_a___' = 5 letters, 2nd is a)
WHERE name ILIKE 'a%'     -- case-insensitive (Postgres only)
WHERE name ~ '^[A-C]'     -- regex; SIMILAR TO '[A-C]%' also works
WHERE manager_id IS NULL
WHERE EXISTS (SELECT 1 FROM t2 WHERE t2.x = t.id)
```

## Which command family

| Family | Commands | Job |
|---|---|---|
| **DDL** | `CREATE`, `ALTER`, `DROP`, `TRUNCATE`, `COMMENT`, `RENAME` | define or change structure |
| **DQL** | `SELECT` (+ `WHERE`, `GROUP BY`, `HAVING`, `ORDER BY`, `LIMIT`) | read data |
| **DML** | `INSERT`, `UPDATE`, `DELETE` | change rows |
| **DCL** | `GRANT`, `REVOKE` | give or take privileges |
| **TCL** | `BEGIN`, `COMMIT`, `ROLLBACK`, `SAVEPOINT` | group statements into a transaction |

## Same type in other databases

| Need | MySQL | SQL Server | PostgreSQL |
|---|---|---|---|
| tiny integer | `TINYINT` | `TINYINT` | `SMALLINT` (no `TINYINT`) |
| exact money | `DECIMAL(10,2)` | `DECIMAL(10,2)` / `MONEY` | `NUMERIC(10,2)` |
| Unicode text | `VARCHAR` (utf8mb4) | `NVARCHAR` | `VARCHAR` / `TEXT` (UTF-8, no `NVARCHAR`) |
| date + time | `DATETIME` | `DATETIME2` | `TIMESTAMP` / `TIMESTAMPTZ` |
| boolean | `BOOLEAN` = `TINYINT(1)` | `BIT` | real `BOOLEAN` |
| binary | `BLOB` / `VARBINARY` | `VARBINARY(MAX)` | `BYTEA` |
| XOR operator | `^` | `^` | `#` (`^` is power) |

## Traps to remember

- **`= NULL` is never true;** use `IS NULL` / `IS NOT NULL`.
- **Integer division cuts the fraction:** `17 / 5` = 3; write `17.0 / 5` to keep it.
- **Single quotes for text,** double quotes for names in Postgres (`"order"`).
- **`LIKE` is case-sensitive in Postgres** (MySQL usually is not); use `ILIKE` for case-insensitive matching.
- **`[A-C]` wildcards only work in SQL Server;** in Postgres use `SIMILAR TO` or `~`.
- **`^` means power in Postgres,** not XOR.
- **An uncorrelated `EXISTS`** gives the same answer for every row, so you get all rows or none.
- **`FLOAT` / `REAL` are approximate;** use `DECIMAL` / `NUMERIC` for money.
- **Avoid reserved words** (`order`, `select`) as table or column names.

### One line to remember
SQL is the standard language for relational databases: pick the right **data types**, filter with **operators** and **wildcards**, know the **five command families** (DDL, DQL, DML, DCL, TCL), comment your code, and remember that every vendor has its own dialect.

## Practice questions

1. What is the output of `SELECT 17 / 5, 17 % 5, 17.0 / 5;` in PostgreSQL?
<details><summary>Answer</summary>

`3`, `2`, `3.4000000000000000`. Integer divided by integer gives a whole number (the fraction is cut off). `%` gives the remainder. If one side is a decimal, the result keeps the fraction.
</details>

2. Which command family does each belong to: `TRUNCATE`, `SELECT`, `GRANT`, `UPDATE`, `SAVEPOINT`?
<details><summary>Answer</summary>

`TRUNCATE` → DDL, `SELECT` → DQL, `GRANT` → DCL, `UPDATE` → DML, `SAVEPOINT` → TCL.
</details>

3. Write a pattern for names that have exactly 5 letters and the second letter is `a`.
<details><summary>Answer</summary>

`WHERE name LIKE '_a___'` – one `_` before the `a`, three after it, 5 characters in total.
</details>

4. Why does `WHERE manager_id = NULL` return no rows, and what should you write?
<details><summary>Answer</summary>

`NULL` means "unknown", and comparing anything with unknown gives unknown (not TRUE), so no row passes the filter. Write `WHERE manager_id IS NULL`.
</details>

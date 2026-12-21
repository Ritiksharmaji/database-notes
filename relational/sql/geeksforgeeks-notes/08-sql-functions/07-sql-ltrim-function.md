# SQL LTRIM() Function
> Part of **SQL Functions** (GeeksforGeeks SQL tutorial, section 8). Notes are in my own words.

`LTRIM()` removes characters from the **left (start)** of a string.
- With **one** argument it removes leading **spaces**.
- With a **second** argument it removes any of the **listed characters** from the start.
- It is a common data-cleaning tool for admins (stray spaces from forms, leading zeros, dashes).

Syntax: `LTRIM(input_string [, trim_characters])`
- MySQL and SQL Server (before 2022) only allow the **one-argument** form. Oracle and PostgreSQL allow two.

```sql
SELECT '[' || ltrim('   Asha') || ']'   AS spaces_gone,
       ltrim('---Ravi', '-')           AS dashes_gone,
       ltrim('000123', '0')            AS zeros_gone,
       ltrim('xxyxNeha', 'xy')         AS set_of_chars,
       ltrim('SQLServer', 'SQL')       AS surprise;
--  spaces_gone | dashes_gone | zeros_gone | set_of_chars | surprise
-- -------------+-------------+------------+--------------+---------
--  [Asha]      | Ravi        | 123        | Neha         | erver
```
**Important:** the second argument is a **set of characters**, not a word. In `ltrim('SQLServer', 'SQL')` the letters S, Q, L are removed again and again — so the `S` of "Server" goes too, leaving `erver`. To remove an exact prefix, use `regexp_replace(s, '^SQL', '')`. (my addition)

## LTRIM on a table column
```sql
DROP TABLE IF EXISTS signups CASCADE;
CREATE TABLE signups (id int, name varchar(45));
INSERT INTO signups VALUES (1, '   Asha'), (2, ' Ravi'), (3, 'Neha'), (4, '     Karan'), (5, '  Meera');

SELECT id, '[' || name || ']' AS raw, '[' || ltrim(name) || ']' AS trimmed
FROM signups ORDER BY id;
--  id |     raw      | trimmed
-- ----+--------------+---------
--   1 | [   Asha]    | [Asha]
--   2 | [ Ravi]      | [Ravi]
--   3 | [Neha]       | [Neha]
--   4 | [     Karan] | [Karan]
--   5 | [  Meera]    | [Meera]
```
Brackets are only there to make the spaces visible.

---
← [Data Type Conversion in SQL](06-data-type-conversion-in-sql.md) | [Section overview](README.md) · [Quick view](notes.md) | [SQL UPPER() Function](08-sql-upper-function.md) →

# SQL UPPER() Function
> Part of **SQL Functions** (GeeksforGeeks SQL tutorial, section 8). Notes are in my own words.

`UPPER()` turns lowercase letters into **uppercase**.
- Only **letters** change; digits and symbols stay as they are.
- `UCASE()` is the MySQL alias that does the same thing (not in Postgres).
- Works in almost every database. Useful for consistent display and **case-insensitive comparison**.

Syntax: `UPPER(text)` on a literal, or `UPPER(column)` on every row.

```sql
SELECT 'Microsoft' AS original, upper('Microsoft') AS upper_case,
       upper('12@tEsla') AS mixed, upper('ñandú') AS unicode;
--  original  | upper_case |  mixed   | unicode
-- -----------+------------+----------+--------
--  Microsoft | MICROSOFT  | 12@TESLA | ÑANDÚ
```

## UPPER on a column + case-insensitive search
```sql
DROP TABLE IF EXISTS company CASCADE;
CREATE TABLE company (code text, name text);
INSERT INTO company VALUES ('ab12', 'Infotech'), ('cd34', 'datasoft'), ('Ef56', 'CloudNine');

SELECT code, upper(code) AS code_upper FROM company ORDER BY code;
--  code | code_upper
-- ------+-----------
--  ab12 | AB12
--  cd34 | CD34
--  Ef56 | EF56

SELECT name FROM company WHERE upper(name) = upper('DATASOFT');
--    name
-- ----------
--  datasoft
```
In Postgres you can also write `name ILIKE 'datasoft'`. (my addition)

---
← [SQL LTRIM() Function](07-sql-ltrim-function.md) | [Section overview](README.md) · [Quick view](notes.md) | [SQL RTRIM() Function](09-sql-rtrim-function.md) →

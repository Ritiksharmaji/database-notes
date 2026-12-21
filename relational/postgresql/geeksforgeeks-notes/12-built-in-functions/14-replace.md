# REPLACE()
> Part of **Built-in Functions** (GeeksforGeeks PostgreSQL tutorial, section 12). Notes are in my own words.

**`REPLACE(string, from_substring, to_substring)`** returns a copy of `string` with **every** occurrence of `from_substring` swapped for `to_substring`.

Uses:
- Change text in query output **without changing the stored data**.
- **Clean and format** strings (remove dashes, fix spellings).
- Fix repeated text in many rows at once (with `UPDATE`).

## Syntax
```sql
-- no-run
REPLACE(string, from_substring, to_substring)
```
- `string` – the original text.
- `from_substring` – the text to look for.
- `to_substring` – the text to put in its place (use `''` to delete).

## Examples
```sql
-- Example 1: replace a word in a literal
SELECT REPLACE('Hello World', 'World', 'PostgreSQL') AS updated_text;
--     updated_text
-- ------------------
--  Hello PostgreSQL
```

```sql
-- Example 2: replace text in a column
DROP TABLE IF EXISTS courses CASCADE;
CREATE TABLE courses (
  course_id   int PRIMARY KEY,
  course_name varchar(100) NOT NULL,
  instructor  varchar(50)  NOT NULL
);
INSERT INTO courses VALUES
  (1, 'SQL Basics',       'Asha'),
  (2, 'SQL Joins Deep Dive', 'Ravi'),
  (3, 'SQL for Analysts',  'Neha');

SELECT course_name, REPLACE(course_name, 'SQL', 'PostgreSQL') AS updated_course
FROM courses ORDER BY course_id;
--      course_name     |       updated_course
-- ---------------------+----------------------------
--  SQL Basics          | PostgreSQL Basics
--  SQL Joins Deep Dive | PostgreSQL Joins Deep Dive
--  SQL for Analysts    | PostgreSQL for Analysts
```

```sql
-- Example 3: every occurrence is replaced
SELECT REPLACE('2026-03-07', '-', '/') AS formatted_date,
       REPLACE('98-200-11-111', '-', '') AS digits_only;
--  formatted_date | digits_only
-- ----------------+-------------
--  2026/03/07     | 9820011111
```

## Changing stored data with UPDATE (my addition)
`SELECT REPLACE(...)` only changes the output. To change the table, use it in `UPDATE`:
```sql
DROP TABLE IF EXISTS courses CASCADE;
CREATE TABLE courses (course_id int PRIMARY KEY, course_name text);
INSERT INTO courses VALUES (1, 'SQL Basics'), (2, 'Intro to Python'), (3, 'SQL for Analysts');

UPDATE courses
SET course_name = REPLACE(course_name, 'SQL', 'PostgreSQL')
WHERE course_name LIKE '%SQL%'
RETURNING course_id, course_name;
--  course_id |       course_name
-- -----------+-------------------------
--          1 | PostgreSQL Basics
--          3 | PostgreSQL for Analysts
```

## Case sensitivity, regexp_replace, translate (my addition)
`REPLACE` is **case-sensitive**. For patterns or case-insensitive replacement use **`regexp_replace`**; for one-character-to-one-character swaps use **`translate`**.
```sql
SELECT REPLACE('sql, SQL, Sql', 'SQL', 'PG')                  AS replace_cs,
       regexp_replace('sql, SQL, Sql', 'sql', 'PG', 'gi')     AS regexp_ci,
       regexp_replace('Phone: 98-200 11 111', '[^0-9]', '', 'g') AS only_digits,
       translate('2026-03-07', '-', '.')                       AS translated;
--    replace_cs   | regexp_ci  | only_digits |  translated
-- ----------------+------------+-------------+--------------
--  sql, PG, Sql   | PG, PG, PG | 9820011111  | 2026.03.07
```
In `regexp_replace`, flag **`g`** = all matches (default is only the first), **`i`** = ignore case.

**One line to remember:** `REPLACE(s, from, to)` swaps every exact (case-sensitive) match; use `regexp_replace` for patterns.

---
← [LOWER()](13-lower.md) | [Section overview](README.md) · [Quick view](notes.md) | [Aggregate FILTER clause (my addition)](15-aggregate-filter-clause.md) →

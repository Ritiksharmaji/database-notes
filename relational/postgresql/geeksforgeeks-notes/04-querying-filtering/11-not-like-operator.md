# NOT LIKE Operator
> Part of **Querying and Filtering Data** (GeeksforGeeks PostgreSQL tutorial, section 4). Notes are in my own words.

**NOT LIKE** keeps the rows whose value does **not** match the pattern. It is the opposite of LIKE and uses the same wildcards:
- `%` - zero or more characters.
- `_` - exactly one character.

Key points:
- Normally used in the **WHERE** clause.
- Can be combined with **ORDER BY** and **LIMIT**.

## Syntax
```sql
-- no-run
SELECT column_1, column_2, ...
FROM   table_name
WHERE  column_name NOT LIKE pattern;
```
- `column_1, column_2, ...` - columns to return.
- `table_name` - the table.
- `column_name` - the column tested.
- `pattern` - the wildcard pattern to **exclude**.

## Examples
```sql
DROP TABLE IF EXISTS student CASCADE;
CREATE TABLE student (student_id int PRIMARY KEY, first_name text, course text);
INSERT INTO student VALUES
  (1, 'Jahnvi', 'Chemistry'),
  (2, 'Jatin',  'Physics'),
  (3, 'Meera',  'Commerce'),
  (4, 'Ananya', 'Biology'),
  (5, 'Alisha', 'Maths'),
  (6, 'Rohan',  'Physics'),
  (7, 'Manav',  'Computer Science'),
  (8, 'Kabir',  'Maths');

-- Example 1: first name does not start with 'J'
SELECT first_name FROM student WHERE first_name NOT LIKE 'J%';
--  first_name
-- ------------
--  Meera
--  Ananya
--  Alisha
--  Rohan
--  Manav
--  Kabir

-- Example 2: first name does not end with 'a'
SELECT first_name FROM student WHERE first_name NOT LIKE '%a';
--  first_name
-- ------------
--  Jahnvi
--  Jatin
--  Rohan
--  Manav
--  Kabir

-- Example 3: first name does not contain 'li'
SELECT first_name FROM student WHERE first_name NOT LIKE '%li%';
--  first_name
-- ------------
--  Jahnvi
--  Jatin
--  Meera
--  Ananya
--  Rohan
--  Manav
--  Kabir

-- Example 4: course does not start with 'C'
SELECT first_name, course FROM student WHERE course NOT LIKE 'C%';
--  first_name | course
-- ------------+---------
--  Jatin      | Physics
--  Ananya     | Biology
--  Alisha     | Maths
--  Rohan      | Physics
--  Kabir      | Maths

-- Example 5: (LIKE, for contrast) starts with 'J' AND the 3rd letter is 'h'
SELECT first_name FROM student WHERE first_name LIKE 'J_h%';
--  first_name
-- ------------
--  Jahnvi
-- ...and its NOT LIKE version
SELECT first_name FROM student WHERE first_name NOT LIKE 'J_h%' AND first_name LIKE 'J%';
--  first_name
-- ------------
--  Jatin

-- Example 6: NOT LIKE + ORDER BY - names not starting with 'M', sorted A to Z
SELECT first_name FROM student WHERE first_name NOT LIKE 'M%' ORDER BY first_name;
--  first_name
-- ------------
--  Alisha
--  Ananya
--  Jahnvi
--  Jatin
--  Kabir
--  Rohan
```

How `'J_h%'` is read:
```
J        _          h         %
'J'      any one    'h'       anything after
Jahnvi:  J  a  h  nvi   -> match
Jatin:   J  a  t  ...   -> 3rd letter is t, no match
```

## NOT LIKE and NULL (my addition)
`NULL NOT LIKE 'x%'` is **NULL**, not TRUE, so rows with a NULL value are **dropped** by both LIKE and NOT LIKE. Add `OR col IS NULL` if you want them.

```sql
DROP TABLE IF EXISTS student CASCADE;
CREATE TABLE student (student_id int PRIMARY KEY, first_name text);
INSERT INTO student VALUES (1, 'Jatin'), (2, 'Meera'), (3, NULL);

SELECT student_id FROM student WHERE first_name NOT LIKE 'J%';
--  student_id
-- ------------
--           2

SELECT student_id FROM student WHERE first_name NOT LIKE 'J%' OR first_name IS NULL;
--  student_id
-- ------------
--           2
--           3

-- NOT ILIKE ignores case (Postgres)
SELECT student_id FROM student WHERE first_name NOT ILIKE 'j%';
--  student_id
-- ------------
--           2
```

One line to remember: NOT LIKE removes pattern matches, but it also silently drops NULLs.

---
← [LIKE Operator](10-like-operator.md) | [Section overview](README.md) · [Quick view](notes.md) | [BETWEEN Operator](12-between-operator.md) →

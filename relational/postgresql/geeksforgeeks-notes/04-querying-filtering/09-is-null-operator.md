# IS NULL Operator
> Part of **Querying and Filtering Data** (GeeksforGeeks PostgreSQL tutorial, section 4). Notes are in my own words.

**NULL** means **missing / unknown / not applicable**. It is **not** the same as an empty string `''` and **not** the same as `0`.

**IS NULL** finds rows where a column holds NULL. **IS NOT NULL** finds rows where it has a value.

Key points:
- Used in **WHERE** to filter NULLs.
- The usual way to find **missing or incomplete data**.

## Syntax
```sql
-- no-run
SELECT column_1, column_2, ...
FROM   table_name
WHERE  column_name IS NULL;       -- or IS NOT NULL
```
- `column_name` - the column checked for NULL.

## Examples
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (
  emp_id         int PRIMARY KEY,
  employee_name  text,
  department     text,
  email          text
);
INSERT INTO employees VALUES
  (1, 'Asha',  'IT',    'asha@corp.in'),
  (2, 'Ravi',  'IT',    NULL),
  (3, 'Neha',  'HR',    NULL),
  (4, 'Karan', 'Sales', 'karan@corp.in'),
  (5, 'Diya',  'IT',    NULL),
  (6, 'Arjun', 'HR',    '');            -- empty string, NOT null

-- Example 1: employees with no email
SELECT * FROM employees WHERE email IS NULL;
--  emp_id | employee_name | department | email
-- --------+---------------+------------+--------
--       2 | Ravi          | IT         | (null)
--       3 | Neha          | HR         | (null)
--       5 | Diya          | IT         | (null)

-- Example 2: how many have no email
SELECT COUNT(*) AS null_emails FROM employees WHERE email IS NULL;
--  null_emails
-- -------------
--            3

-- Example 3: combine with another condition
SELECT employee_name, department FROM employees WHERE department = 'IT' AND email IS NULL;
--  employee_name | department
-- ---------------+------------
--  Ravi          | IT
--  Diya          | IT

-- IS NOT NULL: Arjun's '' counts as a value
SELECT employee_name, email FROM employees WHERE email IS NOT NULL;
--  employee_name |     email
-- ---------------+---------------
--  Asha          | asha@corp.in
--  Karan         | karan@corp.in
--  Arjun         |
```

## Why `= NULL` does not work (my addition)
Any comparison with NULL (`=`, `<>`, `>`, ...) gives **NULL (unknown)**, never TRUE. WHERE keeps only TRUE rows, so `email = NULL` matches nothing.

```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (emp_id int PRIMARY KEY, email text);
INSERT INTO employees VALUES (1, 'asha@corp.in'), (2, NULL), (3, '');

SELECT count(*) AS wrong_way FROM employees WHERE email = NULL;
--  wrong_way
-- -----------
--          0

SELECT NULL IS NULL AS a, '' IS NULL AS b, 0 IS NULL AS c, (NULL = NULL) IS NULL AS d;
--  a | b | c | d
-- ---+---+---+---
--  t | f | f | t

-- COUNT(*) counts rows, COUNT(col) skips NULLs
SELECT count(*) AS all_rows, count(email) AS with_email FROM employees;
--  all_rows | with_email
-- ----------+------------
--         3 |          2

-- show a default instead of NULL
SELECT emp_id, COALESCE(email, 'no email') AS email FROM employees ORDER BY emp_id;
--  emp_id |    email
-- --------+--------------
--       1 | asha@corp.in
--       2 | no email
--       3 |
```

## IS DISTINCT FROM: NULL-safe comparison (my addition)
`a IS DISTINCT FROM b` works like `<>` but treats two NULLs as **equal** and NULL vs a value as **different**. It always returns TRUE or FALSE, never NULL.

```sql
SELECT (NULL <> 5)                     AS plain_not_equal,
       (NULL IS DISTINCT FROM 5)        AS distinct_5,
       (NULL IS DISTINCT FROM NULL)     AS distinct_null,
       (NULL IS NOT DISTINCT FROM NULL) AS same_null;
--  plain_not_equal | distinct_5 | distinct_null | same_null
-- -----------------+------------+---------------+-----------
--  (null)          | t          | f             | t
```

One line to remember: test NULL with IS NULL / IS NOT NULL, never with = or <>.

---
← [IN Operator](08-in-operator.md) | [Section overview](README.md) · [Quick view](notes.md) | [LIKE Operator](10-like-operator.md) →

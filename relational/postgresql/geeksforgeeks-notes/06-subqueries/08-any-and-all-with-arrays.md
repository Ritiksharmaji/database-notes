# ANY and ALL with arrays (my addition)
> Part of **Subqueries** (GeeksforGeeks PostgreSQL tutorial, section 6). Notes are in my own words.

Postgres has real **array** columns (`int[]`, `text[]`). `ANY` and `ALL` work directly on them, which makes "is this value in the list?" easy, and lets an app send a whole list as **one parameter**.

## Checking values inside an array column
```sql
DROP TABLE IF EXISTS posts CASCADE;
DROP TABLE IF EXISTS exam_scores CASCADE;
CREATE TABLE posts (post_id int PRIMARY KEY, title text, tags text[]);
CREATE TABLE exam_scores (student text PRIMARY KEY, scores int[]);
INSERT INTO posts VALUES
  (1, 'Intro to joins',   ARRAY['sql', 'postgres']),
  (2, 'React hooks',      ARRAY['react', 'js']),
  (3, 'Window functions', ARRAY['sql', 'analytics']),
  (4, 'Node streams',     ARRAY['js', 'node']);
INSERT INTO exam_scores VALUES
  ('Asha', ARRAY[72, 85, 90]),
  ('Ravi', ARRAY[35, 60, 58]),
  ('Neha', ARRAY[40, 41, 99]);

-- posts tagged 'sql'
SELECT title FROM posts WHERE 'sql' = ANY (tags) ORDER BY post_id;
--       title
-- ------------------
--  Intro to joins
--  Window functions

-- posts with no 'js' tag
SELECT title FROM posts WHERE 'js' <> ALL (tags) ORDER BY post_id;
--       title
-- ------------------
--  Intro to joins
--  Window functions

-- array operators: && = "share at least one element", @> = "contains all of"
SELECT title FROM posts WHERE tags && ARRAY['js', 'analytics'] ORDER BY post_id;
--       title
-- ------------------
--  React hooks
--  Window functions
--  Node streams
SELECT title FROM posts WHERE tags @> ARRAY['js', 'node'];
--     title
-- --------------
--  Node streams

-- students who scored at least 40 in EVERY exam
SELECT student FROM exam_scores WHERE 40 <= ALL (scores) ORDER BY student;
--  student
-- ---------
--  Asha
--  Neha
```
Note the order: the single value goes on the **left**, `ANY(array)` / `ALL(array)` on the **right**. `tags = ANY('sql')` is wrong.

## Passing a list as one parameter
In application code (JDBC, node-postgres, psycopg), `WHERE id IN ($1)` cannot take a list. `WHERE id = ANY($1)` with an array parameter can. `PREPARE` lets you try this in psql:

```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (emp_id int PRIMARY KEY, employee_name text);
INSERT INTO employees VALUES (1, 'Asha'), (2, 'Ravi'), (3, 'Neha'), (4, 'Karan');

PREPARE find_emps(int[]) AS
  SELECT employee_name FROM employees WHERE emp_id = ANY ($1) ORDER BY emp_id;

EXECUTE find_emps(ARRAY[1, 3]);
--  employee_name
-- ---------------
--  Asha
--  Neha

EXECUTE find_emps('{2,4}');          -- array literal in text form
--  employee_name
-- ---------------
--  Ravi
--  Karan

DEALLOCATE find_emps;
```

## Building an array from rows, NULLs and empty arrays
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (emp_id int PRIMARY KEY, employee_name text, department text, salary int);
INSERT INTO employees VALUES (1, 'Asha', 'IT', 85000), (2, 'Ravi', 'IT', 62000), (3, 'Neha', 'HR', 48000);

-- ARRAY_AGG turns rows into one array per group
SELECT department, ARRAY_AGG(employee_name ORDER BY employee_name) AS people
FROM employees GROUP BY department ORDER BY department;
--  department |   people
-- ------------+-------------
--  HR         | {Neha}
--  IT         | {Asha,Ravi}

-- ARRAY(subquery) turns a subquery into an array, then ANY tests it
SELECT 62000 = ANY (ARRAY(SELECT salary FROM employees WHERE department = 'IT')) AS in_it;
--  in_it
-- -------
--  t

-- NULL inside the array: a definite match still wins, otherwise the answer is NULL
SELECT 1 = ANY (ARRAY[1, NULL])  AS found,
       5 = ANY (ARRAY[1, NULL])  AS unknown,
       5 <> ALL (ARRAY[1, NULL]) AS also_unknown,
       5 = ANY ('{}'::int[])     AS empty_any,
       5 > ALL ('{}'::int[])     AS empty_all;
--  found | unknown | also_unknown | empty_any | empty_all
-- -------+---------+--------------+-----------+-----------
--  t     | (null)  | (null)       | f         | t
```

In short: `value = ANY(array)` is Postgres's "IN for arrays"; `value op ALL(array)` checks every element; the same NULL and empty-set rules apply as with subqueries.

---
← [ALL Operator](07-all-operator.md) | [Section overview](README.md) · [Quick view](notes.md) | [LATERAL subqueries (my addition)](09-lateral-subqueries.md) →

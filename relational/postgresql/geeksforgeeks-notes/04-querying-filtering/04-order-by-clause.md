# ORDER BY Clause
> Part of **Querying and Filtering Data** (GeeksforGeeks PostgreSQL tutorial, section 4). Notes are in my own words.

**ORDER BY** sorts the result by one or more columns or expressions. The default direction is **ascending** (`ASC`, small to big, A to Z, old to new). Use `DESC` for the reverse.

Key points:
- Sorts **numbers**, **text** and **dates**.
- Works together with **WHERE**, **LIMIT** and **OFFSET**.
- **Without ORDER BY, the row order is not guaranteed** (my addition). It can change after updates or with a different plan.

## Syntax
```sql
-- no-run
SELECT column_1, column_2, ...
FROM   table_name
ORDER BY sort_col_1 [ASC | DESC], sort_col_2 [ASC | DESC], ...;
```
- `column_1, column_2, ...` - columns to return.
- `table_name` - the table.
- `ORDER BY` - the columns that decide the order (the first one wins, the next ones break ties).
- `ASC` - optional, ascending, the default.
- `DESC` - optional, descending.

## Examples
```sql
DROP TABLE IF EXISTS student CASCADE;
CREATE TABLE student (
  student_id  int PRIMARY KEY,
  first_name  text,
  last_name   text,
  course      text,
  age         int
);
INSERT INTO student VALUES
  (101, 'Asha',  'Verma', 'CS',        21),
  (102, 'Ravi',  'Kumar', 'Maths',     20),
  (103, 'Neha',  'Singh', 'Physics',   23),
  (104, 'Karan', 'Mehta', 'CS',        21),
  (105, 'Diya',  'Shah',  'Chemistry', 22);

-- Example 1: youngest first (ASC is the default)
SELECT first_name, age FROM student ORDER BY age;
--  first_name | age
-- ------------+-----
--  Ravi       |  20
--  Asha       |  21
--  Karan      |  21
--  Diya       |  22
--  Neha       |  23

-- Example 2: oldest first
SELECT first_name, age FROM student ORDER BY age DESC;
--  first_name | age
-- ------------+-----
--  Neha       |  23
--  Diya       |  22
--  Asha       |  21
--  Karan      |  21
--  Ravi       |  20

-- Example 3: two columns - age, then first_name breaks the tie between Asha and Karan
SELECT first_name, age FROM student ORDER BY age ASC, first_name ASC;
--  first_name | age
-- ------------+-----
--  Ravi       |  20
--  Asha       |  21
--  Karan      |  21
--  Diya       |  22
--  Neha       |  23

-- Example 4: filter first (WHERE), then sort
SELECT first_name, age FROM student WHERE age > 20 ORDER BY age;
--  first_name | age
-- ------------+-----
--  Asha       |  21
--  Karan      |  21
--  Diya       |  22
--  Neha       |  23

-- Example 5: sort, then keep only the top 2 (the two oldest)
SELECT first_name, age FROM student ORDER BY age DESC LIMIT 2;
--  first_name | age
-- ------------+-----
--  Neha       |  23
--  Diya       |  22
```
In Examples 1, 2 and 4, Asha and Karan have the **same age**, so their order between each other is **not promised**. Example 3 adds a second sort column to make the order fixed. Always add a tie-breaker (often the primary key) when the order matters.

## NULLS FIRST / NULLS LAST (my addition)
Postgres treats NULL as **bigger than every value** when sorting:
- `ASC` puts NULLs **last** by default.
- `DESC` puts NULLs **first** by default.

You can change this with `NULLS FIRST` or `NULLS LAST`.

```sql
DROP TABLE IF EXISTS student CASCADE;
CREATE TABLE student (student_id int PRIMARY KEY, first_name text, age int);
INSERT INTO student VALUES (1, 'Asha', 21), (2, 'Ravi', NULL), (3, 'Neha', 23), (4, 'Karan', 19);

SELECT first_name, age FROM student ORDER BY age DESC;               -- NULL comes first
--  first_name |  age
-- ------------+--------
--  Ravi       | (null)
--  Neha       |     23
--  Asha       |     21
--  Karan      |     19

SELECT first_name, age FROM student ORDER BY age DESC NULLS LAST;    -- push NULL to the end
--  first_name |  age
-- ------------+--------
--  Neha       |     23
--  Asha       |     21
--  Karan      |     19
--  Ravi       | (null)

SELECT first_name, age FROM student ORDER BY age NULLS FIRST;        -- ASC, NULL on top
--  first_name |  age
-- ------------+--------
--  Ravi       | (null)
--  Karan      |     19
--  Asha       |     21
--  Neha       |     23
```

## Sorting by an expression, an alias or a position (my addition)
```sql
DROP TABLE IF EXISTS student CASCADE;
CREATE TABLE student (student_id int PRIMARY KEY, first_name text, age int);
INSERT INTO student VALUES (1, 'Asha', 21), (2, 'Ravi', 20), (3, 'Meenakshi', 23), (4, 'Om', 19);

-- by an expression
SELECT first_name FROM student ORDER BY length(first_name), first_name;
--  first_name
-- ------------
--  Om
--  Asha
--  Ravi
--  Meenakshi

-- by a SELECT alias (allowed: ORDER BY runs after SELECT)
SELECT first_name, age + 1 AS age_next_year FROM student ORDER BY age_next_year DESC;
--  first_name | age_next_year
-- ------------+---------------
--  Meenakshi  |            24
--  Asha       |            22
--  Ravi       |            21
--  Om         |            20

-- by column position (2 = second column in the SELECT list); quick, but fragile
SELECT first_name, age FROM student ORDER BY 2;
--  first_name | age
-- ------------+-----
--  Om         |  19
--  Ravi       |  20
--  Asha       |  21
--  Meenakshi  |  23
```

One line to remember: ORDER BY is the only way to get a guaranteed order; add a tie-breaker column and decide where NULLs go.

---
← [WHERE Clause](03-where-clause.md) | [Section overview](README.md) · [Quick view](notes.md) | [GROUP BY Clause](05-group-by-clause.md) →

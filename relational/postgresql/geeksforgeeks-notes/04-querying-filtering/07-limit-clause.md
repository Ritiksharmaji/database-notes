# LIMIT Clause
> Part of **Querying and Filtering Data** (GeeksforGeeks PostgreSQL tutorial, section 4). Notes are in my own words.

**LIMIT n** returns **at most n rows**. It keeps big results small and fast to send.

Key points:
1. Often used with **ORDER BY** to get the **top** or **bottom** rows.
2. Makes queries lighter because fewer rows are returned.
3. With **OFFSET** it gives **pagination** (page 1, page 2, ...).

## Syntax
```sql
-- no-run
SELECT column_1, column_2, ...
FROM   table_name
[ORDER BY ...]
LIMIT  row_count          -- maximum number of rows to return
[OFFSET skip_count];      -- rows to skip first
```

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
  (101, 'Asha',  'Verma', 'CS',        20),
  (102, 'Ravi',  'Kumar', 'Maths',     22),
  (103, 'Neha',  'Singh', 'Physics',   21),
  (104, 'Karan', 'Mehta', 'Chemistry', 23),
  (105, 'Diya',  'Shah',  'Biology',   22),
  (106, 'Arjun', 'Nair',  'CS',        19);

-- Example 1: just the first three rows (no ORDER BY = no promise which three)
SELECT student_id, first_name FROM student LIMIT 3;
--  student_id | first_name
-- ------------+------------
--         101 | Asha
--         102 | Ravi
--         103 | Neha

-- Example 2: the two oldest students (student_id breaks the tie between Ravi and Diya)
SELECT first_name, age FROM student ORDER BY age DESC, student_id LIMIT 2;
--  first_name | age
-- ------------+-----
--  Karan      |  23
--  Ravi       |  22

-- Example 3: filter, then limit
SELECT first_name, age FROM student WHERE age > 20 ORDER BY student_id LIMIT 2;
--  first_name | age
-- ------------+-----
--  Ravi       |  22
--  Neha       |  21

-- Example 4: OFFSET - skip 2 rows, then take 2 (this is "page 2" with 2 rows per page)
SELECT student_id, first_name FROM student ORDER BY student_id LIMIT 2 OFFSET 2;
--  student_id | first_name
-- ------------+------------
--         103 | Neha
--         104 | Karan

-- Example 5: the youngest student
SELECT first_name, age FROM student ORDER BY age LIMIT 1;
--  first_name | age
-- ------------+-----
--  Arjun      |  19
```

## Pagination formula (my addition)
```
page size = s, page number = p (starting at 1)
LIMIT s OFFSET (p - 1) * s

p=1 -> rows 1..s        p=2 -> rows s+1..2s        p=3 -> rows 2s+1..3s
```
Postgres still **reads and throws away** the skipped rows, so `OFFSET 100000` is slow. For deep pages, use **keyset pagination**: remember the last id you showed and ask `WHERE student_id > last_id ORDER BY student_id LIMIT s`.

## FETCH FIRST ... ROWS ONLY and WITH TIES (my addition)
`LIMIT` is not in the SQL standard. The standard form is `FETCH FIRST n ROWS ONLY`, and Postgres supports both. The standard form has one extra power: **`WITH TIES`** also returns every row that **ties** with the last row (it needs an `ORDER BY`).

```sql
DROP TABLE IF EXISTS student CASCADE;
CREATE TABLE student (student_id int PRIMARY KEY, first_name text, age int);
INSERT INTO student VALUES
  (101, 'Asha', 20), (102, 'Ravi', 22), (103, 'Neha', 21),
  (104, 'Karan', 23), (105, 'Diya', 22), (106, 'Arjun', 19);

-- same as LIMIT 2
SELECT first_name, age FROM student ORDER BY age DESC, student_id
FETCH FIRST 2 ROWS ONLY;
--  first_name | age
-- ------------+-----
--  Karan      |  23
--  Ravi       |  22

-- WITH TIES: Diya has the same age as Ravi (the 2nd row), so she comes too
SELECT first_name, age FROM student ORDER BY age DESC
FETCH FIRST 2 ROWS WITH TIES;
--  first_name | age
-- ------------+-----
--  Karan      |  23
--  Ravi       |  22
--  Diya       |  22

-- OFFSET in the standard style
SELECT student_id, first_name FROM student ORDER BY student_id
OFFSET 4 ROWS FETCH NEXT 2 ROWS ONLY;
--  student_id | first_name
-- ------------+------------
--         105 | Diya
--         106 | Arjun
```

| Want | MySQL / Postgres | SQL Server | Standard / Postgres / Oracle 12c+ |
|---|---|---|---|
| First 5 rows | `LIMIT 5` | `TOP 5` | `FETCH FIRST 5 ROWS ONLY` |
| Skip 10, take 5 | `LIMIT 5 OFFSET 10` | `OFFSET 10 ROWS FETCH NEXT 5 ROWS ONLY` | `OFFSET 10 ROWS FETCH NEXT 5 ROWS ONLY` |
| Keep ties | - | `TOP 5 WITH TIES` | `FETCH FIRST 5 ROWS WITH TIES` |

Small extras: `LIMIT ALL` and `LIMIT NULL` mean "no limit".

One line to remember: LIMIT without ORDER BY gives "some" rows; with ORDER BY it gives the top rows; WITH TIES keeps the ties.

---
← [HAVING Clause](06-having-clause.md) | [Section overview](README.md) · [Quick view](notes.md) | [IN Operator](08-in-operator.md) →

# What is a Subquery
> Part of **SQL Subqueries** (GeeksforGeeks SQL tutorial, section 12). Notes are in my own words.

A **subquery** (also called an **inner query** or **nested query**) is a SELECT written **inside another SQL statement**. The statement around it is the **outer query**. The result of the inner query is used by the outer one.

We use subqueries to:
- **Filter** rows using a value or list that another query finds (e.g. "above the average").
- Do a **multi-step** question in **one statement**, instead of running two queries by hand.

## First example: students who scored above the class average
```sql
DROP TABLE IF EXISTS students CASCADE;
CREATE TABLE students (
    student_id INT PRIMARY KEY,
    name       TEXT,
    score      INT
);
INSERT INTO students VALUES
 (1, 'Asha', 82), (2, 'Ravi', 64), (3, 'Neha', 91), (4, 'Karan', 55), (5, 'Pooja', 73);

SELECT * FROM students
WHERE score > (SELECT AVG(score) FROM students)
ORDER BY student_id;
-- the inner query gives the average: (82+64+91+55+73)/5 = 73
-- result:
--  student_id | name | score
-- ------------+------+-------
--           1 | Asha |    82
--           3 | Neha |    91
```

How it runs:
1. The inner query `SELECT AVG(score) FROM students` returns **73**.
2. The outer query becomes `WHERE score > 73` and returns Asha and Neha.

## Syntax
The most common form (subquery in WHERE):

```sql
-- no-run
-- syntax template
SELECT column_name
FROM table_name
WHERE column_name operator (SELECT column_name
                            FROM table_name
                            WHERE condition);
```

Rules (some are my addition):
- A subquery is always written in **parentheses** `( )`.
- There is **no single fixed syntax**: a subquery can sit in **SELECT, FROM, WHERE and HAVING** (and inside INSERT / UPDATE / DELETE).
- A subquery in `FROM` **must have an alias** in most databases (PostgreSQL 16+ allows leaving it out, but always give one). (my addition)
- `ORDER BY` inside a subquery usually has no effect on the final order; sort in the **outer** query. (my addition)

---
[Section overview](README.md) · [Quick view](notes.md) | [Where a Subquery Can Go](02-where-a-subquery-can-go.md) →

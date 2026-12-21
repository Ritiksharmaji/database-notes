# string_agg and array_agg (my addition)
> Part of **Built-in Functions** (GeeksforGeeks PostgreSQL tutorial, section 12). Notes are in my own words.

Both are aggregates that **collect** a group's values instead of doing math.

| Function | Returns | Example result |
|---|---|---|
| `string_agg(expr, separator [ORDER BY ...])` | one `text` | `Asha, Neha, Ravi` |
| `array_agg(expr [ORDER BY ...])` | a Postgres **array** | `{Asha,Neha,Ravi}` |

```sql
DROP TABLE IF EXISTS enrollments CASCADE;
CREATE TABLE enrollments (student text, course text);
INSERT INTO enrollments VALUES
  ('Ravi', 'DBMS'), ('Asha', 'DBMS'), ('Neha', 'DBMS'),
  ('Asha', 'Java'), ('Karan', 'Java'), ('Asha', 'DBMS');   -- duplicate row

SELECT course,
       string_agg(student, ', ' ORDER BY student)          AS students_text,
       string_agg(DISTINCT student, ', ' ORDER BY student) AS distinct_text,
       array_agg(DISTINCT student ORDER BY student)        AS students_array
FROM enrollments
GROUP BY course ORDER BY course;
--  course |     students_text      |  distinct_text   |  students_array
-- --------+------------------------+------------------+------------------
--  DBMS   | Asha, Asha, Neha, Ravi | Asha, Neha, Ravi | {Asha,Neha,Ravi}
--  Java   | Asha, Karan            | Asha, Karan      | {Asha,Karan}

-- arrays can be used further: size, first element, membership
SELECT course,
       cardinality(array_agg(DISTINCT student))          AS how_many,
       (array_agg(student ORDER BY student))[1]          AS first_alpha,
       'Neha' = ANY (array_agg(student))                 AS has_neha
FROM enrollments
GROUP BY course ORDER BY course;
--  course | how_many | first_alpha | has_neha
-- --------+----------+-------------+----------
--  DBMS   |        3 | Asha        | t
--  Java   |        2 | Asha        | f
```
With `DISTINCT`, the `ORDER BY` inside the aggregate must use the same expression as the argument.

---
← [Aggregate FILTER clause (my addition)](15-aggregate-filter-clause.md) | [Section overview](README.md) · [Quick view](notes.md) | [date_trunc and age() (my addition)](17-date-trunc-and-age.md) →

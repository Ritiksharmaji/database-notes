# Pivot and Unpivot
> Part of **Miscellaneous SQL Topics** (GeeksforGeeks SQL tutorial, section 14). Notes are in my own words.


**Pivot** and **unpivot** change the **shape** of a result. They swap rows and columns so a report is easier to read.

| Operation | What it does | Typical use |
|---|---|---|
| **Pivot** | turns **row values** into **columns** | a report: one column per category / month |
| **Unpivot** | turns **columns** back into **rows** | normalising a wide spreadsheet-like table |

```
Before pivot (long)            After pivot (wide)
student  subject  marks        student  maths  science
Asha     maths    80     -->   Asha     80     70
Asha     science  70           Ravi     65     90
Ravi     maths    65
Ravi     science  90
```

## Pivot

A pivot needs three things:
1. A **grouping column** (stays as a row label) — e.g. `student`.
2. A **pivot column** whose distinct values become new columns — e.g. `subject`.
3. An **aggregate** for the cell value — `SUM`, `COUNT`, `AVG`, `MAX` ...

SQL Server and Oracle have a `PIVOT` keyword:

```sql
-- no-run
-- SQL Server / Oracle syntax (not in PostgreSQL)
SELECT student, [maths], [science]
FROM (SELECT student, subject, marks FROM results) AS src
PIVOT (
    SUM(marks)                       -- aggregate + value column
    FOR subject IN ([maths], [science])  -- pivot column + list of values
) AS pvt;
```

PostgreSQL has **no `PIVOT` keyword**. The normal way is **conditional aggregation**: one `SUM(...) FILTER (WHERE ...)` (or `SUM(CASE WHEN ...)`) per wanted column.

```sql
DROP TABLE IF EXISTS course_sales CASCADE;
CREATE TABLE course_sales (
    course   text,
    category text,
    price    int
);
INSERT INTO course_sales VALUES
  ('SQL Basics',   'programming', 500),
  ('SQL Basics',   'interview',   300),
  ('Java Core',    'programming', 800),
  ('Java Core',    'programming', 200),
  ('DSA Sprint',   'interview',   700);

-- Way 1: FILTER (Postgres-style, clean)
SELECT course,
       COALESCE(SUM(price) FILTER (WHERE category = 'programming'), 0) AS programming,
       COALESCE(SUM(price) FILTER (WHERE category = 'interview'),   0) AS interview
FROM course_sales
GROUP BY course
ORDER BY course;
--   course    | programming | interview
-- ------------+-------------+-----------
--  DSA Sprint |           0 |       700
--  Java Core  |        1000 |         0
--  SQL Basics |         500 |       300

-- Way 2: CASE inside SUM (works in every database)
SELECT course,
       SUM(CASE WHEN category = 'programming' THEN price ELSE 0 END) AS programming,
       SUM(CASE WHEN category = 'interview'   THEN price ELSE 0 END) AS interview
FROM course_sales
GROUP BY course
ORDER BY course;
-- same result as Way 1
```

Key points:
- Each distinct category value became **its own column**.
- `SUM` combined the two `Java Core / programming` rows into one cell (1000).

### crosstab() from the tablefunc extension (my addition)

Postgres ships an optional extension, **tablefunc**, with a `crosstab()` function. You give it a query that returns `(row_name, category, value)` sorted, and you must list the output columns and their types.

```sql
CREATE EXTENSION IF NOT EXISTS tablefunc;
DROP TABLE IF EXISTS course_sales CASCADE;
CREATE TABLE course_sales (course text, category text, price int);
INSERT INTO course_sales VALUES
  ('SQL Basics','programming',500), ('SQL Basics','interview',300),
  ('Java Core','programming',800),  ('Java Core','programming',200),
  ('DSA Sprint','interview',700);

SELECT *
FROM crosstab(
  $$ SELECT course, category, SUM(price)::int
     FROM course_sales GROUP BY course, category ORDER BY 1, 2 $$,
  $$ VALUES ('programming'), ('interview') $$      -- fixed list of categories
) AS ct(course text, programming int, interview int);
--    course   | programming | interview
-- ------------+-------------+-----------
--  DSA Sprint |             |       700
--  Java Core  |        1000 |
--  SQL Basics |         500 |       300
```

Missing cells come back as **NULL** (not 0). Use the two-argument form (with the category list) so values land in the right column even when some are missing.

## Unpivot

**Unpivot** does the reverse: several columns become **(name, value)** rows.

Important: if the pivot **aggregated** data (like the two Java rows summed to 1000), the unpivot cannot bring back the original detail rows. You get the totals, not the originals.

```sql
-- no-run
-- SQL Server / Oracle syntax (not in PostgreSQL)
SELECT course, category, price
FROM course_totals
UNPIVOT (
    price FOR category IN (programming, interview)
) AS unpvt;
```

In PostgreSQL use **`CROSS JOIN LATERAL (VALUES ...)`** or **`unnest()`** of two arrays.

```sql
DROP TABLE IF EXISTS course_totals CASCADE;
CREATE TABLE course_totals (course text, programming int, interview int);
INSERT INTO course_totals VALUES
  ('DSA Sprint', 0, 700),
  ('Java Core', 1000, 0),
  ('SQL Basics', 500, 300);

-- Way 1: LATERAL VALUES — one output row per listed column
SELECT t.course, v.category, v.price
FROM course_totals t
CROSS JOIN LATERAL (VALUES
    ('programming', t.programming),
    ('interview',   t.interview)
) AS v(category, price)
WHERE v.price > 0                 -- drop empty cells, like UNPIVOT drops NULLs
ORDER BY t.course, v.category;
--    course   |  category   | price
-- ------------+-------------+-------
--  DSA Sprint | interview   |   700
--  Java Core  | programming |  1000
--  SQL Basics | interview   |   300
--  SQL Basics | programming |   500

-- Way 2: unnest two arrays side by side
SELECT course,
       unnest(ARRAY['programming', 'interview'])  AS category,
       unnest(ARRAY[programming, interview])      AS price
FROM course_totals
WHERE course = 'SQL Basics';
--    course   |  category   | price
-- ------------+-------------+-------
--  SQL Basics | programming |   500
--  SQL Basics | interview   |   300
```

**In short:** Pivot = rows → columns with an aggregate. Unpivot = columns → rows. Postgres has no keyword for either: use `FILTER`/`CASE` (or `crosstab`) to pivot and `LATERAL VALUES`/`unnest` to unpivot.

---
[Section overview](README.md) · [Quick view](notes.md) | [Triggers](02-triggers.md) →

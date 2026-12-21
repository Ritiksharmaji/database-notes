# FULL OUTER JOIN
> Part of **Joins and Schemas** (GeeksforGeeks PostgreSQL tutorial, section 10). Notes are in my own words.


A **FULL OUTER JOIN** joins on a common column and returns:
- every **matched** pair as one combined row,
- every **unmatched left** row (right columns NULL),
- every **unmatched right** row (left columns NULL).

```
     staff                     assignments
   +-------+              +----------------+
   | Asha  |----match-----| Website revamp |
   | Ravi  |----match-----| Exam portal    |
   | Neha  |   (none)     |                |
   |       |   (none)     | Library app    |  <- nobody assigned
   +-------+              +----------------+

   FULL OUTER JOIN keeps all four lines.
```

```sql
-- no-run
-- syntax template
SELECT t1.col_1, t1.col_2, t2.col_1
FROM table_1 t1
FULL OUTER JOIN table_2 t2
    ON t1.matching_column = t2.matching_column;
```

| Part | Meaning |
|---|---|
| `table_1` | Left table (all its rows are kept) |
| `table_2` | Right table (all its rows are kept too) |
| `matching_column` | Column used to pair the rows |

## Example: all staff and all projects

```sql
DROP TABLE IF EXISTS projects CASCADE;
DROP TABLE IF EXISTS staff CASCADE;

CREATE TABLE staff (staff_id INT PRIMARY KEY, staff_name TEXT);
CREATE TABLE projects (project_id INT PRIMARY KEY, project_name TEXT, staff_id INT);

INSERT INTO staff VALUES (1, 'Asha'), (2, 'Ravi'), (3, 'Neha');
INSERT INTO projects VALUES
    (100, 'Website revamp', 1),
    (101, 'Exam portal',    2),
    (102, 'Library app',    NULL);   -- not assigned yet

SELECT s.staff_name, p.project_name
FROM staff s
FULL OUTER JOIN projects p ON s.staff_id = p.staff_id
ORDER BY s.staff_id NULLS LAST;
-- result:
--  staff_name |  project_name
-- ------------+----------------
--  Asha       | Website revamp
--  Ravi       | Exam portal
--  Neha       |
--             | Library app
```

## FULL OUTER JOIN with WHERE: only the unmatched rows

```sql
DROP TABLE IF EXISTS projects CASCADE;
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (staff_id INT PRIMARY KEY, staff_name TEXT);
CREATE TABLE projects (project_id INT PRIMARY KEY, project_name TEXT, staff_id INT);
INSERT INTO staff VALUES (1, 'Asha'), (2, 'Ravi'), (3, 'Neha');
INSERT INTO projects VALUES (100, 'Website revamp', 1), (101, 'Exam portal', 2), (102, 'Library app', NULL);

SELECT s.staff_name, p.project_name
FROM staff s
FULL OUTER JOIN projects p ON s.staff_id = p.staff_id
WHERE s.staff_id IS NULL        -- project with no staff
   OR p.project_id IS NULL      -- staff with no project
ORDER BY s.staff_name NULLS LAST;
-- result:
--  staff_name | project_name
-- ------------+--------------
--  Neha       |
--             | Library app
```

Tip (my addition): test the right table's **primary key** (`p.project_id IS NULL`), not its FK column. The FK column can be NULL even on a real row (like Library app's `staff_id`), which would give wrong answers in other queries.

(my addition) `COALESCE` is handy to label the gaps:

```sql
DROP TABLE IF EXISTS projects CASCADE;
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (staff_id INT PRIMARY KEY, staff_name TEXT);
CREATE TABLE projects (project_id INT PRIMARY KEY, project_name TEXT, staff_id INT);
INSERT INTO staff VALUES (1, 'Asha'), (2, 'Ravi'), (3, 'Neha');
INSERT INTO projects VALUES (100, 'Website revamp', 1), (101, 'Exam portal', 2), (102, 'Library app', NULL);

SELECT coalesce(s.staff_name, '-- unassigned --') AS staff,
       coalesce(p.project_name, '-- free --')    AS project
FROM staff s
FULL JOIN projects p ON s.staff_id = p.staff_id
ORDER BY s.staff_id NULLS LAST;
-- result:
--       staff       |    project
-- ------------------+----------------
--  Asha             | Website revamp
--  Ravi             | Exam portal
--  Neha             | -- free --
--  -- unassigned -- | Library app
```

**In short:** FULL OUTER JOIN = "show me everything from both sides, matched where possible"; add `WHERE a.pk IS NULL OR b.pk IS NULL` to see only the leftovers.

---

---
← [INNER JOIN](03-inner-join.md) | [Section overview](README.md) · [Quick view](notes.md) | [SELF JOIN](05-self-join.md) →

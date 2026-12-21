# EXISTS Operator
> Part of **Subqueries** (GeeksforGeeks PostgreSQL tutorial, section 6). Notes are in my own words.

**EXISTS (subquery)** is TRUE if the subquery returns **at least one row**, FALSE if it returns **none**. It does not care **what** the rows contain, only **whether** there are any.

Key points:
- Usually used with a **correlated** subquery (the inner query refers to the outer table).
- Postgres **stops** reading the subquery as soon as it finds the **first** matching row, so it is efficient.
- `NOT EXISTS` is TRUE when the subquery returns no rows (my addition).

## Syntax
```sql
-- no-run
SELECT column_1, column_2, ...
FROM   table_name t
WHERE  EXISTS (SELECT 1
               FROM   another_table a
               WHERE  condition);       -- usually links a.col to t.col
```
- `table_name` - the table you return rows from.
- `SELECT 1` - a constant. The value does not matter (only "is there a row?"), so `1` is the usual choice. `SELECT *` or `SELECT NULL` work the same.
- `another_table` - the table checked inside the subquery.
- `condition` - how rows of the two tables are matched.

## Examples
```sql
DROP TABLE IF EXISTS students CASCADE;
DROP TABLE IF EXISTS enrollments CASCADE;
CREATE TABLE students (student_id int PRIMARY KEY, name text, fees int);
CREATE TABLE enrollments (enroll_id int PRIMARY KEY, student_id int, course text);   -- no FK, so the DELETE below works
INSERT INTO students VALUES (1, 'Asha', 30000), (2, 'Ravi', 28000), (3, 'Neha', 30000), (4, 'Karan', 25000), (5, 'Diya', 27000);
INSERT INTO enrollments VALUES (1, 1, 'SQL'), (2, 1, 'Java'), (3, 3, 'Python'), (4, 5, 'SQL');

-- Example 1: EXISTS with SELECT - students with at least one enrollment
SELECT s.student_id, s.name
FROM students s
WHERE EXISTS (SELECT 1 FROM enrollments e WHERE e.student_id = s.student_id)
ORDER BY s.student_id;
--  student_id | name
-- ------------+------
--           1 | Asha
--           3 | Neha
--           5 | Diya

-- Example 2: EXISTS with UPDATE - enrolled students pay 2000 more
UPDATE students s
SET fees = fees + 2000
WHERE EXISTS (SELECT 1 FROM enrollments e WHERE e.student_id = s.student_id)
RETURNING s.name, s.fees;
--  name | fees
-- ------+-------
--  Asha | 32000
--  Neha | 32000
--  Diya | 29000

-- Example 3: EXISTS with DELETE - remove students that have an enrollment
DELETE FROM students s
WHERE EXISTS (SELECT 1 FROM enrollments e WHERE e.student_id = s.student_id)
RETURNING s.name;
--  name
-- ------
--  Asha
--  Neha
--  Diya

SELECT name FROM students ORDER BY student_id;
--  name
-- -------
--  Ravi
--  Karan
```
Notes:
- In Example 1, Asha has **two** enrollments but appears **once**. A `JOIN` would return her twice. EXISTS answers yes/no per student, so it never duplicates the outer rows.
- **Always keep the WHERE inside a DELETE with EXISTS.** `DELETE FROM students s;` on its own deletes every student.
- In a real schema, `enrollments.student_id` would be a **foreign key** to `students`. Then Example 3 would fail unless the FK has `ON DELETE CASCADE` or you delete the enrollments first.

## NOT EXISTS (my addition)
"Rows with **no** match" - the classic **anti-join**.
```sql
DROP TABLE IF EXISTS students CASCADE;
DROP TABLE IF EXISTS enrollments CASCADE;
CREATE TABLE students (student_id int PRIMARY KEY, name text);
CREATE TABLE enrollments (enroll_id int PRIMARY KEY, student_id int, course text);
INSERT INTO students VALUES (1, 'Asha'), (2, 'Ravi'), (3, 'Neha'), (4, 'Karan'), (5, 'Diya');
INSERT INTO enrollments VALUES (1, 1, 'SQL'), (2, 1, 'Java'), (3, 3, 'Python'), (4, 5, 'SQL'), (5, NULL, 'Guest pass');

-- students with no enrollment
SELECT s.name
FROM students s
WHERE NOT EXISTS (SELECT 1 FROM enrollments e WHERE e.student_id = s.student_id)
ORDER BY s.student_id;
--  name
-- -------
--  Ravi
--  Karan

-- the NOT IN version breaks because enrollments.student_id contains a NULL
SELECT s.name
FROM students s
WHERE s.student_id NOT IN (SELECT student_id FROM enrollments);
--  name
-- ------
-- (0 rows)

-- EXISTS with a subquery that returns a NULL row is still TRUE
SELECT EXISTS (SELECT NULL) AS has_row, EXISTS (SELECT 1 WHERE false) AS no_row;
--  has_row | no_row
-- ---------+--------
--  t       | f
```

## EXISTS vs IN vs JOIN (my addition)
| | `EXISTS` | `IN (subquery)` | `JOIN` |
|---|---|---|---|
| Question | "is there any matching row?" | "is my value in this list?" | "give me columns from both tables" |
| Duplicates in outer result | never | never | yes, one per match |
| Negated form with NULLs | `NOT EXISTS` is safe | `NOT IN` returns nothing if the list has a NULL | `LEFT JOIN ... WHERE b.id IS NULL` is safe |
| Can return inner columns | no | no | yes |

One line to remember: EXISTS asks "is there at least one row?"; use NOT EXISTS (not NOT IN) to find rows with no match.

---
← [Subquery Examples: WHERE, UPDATE, DELETE, FROM](04-subquery-examples-where-update-delete-from.md) | [Section overview](README.md) · [Quick view](notes.md) | [ANY Operator](06-any-operator.md) →

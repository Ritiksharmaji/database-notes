# SQL Joins — quick view
> Source topics: GeeksforGeeks SQL tutorial, section 9. Notes are in my own words.

A one-page summary of this section for revision. The full notes, with runnable PostgreSQL examples, are in the topic files listed in [README.md](README.md).

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [Joins overview](01-sql-joins.md) | A join combines rows of two tables on a related column (usually a foreign key). |
| 02 | [Outer join](02-sql-outer-join.md) | "Outer" keeps the rows that did **not** match and fills the gaps with NULL. |
| 03 | [LEFT JOIN](03-sql-left-join.md) | All rows of the left table + whatever matches on the right. |
| 04 | [RIGHT JOIN](04-sql-right-join.md) | All rows of the right table + whatever matches on the left. |
| 05 | [FULL JOIN](05-sql-full-join.md) | Never loses a row from either table. |
| 06 | [CROSS JOIN](06-sql-cross-join.md) | Every row with every row: m × n rows. |
| 07 | [Self join](07-sql-self-join.md) | The same table twice, with two aliases (employee ↔ manager). |
| 08 | [UPDATE with JOIN](08-sql-update-with-join.md) | Postgres: `UPDATE t SET ... FROM other WHERE <join>`. |
| 09 | [DELETE JOIN](09-sql-delete-join.md) | Postgres: `DELETE FROM t USING other WHERE <join>`. |
| 10 | [Recursive join](10-recursive-join-in-sql.md) | `WITH RECURSIVE`: anchor + `UNION ALL` + a member that joins back to the CTE. |
| 11 | [Mini project: healthcare](11-mini-project-healthcare-data-analysis.md) | Every join type on one small hospital database. |

## Which join keeps which rows

```
 INNER            LEFT             RIGHT            FULL
 ┌───┬─┬───┐      ┌───┬─┬───┐      ┌───┬─┬───┐      ┌───┬─┬───┐
 │   │█│   │      │███│█│   │      │   │█│███│      │███│█│███│
 └───┴─┴───┘      └───┴─┴───┘      └───┴─┴───┘      └───┴─┴───┘
  A  both  B       A  both  B       A  both  B       A  both  B
```

| Join | Rows kept | Missing side shows |
|---|---|---|
| `INNER JOIN` | only matches | (row dropped) |
| `LEFT JOIN` | all left + matches | NULL on the right |
| `RIGHT JOIN` | all right + matches | NULL on the left |
| `FULL JOIN` | everything from both | NULL on the missing side |
| `CROSS JOIN` | every pair (m × n) | — |
| `NATURAL JOIN` | matches on same-named columns | (row dropped) — avoid in real code |

## Syntax cheat sheet (PostgreSQL)

```sql
-- no-run  (templates)
SELECT ... FROM a INNER JOIN b ON a.id = b.a_id;           -- matches only
SELECT ... FROM a LEFT  JOIN b ON a.id = b.a_id;           -- all of a
SELECT ... FROM a LEFT  JOIN b ON a.id = b.a_id
WHERE b.a_id IS NULL;                                       -- anti-join: a with no b
SELECT ... FROM a FULL  JOIN b ON a.id = b.a_id;           -- all of both
SELECT ... FROM a CROSS JOIN b;                             -- every pair
SELECT e.name, m.name FROM staff e
LEFT JOIN staff m ON m.id = e.manager_id;                   -- self join

UPDATE a SET col = b.col FROM b WHERE a.id = b.a_id;        -- UPDATE ... FROM
DELETE FROM a USING b WHERE a.id = b.a_id AND b.flag;       -- DELETE ... USING

WITH RECURSIVE tree AS (
  SELECT id, name, manager_id FROM staff WHERE id = 1       -- anchor
  UNION ALL
  SELECT s.id, s.name, s.manager_id
  FROM staff s JOIN tree t ON s.manager_id = t.id           -- recursive member
)
SELECT * FROM tree;
```

## Same thing in other databases

| Task | PostgreSQL | MySQL | SQL Server |
|---|---|---|---|
| FULL JOIN | `FULL JOIN` | not supported → `LEFT JOIN ... UNION ... RIGHT JOIN` | `FULL JOIN` |
| UPDATE with join | `UPDATE a ... FROM b WHERE ...` | `UPDATE a JOIN b ON ... SET ...` | `UPDATE a SET ... FROM a JOIN b ON ...` |
| DELETE with join | `DELETE FROM a USING b WHERE ...` | `DELETE a FROM a JOIN b ON ...` | `DELETE a FROM a JOIN b ON ...` |
| Recursive query | `WITH RECURSIVE` | `WITH RECURSIVE` (8.0+) | plain `WITH` |

## Traps to remember

- **Filter in ON vs WHERE with LEFT JOIN:** a condition on the right table in `WHERE` removes the NULL rows and turns the LEFT JOIN into an INNER JOIN. Put it in `ON` to keep every left row.
- **Join on the right columns:** joining an ID to a different kind of ID gives wrong (but valid-looking) results.
- **Duplicates multiply:** a one-to-many join repeats the "one" row for each match; aggregate or use `DISTINCT` only when you mean it.
- **`UPDATE ... FROM` with many matches** updates the row only once, with an unpredictable match — make the join unique.
- **Recursive queries need a stop:** they end when a pass adds no rows; on graphs with cycles add a cycle guard (`CYCLE` clause or a path array).

### One line to remember
Pick the join by **which rows must survive**: INNER = matches only, LEFT/RIGHT = one whole side, FULL = both sides, CROSS = every pair, SELF = a table with itself, RECURSIVE = a self join repeated down a tree — and in Postgres, UPDATE joins with **FROM**, DELETE joins with **USING**.

## Practice questions

1. Table A has 4 rows and table B has 5 rows. How many rows does `A CROSS JOIN B` return? What is the minimum and maximum number of rows `A LEFT JOIN B ON ...` can return?
<details><summary>Answer</summary>

CROSS JOIN: 4 × 5 = **20** rows.
LEFT JOIN: at least **4** (every A row appears at least once, with NULLs if no match). At most **20** (if every A row matches every B row).
</details>

2. Why does this query lose students who have no enrollment, and how do you fix it?
`SELECT s.name, e.course_id FROM students s LEFT JOIN enrollments e ON s.roll_no = e.roll_no WHERE e.course_id = 'C1';`
<details><summary>Answer</summary>

For unmatched students `e.course_id` is NULL, and `NULL = 'C1'` is not TRUE, so WHERE removes them — the LEFT JOIN acts like an INNER JOIN. Move the filter into ON: `... LEFT JOIN enrollments e ON s.roll_no = e.roll_no AND e.course_id = 'C1'`.
</details>

3. Rewrite this SQL Server statement for PostgreSQL: `DELETE o FROM orders o JOIN customers c ON o.customer_id = c.customer_id WHERE c.country = 'X';`
<details><summary>Answer</summary>

```sql
-- no-run
DELETE FROM orders o
USING customers c
WHERE o.customer_id = c.customer_id
  AND c.country = 'X';
```
</details>

4. Write a query listing each employee with their manager's name from `staff(id, name, manager_id)`, keeping the top boss with "(none)".
<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (id int PRIMARY KEY, name text, manager_id int);
INSERT INTO staff VALUES (1,'Asha',NULL), (2,'Ravi',1), (3,'Neha',2);

SELECT e.name, coalesce(m.name, '(none)') AS manager
FROM staff e LEFT JOIN staff m ON m.id = e.manager_id
ORDER BY e.id;
--  name | manager
-- ------+---------
--  Asha | (none)
--  Ravi | Asha
--  Neha | Ravi
```
A self join with LEFT JOIN so the row whose `manager_id` is NULL is kept.
</details>

# SQL CROSS JOIN
> Part of **SQL Joins** (GeeksforGeeks SQL tutorial, section 9). Notes are in my own words.

A **CROSS JOIN** pairs **every row** of the first table with **every row** of the second. The result is called the **Cartesian product**.
- No join condition.
- If table A has **m** rows and B has **n** rows, the result has **m × n** rows.

```
sizes          colours          sizes CROSS JOIN colours  (3 x 2 = 6 rows)
+----+         +-------+        S-Red   S-Blue
| S  |         | Red   |        M-Red   M-Blue
| M  |   x     | Blue  |   =    L-Red   L-Blue
| L  |         +-------+
+----+
```

Syntax: `SELECT * FROM table1 CROSS JOIN table2;`

```sql
DROP TABLE IF EXISTS customers, menu CASCADE;
CREATE TABLE customers (cust text);
CREATE TABLE menu (dish text);
INSERT INTO customers VALUES ('Asha'), ('Ravi');
INSERT INTO menu VALUES ('Dosa'), ('Poha');

SELECT * FROM customers CROSS JOIN menu ORDER BY cust, dish;
--  cust | dish
-- ------+------
--  Asha | Dosa
--  Asha | Poha
--  Ravi | Dosa
--  Ravi | Poha

SELECT count(*) AS rows_in_result FROM customers CROSS JOIN menu;   -- 2 x 2
--  rows_in_result
-- ----------------
--               4
```
Also written as `FROM customers, menu` (comma, no WHERE). (my addition)

Useful for (my addition): building all combinations (size × colour), a calendar × store grid for reports, test data. Danger: two tables of 10,000 rows give 100 million rows.

**In short:** CROSS JOIN = every row with every row, m × n.

---
← [SQL FULL JOIN](05-sql-full-join.md) | [Section overview](README.md) · [Quick view](notes.md) | [SQL Self Join](07-sql-self-join.md) →

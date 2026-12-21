# SQL Self Join
> Part of **SQL Joins** (GeeksforGeeks SQL tutorial, section 9). Notes are in my own words.

A **self join** joins a table **to itself**, so rows of the same table can be compared or linked.
- It is **not a new join type** — just a normal (INNER/LEFT) join where both sides are the same table.
- You **must** use two different **aliases**, so SQL treats it as two copies.

Syntax:
```sql
-- no-run
SELECT cols
FROM my_table AS a
JOIN my_table AS b ON a.some_col = b.related_col;
```

## Example: employees and their managers
```
staff
+----+-------+------------+
| id | name  | manager_id |
+----+-------+------------+
| 1  | Asha  |    NULL    |   <- top boss
| 2  | Ravi  |     1      |
| 3  | Neha  |     1      |
| 4  | Karan |     2      |
| 5  | Meera |     2      |
+----+-------+------------+
copy "e" (employee) . manager_id  =  copy "m" (manager) . id
```
```sql
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (id int PRIMARY KEY, name text, manager_id int REFERENCES staff(id), dept text, salary int);
INSERT INTO staff VALUES
  (1,'Asha',NULL,'Mgmt',150000), (2,'Ravi',1,'IT',90000), (3,'Neha',1,'Sales',85000),
  (4,'Karan',2,'IT',70000), (5,'Meera',2,'IT',72000);

SELECT e.name AS employee, m.name AS manager
FROM staff AS e
JOIN staff AS m ON e.manager_id = m.id
ORDER BY e.id;
--  employee | manager
-- ----------+---------
--  Ravi     | Asha
--  Neha     | Asha
--  Karan    | Ravi
--  Meera    | Ravi

-- LEFT JOIN keeps the top boss too (my addition)
SELECT e.name AS employee, coalesce(m.name, '(no manager)') AS manager
FROM staff e LEFT JOIN staff m ON e.manager_id = m.id
ORDER BY e.id;
--  employee |   manager
-- ----------+--------------
--  Asha     | (no manager)
--  Ravi     | Asha
--  Neha     | Asha
--  Karan    | Ravi
--  Meera    | Ravi
```

## Applications
| Use | Example |
|---|---|
| Hierarchies | employee → manager, category → sub-category, parent → child |
| Relationships inside one table | friends in a social network, task depends on task |
| Comparing rows | employees in the same department earning more than a colleague |
| Finding duplicates | same email on two different ids |
| Sequential analysis | this month's sales vs last month's row |

```sql
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (id int PRIMARY KEY, name text, manager_id int, dept text, salary int);
INSERT INTO staff VALUES
  (1,'Asha',NULL,'Mgmt',150000), (2,'Ravi',1,'IT',90000), (3,'Neha',1,'Sales',85000),
  (4,'Karan',2,'IT',70000), (5,'Meera',2,'IT',72000);

-- pairs in the same department; a.id < b.id avoids (x,x) and duplicate (y,x) pairs
SELECT a.name AS person1, b.name AS person2, a.dept, b.salary - a.salary AS diff
FROM staff a
JOIN staff b ON a.dept = b.dept AND a.id < b.id
ORDER BY a.id, b.id;
--  person1 | person2 | dept | diff
-- ---------+---------+------+--------
--  Ravi    | Karan   | IT   | -20000
--  Ravi    | Meera   | IT   | -18000
--  Karan   | Meera   | IT   |   2000
```

**In short:** self join = same table, two aliases, one join condition.

---
← [SQL CROSS JOIN](06-sql-cross-join.md) | [Section overview](README.md) · [Quick view](notes.md) | [SQL UPDATE with JOIN](08-sql-update-with-join.md) →

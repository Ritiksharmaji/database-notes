# SELF JOIN
> Part of **Joins and Schemas** (GeeksforGeeks PostgreSQL tutorial, section 10). Notes are in my own words.


A **self join** is an ordinary join where **both sides are the same table**. It is used when rows of one table relate to **other rows of the same table**:
- employee → manager (both are employees),
- category → parent category,
- comparing rows of one table with each other (same city, same price, ...),
- any **hierarchy** stored in a single table.

```sql
-- no-run
-- syntax template
SELECT t1.col_1, t2.col_1
FROM table_name t1
JOIN table_name t2
    ON t1.common_column = t2.common_column;
```

- `t1`, `t2` are **aliases**: two names for two "copies" of the same table.
- `common_column` links one row to another row (for example `manager_id` to `staff_id`).
- **Aliases are required.** Without them Postgres cannot tell which copy a column belongs to, and gives `ERROR: table name "staff" specified more than once`.

```
 college_staff
 +----------+------------+------------+
 | staff_id | staff_name | manager_id |
 +----------+------------+------------+
 |    1     | Dr. Iyer   |   NULL     |   <- principal
 |    2     | Asha       |    1       |
 |    3     | Ravi       |    1       |
 |    4     | Neha       |    2       |
 |    5     | Karan      |    2       |
 +----------+------------+------------+

          Dr. Iyer
          /      \
       Asha      Ravi
       /  \
    Neha  Karan
```

## Example: each staff member with their manager

```sql
DROP TABLE IF EXISTS college_staff CASCADE;

CREATE TABLE college_staff (
    staff_id   INT PRIMARY KEY,
    staff_name TEXT NOT NULL,
    manager_id INT REFERENCES college_staff (staff_id)
);
INSERT INTO college_staff VALUES
    (1, 'Dr. Iyer', NULL),
    (2, 'Asha', 1),
    (3, 'Ravi', 1),
    (4, 'Neha', 2),
    (5, 'Karan', 2);

SELECT e.staff_name AS employee,
       m.staff_name AS manager
FROM college_staff e                       -- e = the employee copy
LEFT JOIN college_staff m                  -- m = the manager copy
       ON e.manager_id = m.staff_id
ORDER BY e.staff_id;
-- result:
--  employee | manager
-- ----------+----------
--  Dr. Iyer |
--  Asha     | Dr. Iyer
--  Ravi     | Dr. Iyer
--  Neha     | Asha
--  Karan    | Asha
```

- `e` and `m` are two views of the same table.
- LEFT JOIN keeps Dr. Iyer even though she has no manager (NULL).

## Self join with WHERE: who reports to Asha?

```sql
DROP TABLE IF EXISTS college_staff CASCADE;
CREATE TABLE college_staff (staff_id INT PRIMARY KEY, staff_name TEXT NOT NULL,
                            manager_id INT REFERENCES college_staff (staff_id));
INSERT INTO college_staff VALUES (1,'Dr. Iyer',NULL), (2,'Asha',1), (3,'Ravi',1), (4,'Neha',2), (5,'Karan',2);

SELECT e.staff_name AS employee, m.staff_name AS manager
FROM college_staff e
INNER JOIN college_staff m ON e.manager_id = m.staff_id
WHERE m.staff_name = 'Asha'
ORDER BY e.staff_name;
-- result:
--  employee | manager
-- ----------+---------
--  Karan    | Asha
--  Neha     | Asha
```

- The join pairs every employee with their manager.
- `WHERE` keeps only the pairs where the manager is Asha.
- Result: Asha's direct reports.

## Comparing rows of one table (my addition)

Pairs of students from the same city. `a.id < b.id` avoids showing (Asha, Neha) and (Neha, Asha) both, and avoids pairing someone with themselves.

```sql
DROP TABLE IF EXISTS hostel_students CASCADE;
CREATE TABLE hostel_students (id INT PRIMARY KEY, name TEXT, city TEXT);
INSERT INTO hostel_students VALUES (1,'Asha','Pune'), (2,'Ravi','Indore'), (3,'Neha','Pune'), (4,'Karan','Indore'), (5,'Dev','Delhi');

SELECT a.name AS student_1, b.name AS student_2, a.city
FROM hostel_students a
JOIN hostel_students b ON a.city = b.city AND a.id < b.id
ORDER BY a.city;
-- result:
--  student_1 | student_2 |  city
-- -----------+-----------+--------
--  Ravi      | Karan     | Indore
--  Asha      | Neha      | Pune
```

## Whole hierarchy with a recursive CTE (my addition)

A self join goes **one level**. For all levels, use `WITH RECURSIVE`.

```sql
DROP TABLE IF EXISTS college_staff CASCADE;
CREATE TABLE college_staff (staff_id INT PRIMARY KEY, staff_name TEXT NOT NULL,
                            manager_id INT REFERENCES college_staff (staff_id));
INSERT INTO college_staff VALUES (1,'Dr. Iyer',NULL), (2,'Asha',1), (3,'Ravi',1), (4,'Neha',2), (5,'Karan',2);

WITH RECURSIVE chain AS (
    SELECT staff_id, staff_name, 0 AS level, staff_name::TEXT AS path
    FROM college_staff WHERE manager_id IS NULL
  UNION ALL
    SELECT c.staff_id, c.staff_name, ch.level + 1, ch.path || ' > ' || c.staff_name
    FROM college_staff c JOIN chain ch ON c.manager_id = ch.staff_id
)
SELECT level, path FROM chain ORDER BY path;
-- result:
--  level |          path
-- -------+------------------------
--      0 | Dr. Iyer
--      1 | Dr. Iyer > Asha
--      2 | Dr. Iyer > Asha > Karan
--      2 | Dr. Iyer > Asha > Neha
--      1 | Dr. Iyer > Ravi
```

**In short:** a self join is one table under two aliases; LEFT JOIN it to keep the top of the tree.

See also: [SQL notes on joins](../../../sql/geeksforgeeks-notes/09-sql-joins/notes.md)

---

# Part B: Schemas

---
← [FULL OUTER JOIN](04-full-outer-join.md) | [Section overview](README.md) · [Quick view](notes.md) | [PostgreSQL Schema](06-postgresql-schema.md) →

# LEFT JOIN
> Part of **Joins and Schemas** (GeeksforGeeks PostgreSQL tutorial, section 10). Notes are in my own words.


A **LEFT JOIN** returns **every row from the left table**, plus the matching right rows. If a left row has no partner, the right-side columns are **NULL**.

Use it to:
- keep all records from the left table,
- pull matching details from the right table when they exist,
- show NULL where nothing matches,
- find rows that **have** or **do not have** related data.

```sql
-- no-run
-- syntax template
SELECT t1.col_1, t1.col_2, t2.col_1
FROM table_1 t1
LEFT JOIN table_2 t2
    ON t1.matching_column = t2.matching_column;
```

## Example: all canteen items with their orders (if any)

```sql
DROP TABLE IF EXISTS item_orders CASCADE;
DROP TABLE IF EXISTS items CASCADE;

CREATE TABLE items (item_name TEXT PRIMARY KEY, price INT);
CREATE TABLE item_orders (order_id INT PRIMARY KEY, item_name TEXT, ordered_by TEXT);

INSERT INTO items VALUES ('Samosa', 15), ('Tea', 10), ('Poha', 25), ('Sandwich', 35);
INSERT INTO item_orders VALUES
    (1, 'Tea',    'Asha'),
    (2, 'Samosa', 'Ravi'),
    (3, 'Tea',    'Neha');

SELECT i.item_name, o.order_id
FROM items i
LEFT JOIN item_orders o ON i.item_name = o.item_name
ORDER BY i.item_name, o.order_id;
-- result:
--  item_name | order_id
-- -----------+----------
--  Poha      |
--  Samosa    |        2
--  Sandwich  |
--  Tea       |        1
--  Tea       |        3
```

Poha and Sandwich were never ordered, but they still appear, with NULL `order_id`.

## LEFT JOIN with WHERE: find rows with NO match (anti-join)

Keep only rows where the right side came back NULL.

```sql
DROP TABLE IF EXISTS item_orders CASCADE;
DROP TABLE IF EXISTS items CASCADE;
CREATE TABLE items (item_name TEXT PRIMARY KEY, price INT);
CREATE TABLE item_orders (order_id INT PRIMARY KEY, item_name TEXT, ordered_by TEXT);
INSERT INTO items VALUES ('Samosa', 15), ('Tea', 10), ('Poha', 25), ('Sandwich', 35);
INSERT INTO item_orders VALUES (1, 'Tea', 'Asha'), (2, 'Samosa', 'Ravi'), (3, 'Tea', 'Neha');

SELECT i.item_name, o.order_id
FROM items i
LEFT JOIN item_orders o ON i.item_name = o.item_name
WHERE o.order_id IS NULL
ORDER BY i.item_name;
-- result:
--  item_name | order_id
-- -----------+----------
--  Poha      |
--  Sandwich  |

-- Same answer with NOT EXISTS (my addition), often clearer:
SELECT i.item_name
FROM items i
WHERE NOT EXISTS (SELECT 1 FROM item_orders o WHERE o.item_name = i.item_name)
ORDER BY i.item_name;
-- result: Poha, Sandwich
```

## ON vs WHERE in a LEFT JOIN (my addition)

A filter on the **right** table behaves differently in `ON` and in `WHERE`:
- In **ON**: it limits which right rows can match. Left rows are still all kept.
- In **WHERE**: it runs **after** the join and throws away the NULL rows, so the LEFT JOIN acts like an INNER JOIN.

```sql
DROP TABLE IF EXISTS item_orders CASCADE;
DROP TABLE IF EXISTS items CASCADE;
CREATE TABLE items (item_name TEXT PRIMARY KEY, price INT);
CREATE TABLE item_orders (order_id INT PRIMARY KEY, item_name TEXT, ordered_by TEXT);
INSERT INTO items VALUES ('Samosa', 15), ('Tea', 10), ('Poha', 25), ('Sandwich', 35);
INSERT INTO item_orders VALUES (1, 'Tea', 'Asha'), (2, 'Samosa', 'Ravi'), (3, 'Tea', 'Neha');

-- filter in ON: all 4 items stay
SELECT i.item_name, o.ordered_by
FROM items i
LEFT JOIN item_orders o ON i.item_name = o.item_name AND o.ordered_by = 'Asha'
ORDER BY i.item_name;
-- result:
--  item_name | ordered_by
-- -----------+------------
--  Poha      |
--  Samosa    |
--  Sandwich  |
--  Tea       | Asha

-- filter in WHERE: only 1 row survives
SELECT i.item_name, o.ordered_by
FROM items i
LEFT JOIN item_orders o ON i.item_name = o.item_name
WHERE o.ordered_by = 'Asha';
-- result:
--  item_name | ordered_by
-- -----------+------------
--  Tea       | Asha
```

**In short:** LEFT JOIN = "all of the left, plus what matches"; add `WHERE right.key IS NULL` to find the ones with no match.

---

---
← [PostgreSQL Joins (overview)](01-postgresql-joins.md) | [Section overview](README.md) · [Quick view](notes.md) | [INNER JOIN](03-inner-join.md) →

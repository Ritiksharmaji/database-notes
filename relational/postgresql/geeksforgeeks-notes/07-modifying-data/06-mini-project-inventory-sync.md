# Mini project: inventory sync
> Part of **Modifying Data** (GeeksforGeeks PostgreSQL tutorial, section 7). Notes are in my own words.

A shop keeps its **inventory** in Postgres. Every night a supplier sends a **feed** (loaded into a staging table). We sync the inventory with the statements from this section and keep an **audit log** of every change.

```
 supplier_feed (staging)        inventory (main)            inventory_log
 +---------+------+-------+     +---------+------+-----+-------+--------+     +----+--------+--------+--------+
 | sku PK  | name | price |     | sku PK  | name | qty | price | active |     | id | sku    | action | detail |
 +---------+------+-------+     +---------+------+-----+-------+--------+     +----+--------+--------+--------+
          \___________ ON sku ____________/                      ^
                               every change writes a row -------/
```

All queries below are in **one block** so that each step sees the result of the one before.

```sql
DROP TABLE IF EXISTS inventory CASCADE;
DROP TABLE IF EXISTS supplier_feed CASCADE;
DROP TABLE IF EXISTS inventory_log CASCADE;
DROP TABLE IF EXISTS sales CASCADE;

CREATE TABLE inventory (
    sku    TEXT PRIMARY KEY,
    name   TEXT NOT NULL,
    qty    INT  NOT NULL DEFAULT 0 CHECK (qty >= 0),
    price  NUMERIC(8,2) NOT NULL,
    active BOOLEAN NOT NULL DEFAULT true
);
CREATE TABLE supplier_feed (
    sku   TEXT PRIMARY KEY,
    name  TEXT,
    price NUMERIC(8,2),
    delivered INT                     -- units delivered tonight
);
CREATE TABLE inventory_log (
    log_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    sku    TEXT,
    action TEXT,
    detail TEXT
);
CREATE TABLE sales (sku TEXT, units INT);

INSERT INTO inventory (sku, name, qty, price) VALUES
 ('A100', 'Blue Pen',      120,  10.00),
 ('A200', 'Notebook A5',    40,  55.00),
 ('A300', 'Stapler',         8, 140.00),
 ('A400', 'Glue Stick',      0,  25.00),
 ('A500', 'Highlighter',    30,  35.00);

INSERT INTO supplier_feed VALUES
 ('A100', 'Blue Pen',      11.00,  50),   -- price up, delivery
 ('A200', 'Notebook A5',   55.00,   0),   -- same price, nothing delivered
 ('A300', 'Stapler',      135.00,  12),   -- price down, delivery
 ('A600', 'Sticky Notes',  45.00,  60),   -- brand new product
 ('A700', 'Marker',        30.00,  25);   -- brand new product
                                          -- A400 and A500 are not in the feed

INSERT INTO sales VALUES ('A100', 20), ('A200', 5), ('A100', 10), ('A600', 4);

-- Q1. What will change? Compare feed with inventory before touching anything.
SELECT f.sku, f.name,
       CASE WHEN i.sku IS NULL THEN 'new'
            WHEN i.price <> f.price THEN 'price change'
            ELSE 'restock only' END AS change_type,
       i.price AS old_price, f.price AS new_price, f.delivered
FROM supplier_feed f
LEFT JOIN inventory i ON i.sku = f.sku
ORDER BY f.sku;
--  sku  |     name     | change_type  | old_price | new_price | delivered
-- ------+--------------+--------------+-----------+-----------+-----------
--  A100 | Blue Pen     | price change |     10.00 |     11.00 |        50
--  A200 | Notebook A5  | restock only |     55.00 |     55.00 |         0
--  A300 | Stapler      | price change |    140.00 |    135.00 |        12
--  A600 | Sticky Notes | new          |           |     45.00 |        60
--  A700 | Marker       | new          |           |     30.00 |        25
-- (5 rows)

-- Q2. Upsert the feed: new products are inserted, existing ones get the new
--     price and the delivered units ADDED to qty. Log every row in the same statement.
WITH up AS (
    INSERT INTO inventory (sku, name, qty, price)
    SELECT sku, name, delivered, price FROM supplier_feed
    ON CONFLICT (sku) DO UPDATE
        SET qty   = inventory.qty + EXCLUDED.qty,
            price = EXCLUDED.price
    RETURNING sku, qty, price, (xmax = 0) AS was_insert
)
INSERT INTO inventory_log (sku, action, detail)
SELECT sku,
       CASE WHEN was_insert THEN 'insert' ELSE 'update' END,
       'qty=' || qty || ' price=' || price
FROM up;
SELECT sku, name, qty, price FROM inventory ORDER BY sku;
--  sku  |     name     | qty | price
-- ------+--------------+-----+--------
--  A100 | Blue Pen     | 170 |  11.00
--  A200 | Notebook A5  |  40 |  55.00
--  A300 | Stapler      |  20 | 135.00
--  A400 | Glue Stick   |   0 |  25.00
--  A500 | Highlighter  |  30 |  35.00
--  A600 | Sticky Notes |  60 |  45.00
--  A700 | Marker       |  25 |  30.00
-- (7 rows)

-- Q3. Apply today's sales: subtract total units sold per sku (UPDATE ... FROM).
UPDATE inventory i
SET qty = i.qty - s.total
FROM (SELECT sku, SUM(units) AS total FROM sales GROUP BY sku) s
WHERE i.sku = s.sku
RETURNING i.sku, s.total AS sold, i.qty AS qty_left;
--  sku  | sold | qty_left
-- ------+------+----------
--  A100 |   30 |      140
--  A200 |    5 |       35
--  A600 |    4 |       56
-- (3 rows)

-- Q4. Products missing from the feed AND out of stock are discontinued:
--     mark them inactive and log it.
WITH off AS (
    UPDATE inventory i
    SET active = false
    WHERE NOT EXISTS (SELECT 1 FROM supplier_feed f WHERE f.sku = i.sku)
      AND i.qty = 0
    RETURNING i.sku
)
INSERT INTO inventory_log (sku, action, detail)
SELECT sku, 'deactivate', 'not in feed, qty=0' FROM off
RETURNING sku, action;
--  sku  |   action
-- ------+------------
--  A400 | deactivate
-- (1 row)

-- Q5. Delete inactive products and log them (DELETE ... RETURNING into the log).
WITH del AS (
    DELETE FROM inventory WHERE NOT active RETURNING sku, name
)
INSERT INTO inventory_log (sku, action, detail)
SELECT sku, 'delete', name FROM del;
SELECT count(*) AS products_left FROM inventory;
--  products_left
-- ---------------
--              6
-- (1 row)

-- Q6. The full audit log, in order.
SELECT log_id, sku, action, detail FROM inventory_log ORDER BY log_id;
--  log_id | sku  |   action   |       detail
-- --------+------+------------+---------------------
--       1 | A100 | update     | qty=170 price=11.00
--       2 | A200 | update     | qty=40 price=55.00
--       3 | A300 | update     | qty=20 price=135.00
--       4 | A600 | insert     | qty=60 price=45.00
--       5 | A700 | insert     | qty=25 price=30.00
--       6 | A400 | deactivate | not in feed, qty=0
--       7 | A400 | delete     | Glue Stick
-- (7 rows)

-- Q7. Low-stock report (qty under 25) with stock value.
SELECT sku, name, qty, price, qty * price AS stock_value
FROM inventory
WHERE qty < 25
ORDER BY qty;
--  sku  |  name   | qty | price  | stock_value
-- ------+---------+-----+--------+-------------
--  A300 | Stapler |  20 | 135.00 |     2700.00
-- (1 row)

-- Q8. Late correction from the supplier, done with MERGE (PG 17):
--     Notebook gets a new price, Marker is recalled (delete), Eraser is new.
MERGE INTO inventory AS t
USING (VALUES ('A200', 'Notebook A5', 52.00, NULL),
              ('A700', 'Marker',      30.00, 'recall'),
              ('A800', 'Eraser',       6.00, NULL)) AS s(sku, name, price, flag)
ON t.sku = s.sku
WHEN MATCHED AND s.flag = 'recall' THEN DELETE
WHEN MATCHED THEN UPDATE SET price = s.price
WHEN NOT MATCHED THEN INSERT (sku, name, qty, price) VALUES (s.sku, s.name, 0, s.price)
RETURNING merge_action() AS action, t.sku, t.price;
--  action | sku  | price
-- --------+------+-------
--  DELETE | A700 | 30.00
--  UPDATE | A200 | 52.00
--  INSERT | A800 |  6.00
-- (3 rows)

-- Q9. Final inventory and total stock value.
SELECT sku, name, qty, price FROM inventory ORDER BY sku;
--  sku  |     name     | qty | price
-- ------+--------------+-----+--------
--  A100 | Blue Pen     | 140 |  11.00
--  A200 | Notebook A5  |  35 |  52.00
--  A300 | Stapler      |  20 | 135.00
--  A500 | Highlighter  |  30 |  35.00
--  A600 | Sticky Notes |  56 |  45.00
--  A800 | Eraser       |   0 |   6.00
-- (6 rows)
SELECT sum(qty * price) AS total_stock_value, count(*) AS products FROM inventory;
--  total_stock_value | products
-- -------------------+----------
--            9630.00 |        6
-- (1 row)
```

What each step practised:

| Query | Statement used |
|---|---|
| Q1 | preview with `LEFT JOIN` + `CASE` (always look before you change) |
| Q2 | `INSERT ... SELECT ... ON CONFLICT DO UPDATE` with `EXCLUDED`, `RETURNING`, data-modifying CTE |
| Q3 | `UPDATE ... FROM` a grouped subquery |
| Q4 | `UPDATE ... WHERE NOT EXISTS` + `RETURNING` into the log |
| Q5 | `DELETE ... RETURNING` into the log |
| Q8 | `MERGE` with `DELETE`/`UPDATE`/`INSERT` and `merge_action()` |

---
← [MERGE (PostgreSQL 15+) (my addition)](05-merge.md) | [Section overview](README.md) · [Quick view](notes.md)

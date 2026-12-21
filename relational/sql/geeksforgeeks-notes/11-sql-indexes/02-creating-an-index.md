# Creating an Index (CREATE INDEX)
> Part of **SQL Indexes** (GeeksforGeeks SQL tutorial, section 11). Notes are in my own words.

## Syntax
```sql
-- no-run
-- syntax template
CREATE INDEX index_name ON table_name (column1, column2, ...);
CREATE UNIQUE INDEX index_name ON table_name (column1, column2, ...);
```

| Part | Meaning |
|---|---|
| `index_name` | name of the index (common style: `idx_<table>_<column>`) |
| `table_name` | the table the index is built on |
| `column1, column2, ...` | the column(s) the index is built on |

There are three main kinds you create by hand:

| Kind | Built on | Use it when |
|---|---|---|
| **Single-column index** | one column | you often search, filter or sort by that column |
| **Multi-column (composite) index** | two or more columns | queries filter or join on those columns **together** |
| **Unique index** | one or more columns | values must **never repeat** (also speeds up lookups) |

## Single-column index
```sql
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (
    staff_id   INT PRIMARY KEY,
    name       TEXT,
    department TEXT,
    salary     INT
);
INSERT INTO staff VALUES
 (1, 'Asha', 'IT', 72000), (2, 'Ravi', 'HR', 38000),
 (3, 'Neha', 'IT', 55000), (4, 'Karan', 'Sales', 61000);

CREATE INDEX idx_staff_department ON staff (department);

-- a query that can use the index
SELECT name, salary FROM staff WHERE department = 'IT' ORDER BY name;
-- result:
--  name | salary
-- ------+--------
--  Asha |  72000
--  Neha |  55000
```

The result is the **same** with or without the index. An index changes only **speed**, never the answer.

## Multi-column (composite) index
```sql
DROP TABLE IF EXISTS sales CASCADE;
CREATE TABLE sales (
    sale_id     INT PRIMARY KEY,
    product_id  INT,
    quantity    INT,
    customer_id INT
);
INSERT INTO sales VALUES
 (1, 101, 2, 501), (2, 102, 1, 502), (3, 101, 5, 503), (4, 103, 3, 504);

CREATE INDEX idx_sales_product ON sales (product_id);                  -- single column
CREATE INDEX idx_sales_product_qty ON sales (product_id, quantity);    -- two columns

SELECT indexname FROM pg_indexes WHERE tablename = 'sales' ORDER BY indexname;
-- result:
--        indexname
-- -----------------------
--  idx_sales_product
--  idx_sales_product_qty
--  sales_pkey
```

**Column order matters (my addition).** An index on `(product_id, quantity)` is sorted by `product_id` first, then by `quantity` inside each product (like a phone book sorted by surname, then first name). So it helps:
- `WHERE product_id = 101` (leading column) ✓
- `WHERE product_id = 101 AND quantity = 5` ✓
- `WHERE quantity = 5` alone: it **cannot jump** to the rows, because `quantity` is not the first column. This is the **leftmost-prefix rule**.

(Side note: in this example `idx_sales_product` is **redundant**, because `idx_sales_product_qty` already starts with `product_id`. In real life keep only the composite one.)

## Unique index
A unique index refuses duplicate values in the indexed column(s).

```sql
DROP TABLE IF EXISTS sales CASCADE;
CREATE TABLE sales (sale_id INT PRIMARY KEY, product_id INT, quantity INT, customer_id INT);
INSERT INTO sales VALUES (1, 101, 2, 501), (2, 102, 1, 502);

CREATE UNIQUE INDEX idx_sales_customer_uq ON sales (customer_id);

INSERT INTO sales VALUES (3, 103, 4, 503);   -- OK: 503 is new
SELECT count(*) FROM sales;                  -- result: 3
```

```sql
-- no-run
-- continuing the block above: customer 501 already exists
INSERT INTO sales VALUES (4, 104, 1, 501);
-- ERROR:  duplicate key value violates unique constraint "idx_sales_customer_uq"
-- DETAIL:  Key (customer_id)=(501) already exists.
```

## Forcing an index: MySQL hint vs PostgreSQL
MySQL lets you **hint** which index to use:

```sql
-- no-run
-- MySQL only
CREATE INDEX idx_name ON students (name);
SELECT * FROM students USE INDEX (idx_name) WHERE name = 'Asha';
```

PostgreSQL has **no index hints**. The **planner** picks the plan by itself, using table statistics. To see what it chose, use `EXPLAIN` (next topic).

**In short:** `CREATE INDEX` makes lookups faster; `CREATE UNIQUE INDEX` also blocks duplicates; in a composite index the first column matters most.

---
← [What is an Index](01-what-is-an-index.md) | [Section overview](README.md) · [Quick view](notes.md) | [Seeing an index at work: EXPLAIN](03-seeing-an-index-at-work-explain.md) →

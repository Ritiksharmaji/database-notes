# Dimensional Data Modeling
> Part of **Data Warehouse and Data Mining** (GeeksforGeeks DBMS tutorial, section 9). Notes are in my own words.

**Dimensional modeling** is a design technique for data warehouses. It is optimized for **fast reads (SELECT)**, and is the model behind most **OLAP** systems. Data is split into **facts** (numbers to measure) and **dimensions** (context to describe them). The simple shape makes reporting easy.

## Core elements
| Element | Meaning | Example (mine, from a shop) |
|---|---|---|
| **Fact** | A measurable business number | revenue, units sold, discount |
| **Dimension** | A way to categorize/describe the fact | product, store, date, customer |
| **Attribute** | A property of a dimension, used to filter/group | store: city, state, pincode |
| **Fact table** | Central table of measures + **foreign keys** to dimensions | `fact_sales` |
| **Dimension table** | Descriptive table joined to the fact table by a key; usually **denormalized** | `dim_product(product_key, name, category)` |

## Star and snowflake schema
**Star schema**: one fact table in the middle, dimension tables around it (denormalized, one join per dimension).
```
                 dim_date
            (date_key, month, quarter, year)
                     |
 dim_product ─── fact_sales ─── dim_store
 (product_key,   (date_key FK,       (store_key,
  name,           product_key FK,     name, city)
  category)       store_key FK,
                  units_sold, revenue)
```
**Snowflake schema** (my addition for contrast): dimensions are **normalized** into more tables (e.g. `dim_product → dim_category`). Saves space, needs more joins.
```
 fact_sales ── dim_product ── dim_category
            └─ dim_store   ── dim_city ── dim_state
```

## Types of dimensions
| Type | Meaning | Example (mine) |
|---|---|---|
| **Conformed** | Same dimension (same meaning and structure) shared by many fact tables / marts | One `dim_date` used by sales and by returns |
| **Outrigger** | A dimension linked to **another dimension**, not to the fact | `dim_customer` → `dim_city` |
| **Shrunken** | A smaller subset of a big dimension (fewer rows or attributes) | `dim_month` built from `dim_date` |
| **Role-playing** | One physical dimension used **several times** in a fact, each in a different role | `dim_date` as order date, ship date, delivery date |
| **Dimension-to-dimension (bridge)** | A **bridge table** between two dimensions for hierarchies or many-to-many | A patient with several diagnoses |
| **Junk** | Many small low-cardinality flags packed into one table | is_gift, is_paid_online, is_express |
| **Degenerate** | A dimension value kept **in the fact table** with no own table | invoice number |
| **Swappable** | Can be replaced by another version without changing the fact table | Swap `dim_customer` for `dim_customer_premium` |
| **Step** | Shows the **stage / order** of a process | checkout step 1, 2, 3 in a sales funnel |

## Steps to build a dimensional model
1. **Identify the business objective** (sales, HR, marketing…). Most important step; the data must be good enough to support it.
2. **Identify the granularity (grain)** — the **lowest level of detail** one fact row stands for (e.g. "one product in one store on one day"). It decides which questions you can answer.
3. **Identify dimensions and their attributes** — the things that describe the facts; attributes become columns (date dimension: year, month, weekday).
4. **Identify the facts** — the mostly numeric measures (price, unit cost, quantity).
5. **Build the schema** — implement it as a **star** or **snowflake** schema.

## Star schema with OLAP queries (my addition)
`ROLLUP` gives subtotals along a hierarchy; `CUBE` gives subtotals for **every** combination. Rows where a column is `NULL` (or `'ALL'` below) are the subtotal rows.
```sql
DROP TABLE IF EXISTS fact_sales, dim_date, dim_product, dim_store CASCADE;

-- Dimension tables: the "who / what / when / where"
CREATE TABLE dim_date    (date_key INT PRIMARY KEY, full_date DATE, month TEXT, quarter TEXT, year INT);
CREATE TABLE dim_product (product_key INT PRIMARY KEY, product_name TEXT, category TEXT);
CREATE TABLE dim_store   (store_key INT PRIMARY KEY, store_name TEXT, city TEXT);

-- Fact table: numbers (measures) + foreign keys to every dimension
CREATE TABLE fact_sales (
  date_key    INT REFERENCES dim_date,
  product_key INT REFERENCES dim_product,
  store_key   INT REFERENCES dim_store,
  units_sold  INT,
  revenue     NUMERIC(10,2)
);

INSERT INTO dim_date VALUES
  (20260105, '2026-01-05', 'Jan', 'Q1', 2026),
  (20260410, '2026-04-10', 'Apr', 'Q2', 2026);
INSERT INTO dim_product VALUES
  (1, 'Notebook', 'Stationery'),
  (2, 'Pen',      'Stationery'),
  (3, 'Headphones','Electronics');
INSERT INTO dim_store VALUES
  (10, 'Asha Stores', 'Pune'),
  (20, 'Ravi Mart',   'Jaipur');
INSERT INTO fact_sales VALUES
  (20260105, 1, 10, 30,  1500.00),
  (20260105, 3, 10,  2,  4000.00),
  (20260105, 2, 20, 50,   500.00),
  (20260410, 1, 20, 20,  1000.00),
  (20260410, 3, 20,  3,  6000.00),
  (20260410, 2, 10, 40,   400.00);

-- ROLLUP: subtotals along a hierarchy (city -> category), plus a grand total
SELECT s.city, p.category, SUM(f.revenue) AS revenue
FROM fact_sales f
JOIN dim_store   s ON s.store_key   = f.store_key
JOIN dim_product p ON p.product_key = f.product_key
GROUP BY ROLLUP (s.city, p.category)
ORDER BY s.city NULLS LAST, p.category NULLS LAST;
-- result:
--   city  |  category   | revenue
--  Jaipur | Electronics |  6000.00
--  Jaipur | Stationery  |  1500.00
--  Jaipur |             |  7500.00   ← Jaipur subtotal
--  Pune   | Electronics |  4000.00
--  Pune   | Stationery  |  1900.00
--  Pune   |             |  5900.00   ← Pune subtotal
--         |             | 13400.00   ← grand total

-- CUBE: subtotals for EVERY combination of quarter and category
SELECT COALESCE(d.quarter, 'ALL')  AS quarter,
       COALESCE(p.category, 'ALL') AS category,
       SUM(f.units_sold) AS units
FROM fact_sales f
JOIN dim_date    d ON d.date_key    = f.date_key
JOIN dim_product p ON p.product_key = f.product_key
GROUP BY CUBE (d.quarter, p.category)
ORDER BY GROUPING(d.quarter), d.quarter, GROUPING(p.category), p.category;
-- result:
--  quarter |  category   | units
--  Q1      | Electronics |     2
--  Q1      | Stationery  |    80
--  Q1      | ALL         |    82
--  Q2      | Electronics |     3
--  Q2      | Stationery  |    60
--  Q2      | ALL         |    63
--  ALL     | Electronics |     5    ← only CUBE gives "per category over all quarters"
--  ALL     | Stationery  |   140
--  ALL     | ALL         |   145
```
`ROLLUP(a, b)` = groups (a,b), (a), (). `CUBE(a, b)` = groups (a,b), (a), (b), (). `GROUPING(col)` returns 1 on a subtotal row for that column.

## Advantages and disadvantages
| Advantages | Disadvantages |
|---|---|
| **Simple access**: easy queries, less time to get data | Not great for **very complex relationships** |
| **Fast queries** (fewer joins than a normalized model) | Does not mix well with **normalized** models |
| **Flexible**: users explore relationships quickly | May struggle with **very large** data sets |
| Reduces redundancy and inconsistency in reports | Focuses on current data; **tracking history** needs extra work (e.g. slowly changing dimensions — my addition) |
| Easy for **non-technical** users to understand | |

**One line to remember:** facts are the numbers, dimensions are the context; pick the grain first, then build a star.

---
← [Data Mining Process](03-data-mining-process.md) | [Section overview](README.md) · [Quick view](notes.md) | [Data Marts](05-data-marts.md) →

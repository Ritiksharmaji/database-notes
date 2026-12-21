# Data Marts
> Part of **Data Warehouse and Data Mining** (GeeksforGeeks DBMS tutorial, section 9). Notes are in my own words.

A **data mart** is a **smaller slice of a data warehouse** made for **one department or business unit**. Less data → **faster queries** and easier management.
- Works with BI tools like **Tableau, Power BI, QlikView**.
- Designed around **one department's needs**.
- Can scale **horizontally** (more nodes/users) or **vertically** (bigger machine).
- Usually has **one owner** (finance, marketing or sales).

## Types of data mart
### 1. Dependent data mart (top-down)
Takes its data **from the central warehouse**. The warehouse is built first (from sources via ETL). Common in **large** organizations.
```
 Sources ──ETL──► DATA WAREHOUSE ──► Sales mart
                                 ──► Finance mart
```
### 2. Independent data mart (bottom-up)
Built **directly from sources**, no warehouse in between. A warehouse may be built from such marts later. Cheap; good for **small** organizations.
```
 Sources ──ETL──► Sales mart
 Sources ──ETL──► Finance mart     (no central warehouse)
```
### 3. Hybrid data mart
Takes data from **both** the warehouse **and** operational systems. Flexible for changing needs.
```
 DATA WAREHOUSE ─────┐
                     ├──► Hybrid mart
 Operational system ─┘
```

## Features
- **Subset** of a bigger warehouse or data lake.
- Tuned for **fast queries**.
- **Self-contained**: its own tables, indexes and models.
- **Security**: access limited to certain users or groups.
- **ETL**: data is extracted (from the DW or sources), transformed, and loaded into the mart.

## Why we need data marts
- Shorter query response time.
- Serves one department's work directly.
- Clear, single owner.
- Small data → fast retrieval.
- Makes departmental processes more efficient.
- Easier to design, build and maintain than a full warehouse.

## Advantages and disadvantages
| Advantages | Disadvantages |
|---|---|
| **Quick** to implement | **Limited scope**: not for company-wide analysis |
| **Cost-effective** (pick the type that fits the budget) | Many marts for many departments → **management overhead** |
| **Fast access** for the department | |
| Repeated queries reveal **trends** | |
| **Customizable** per department | |

## A dependent data mart in PostgreSQL (my addition)
A materialized view in its own schema behaves like a small mart: it stores only the sales department's slice and is **refreshed** like a scheduled ETL load.
```sql
DROP TABLE IF EXISTS fact_sales, dim_store CASCADE;
DROP SCHEMA IF EXISTS sales_mart CASCADE;

CREATE TABLE dim_store  (store_key INT PRIMARY KEY, city TEXT);
CREATE TABLE fact_sales (store_key INT REFERENCES dim_store, dept TEXT, revenue NUMERIC(10,2));
INSERT INTO dim_store  VALUES (10, 'Pune'), (20, 'Jaipur');
INSERT INTO fact_sales VALUES
  (10, 'Sales',     1500), (20, 'Sales',     2500),
  (10, 'Marketing',  300), (20, 'Marketing',  700);

-- Dependent data mart: a small, department-only slice taken FROM the warehouse
CREATE SCHEMA sales_mart;
CREATE MATERIALIZED VIEW sales_mart.revenue_by_city AS
SELECT s.city, SUM(f.revenue) AS revenue
FROM fact_sales f JOIN dim_store s USING (store_key)
WHERE f.dept = 'Sales'
GROUP BY s.city;

SELECT * FROM sales_mart.revenue_by_city ORDER BY city;
-- result:
--   city  | revenue
--  Jaipur | 2500.00
--  Pune   | 1500.00

-- New warehouse data arrives -> refresh the mart (like a scheduled ETL load)
INSERT INTO fact_sales VALUES (10, 'Sales', 1000);
REFRESH MATERIALIZED VIEW sales_mart.revenue_by_city;
SELECT * FROM sales_mart.revenue_by_city ORDER BY city;
-- result:
--   city  | revenue
--  Jaipur | 2500.00
--  Pune   | 2500.00

DROP SCHEMA sales_mart CASCADE;
```

**One line to remember:** dependent mart = from the warehouse, independent mart = straight from sources, hybrid = both.

---
← [Dimensional Data Modeling](04-dimensional-data-modeling.md) | [Section overview](README.md) · [Quick view](notes.md) | [Apache HBase](06-apache-hbase.md) →

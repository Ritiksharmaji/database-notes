# Applications of SQL
> Part of **SQL Basics** (GeeksforGeeks SQL tutorial, section 1). Notes are in my own words.

SQL is used wherever **structured data** must be stored, read, changed and deleted **reliably**, from small apps to huge companies.

| Area | What SQL does there | Real-life example |
|---|---|---|
| **1. Database management (DBMS)** | create tables, schemas, indexes; alter them when needs change; delete or archive old data while keeping integrity; keep data well organised | a college admin builds and changes the `students` schema |
| **2. Data analysis & BI** | `SELECT` to fetch exactly what is needed; aggregates `SUM`, `AVG`, `COUNT`; `WHERE`, `GROUP BY`, `ORDER BY` to filter and sort; feeds BI reports | monthly sales by region |
| **3. Web & app development** | apps keep **ACID** guarantees (Atomicity, Consistency, Isolation, Durability); `COMMIT` saves good work, `ROLLBACK` undoes failed work | checkout in an online shop, banking app |
| **4. Data warehousing** | **ETL** – Extract, Transform, Load; combine data from many databases and platforms; keep it consistent; manage company-wide data | nightly load into a reporting warehouse |
| **5. Finance & banking** | track transactions, balances, loans; keep audit trails for regulators; handle very high volumes safely | ATM withdrawals, online banking, card payments |
| **6. Healthcare** | patient records, history, prescriptions, appointments; controlled access for doctors and staff; research analytics | hospital system tracking treatments and lab results |
| **7. Inventory & supply chain** | products, suppliers and stock in real time; automatic re-ordering; finding slow parts of the chain | a large online retailer running warehouses worldwide |

A tiny example of the "analysis" use (my addition):
```sql
DROP TABLE IF EXISTS store_sale CASCADE;
CREATE TABLE store_sale (sale_id INT, region TEXT, amount NUMERIC(8,2));
INSERT INTO store_sale VALUES (1,'North',1200),(2,'South',800),(3,'North',450),(4,'East',990),(5,'South',300);

SELECT region, COUNT(*) AS sales, SUM(amount) AS total, ROUND(AVG(amount), 2) AS average
FROM store_sale
GROUP BY region
ORDER BY total DESC;
-- result:
--  region | sales |  total  | average
-- --------+-------+---------+---------
--  North  |     2 | 1650.00 |  825.00
--  South  |     2 | 1100.00 |  550.00
--  East   |     1 |  990.00 |  990.00
```

**In short:** anywhere there is structured data – banks, hospitals, shops, websites, analytics – SQL is the tool.

---
← [SQL Wildcard Characters](06-sql-wildcard-characters.md) | [Section overview](README.md) · [Quick view](notes.md) | [SQL Career Paths](08-sql-career-paths.md) →

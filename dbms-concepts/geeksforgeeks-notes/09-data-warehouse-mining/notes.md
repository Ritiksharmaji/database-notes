# Data Warehouse and Data Mining
> Source topics: GeeksforGeeks DBMS tutorial, section 9. Notes are in my own words.

## ===== Data Warehousing =====
A **data warehouse (DW)** collects data from **many sources**, combines it, and stores it in **one central place**. It keeps **current and historical** data, organized so that it is easy to **query, analyze and report** on. Its main job is to support **decision making** with reliable, consistent data, even at very large scale.

### Why we need a data warehouse
| Need | Explanation |
|---|---|
| **Large-scale storage** | Normal databases hold MBs to GBs; warehouses hold **TBs of long-term history** |
| **Analytics** | Databases run daily transactions; warehouses are built for **complex analysis** |
| **Unified view** | Data from many systems is merged into **one picture** |
| **Trend analysis** | History shows patterns and helps **forecasting** |
| **Business intelligence (BI)** | Feeds BI tools so managers get insights quickly |

### Components
```
 Data sources          ETL                Warehouse               Access
 ------------     -------------     -----------------------     ------------
 Shop DB    ─┐                       ┌───────────────────┐  ──► Sales mart ──► Dashboards
 CRM        ─┼──► Extract →          │ Central DW         │  ──► HR mart    ──► Reports
 Web logs   ─┤    Transform →  ───►  │ (+ metadata)       │  ──► OLAP tools ──► BI apps
 Excel/API  ─┘    Load               └───────────────────┘
```
1. **Data sources**: operational systems, databases, external feeds.
2. **ETL**: **Extract** data, **Transform** it into a clean usable format, **Load** it into the DW.
3. **Warehouse database**: the central store of cleaned data, usually **multidimensional**.
4. **Metadata**: "data about data" — structure, origin, meaning and use of each field.
5. **Data marts**: smaller subsets for one department.
6. **OLAP tools**: multidimensional analysis (slice, dice, drill down, roll up).
7. **End-user tools**: dashboards, reports, BI applications.

### Types of data warehouse
| Type | Idea |
|---|---|
| **Enterprise DW (EDW)** | One central warehouse for the **whole organization** |
| **Operational Data Store (ODS)** | Near **real-time** operational data for daily work, not deep analysis |
| **Data mart** | Subset for **one business area** |
| **Cloud DW** | Hosted in the cloud; elastic and flexible (e.g. Snowflake, BigQuery, Redshift — my examples) |
| **Big data DW** | Holds huge structured **and** unstructured data |
| **Virtual DW** | Queries many sources **without copying** the data physically |
| **Hybrid DW** | Mix of on-premises and cloud |
| **Real-time DW** | Processes **streaming** data for instant insights |

### Database (DBMS) vs Data Warehouse
| Point | Operational database | Data warehouse |
|---|---|---|
| Purpose | Run transactions and operations | Analysis and decisions |
| Data | **Current** | **Historical** |
| Usage | Insert, update, daily transactions | Reports, trends, forecasting, BI |
| Scope | Usually one application | Whole organization |
| Optimized for | **Fast writes** | **Complex reads** |
| Time horizon | Now | Many years |
| Example (mine) | A college's admission system storing today's applications | A state education board comparing pass rates of all colleges over 10 years |

(My addition) This is the classic **OLTP vs OLAP** split: OLTP = many small, fast transactions on current data; OLAP = few big read-only queries over history.

### Challenges in building a warehouse
1. **Gathering data**: sources can **push** changes, or the DW can **pull** on a schedule. Perfect, instant sync is expensive, so a **small delay** is normally accepted.
2. **Schema design**: every source has its own format, so the DW keeps one **cleaned, unified** version, not raw copies.
3. **Transformation and cleansing**: fix typos and invalid codes using **reference data**; use **fuzzy matching** for near-duplicates ("Bengaluru" vs "Bangalore").
4. **Propagating updates**: easy if schemas match; if not, it becomes a **view-maintenance** problem (keeping derived data in step with the sources).
5. **Summarization**: store **aggregates** (e.g. total sales per category per month) so queries are fast without scanning every detail row.

### Real-world examples (my own wording)
**E-commerce shop:**
- Gather: orders, returns, payments, clicks, delivery status.
- Schema: a **star schema** (sales fact + product, customer, date dimensions).
- Cleanse: standardize customer names, cities, category labels.
- Update: near real-time or scheduled loads.
- Summaries: best sellers, demand by region, delivery performance.

**Bank:**
- Gather: ATM, net-banking, card and loan records.
- Integrate: core banking, CRM, fraud-detection systems.
- Cleanse: fix account details, transaction logs, addresses.
- Update: **nightly batch** loads.
- Summaries: daily cash flow, high-risk accounts, profit per customer.

### Advantages and disadvantages
| Advantages | Disadvantages |
|---|---|
| Faster, better decisions from central data | **High setup cost** |
| Strong BI and operational insight | Needs **skilled staff** |
| High data quality and consistency | **Long** setup and integration time |
| Scales with growing data | Combining very different sources is hard |

**One line to remember:** a data warehouse is a cleaned, integrated, historical, read-optimized copy of the business, filled by ETL and used for analysis.

## ===== Data Warehouse Design Approaches =====
The design approach decides **data consistency, performance, integration effort and time to first insight**. Two common approaches:
- **Top-down**: design the **whole warehouse first**, then build data marts from it.
- **Bottom-up**: build **data marts first** for urgent needs, then join them into a warehouse.

### Components of the architecture
| Component | Role |
|---|---|
| **External sources** | Where data comes from: **structured** (DB tables, spreadsheets), **semi-structured** (XML, JSON), **unstructured** (emails, images) |
| **Staging area** | Temporary space where raw data is **cleaned and validated**; the **ETL** happens here |
| **Data warehouse** | Central store of organized, cleansed data **plus metadata** |
| **Data marts** | Focused subsets for teams such as sales or marketing |
| **Data mining** | Analysis of DW data to find **patterns and trends** |

### Top-down approach (Bill Inmon)
```
 Sources ──► Staging/ETL ──► ENTERPRISE DATA WAREHOUSE ──► Finance mart
                                (single source of truth)  ──► Sales mart
                                                           ──► HR mart
```
Steps:
1. Build the **central warehouse** first: collect, integrate and clean all data via ETL.
2. Build **department marts** (finance, marketing, …) that take their data **from** the warehouse.

| Advantages | Disadvantages |
|---|---|
| One consistent view for all departments (fewer report mismatches) | **High cost**, long time to build |
| High consistency and reliability | Complex; needs skilled people and careful planning |
| Easy maintenance: fix once centrally, all marts benefit | **Not flexible** when needs change |
| Scalable: new marts are easy to add | Less business-user input (IT drives it) |
| Strong governance (security, access, compliance) | Processing delays can hurt real-time reports |
| Less duplication; faster reporting; easier source integration | Data ownership can be unclear |

### Bottom-up approach (Ralph Kimball)
```
 Sources ──► Sales mart  ─┐
 Sources ──► HR mart     ─┼──► (later) integrated DATA WAREHOUSE
 Sources ──► Finance mart─┘
```
Steps:
1. Build **data marts** for individual departments to meet immediate needs.
2. Over time, **connect and merge** the marts into one warehouse.

| Advantages | Disadvantages |
|---|---|
| Faster reports, quick insights | **Inconsistent views** (marts built differently) |
| Step-by-step rollout with **early wins** | **Data silos** and duplication |
| User-centric; business users involved | Hard to integrate different marts later |
| Very flexible, easy to customize | Repeated work if teams build similar marts |
| Immediate value | Maintenance grows with each new mart |

(My addition) Kimball's marts stay consistent if they share **conformed dimensions** (the same date, product, customer tables). That is the "bus architecture".

**One line to remember:** Inmon = warehouse first, then marts (top-down, consistent but slow); Kimball = marts first, then warehouse (bottom-up, fast but risk of silos).

## ===== Data Mining Process =====
**Data mining** uses **statistics, machine learning and AI** to find **hidden patterns, relationships and trends** in large data sets, and turns raw data into **insight for prediction and decisions**.

### Data mining and business intelligence (pyramid)
Value grows as data moves **up** the pyramid.
```
                     /\
                    /  \     Decision making          ← executives, managers
                   /----\
                  /      \   Data mining (patterns)   ← analysts
                 /--------\
                /          \  Data exploration         ← analysts (stats, queries, OLAP)
               /------------\
              /              \ Data preprocessing      ← data engineers
             /----------------\
            /  Data sources    \  (DBs, files, logs)   ← DBAs, data professionals
           /--------------------\
```

### Data mining is a mix of many fields
```
   Statistics      Machine learning      Database systems
          \               |                   /
           \              |                  /
            +------  DATA MINING  ----------+
           /              |                  \
          /               |                   \
 Visualization   Pattern recognition   High-performance / distributed computing
```
(Field names are the usual textbook list — the page shows this only as a picture.)

### Steps of the data mining process
1. **Define the problem**
   - Pick the key variables and make first **hypotheses** about how they relate.
   - **Domain experts and data-mining experts work together** from start to end.
2. **Collect the data**
   - Collect it in a **consistent** way.
   - **Training and test data should come from the same distribution**, otherwise the model won't generalize.
3. **Preprocess the data**
   - Data usually comes from databases, data warehouses and data marts.
   - **Outliers**: either (a) **detect and remove** them here, or (b) use **robust** modeling methods that are not hurt by them.
   - **Scaling**: bring features to a common range so each contributes fairly.
   - **Encoding**: turn categories into numbers (e.g. city → 0/1 columns).
   - **Feature selection**: keep only useful columns.
4. **Build and estimate the model**
   - Try **several** techniques, compare their results, choose the best.
5. **Interpret the model and draw conclusions**
   - The final model must be **understandable** and useful for decisions.

```
 Define problem → Collect data → Preprocess → Build models → Interpret → Decide
        ↑                                                          |
        └────────────── refine (the process is iterative) ─────────┘
```

Preprocessing in SQL (my addition): flag an outlier and min-max scale a column to 0..1.
```sql
DROP TABLE IF EXISTS student_score CASCADE;
CREATE TABLE student_score (name TEXT, study_hours INT, marks INT);
INSERT INTO student_score VALUES
  ('Asha', 2, 40), ('Ravi', 5, 65), ('Neha', 8, 90), ('Karan', 4, 55), ('Meera', 40, 60);

-- 1. Outlier check: flag values more than 1.5 standard deviations from the mean
SELECT name, study_hours,
       ABS(study_hours - AVG(study_hours) OVER ()) > 1.5 * STDDEV_POP(study_hours) OVER () AS is_outlier
FROM student_score ORDER BY name;
-- result:
--  name  | study_hours | is_outlier
--  Asha  |           2 | f
--  Karan |           4 | f
--  Meera |          40 | t      ← 40 hours is far from the others
--  Neha  |           8 | f
--  Ravi  |           5 | f

-- 2. Min-max scaling of marks to the range 0..1
SELECT name, marks,
       ROUND((marks - MIN(marks) OVER ())::numeric
             / (MAX(marks) OVER () - MIN(marks) OVER ()), 2) AS marks_scaled
FROM student_score ORDER BY name;
-- result:
--  name  | marks | marks_scaled
--  Asha  |    40 |         0.00
--  Karan |    55 |         0.30
--  Meera |    60 |         0.40
--  Neha  |    90 |         1.00
--  Ravi  |    65 |         0.50
```

### Major issues in data mining
- Supporting **different kinds of knowledge** for different users.
- Using **background (domain) knowledge** to guide mining.
- **Interactive** exploration and flexible querying.
- **Data cleaning**: noisy, missing and inconsistent records.
- **Pattern evaluation**: keep only patterns that are **interesting and useful**.
- **Efficiency and scalability** on big data.
- **Parallel, distributed and incremental** mining (update results when new data arrives).
- **Presenting results**: visualizations and summaries people understand.

### Other names for data mining
**Knowledge Discovery in Databases (KDD)**, knowledge extraction, data/pattern analysis, **data archaeology**, information harvesting.

**One line to remember:** define → collect → clean → model → interpret; mining is only as good as the cleaned data you give it.

## ===== Dimensional Data Modeling =====
**Dimensional modeling** is a design technique for data warehouses. It is optimized for **fast reads (SELECT)**, and is the model behind most **OLAP** systems. Data is split into **facts** (numbers to measure) and **dimensions** (context to describe them). The simple shape makes reporting easy.

### Core elements
| Element | Meaning | Example (mine, from a shop) |
|---|---|---|
| **Fact** | A measurable business number | revenue, units sold, discount |
| **Dimension** | A way to categorize/describe the fact | product, store, date, customer |
| **Attribute** | A property of a dimension, used to filter/group | store: city, state, pincode |
| **Fact table** | Central table of measures + **foreign keys** to dimensions | `fact_sales` |
| **Dimension table** | Descriptive table joined to the fact table by a key; usually **denormalized** | `dim_product(product_key, name, category)` |

### Star and snowflake schema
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

### Types of dimensions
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

### Steps to build a dimensional model
1. **Identify the business objective** (sales, HR, marketing…). Most important step; the data must be good enough to support it.
2. **Identify the granularity (grain)** — the **lowest level of detail** one fact row stands for (e.g. "one product in one store on one day"). It decides which questions you can answer.
3. **Identify dimensions and their attributes** — the things that describe the facts; attributes become columns (date dimension: year, month, weekday).
4. **Identify the facts** — the mostly numeric measures (price, unit cost, quantity).
5. **Build the schema** — implement it as a **star** or **snowflake** schema.

### Star schema with OLAP queries (my addition)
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

### Advantages and disadvantages
| Advantages | Disadvantages |
|---|---|
| **Simple access**: easy queries, less time to get data | Not great for **very complex relationships** |
| **Fast queries** (fewer joins than a normalized model) | Does not mix well with **normalized** models |
| **Flexible**: users explore relationships quickly | May struggle with **very large** data sets |
| Reduces redundancy and inconsistency in reports | Focuses on current data; **tracking history** needs extra work (e.g. slowly changing dimensions — my addition) |
| Easy for **non-technical** users to understand | |

**One line to remember:** facts are the numbers, dimensions are the context; pick the grain first, then build a star.

## ===== Data Marts =====
A **data mart** is a **smaller slice of a data warehouse** made for **one department or business unit**. Less data → **faster queries** and easier management.
- Works with BI tools like **Tableau, Power BI, QlikView**.
- Designed around **one department's needs**.
- Can scale **horizontally** (more nodes/users) or **vertically** (bigger machine).
- Usually has **one owner** (finance, marketing or sales).

### Types of data mart
#### 1. Dependent data mart (top-down)
Takes its data **from the central warehouse**. The warehouse is built first (from sources via ETL). Common in **large** organizations.
```
 Sources ──ETL──► DATA WAREHOUSE ──► Sales mart
                                 ──► Finance mart
```
#### 2. Independent data mart (bottom-up)
Built **directly from sources**, no warehouse in between. A warehouse may be built from such marts later. Cheap; good for **small** organizations.
```
 Sources ──ETL──► Sales mart
 Sources ──ETL──► Finance mart     (no central warehouse)
```
#### 3. Hybrid data mart
Takes data from **both** the warehouse **and** operational systems. Flexible for changing needs.
```
 DATA WAREHOUSE ─────┐
                     ├──► Hybrid mart
 Operational system ─┘
```

### Features
- **Subset** of a bigger warehouse or data lake.
- Tuned for **fast queries**.
- **Self-contained**: its own tables, indexes and models.
- **Security**: access limited to certain users or groups.
- **ETL**: data is extracted (from the DW or sources), transformed, and loaded into the mart.

### Why we need data marts
- Shorter query response time.
- Serves one department's work directly.
- Clear, single owner.
- Small data → fast retrieval.
- Makes departmental processes more efficient.
- Easier to design, build and maintain than a full warehouse.

### Advantages and disadvantages
| Advantages | Disadvantages |
|---|---|
| **Quick** to implement | **Limited scope**: not for company-wide analysis |
| **Cost-effective** (pick the type that fits the budget) | Many marts for many departments → **management overhead** |
| **Fast access** for the department | |
| Repeated queries reveal **trends** | |
| **Customizable** per department | |

### A dependent data mart in PostgreSQL (my addition)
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

## ===== Apache HBase =====
**HBase** is an open-source, distributed **NoSQL** database that runs on top of **HDFS**. It is modeled on Google's **Bigtable** (2006 paper). It uses a **column-family** model for **huge, sparse, semi-structured** data and gives **real-time random reads and writes** across a cluster.
- Story: Facebook moved its messaging system (chat, email, SMS together) to HBase in 2010.

### Data model
- A table is a set of **rows**, each with a unique **row key**; rows are **sorted by row key**.
- Columns are grouped into **column families**; a full column name is `family:qualifier`.
- Each **cell** can keep **many versions**, told apart by a **timestamp**.
- Empty cells are not stored, so **sparse** tables (many empty columns) are cheap.
```
 Table: student_activity
 row key      | info:name | info:city | marks:maths | marks:physics
 -------------+-----------+-----------+-------------+--------------
 s001         | Asha      | Pune      | 88 (t2), 81 (t1)
 s002         | Ravi      |           |             | 74
 (blank cells are simply not stored; "(t1)", "(t2)" = versions by timestamp)
```
(The sample table is mine.)

### Features
- **Distributed** storage across cluster machines.
- **Horizontal scaling**: add RegionServers.
- **Strong consistency** (not eventual).
- Efficient with **sparse** data.
- **Row-level atomic** reads/writes.
- **Automatic sharding**: tables split into **regions** as they grow.
- **Versioning** with timestamps.
- Works with **HDFS and MapReduce**.

### Architecture (master–slave on HDFS)
```
                 ZooKeeper  (who is alive, master election, where is hbase:meta)
                     |
        HMaster (+ backup HMaster)
        assigns regions, balances load, DDL, recovery
                     |
     +---------------+---------------+
     |                               |
 RegionServer 1                  RegionServer 2
  ├─ WAL (write-ahead log)        ├─ WAL
  ├─ BlockCache (read cache)      ├─ BlockCache
  ├─ Region A [rows a..m]         ├─ Region C [rows ...]
  │    └─ MemStore → HFiles       │    └─ MemStore → HFiles
  └─ Region B [rows n..z]         └─ ...
                     |
                   HDFS  (stores HFiles and WAL files, replicated)
```
| Component | Job |
|---|---|
| **HMaster** | Assigns regions to RegionServers; watches their health; create/delete/alter tables; **load-balances**; coordinates **recovery**; a **backup HMaster** takes over if it fails |
| **RegionServer** | Serves client reads/writes; hosts many regions (from different tables) |
| ↳ **MemStore** | In-memory write buffer; **flushed** to disk when full |
| ↳ **HFile** | The on-disk data files in HDFS |
| ↳ **BlockCache** | Keeps frequently read blocks in memory |
| ↳ **WAL** | Every change is written here **first** (before MemStore) so it can be **replayed** after a crash |
| **Region** | A horizontal piece of a table: a **continuous row-key range**. One RegionServer serves it at a time. It **splits in two** when it gets too big |
| **ZooKeeper** | Tracks live RegionServers; helps elect the HMaster; stores coordination info; helps clients find the `hbase:meta` table |
| **HDFS** | Stores HFiles and WAL files; its **replication** protects against hardware failure |

**Write path (my addition):** client → WAL → MemStore → (when full) flush to a new HFile. **Read path:** BlockCache → MemStore → HFiles.

### HBase shell example (my addition)
```
-- no-run  (HBase shell, not SQL)
create 'student_activity', 'info', 'marks'
put 'student_activity', 's001', 'info:name', 'Asha'
put 'student_activity', 's001', 'marks:maths', '88'
get 'student_activity', 's001'
scan 'student_activity', {STARTROW => 's001', STOPROW => 's010'}
```

### Limitations
- **No native SQL** (tools like Phoenix or Hive add it on top — my addition).
- Atomicity only **per row**; no general multi-row transactions.
- **Complex** to run; needs Hadoop and distributed-systems skills.
- Overkill for **small** data sets.
- Good at **row-key lookups and range scans**, bad at **joins** and complex relational queries.

Related: Hive vs HBase — Hive = SQL-like **batch analytics** over files; HBase = **real-time** key-value/column store.

**One line to remember:** HBase = Bigtable on HDFS — sorted row keys, column families, regions on RegionServers, HMaster + ZooKeeper to coordinate.

## ===== Apache Hive =====
**Hive** is a **data warehouse and ETL tool** on top of **Hadoop**. It gives an **SQL-like language (HiveQL)** to query huge data sets stored in **HDFS**. It is built for **batch processing and analytics (OLAP)**, **not for OLTP**.

What it does:
- Manages **structured** data as tables.
- Keeps table **schemas in a database** (the metastore).
- Processes data that lives in HDFS.
- Gives optimization and ease of use that raw MapReduce code lacks.
- **Partitions** data to speed up queries.
- Reads many Hadoop file formats.

Background: Hive was created at **Facebook**; later used by companies like Amazon and Netflix.

### Features
1. **SQL-like interface (HiveQL)**: SQL users can query Hadoop without writing MapReduce code.
2. **Data warehousing**: aggregation, ad-hoc queries, reports (OLAP).
3. **Partitioning and bucketing**: read only the relevant part of the data.
   - **Partition** = a folder per value (e.g. one folder per `year`).
   - **Bucket** = rows hashed into a fixed number of files (e.g. by `student_id`).
4. **UDFs** (user-defined functions): add your own functions.
5. **File formats**: TEXTFILE, SEQUENCEFILE, ORC, RCFILE and more.
6. **Metadata storage** in an RDBMS: **Derby** (single user) or **MySQL** (multi-user).
7. **Optimizations**: **predicate pushdown** (filter early), **column pruning** (read only needed columns), **parallel execution**, compression (**DEFLATE**, **Snappy**).

### Components
| Component | Role |
|---|---|
| **HCatalog** | Table and storage management layer, so **Pig, MapReduce** and others can read/write Hive tables |
| **WebHCat** | **HTTP (REST)** interface to run Hive, Pig, MapReduce jobs and manage Hive metadata |

### Modes
| Mode | When |
|---|---|
| **Local mode** | One machine; small data; testing |
| **MapReduce mode** | Full Hadoop cluster; large data; parallel processing |

### HiveQL example (my addition)
```
-- no-run  (HiveQL, runs on Hive, not PostgreSQL)
CREATE TABLE exam_result (student_id INT, subject STRING, marks INT)
PARTITIONED BY (exam_year INT)
CLUSTERED BY (student_id) INTO 8 BUCKETS
STORED AS ORC;

LOAD DATA INPATH '/data/results_2025.csv' INTO TABLE exam_result PARTITION (exam_year = 2025);

-- only the exam_year=2025 folder is read (partition pruning)
SELECT subject, AVG(marks) FROM exam_result WHERE exam_year = 2025 GROUP BY subject;
```

### Advantages and disadvantages
| Advantages | Disadvantages |
|---|---|
| **Scales** to very large data | **Batch-oriented**, not for real-time/interactive use |
| **Familiar** SQL-like syntax | **High latency** compared to an RDBMS |
| Integrates with **Pig, MapReduce, Spark** | Needs Hadoop/distributed computing knowledge |
| Partitioning and bucketing speed up queries | Tied to Hadoop, less flexible elsewhere |
| Extensible with **UDFs** | |

**One line to remember:** Hive = SQL-like batch analytics on Hadoop files, with schemas kept in a metastore.

## ===== Architecture and Working of Hive =====
Hive turns a **HiveQL** query into **Hadoop jobs** (MapReduce, **Tez** or **Spark**) and runs them on data in **HDFS**. It hides MapReduce coding. Mainly for **batch processing and ETL** on structured data.

### Architecture
```
  CLI   Web UI   JDBC/ODBC clients          ← User Interface
            \      |      /
             +---- Driver ----+              ← session, parse, validate, lifecycle
                  |      ^
                  v      |
               Compiler <──── metadata ──── Metastore (MySQL / PostgreSQL / Derby)
                  |                          table schemas, types, partitions
                  v  (DAG of jobs)
           Execution Engine (MapReduce / Tez / Spark)
                  |
                HDFS  (Text, Sequence, RC, ORC, Parquet, Avro files)
```
| Component | Job |
|---|---|
| **User Interface** | CLI, Hive Web UI, **JDBC**, **ODBC**; takes HiveQL and sends it to the Driver |
| **Driver** | Controls the **whole life of a query**; works with compiler, optimizer, engine; parsing, validation, **sessions** |
| **Compiler** | Turns HiveQL into an **execution plan** — a **DAG** of MapReduce/Tez/Spark jobs; optimizes the logical plan (removes unneeded steps) |
| **Metastore** | Stores **metadata**: schemas, data types, **partitions**; kept in an RDBMS; key to **schema-on-read** |
| **Execution Engine** | Runs the plan as physical jobs (MapReduce default, Tez, Spark); reads data from HDFS |
| **HDFS** | Storage layer where table data files live |

(My addition) **Schema-on-read** means the files in HDFS are just files; Hive applies the table schema **when reading**. An RDBMS is **schema-on-write**: data is checked when inserted.

### How a query runs (step by step)
```
 User/UI ──1 execute──► Driver ──2 compile──► Compiler ──3 get metadata──► Metastore
                                                 ▲                              |
                                                 └──────4 send metadata─────────┘
 Driver ◄──5 plan──── Compiler
 Driver ──6 run plan──► Execution Engine ──► MapReduce/Tez/Spark on HDFS
 User/UI ◄──7 results── Driver
```
1. The interface (CLI/Web UI, via JDBC/ODBC) sends the query to the **Driver** (execute call).
2. The Driver creates a **session handle** and asks the **Compiler** for a plan.
3. The Compiler asks the **Metastore** for the metadata it needs.
4. The Metastore sends the metadata back.
5. The Compiler returns the finished **execution plan** to the Driver.
6. The **Execution Engine** runs the plan with MapReduce, Tez or Spark.
7. The result goes back to the user through the same interface.

### Storage formats
Text file, Sequence file, RCFile, **ORC**, **Parquet**, Avro. (ORC and Parquet are **columnar** — best for analytics; my addition.)

### Execution engines
| Engine | Notes |
|---|---|
| **MapReduce** | Traditional, default; slower but reliable and fault-tolerant |
| **Tez** | DAG-based; faster than MapReduce |
| **Spark** | **In-memory**; usually the fastest |

### Hive Metastore vs HDFS
| Point | Hive Metastore | HDFS |
|---|---|---|
| Stores | **Metadata** | **Actual data** |
| Storage type | RDBMS (MySQL, Derby, …) | Distributed file system |
| Contents | Table schemas, partition info | Table data files |
| Used by | Driver and Compiler | Execution Engine |

**In short:** UI → Driver → Compiler (+ Metastore) → plan → Execution Engine → HDFS → results back.

### One line to remember
A warehouse is a clean historical copy for analysis (built top-down or bottom-up, modeled as facts + dimensions, sliced into marts), mining finds patterns in it, and on Hadoop, Hive gives SQL-style batch analytics while HBase gives real-time key-based access.

## Practice questions

**Q1.** A college wants a warehouse to answer "how many students enrolled per course per semester per campus". Name the fact table, its measure, its grain and three dimensions.
<details><summary>Answer</summary>

- Fact table: `fact_enrollment`, measure: `students_enrolled` (count).
- Grain: **one course in one semester at one campus**.
- Dimensions: `dim_course` (name, department, credits), `dim_semester` (term, year), `dim_campus` (name, city). Optionally `dim_student` if the grain is one row per student enrollment.
</details>

**Q2.** For `GROUP BY ROLLUP (city, category)` and `GROUP BY CUBE (city, category)`, list the grouping sets each produces. Which one gives "total per category across all cities"?
<details><summary>Answer</summary>

- ROLLUP: (city, category), (city), () — 3 grouping sets.
- CUBE: (city, category), (city), (category), () — 4 grouping sets.
- Only **CUBE** gives (category) alone, i.e. the total per category across all cities.
</details>

**Q3.** A small startup needs sales reports in two weeks and has no warehouse. Which data mart type and which design approach fit? What is the long-term risk?
<details><summary>Answer</summary>

An **independent data mart** built with the **bottom-up (Kimball)** approach. Long-term risk: as more independent marts appear they become **silos** with inconsistent definitions and duplicated data, which are hard to merge later — reduce this by sharing **conformed dimensions** from the start.
</details>

**Q4.** In Hive, which component returns table schemas to the compiler, and where is the actual table data stored? Why is Hive a poor choice for a ticket-booking app?
<details><summary>Answer</summary>

The **Metastore** (backed by an RDBMS such as MySQL/Derby) supplies the schemas; the actual data lives in **HDFS**. A booking app is **OLTP**: it needs many small, fast, transactional reads and writes. Hive is **batch-oriented with high latency** and is meant for OLAP, so it does not fit (an RDBMS — or HBase for key lookups at huge scale — would).
</details>

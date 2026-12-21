# Data Warehouse and Data Mining — quick view
> Source topics: GeeksforGeeks DBMS tutorial, section 9. Notes are in my own words.

A one-page summary of this section for revision. The full notes, with diagrams, PostgreSQL star-schema demos and HBase/Hive examples, are in the topic files listed in [README.md](README.md).

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [Data warehousing](01-data-warehousing.md) | One central, cleaned store of current + historical data from many sources, built for analysis. |
| 02 | [Design approaches](02-data-warehouse-design-approaches.md) | **Inmon** = warehouse first, then marts (top-down); **Kimball** = marts first, then warehouse (bottom-up). |
| 03 | [Data mining process](03-data-mining-process.md) | Define → collect → clean → model → interpret, to find hidden patterns (also called KDD). |
| 04 | [Dimensional data modeling](04-dimensional-data-modeling.md) | **Facts** are the numbers, **dimensions** the context; pick the grain, then build a star. |
| 05 | [Data marts](05-data-marts.md) | A small slice for one department: dependent (from the DW), independent (from sources) or hybrid. |
| 06 | [Apache HBase](06-apache-hbase.md) | Bigtable-style NoSQL on HDFS: sorted row keys, column families, regions, real-time reads/writes. |
| 07 | [Apache Hive](07-apache-hive.md) | SQL-like (**HiveQL**) batch analytics on Hadoop files; OLAP, not OLTP. |
| 08 | [Hive architecture](08-architecture-and-working-of-hive.md) | UI → Driver → Compiler (+ Metastore) → plan → Execution Engine → HDFS → results. |

## Key definitions

| Term | Meaning |
|---|---|
| **Data warehouse (DW)** | Central store of integrated, historical data for reporting and decisions |
| **ETL** | Extract from sources, Transform (clean, unify), Load into the DW |
| **Staging area** | Temporary place where raw data is cleaned and validated during ETL |
| **Metadata** | Data about data: structure, origin and meaning of each field |
| **OLAP** | Multidimensional analysis: slice, dice, drill down, roll up |
| **Data mart** | Department-sized subset of warehouse (or source) data |
| **Grain** | The lowest level of detail one fact row stands for |
| **Fact table** | Measures + foreign keys to dimensions |
| **Dimension table** | Descriptive, usually denormalized context (product, date, store) |
| **ODS** | Near real-time operational data store for daily work |

## Operational DB vs data warehouse

| Point | Operational database | Data warehouse |
|---|---|---|
| Purpose | run transactions | analysis and decisions |
| Data | current | historical (many years) |
| Optimized for | fast writes | complex reads |
| Scope | usually one application | whole organization |

## Pipeline and star schema

```
 Sources ──► Staging / ETL ──► Data warehouse (+ metadata) ──► Data marts ──► OLAP / BI / dashboards

 Star schema:            dim_date
                            |
          dim_product ── fact_sales ── dim_store
                            |
                        dim_customer
 Snowflake = dimensions normalized further (dim_product → dim_category): less space, more joins.
```

**Steps to build a dimensional model:** business objective → grain → dimensions and attributes → facts → star or snowflake schema.

## Dimension types to know

| Type | Idea |
|---|---|
| **Conformed** | One dimension shared by many fact tables (one `dim_date` everywhere) |
| **Role-playing** | One dimension used in several roles (order date, ship date) |
| **Degenerate** | A value kept in the fact table with no own table (invoice number) |
| **Junk** | Many small flags packed into one table |
| **Outrigger** | A dimension linked to another dimension, not to the fact |
| **Shrunken** | Smaller subset of a big dimension (`dim_month` from `dim_date`) |

## Hadoop tools side by side

| Point | HBase | Hive |
|---|---|---|
| Kind | NoSQL column-family database | Data warehouse / ETL tool |
| Access | real-time random reads and writes by row key | SQL-like HiveQL, batch, high latency |
| Key parts | HMaster, RegionServers, regions, ZooKeeper | Driver, Compiler, Metastore, Execution Engine |
| Storage | HFiles + WAL in HDFS | table files in HDFS, schemas in the Metastore (RDBMS) |
| Use for | huge sparse data, key lookups | OLAP reports over huge files |

**HBase write path:** WAL → MemStore → flush to HFile. **Read path:** BlockCache → MemStore → HFiles.
**Hive engines:** MapReduce (default, slower), Tez (DAG, faster), Spark (in-memory, usually fastest).

## Common confusions

- **Dependent vs independent mart:** dependent pulls from the warehouse; independent is built straight from sources and risks **silos**.
- **Top-down** is consistent but slow and costly; **bottom-up** is fast but marts can disagree.
- **Star vs snowflake:** star is denormalized (fewer joins); snowflake normalizes dimensions (more joins).
- **Hive is not a database for OLTP;** HBase is NoSQL with **strong** consistency, not eventual.
- **Metastore** holds metadata only; the actual data is in **HDFS**.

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

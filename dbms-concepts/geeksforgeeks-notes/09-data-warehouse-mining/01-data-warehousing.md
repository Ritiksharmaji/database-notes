# Data Warehousing
> Part of **Data Warehouse and Data Mining** (GeeksforGeeks DBMS tutorial, section 9). Notes are in my own words.

A **data warehouse (DW)** collects data from **many sources**, combines it, and stores it in **one central place**. It keeps **current and historical** data, organized so that it is easy to **query, analyze and report** on. Its main job is to support **decision making** with reliable, consistent data, even at very large scale.

## Why we need a data warehouse
| Need | Explanation |
|---|---|
| **Large-scale storage** | Normal databases hold MBs to GBs; warehouses hold **TBs of long-term history** |
| **Analytics** | Databases run daily transactions; warehouses are built for **complex analysis** |
| **Unified view** | Data from many systems is merged into **one picture** |
| **Trend analysis** | History shows patterns and helps **forecasting** |
| **Business intelligence (BI)** | Feeds BI tools so managers get insights quickly |

## Components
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

## Types of data warehouse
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

## Database (DBMS) vs Data Warehouse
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

## Challenges in building a warehouse
1. **Gathering data**: sources can **push** changes, or the DW can **pull** on a schedule. Perfect, instant sync is expensive, so a **small delay** is normally accepted.
2. **Schema design**: every source has its own format, so the DW keeps one **cleaned, unified** version, not raw copies.
3. **Transformation and cleansing**: fix typos and invalid codes using **reference data**; use **fuzzy matching** for near-duplicates ("Bengaluru" vs "Bangalore").
4. **Propagating updates**: easy if schemas match; if not, it becomes a **view-maintenance** problem (keeping derived data in step with the sources).
5. **Summarization**: store **aggregates** (e.g. total sales per category per month) so queries are fast without scanning every detail row.

## Real-world examples (my own wording)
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

## Advantages and disadvantages
| Advantages | Disadvantages |
|---|---|
| Faster, better decisions from central data | **High setup cost** |
| Strong BI and operational insight | Needs **skilled staff** |
| High data quality and consistency | **Long** setup and integration time |
| Scales with growing data | Combining very different sources is hard |

**One line to remember:** a data warehouse is a cleaned, integrated, historical, read-optimized copy of the business, filled by ETL and used for analysis.

---
[Section overview](README.md) · [Quick view](notes.md) | [Data Warehouse Design Approaches](02-data-warehouse-design-approaches.md) →

# Data Warehouse Design Approaches
> Part of **Data Warehouse and Data Mining** (GeeksforGeeks DBMS tutorial, section 9). Notes are in my own words.

The design approach decides **data consistency, performance, integration effort and time to first insight**. Two common approaches:
- **Top-down**: design the **whole warehouse first**, then build data marts from it.
- **Bottom-up**: build **data marts first** for urgent needs, then join them into a warehouse.

## Components of the architecture
| Component | Role |
|---|---|
| **External sources** | Where data comes from: **structured** (DB tables, spreadsheets), **semi-structured** (XML, JSON), **unstructured** (emails, images) |
| **Staging area** | Temporary space where raw data is **cleaned and validated**; the **ETL** happens here |
| **Data warehouse** | Central store of organized, cleansed data **plus metadata** |
| **Data marts** | Focused subsets for teams such as sales or marketing |
| **Data mining** | Analysis of DW data to find **patterns and trends** |

## Top-down approach (Bill Inmon)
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

## Bottom-up approach (Ralph Kimball)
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

---
← [Data Warehousing](01-data-warehousing.md) | [Section overview](README.md) · [Quick view](notes.md) | [Data Mining Process](03-data-mining-process.md) →

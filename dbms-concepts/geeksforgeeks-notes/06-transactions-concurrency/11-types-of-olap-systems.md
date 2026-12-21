# Types of OLAP Systems
> Part of **Transactions and Concurrency Control** (GeeksforGeeks DBMS tutorial, section 6). Notes are in my own words.

**OLAP (Online Analytical Processing)** is software for **analysing** large data collected from many sources. It uses a **multidimensional model** (a "cube"), e.g. sales by **region × product × month**.

(Why in this section? OLTP = many small transactions — the topic of this file. OLAP = big read-only analysis. They are opposites.) (my addition)

## Main OLAP servers
1. Relational OLAP (ROLAP)
2. Multidimensional OLAP (MOLAP)
3. Hybrid OLAP (HOLAP)
4. Transparent OLAP (TOLAP)

### 1. ROLAP — relational, star schema
- Shows data as multidimensional **without** storing it as a cube.
- Data stays in **normal relational tables** (often a star schema) and is queried with **SQL**.
- **Slice / dice** = just add `WHERE` conditions.
- Scales to **very large** data, because relational databases are good at that.

```
            +-----------+
            | dim_time  |
            +-----+-----+
                  |
+-----------+  +--+--------+  +-------------+
| dim_store |--| fact_sales|--| dim_product |
+-----------+  +-----------+  +-------------+
```

### 2. MOLAP — multidimensional, cube
- Data is stored on disk in a special **multidimensional array**.
- Each **cell** = one combination of dimension values, holding a **measure** (fact), e.g. qty sold.
- Cells are laid out in a fixed order, so the DB jumps directly to a cell (fast random access).
- ROLAP stores only rows that exist (non-zero facts). MOLAP has a cell for **every** combination, so many cells are empty → the array is **sparse**. Indexing and hashing are used to handle this.
- Strengths: very fast reads, great for slice and dice, heavy calculations are **pre-computed** when the cube is built.

```
               product
             Pen  Book
region North [10]  [5]
       South [ 7]  [3]     <- one 2-D layer of the cube (third axis: month)
```

### 3. HOLAP — hybrid
- Mix of ROLAP and MOLAP.
- **Detailed** data stays in relational tables (scales like ROLAP).
- **Summaries** are kept in cubes (fast like MOLAP).
- Cubes are smaller than in pure MOLAP.

### 4. TOLAP — transparent
- Works **directly** on an existing RDBMS.
- Users get OLAP features **without moving data** into a separate OLAP system.
- Tight link between OLAP and the normal relational database.

## Other kinds of OLAP
| Type | Idea |
|---|---|
| **Web OLAP (WOLAP)** | Used through a **browser**; 3-tier (client, middleware, DB server); nothing to install. |
| **Desktop OLAP (DOLAP)** | User downloads a slice of data and analyses it **locally**; cheap, limited features. |
| **Mobile OLAP** | Analysis from **phones/tablets** over wireless. (Don't confuse its short name with Multidimensional OLAP.) |
| **Spatial OLAP (SOLAP)** | OLAP + **GIS** (maps); handles text, image and map (vector) data in one interface. |
| **Real-time OLAP** | OLTP + OLAP together; analysis as data changes; unified view across sources; supports prediction. (Don't confuse with Relational OLAP.) |
| **Cloud OLAP (COLAP)** | Hosted in the **cloud**; no own servers; scalable, cheap, highly available, built-in disaster recovery. |
| **Big Data OLAP (BOLAP)** | Works on huge data from platforms like **Hadoop**; complex queries at scale. |
| **In-memory OLAP (IOLAP)** | Keeps data in **RAM** for very fast, real-time analysis, data mining and prediction. |

## Quick comparison (my addition)
| Point | ROLAP | MOLAP | HOLAP |
|---|---|---|---|
| Storage | Relational tables | Cube arrays | Detail in tables, summary in cube |
| Speed | Slower | Fastest | In between |
| Data size | Very large | Limited | Large |
| Pre-computation | Little | Heavy | Summaries only |

## Advantages
- Fast answers to queries.
- Handles big, complex queries quickly.
- Multidimensional analysis (by time, region, product ...).
- Flexible: you can define dimensions, hierarchies and calculations.
- Helps take better business decisions.

## Disadvantages
- Complex to set up; needs special skills.
- Multidimensional storage needs a lot of space.
- Not meant for transaction processing (bad for OLTP work).
- Can slow down with extremely large data.

**One line to remember:** ROLAP = SQL on tables, MOLAP = pre-built cube, HOLAP = both.

---
← [Log-Based Recovery](10-log-based-recovery.md) | [Section overview](README.md) · [Quick view](notes.md) | [Transactions in PostgreSQL (my addition)](12-transactions-in-postgresql.md) →

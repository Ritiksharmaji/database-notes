# Architecture and Working of Hive
> Part of **Data Warehouse and Data Mining** (GeeksforGeeks DBMS tutorial, section 9). Notes are in my own words.

Hive turns a **HiveQL** query into **Hadoop jobs** (MapReduce, **Tez** or **Spark**) and runs them on data in **HDFS**. It hides MapReduce coding. Mainly for **batch processing and ETL** on structured data.

## Architecture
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

## How a query runs (step by step)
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

## Storage formats
Text file, Sequence file, RCFile, **ORC**, **Parquet**, Avro. (ORC and Parquet are **columnar** — best for analytics; my addition.)

## Execution engines
| Engine | Notes |
|---|---|
| **MapReduce** | Traditional, default; slower but reliable and fault-tolerant |
| **Tez** | DAG-based; faster than MapReduce |
| **Spark** | **In-memory**; usually the fastest |

## Hive Metastore vs HDFS
| Point | Hive Metastore | HDFS |
|---|---|---|
| Stores | **Metadata** | **Actual data** |
| Storage type | RDBMS (MySQL, Derby, …) | Distributed file system |
| Contents | Table schemas, partition info | Table data files |
| Used by | Driver and Compiler | Execution Engine |

**In short:** UI → Driver → Compiler (+ Metastore) → plan → Execution Engine → HDFS → results back.

---
← [Apache Hive](07-apache-hive.md) | [Section overview](README.md) · [Quick view](notes.md)

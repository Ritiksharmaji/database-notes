# Apache Hive
> Part of **Data Warehouse and Data Mining** (GeeksforGeeks DBMS tutorial, section 9). Notes are in my own words.

**Hive** is a **data warehouse and ETL tool** on top of **Hadoop**. It gives an **SQL-like language (HiveQL)** to query huge data sets stored in **HDFS**. It is built for **batch processing and analytics (OLAP)**, **not for OLTP**.

What it does:
- Manages **structured** data as tables.
- Keeps table **schemas in a database** (the metastore).
- Processes data that lives in HDFS.
- Gives optimization and ease of use that raw MapReduce code lacks.
- **Partitions** data to speed up queries.
- Reads many Hadoop file formats.

Background: Hive was created at **Facebook**; later used by companies like Amazon and Netflix.

## Features
1. **SQL-like interface (HiveQL)**: SQL users can query Hadoop without writing MapReduce code.
2. **Data warehousing**: aggregation, ad-hoc queries, reports (OLAP).
3. **Partitioning and bucketing**: read only the relevant part of the data.
   - **Partition** = a folder per value (e.g. one folder per `year`).
   - **Bucket** = rows hashed into a fixed number of files (e.g. by `student_id`).
4. **UDFs** (user-defined functions): add your own functions.
5. **File formats**: TEXTFILE, SEQUENCEFILE, ORC, RCFILE and more.
6. **Metadata storage** in an RDBMS: **Derby** (single user) or **MySQL** (multi-user).
7. **Optimizations**: **predicate pushdown** (filter early), **column pruning** (read only needed columns), **parallel execution**, compression (**DEFLATE**, **Snappy**).

## Components
| Component | Role |
|---|---|
| **HCatalog** | Table and storage management layer, so **Pig, MapReduce** and others can read/write Hive tables |
| **WebHCat** | **HTTP (REST)** interface to run Hive, Pig, MapReduce jobs and manage Hive metadata |

## Modes
| Mode | When |
|---|---|
| **Local mode** | One machine; small data; testing |
| **MapReduce mode** | Full Hadoop cluster; large data; parallel processing |

## HiveQL example (my addition)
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

## Advantages and disadvantages
| Advantages | Disadvantages |
|---|---|
| **Scales** to very large data | **Batch-oriented**, not for real-time/interactive use |
| **Familiar** SQL-like syntax | **High latency** compared to an RDBMS |
| Integrates with **Pig, MapReduce, Spark** | Needs Hadoop/distributed computing knowledge |
| Partitioning and bucketing speed up queries | Tied to Hadoop, less flexible elsewhere |
| Extensible with **UDFs** | |

**One line to remember:** Hive = SQL-like batch analytics on Hadoop files, with schemas kept in a metastore.

---
← [Apache HBase](06-apache-hbase.md) | [Section overview](README.md) · [Quick view](notes.md) | [Architecture and Working of Hive](08-architecture-and-working-of-hive.md) →

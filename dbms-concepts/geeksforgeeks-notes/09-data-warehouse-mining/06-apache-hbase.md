# Apache HBase
> Part of **Data Warehouse and Data Mining** (GeeksforGeeks DBMS tutorial, section 9). Notes are in my own words.

**HBase** is an open-source, distributed **NoSQL** database that runs on top of **HDFS**. It is modeled on Google's **Bigtable** (2006 paper). It uses a **column-family** model for **huge, sparse, semi-structured** data and gives **real-time random reads and writes** across a cluster.
- Story: Facebook moved its messaging system (chat, email, SMS together) to HBase in 2010.

## Data model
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

## Features
- **Distributed** storage across cluster machines.
- **Horizontal scaling**: add RegionServers.
- **Strong consistency** (not eventual).
- Efficient with **sparse** data.
- **Row-level atomic** reads/writes.
- **Automatic sharding**: tables split into **regions** as they grow.
- **Versioning** with timestamps.
- Works with **HDFS and MapReduce**.

## Architecture (master–slave on HDFS)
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

## HBase shell example (my addition)
```
-- no-run  (HBase shell, not SQL)
create 'student_activity', 'info', 'marks'
put 'student_activity', 's001', 'info:name', 'Asha'
put 'student_activity', 's001', 'marks:maths', '88'
get 'student_activity', 's001'
scan 'student_activity', {STARTROW => 's001', STOPROW => 's010'}
```

## Limitations
- **No native SQL** (tools like Phoenix or Hive add it on top — my addition).
- Atomicity only **per row**; no general multi-row transactions.
- **Complex** to run; needs Hadoop and distributed-systems skills.
- Overkill for **small** data sets.
- Good at **row-key lookups and range scans**, bad at **joins** and complex relational queries.

Related: Hive vs HBase — Hive = SQL-like **batch analytics** over files; HBase = **real-time** key-value/column store.

**One line to remember:** HBase = Bigtable on HDFS — sorted row keys, column families, regions on RegionServers, HMaster + ZooKeeper to coordinate.

---
← [Data Marts](05-data-marts.md) | [Section overview](README.md) · [Quick view](notes.md) | [Apache Hive](07-apache-hive.md) →

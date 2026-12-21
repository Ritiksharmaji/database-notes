# Row-Oriented vs Column-Oriented Data Stores
> Part of **Relational Algebra and Calculus** (GeeksforGeeks DBMS tutorial, section 5). Notes are in my own words.

How data is laid out on disk has a big effect on speed. Databases use two main layouts.

Sample data (my own):
```
id | name  | age | dept
 1 | Asha  | 25  | IT
 2 | Ravi  | 31  | HR
 3 | Neha  | 28  | Sales
```

## Row-oriented store
- All the values of **one row** are stored **together** in the same disk block.
- Data is read **row by row**.

```
Disk block (row store):
[1, Asha, 25, IT] [2, Ravi, 31, HR] [3, Neha, 28, Sales]
```
- Reading a whole row is fast — one place on disk.
- But `SELECT avg(age)` still reads **every column** of every row, even though it needs only `age`.
- Used by traditional RDBMS for **OLTP** (online transaction processing: many small inserts/updates).

**Advantages**
1. Great for **OLTP**: frequent inserts, updates, deletes.
2. Efficient when the **whole row** is needed (e.g. "show order #123").
3. **Simple and familiar** to anyone who knows relational databases.

**Disadvantages**
1. **Slow analytics** that touch only a few columns over many rows.
2. **More storage**, less chance to compress (neighbouring values have different types).
3. Performance can **drop as data grows** very large.

## Column-oriented store
- All the values of **one column** are stored **together**.

```
id   block: [1, 2, 3]
name block: [Asha, Ravi, Neha]
age  block: [25, 31, 28]
dept block: [IT, HR, Sales]
```
- `SELECT avg(age)` reads **only the age block**.
- Similar values sit next to each other → **compression** works very well (e.g. run-length encoding, my addition).
- Rebuilding a full row means **stitching** values from many blocks → more work.
- Used for **OLAP** (online analytical processing) and **data warehouses**.

**Advantages**
1. Very strong for **analytics on huge data**.
2. **Faster column queries** — only the needed columns are scanned.
3. **Better storage efficiency** through compression.

**Disadvantages**
1. **Full-row reads** need extra processing.
2. **Not good for OLTP** — many small writes are slow (one insert touches every column block).
3. Queries can be **more complex** and may need special tuning or languages.

## Comparison table
| Point | Row-oriented | Column-oriented |
|---|---|---|
| Storage | Row by row | Column by column |
| Optimized for | Transactions (**OLTP**) | Analytics (**OLAP**) |
| Examples | MySQL, PostgreSQL, Oracle, SQL Server | Amazon Redshift, HBase, Cassandra (as listed by the source) |
| Query speed | Fast for whole rows | Fast for a few columns |
| Storage efficiency | Lower, less compression | High compression |
| Scaling | Traditional (vertical) scaling; can slow with growth | Designed for horizontal scaling and partitioning |
| Full-row retrieval | Simple | More complex |
| Schema | Fixed schema | Flexible / schema-less (e.g. HBase) |
| Table shape | Narrow ("thin") tables | Wide, sparse tables |

(my addition) Careful in interviews: **HBase and Cassandra** are better called **wide-column stores** (column-*family* NoSQL). They group columns into families but are still row-key based. **Pure analytic column stores** are things like **Amazon Redshift, ClickHouse, Google BigQuery, Snowflake, DuckDB**. Postgres is row-oriented, but extensions (e.g. Citus columnar) add column storage.

**Key takeaway:** many writes, whole-row reads → **row store**. Big scans over a few columns → **column store**.

---
← [Relational Calculus and Tuple Relational Calculus (TRC)](06-relational-calculus-and-tuple-relational-calculus.md) | [Section overview](README.md) · [Quick view](notes.md)

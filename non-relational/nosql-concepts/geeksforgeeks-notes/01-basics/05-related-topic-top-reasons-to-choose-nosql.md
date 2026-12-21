# Related topic: Top Reasons to Choose NoSQL
> Part of **NoSQL Basics** (GeeksforGeeks NoSQL tutorial, section 1). Notes are in my own words.

Relational databases are the traditional choice for storing data and running reliable transactions. But modern apps handle **huge volumes of real-time data** and **many user requests**, and big platforms produce so much data and so many queries that a traditional database struggles to stay fast, mostly around **scaling**. NoSQL is offered as an answer.

Why NoSQL is preferred for many modern apps:
- **high-speed** operations
- **flexible** data storage
- **easy horizontal scaling**
- **distributed** data storage
- **better handling** of unstructured data that grows fast

NoSQL suits **large volumes of unstructured data** whose **requirements change over time**.

## Reason 1: Multi-model (flexible schema)
A relational database needs a **fixed schema** of tables and columns. When requirements change, you must **restructure**. NoSQL needs **no predefined schema** and can keep different kinds of data side by side.
- **Flexible schema**: the structure grows with the app.
- **Agile development**: good for fast projects that must ship quickly.
- **Varied data types**: add new kinds of data without restructuring the whole database.

## Reason 2: Easily scalable
**Scalability is the main reason** people choose NoSQL. Scaling a relational database is complicated and costly.
- **Effortless scaling**: many NoSQL systems use a **masterless, peer-to-peer** design (every node is equal, like Cassandra).
- **Easy expansion**: add new servers to the cluster quickly, with little or no downtime.
- **Performance boost**: more servers means more read and write capacity.

(my addition) Not every NoSQL system is masterless. MongoDB uses a **primary + secondaries** replica set, and scales out by **sharding**.

## Reason 3: Distributed
NoSQL spreads data over many places (data centres, cloud regions) to work at **global scale**.
- **Global distribution**: better reliability, and users read from a nearby copy.
- **Continuous availability**: the system keeps running when a node fails.

## Reason 4: Redundancy and zero downtime
NoSQL handles **hardware failure in its design**, so the app stays available.
- **Multiple copies**: data is stored on **several nodes**, so it stays reachable when one fails.
- **Zero downtime**: the app keeps working during hardware failures.
- **Built-in redundancy**: developers do not have to build their own copy/failover system.

```text
Redundancy with 3 copies (replication factor 3)  (my addition)
   write "order 42"
        |
   +----+----+---------+
   v         v         v
 node A    node B    node C      node B dies -> reads/writes go to A and C
 copy 1    copy 2    copy 3      the app does not notice
```

## Reason 5: Big data applications
NoSQL is tuned for **handling large volumes quickly**, which suits big data.
- **Massive data handling**: built to scale and process very large data sets.
- **Optimised performance**: avoids bottlenecks in fast, high-volume environments.

## When to use NoSQL vs SQL
NoSQL is **not right for every app**; SQL can be better for some data.
- **Transactional data**: **SQL** is the ideal choice. It is designed to process and manage transactions well.
- **Analytical data**: the source says **NoSQL** is usually a better fit for large analytical workloads, and that SQL was not designed for analytics and may struggle with large data sets.

(my addition) This last claim is too strong. Analytical **SQL** engines (data warehouses such as BigQuery, Redshift, Snowflake, or PostgreSQL with good indexes) are excellent at analytics. A fairer rule: pick by **data shape and access pattern**, not by "SQL = transactions, NoSQL = analytics".

**One line to remember:** teams pick NoSQL mainly for easy scale-out, flexible schema and built-in redundancy, and keep SQL for strict transactional work.

---
← [Related topic: Advantages and Disadvantages of SQL vs NoSQL](04-related-topic-advantages-and-disadvantages-of-sql.md) | [Section overview](README.md) · [Quick view](notes.md)

# RDBMS vs HBase
> Part of **Advanced DBMS Topics** (GeeksforGeeks DBMS tutorial, section 8). Notes are in my own words.

## RDBMS (Relational DBMS)
- Stores data in **tables** (rows and columns) and uses **SQL**. Examples: MySQL, PostgreSQL, Oracle.
- Data must be **structured**; tables are linked by keys.
- Follows the **three-level architecture**: external (user views), conceptual (logical structure), internal (physical storage). This gives **data abstraction** and **data independence**.
- **Advantages:** great for structured data; **ACID** transactions; integrity with **candidate, primary and foreign keys**; easy SQL.
- **Disadvantages:** hard to **scale horizontally** (across many servers); **fixed schema** makes changes hard; weak with **big data**.

## HBase (Hadoop Database)
- A **NoSQL**, column-family database with a **flexible schema**, running on top of **HDFS**.
- Built for **huge**, unstructured and semi-structured data spread over many machines.
- Practical only inside the **Hadoop ecosystem**.
- Related: **MapReduce** splits big data, processes parts in parallel (**Map**), then combines the results (**Reduce**).
- **Advantages:** scales to **petabytes**; flexible schema; distributed with high availability and fault tolerance.
- **Disadvantages:** complex to set up and run; **not fully ACID**; **no SQL** support of its own.

## When to use which
| Use RDBMS when … | Use HBase when … |
|---|---|
| Data is small/medium and fits one server | Data is huge and must spread over many servers |
| You need strong consistency and transactions (banking, shop orders) | Data is unstructured/semi-structured, not neat rows and columns |
| Data is well structured | You need real-time reads/analytics on very big data |

## Comparison
| Point | RDBMS | HBase |
|---|---|---|
| Query language | SQL | No SQL (API calls / shell) |
| Schema nature | **Static** (fixed) | **Dynamic** (columns added freely) |
| Data retrieval | Slower at very large scale | Faster for key lookups at scale |
| Guarantees | **ACID** | Designed around the **CAP theorem** |
| Sparse data | Handles poorly (many NULLs) | Handles well (empty cells cost nothing) |
| Capacity | Limited by one server's config | Grows by adding machines |
| Referential integrity | Built-in (foreign keys) | Not built-in |
| Backup / recovery | Native tools | Complex, depends on Hadoop setup |

**One line to remember:** RDBMS = structured + ACID + SQL on one big server; HBase = flexible + huge + many machines, no joins/SQL.

---
← [Query Optimization (in Relational Algebra)](03-query-optimization.md) | [Section overview](README.md) · [Quick view](notes.md) | [Challenges of Database Security](05-challenges-of-database-security.md) →

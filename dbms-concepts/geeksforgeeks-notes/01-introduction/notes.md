# Introduction to DBMS — quick view
> Source topics: GeeksforGeeks DBMS tutorial, section 1. Notes are in my own words.

A one-page summary of this section for revision. The full notes, with runnable PostgreSQL examples, are in the topic files listed in [README.md](README.md).

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [What is a DBMS?](01-what-is-a-dbms.md) | Software in the middle that stores, organizes and serves data to many clients safely. |
| 02 | [Components of a DBMS](02-components-of-a-dbms.md) | Six parts: hardware, software, data, procedures, access language, people. |
| 03 | [Types of DBMS](03-types-of-dbms.md) | Relational, NoSQL, object-oriented, hierarchical (tree), network (graph), cloud. |
| 04 | [Relational vs NoSQL databases](04-relational-vs-nosql-databases.md) | Fixed tables + joins + strong ACID vs flexible shapes + easy horizontal scale. |
| 05 | [Database Languages](05-database-languages.md) | SQL commands split into DDL, DML, DCL, TCL and DQL. |
| 06 | [Applications of DBMS](06-applications-of-dbms.md) | Banking, e-commerce, healthcare, education, social media, data science. |
| 07 | [Need for DBMS](07-need-for-dbms.md) | Why a DBMS beats separate files: less redundancy, consistency, security, relations. |
| 08 | [DBMS Architecture](08-dbms-architecture.md) | 1-tier (one machine), 2-tier (client ↔ DB), 3-tier (client ↔ app server ↔ DB). |

## Key definitions

| Term | Meaning |
|---|---|
| **DBMS** | Software that stores, organizes and returns data; sits between the database and its clients. |
| **Operational data** | The real user data (`name = 'Ravi'`). |
| **Metadata** | Data about data (column `age` is `INTEGER`, table size, created date). |
| **DBA** | Database Administrator: security, performance, user accounts. |
| **Schema** | Blueprint of tables, columns and relationships. |
| **Data redundancy** | Same fact stored in many places; leads to **inconsistency**. |
| **Data independence** | Change storage/schema without changing the programs. |

## SQL command groups

```
                         SQL
   +---------+---------+------+-----+------+
   |   DDL   |   DML   | DCL  | TCL | DQL  |
   |structure|  rows   |rights| txn | read |
```

| Group | Purpose | Commands |
|---|---|---|
| **DDL** | Structure / schema | `CREATE`, `ALTER`, `DROP`, `TRUNCATE`, `COMMENT`, `RENAME` |
| **DML** | Change rows | `INSERT`, `UPDATE`, `DELETE`, `MERGE`, `CALL`, `EXPLAIN PLAN`, `LOCK TABLE` |
| **DCL** | Permissions | `GRANT`, `REVOKE` |
| **TCL** | Transactions | `COMMIT`, `ROLLBACK`, `SAVEPOINT` |
| **DQL** | Read only | `SELECT` |

## Types of DBMS in one table

| Type | Shape | Strength / weakness | Example |
|---|---|---|---|
| **Relational** | Tables, PK/FK, SQL | Strict rules and relations | PostgreSQL, MySQL, Oracle |
| **NoSQL** | Key-value, document, wide-column, graph | Huge data, scales out | MongoDB, Cassandra, Redis |
| **Object-oriented** | Objects with attributes + methods | Complex data types | ObjectDB, db4o |
| **Hierarchical** | Tree, **one parent** per record | Fast, but rigid; bad at many-to-many | IBM IMS |
| **Network** | Graph, **many parents** allowed | Handles many-to-many | IDS, TurboIMAGE |
| **Cloud** | Hosted, SQL or NoSQL | Scale on demand, provider maintains | Amazon RDS, MongoDB Atlas, BigQuery |

## Architecture at a glance

| Point | 1-tier | 2-tier | 3-tier |
|---|---|---|---|
| Client talks to | Itself | Database (JDBC/ODBC) | Application server |
| Users | One | Few to moderate | Many |
| Security | Lowest | Medium | Highest |
| Main downside | Single user, no sharing | Poor scaling, tight coupling | More complex, extra hop, cost |
| Example | MS Access | School library desktop app | Online store |

## Common confusions

- **`TRUNCATE` vs `DELETE` vs `DROP`:** `TRUNCATE` is **DDL** and empties the table (table stays); `DELETE` is **DML** and removes chosen rows; `DROP` removes the table itself.
- **`MERGE` is DML**, not DDL: it is an "upsert" on rows.
- **`SELECT` is DQL**; it only reads.
- **Hierarchical vs network:** one parent vs many parents.
- **2-tier vs 3-tier:** in 3-tier the client **never** touches the database directly.
- File systems are still fine for "just files" (personal files, embedded logs, static media); use a DBMS when data is shared, related, large or must be correct.

## Practice questions
**Q1.** Which SQL group does each command belong to: `GRANT`, `TRUNCATE`, `SAVEPOINT`, `MERGE`, `SELECT`?
<details><summary>Answer</summary>

`GRANT` → DCL, `TRUNCATE` → DDL, `SAVEPOINT` → TCL, `MERGE` → DML, `SELECT` → DQL.
</details>

**Q2.** A college keeps student phone numbers in both the library file and the hostel file. Asha changes her number and only the hostel file is updated. Which problem is this, and how does a DBMS fix it?
<details><summary>Answer</summary>

This is **data redundancy** causing **inconsistency**. A DBMS stores the phone number **once** in a central `students` table that both library and hostel apps read, so one update is seen everywhere.
</details>

**Q3.** Your team builds a food delivery app used by thousands of users on phones. Which architecture should you pick, and why not 2-tier?
<details><summary>Answer</summary>

**3-tier.** The phone app talks to an application server (API), which talks to the DB. In 2-tier, every phone would connect straight to the database: poor scalability, credentials on the client (security risk), and every DB change would need an app update (tight coupling).
</details>

**Q4.** Name the DBMS type: (a) each record has exactly one parent; (b) a record can have many parents; (c) data stored as JSON documents.
<details><summary>Answer</summary>

(a) **Hierarchical** (e.g., IBM IMS). (b) **Network** (e.g., IDS). (c) **NoSQL - document** (e.g., MongoDB).
</details>

### One line to remember
**A DBMS is the manager between data and users: it removes duplication, keeps data correct and safe, speaks SQL (DDL/DML/DCL/TCL/DQL), comes in relational and NoSQL families, and is usually deployed as 3-tier in real apps.**

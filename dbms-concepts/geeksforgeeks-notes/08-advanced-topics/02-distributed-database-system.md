# Distributed Database System
> Part of **Advanced DBMS Topics** (GeeksforGeeks DBMS tutorial, section 8). Notes are in my own words.

A **distributed database system (DDBS)** is a group of databases kept at **different physical places** and connected by a **network**. The data lives on many sites, but the **user sees one single database**.
- Data near the user → **faster local access**.
- Many sites work at once → **parallel processing**.

```
          User sees ONE database
                   |
        +----------+----------+
        |          |          |
   Site: Delhi  Site: Pune  Site: Chennai
   (local DB)   (local DB)  (local DB)
        \__________|__________/
              network links
```

## Types of distributed database
### 1. Homogeneous
- **All sites use the same** OS, DBMS and data structure.
- Same query language and interface everywhere; easy to integrate; sync is efficient.
- Example (mine): a school chain where every branch runs PostgreSQL 17 with the same tables, and branches sync each night.

### 2. Heterogeneous
- Sites can use **different DBMSs, schemas or data models**. Queries and transactions become harder.
- Some sites may not even know about the others, so a **translation layer (middleware)** is needed.
- Good for joining systems after a company merger, or for cooperation between organizations.
- Query optimization and transaction management are complex.
- Example (mine): a hospital group with MySQL for appointments, MongoDB for scanned reports and PostgreSQL for billing, with middleware giving one query view.

### 3. Client-server
- A **server** stores and manages the data; **clients** send queries over the network.
- Central control, distributed access. Clients can be light; the server does heavy work.
- Easy resource management; the server can be tuned; scale by adding clients.
- Example (mine): a food-delivery mobile app (client) calling one central database server for menus and orders.

### 4. Peer-to-peer
- **All nodes are equal**; there is no fixed client or server.
- Every node stores data **and** answers queries.
- **No single point of failure**, high availability, built-in redundancy.
- Examples: blockchain networks (each peer keeps a copy of the ledger), file-sharing networks.

### 5. Cloud-based
- Runs on a cloud platform, often across many **regions**.
- Infrastructure is hidden and sold as **DBaaS** (Database as a Service). Good when the load goes up and down.
- Auto scaling and replication, **pay-as-you-go**, global availability, disaster recovery.
- Examples: **Google Cloud Spanner** (global relational DB), **Amazon DynamoDB** (key-value/document), **Azure Cosmos DB** (multi-model, global).

## Key components and challenges
### Replication
Keep **copies of the same data** at two or more sites. **Full replication** = every site has the whole database.
- Good: higher availability; queries can run in parallel and locally.
- Bad: every update must reach **all copies**, or the copies disagree. More overhead; concurrency control is harder.

### Fragmentation
Split a relation into **smaller pieces** and store each piece where it is used. The pieces must allow us to **rebuild the original table with no data loss**. No duplicate copies → no consistency problem between copies.
- **Horizontal fragmentation**: split by **rows**. Each row goes to at least one fragment. Rebuild with **UNION**.
- **Vertical fragmentation**: split by **columns**. Every fragment must keep a **candidate key** so the rebuild join is lossless. Rebuild with **JOIN**.
- **Hybrid**: mix fragmentation and replication (for example, fragment by city, then replicate each fragment twice).

```sql
DROP TABLE IF EXISTS employee, emp_delhi, emp_mumbai, emp_personal, emp_salary CASCADE;
CREATE TABLE employee (emp_id INT PRIMARY KEY, name TEXT, city TEXT, salary INT);
INSERT INTO employee VALUES
  (1, 'Asha',  'Delhi',  52000),
  (2, 'Ravi',  'Mumbai', 61000),
  (3, 'Neha',  'Delhi',  48000),
  (4, 'Karan', 'Mumbai', 70000);

-- Horizontal fragments: split by ROWS (one fragment per site)
CREATE TABLE emp_delhi  AS SELECT * FROM employee WHERE city = 'Delhi';
CREATE TABLE emp_mumbai AS SELECT * FROM employee WHERE city = 'Mumbai';

-- Vertical fragments: split by COLUMNS (both keep the key emp_id)
CREATE TABLE emp_personal AS SELECT emp_id, name, city FROM employee;
CREATE TABLE emp_salary   AS SELECT emp_id, salary     FROM employee;

-- Rebuild from horizontal fragments: UNION ALL
SELECT * FROM emp_delhi
UNION ALL
SELECT * FROM emp_mumbai
ORDER BY emp_id;

-- Rebuild from vertical fragments: JOIN on the common key
SELECT p.emp_id, p.name, p.city, s.salary
FROM emp_personal p JOIN emp_salary s ON s.emp_id = p.emp_id
ORDER BY p.emp_id;

-- result (both queries print the same original table):
--  emp_id | name  |  city  | salary
--       1 | Asha  | Delhi  |  52000
--       2 | Ravi  | Mumbai |  61000
--       3 | Neha  | Delhi  |  48000
--       4 | Karan | Mumbai |  70000
```

### Concurrency control
Keeps data correct when many transactions run **at the same time** (avoids **lost updates**, **dirty reads**). Goal: the parallel result equals some one-by-one (serial) result. Common methods: **locking**, **timestamp ordering**, **optimistic concurrency control**.

### Semantic heterogeneity
Two databases use the **same name but mean different things**, or use different formats/units. Example (mine): `price` is in rupees at one site and in US dollars at another. This must be resolved before data can be combined correctly.

## Where distributed databases are used
Company management information systems, multimedia applications, military control systems, hotel chains, manufacturing control systems.

## Advantages and disadvantages
| Advantages | Disadvantages |
|---|---|
| Faster processing (sites share the work) | Complex to manage and control |
| High reliability and availability | Security is harder (many sites, many links) |
| Lower operating cost | **Deadlocks** across sites must be handled, or data becomes inconsistent |
| Easy to grow: just add a site | Needs standards across different environments |
| Better data sharing and **local autonomy** | |

Related topics: federated DBMS, centralized vs decentralized vs distributed systems, multimedia databases, object-oriented DBMS.

**In short:** many sites, one logical database. Replication copies data for availability; fragmentation splits data and must be rebuildable without loss.

---
← [RAID (Redundant Array of Independent Disks)](01-raid.md) | [Section overview](README.md) · [Quick view](notes.md) | [Query Optimization (in Relational Algebra)](03-query-optimization.md) →

# Advanced DBMS Topics
> Source topics: GeeksforGeeks DBMS tutorial, section 8. Notes are in my own words.

## ===== RAID (Redundant Array of Independent Disks) =====
**RAID** joins many physical disks (HDD or SSD) into **one logical disk**. The goal is **more speed**, **more safety for data**, or both. If one disk dies, the other disks can often still give back the data. Every RAID level makes a different trade-off between **speed**, **usable space** and **fault tolerance**.

### How RAID works
| Idea | What it means |
|---|---|
| **Distribution (striping)** | Data is cut into blocks and written to many disks **in parallel** |
| **Mirroring** | The same data is copied to another disk (RAID 1) |
| **Parity** | An extra calculated value lets us **rebuild** lost data (RAID 5, RAID 6) |
| **Fault tolerance** | After a disk fails, the mirror or parity rebuilds the missing data |
| **Performance** | Many disks read/write at the same time, so the total speed goes up |

### RAID controller
The **RAID controller** manages the disks so they behave like one unit. It improves speed and handles disk failures.

| Type | Where it runs | Good | Bad |
|---|---|---|---|
| **Hardware RAID** | Own card, or a chip on the motherboard | Fast, reliable, takes load off the CPU | Costs money |
| **Software RAID** | The OS, using host CPU and RAM | Cheap, no special hardware | Shares CPU with other work, slower |
| **Firmware RAID** ("fake" or hybrid RAID) | Set up in BIOS/firmware at boot, an OS driver does the real work | Cheaper than hardware RAID | Still uses the CPU |

### Data redundancy
- Keeping **extra copies** uses more disk space, but makes the data **more reliable**.
- If a copy lives on another disk, we can recover after a failure and keep working.
- Without RAID, losing one disk can make the whole data set useless.

### How we judge a RAID level
1. **Reliability**: how many disk failures it survives without losing data (RAID 0 → none, RAID 5 → one, RAID 6 → two at the same time).
2. **Availability**: how much of the time the system is usable. RAID 1 keeps serving during one failure. RAID 5/6 stay up but get **slower while rebuilding**.
3. **Performance**:
   - **Response time**: how fast one request is answered.
   - **Throughput**: how much data per second (MB/s or IOPS).
   - Parity makes **writes slower** in RAID 5/6.
   - The workload matters (sequential vs random, read vs write).
   - More redundancy usually means slower writes.
4. **Capacity**: usable space after redundancy. With **N disks of B blocks** each:

| Level | Usable capacity |
|---|---|
| RAID 0 | N × B |
| RAID 1 | (N × B) / 2 (half is copies) |
| RAID 3 / 4 / 5 | (N − 1) × B |
| RAID 6 | (N − 2) × B |
| RAID 10 | (N / 2) × B |
| RAID 50 | (N − number of groups) × B |
| RAID 60 | (N − 2 × number of groups) × B |

Example (my addition): 6 disks of 2 TB each → RAID 0 = 12 TB, RAID 1/10 = 6 TB, RAID 5 = 10 TB, RAID 6 = 8 TB.

### RAID 0: Striping
Blocks are spread across disks with **no copy and no parity**.
```
 Disk 0   Disk 1   Disk 2   Disk 3
 ------   ------   ------   ------
  B0       B1       B2       B3
  B4       B5       B6       B7
  B8       B9       B10      B11
```
- **Reliability: 0.** Lose any disk → those blocks are gone for ever.
- **Capacity:** N × B (all space is usable).
- Good: easy, fastest, full space.
- Bad: one disk failure kills the whole array. Never use it for important data.

### RAID 1: Mirroring
Every block is written to **two (or more) disks**.
```
 Mirror pair A          Mirror pair B
 Disk 0   Disk 1        Disk 2   Disk 3
 ------   ------        ------   ------
  B0       B0  (copy)    B1       B1  (copy)
  B2       B2            B3       B3
```
- **Reliability:** at least 1 failure. Best case N/2 failures, if each failure is in a **different** pair.
- **Capacity:** (N × B) / 2.
- Good: full copy of everything, faster reads (read from either copy).
- Bad: expensive, only half the space is usable.

### RAID 2: Bit-level striping with Hamming code
- Data is split **bit by bit** across disks.
- Extra disks store **Hamming code** for error correction.
- Good: built-in error correction.
- Bad: complex and costly. **Almost never used** today (modern disks already have their own error correction).

### RAID 3: Byte-level striping with dedicated parity
```
 Disk 0   Disk 1   Disk 2   Disk 3 (parity)
 ------   ------   ------   ---------------
 byte0    byte1    byte2    P(0,1,2)
 byte3    byte4    byte5    P(3,4,5)
```
- Survives **one** disk failure (rebuild from parity + other disks).
- **Capacity:** (N − 1) × B.
- Good: great for **big sequential transfers** (video, backups); all disks work in parallel.
- Bad: needs one extra parity disk; slow for many small files.
- RAID 2 vs RAID 3: RAID 2 stripes **bits** and uses Hamming code; RAID 3 stripes **bytes** and uses simple parity.

### RAID 4: Block-level striping with dedicated parity
Same as RAID 3, but whole **blocks** are striped, and **one disk** holds the parity of each row.

**Parity = XOR.** Count the 1s in a row: **even → parity 0**, **odd → parity 1**.

Worked example (my own bits):
```
          Disk 0  Disk 1  Disk 2  Disk 3 | Parity disk
 Row 1:     1       0       1       1    |    1   (three 1s = odd)
 Row 2:     0       1       1       0    |    0   (two 1s = even)
 Row 3:     1       1       1       1    |    0   (four 1s = even)
```
Now **Disk 2 dies**. Rebuild each lost bit = XOR of the remaining bits and the parity:
```
 Row 1: 1 XOR 0 XOR 1 XOR (parity 1) = 1   → Disk 2 had 1  ✔
 Row 2: 0 XOR 1 XOR 0 XOR (parity 0) = 1   → Disk 2 had 1  ✔
 Row 3: 1 XOR 1 XOR 1 XOR (parity 0) = 1   → Disk 2 had 1  ✔
```
- Survives **one** failure. **Capacity:** (N − 1) × B.
- Good: can rebuild one lost disk.
- Bad: cannot survive two failures; **every write must update the one parity disk**, so that disk becomes a **bottleneck**.
- RAID 3 vs RAID 4: RAID 3 stripes bytes (all disks busy for every request), RAID 4 stripes blocks (small reads can touch only one disk).

### RAID 5: Block-level striping with distributed parity
Like RAID 4, but the parity block **rotates** across all disks. No single parity disk, so no single bottleneck.
```
 Disk 0   Disk 1   Disk 2   Disk 3
 ------   ------   ------   ------
  D1       D2       D3       P1
  D4       D5       P2       D6
  D7       P3       D8       D9
  P4       D10      D11      D12
```
- Rebuild: XOR the surviving blocks and parity of that row.
- Survives **one** failure. If **two** disks fail at once, data is lost.
- **Capacity:** (N − 1) × B. Minimum 3 disks.
- Good: good balance of space, speed and safety; **writes are better than RAID 4**; very widely used.
- Bad: more complex; random writes are slower (each write also updates parity).

### RAID 6: Block-level striping with double distributed parity
Two **independent** parity blocks (P and Q) per row, both rotating across disks.
```
 Disk 0   Disk 1   Disk 2   Disk 3   Disk 4
 ------   ------   ------   ------   ------
  D1       D2       D3       P1       Q1
  D4       D5       P2       Q2       D6
  D7       P3       Q3       D8       D9
```
- Survives **two** disk failures at the same time.
- **Capacity:** (N − 2) × B. Minimum 4 disks.
- Good: high availability, fast reads, strong safety for **big arrays** (where a second failure during a long rebuild is a real risk).
- Bad: writes are slower (two parities to compute); two disks of space go to parity.

### RAID 10 (1+0): Mirror first, then stripe
```
            RAID 0 (stripe across pairs)
          /                             \
   Pair A (RAID 1)                 Pair B (RAID 1)
   Disk 0   Disk 1                 Disk 2   Disk 3
    B0       B0                     B1       B1
    B2       B2                     B3       B3
```
- Minimum **4 disks** (even number).
- Survives several failures **as long as both disks of the same pair don't fail**.
- Very good read **and** write speed; better than RAID 5/6 for random I/O. Rebuild is fast (just copy the mirror).
- **Capacity:** (N / 2) × B, so 50 % is lost. Good for **databases** and busy systems.

### RAID 50 (5+0): Several RAID 5 groups, striped
```
                  RAID 0 (stripe)
          /                          \
   RAID 5 group 1               RAID 5 group 2
   Disk0 Disk1 Disk2            Disk3 Disk4 Disk5
   D1    D2    P1               D3    D4    P2
```
- Minimum **6 disks** (two groups of 3).
- Survives **one failure per group**; two failures in the same group → data loss.
- Faster than one big RAID 5 (striping adds bandwidth); more reliable than one RAID 5.
- **Capacity:** (N − groups) × B.
- Bad: complex to set up and maintain.

### RAID 60 (6+0): Several RAID 6 groups, striped
- Minimum **8 disks** (two groups of 4).
- Survives **two failures per group**.
- Faster reads than one RAID 6; stays usable during rebuilds.
- **Capacity:** (N − 2 × groups) × B.
- Bad: expensive, needs many disks, writes slower than RAID 10/50, complex.

### Comparison of RAID levels
| Level | Method | Survives | Strong point | Weak point |
|---|---|---|---|---|
| 0 | Striping | 0 failures | Fastest, full space | Any failure = total loss |
| 1 | Mirroring | 1 (more if in different pairs) | Simple, reliable | Half the space |
| 2 | Bit striping + Hamming | 1 | Error correction | Complex, unused |
| 3 | Byte striping + parity disk | 1 | Big sequential transfers | Weak for small/random I/O, parity bottleneck |
| 4 | Block striping + parity disk | 1 | Fast reads | Slow writes, parity bottleneck |
| 5 | Block striping + rotating parity | 1 | Balanced cost/speed/safety | Slow random writes |
| 6 | Double rotating parity | 2 | Safe for big arrays | Slower writes |
| 10 | Mirror + stripe | 1 per pair | Excellent speed + safety | Expensive, even disk count |
| 50 | RAID 5 groups + stripe | 1 per group | Faster and safer than RAID 5 | Slow rebuild, complex |
| 60 | RAID 6 groups + stripe | 2 per group | Very safe | Costly, complex |

**Related storage ideas:** **SAN** (Storage Area Network: a separate fast network that gives servers block-level disks) and **NAS** (Network Attached Storage: a file server on the normal network that shares files).

**One line to remember:** RAID 0 = speed only, RAID 1 = copy, RAID 5 = one parity (survives 1), RAID 6 = two parities (survives 2), RAID 10 = copy + speed.

## ===== Distributed Database System =====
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

### Types of distributed database
#### 1. Homogeneous
- **All sites use the same** OS, DBMS and data structure.
- Same query language and interface everywhere; easy to integrate; sync is efficient.
- Example (mine): a school chain where every branch runs PostgreSQL 17 with the same tables, and branches sync each night.

#### 2. Heterogeneous
- Sites can use **different DBMSs, schemas or data models**. Queries and transactions become harder.
- Some sites may not even know about the others, so a **translation layer (middleware)** is needed.
- Good for joining systems after a company merger, or for cooperation between organizations.
- Query optimization and transaction management are complex.
- Example (mine): a hospital group with MySQL for appointments, MongoDB for scanned reports and PostgreSQL for billing, with middleware giving one query view.

#### 3. Client-server
- A **server** stores and manages the data; **clients** send queries over the network.
- Central control, distributed access. Clients can be light; the server does heavy work.
- Easy resource management; the server can be tuned; scale by adding clients.
- Example (mine): a food-delivery mobile app (client) calling one central database server for menus and orders.

#### 4. Peer-to-peer
- **All nodes are equal**; there is no fixed client or server.
- Every node stores data **and** answers queries.
- **No single point of failure**, high availability, built-in redundancy.
- Examples: blockchain networks (each peer keeps a copy of the ledger), file-sharing networks.

#### 5. Cloud-based
- Runs on a cloud platform, often across many **regions**.
- Infrastructure is hidden and sold as **DBaaS** (Database as a Service). Good when the load goes up and down.
- Auto scaling and replication, **pay-as-you-go**, global availability, disaster recovery.
- Examples: **Google Cloud Spanner** (global relational DB), **Amazon DynamoDB** (key-value/document), **Azure Cosmos DB** (multi-model, global).

### Key components and challenges
#### Replication
Keep **copies of the same data** at two or more sites. **Full replication** = every site has the whole database.
- Good: higher availability; queries can run in parallel and locally.
- Bad: every update must reach **all copies**, or the copies disagree. More overhead; concurrency control is harder.

#### Fragmentation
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

#### Concurrency control
Keeps data correct when many transactions run **at the same time** (avoids **lost updates**, **dirty reads**). Goal: the parallel result equals some one-by-one (serial) result. Common methods: **locking**, **timestamp ordering**, **optimistic concurrency control**.

#### Semantic heterogeneity
Two databases use the **same name but mean different things**, or use different formats/units. Example (mine): `price` is in rupees at one site and in US dollars at another. This must be resolved before data can be combined correctly.

### Where distributed databases are used
Company management information systems, multimedia applications, military control systems, hotel chains, manufacturing control systems.

### Advantages and disadvantages
| Advantages | Disadvantages |
|---|---|
| Faster processing (sites share the work) | Complex to manage and control |
| High reliability and availability | Security is harder (many sites, many links) |
| Lower operating cost | **Deadlocks** across sites must be handled, or data becomes inconsistent |
| Easy to grow: just add a site | Needs standards across different environments |
| Better data sharing and **local autonomy** | |

Related topics: federated DBMS, centralized vs decentralized vs distributed systems, multimedia databases, object-oriented DBMS.

**In short:** many sites, one logical database. Replication copies data for availability; fragmentation splits data and must be rebuildable without loss.

## ===== Query Optimization (in Relational Algebra) =====
One SQL query can be run in **many different ways**. The **query optimizer** compares these ways (**execution plans**) and picks the **cheapest** one. Goal: use **fewer system resources** and return the **same correct result faster**.

**Why it matters:**
- Faster answers → the application feels quicker.
- More queries can be served in the same time.
- Less disk wear, less power and memory used.

### What an optimizer does
| Feature | Meaning |
|---|---|
| **Cost estimation** | Estimates each plan's cost (disk I/O, CPU) and takes the lowest |
| **Plan exploration** | Searches the possible plans; the number grows very fast with many joins |
| **Query rewriting** | Changes the query into an **equivalent** cheaper form (reorder joins, filter early) |
| **Statistics** | Uses row counts, value distribution, index info |
| **Index selection** | Decides which indexes help |
| **Caching** | Frequently run queries/plans may be cached |

Two families (my framing): **cost-based** optimization (estimate costs with statistics, choose the minimum) and **heuristic / rule-based** optimization (apply rules that are almost always good, like "do selections early"). The equivalence rules below are the heuristic part.

### Equivalence rules
Notation: σ = selection (WHERE), π = projection (columns), ⋈ = join, × = Cartesian product, θ = a condition, E = any expression, L = a list of columns.

#### Selection rules
**Rule 1: Cascade of selections.** An AND condition can be split into two selections one after another. Put the **more selective** one inside, so the outer one sees fewer rows.
```
σ θ1 ∧ θ2 (E)  =  σ θ1 ( σ θ2 (E) )
```
**Rule 2: Selections are commutative.** Order does not change the result, so apply the one that keeps **fewer rows** first.
```
σ θ1 ( σ θ2 (E) )  =  σ θ2 ( σ θ1 (E) )
```
**Rule 7: Push selection through a join.**
- (a) If θ0 uses only columns of E1, filter E1 **before** the join:
```
σ θ0 (E1 ⋈θ E2)  =  (σ θ0 (E1)) ⋈θ E2
```
- (b) If θ1 uses only E1 and θ2 uses only E2, filter each side first:
```
σ θ1 ∧ θ2 (E1 ⋈θ E2)  =  (σ θ1 (E1)) ⋈θ (σ θ2 (E2))
```
**Rule 11: Selection over set operations.** Selection can go inside union, intersection and difference. Fewer rows → fewer comparisons.
```
σ θ (E1 − E2)  =  σ θ (E1) − σ θ (E2)        (same for ∪ and ∩)
σ θ (E1 − E2)  =  σ θ (E1) − E2              (also valid for − and ∩)
```

#### Projection rules
**Rule 3: Cascade of projections.** Only the **outermost** projection matters (when L1 ⊆ L2 ⊆ … ⊆ Ln).
```
π L1 ( π L2 ( ... ( π Ln (E) ) ) )  =  π L1 (E)
```
**Rule 8: Push projection through a theta join.**
- (a) If L1 has only E1 columns, L2 only E2 columns, and the join condition uses only L1 ∪ L2:
```
π L1 ∪ L2 (E1 ⋈θ E2)  =  (π L1 (E1)) ⋈θ (π L2 (E2))
```
- (b) If the join needs extra columns L3 (from E1) and L4 (from E2), keep them during the inner projection:
```
π L1 ∪ L2 (E1 ⋈θ E2)  =  π L1 ∪ L2 ( (π L1 ∪ L3 (E1)) ⋈θ (π L2 ∪ L4 (E2)) )
```
**Rule 12: Projection over union.**
```
π L (E1 ∪ E2)  =  (π L (E1)) ∪ (π L (E2))
```

#### Join rules
**Rule 4: Selection on a Cartesian product = theta join.** Never build the huge m × n product and filter later.
```
σ θ (E1 × E2)            =  E1 ⋈θ E2
σ θ1 (E1 ⋈θ2 E2)         =  E1 ⋈ θ1 ∧ θ2 E2
```
**Rule 5: Theta join is commutative.** Which side is "outer" and which is "inner" changes the cost (indexes, blocks), not the result.
```
E1 ⋈θ E2  =  E2 ⋈θ E1
```
**Rule 6: Joins are associative.**
```
Natural join:  (E1 ⋈ E2) ⋈ E3  =  E1 ⋈ (E2 ⋈ E3)      → join the pair with the smaller result first
Theta join:    (E1 ⋈θ1 E2) ⋈ θ2 ∧ θ3 E3  =  E1 ⋈ θ1 ∧ θ3 (E2 ⋈θ2 E3)
               (θ2 uses only E2 and E3 columns)
```

#### Set operation rules
**Rule 9: Union and intersection are commutative.** `E1 ∪ E2 = E2 ∪ E1`, `E1 ∩ E2 = E2 ∩ E1`.
**Rule 10: Union and intersection are associative.** `(E1 ∪ E2) ∪ E3 = E1 ∪ (E2 ∪ E3)`, same for ∩.

### Minimality
A set of equivalence rules is **minimal** if **no rule can be derived** from the other rules. (The source also says a query is "optimal when it is minimal"; treat that as a loose statement: a minimal rule set is smaller to search, but it does not guarantee the cheapest plan.)

### Worked examples (my own schema)
```
teacher(id, name, dept, salary)
timetable(teacher_id, course_id, sem, year)
course(course_id, title, dept, credits)
```
**Query 1: names of Physics teachers and the titles of courses they teach.**
```
Before:  π name, title ( σ dept='Physics' ( teacher ⋈ ( timetable ⋈ π course_id, title (course) ) ) )

After (Rule 7a, push σ down to teacher):
         π name, title ( ( σ dept='Physics' (teacher) ) ⋈ ( timetable ⋈ π course_id, title (course) ) )
```
Only Physics teachers enter the join, so the join input is much smaller.

**Query 2: Maths teachers who taught in 2024, with course titles.**
```
Before:  π name, title ( σ dept='Maths' ∧ year=2024 ( teacher ⋈ ( timetable ⋈ π course_id, title (course) ) ) )

Step 1 (Rule 6, regroup the joins):
         π name, title ( σ dept='Maths' ∧ year=2024 ( ( teacher ⋈ timetable ) ⋈ π course_id, title (course) ) )
Step 2 (Rule 7a, push the whole σ onto teacher ⋈ timetable — it only uses their columns):
         π name, title ( ( σ dept='Maths' ∧ year=2024 ( teacher ⋈ timetable ) ) ⋈ π course_id, title (course) )
Step 3 (Rule 7b, split: dept belongs to teacher, year to timetable):
         π name, title ( ( σ dept='Maths' (teacher) ⋈ σ year=2024 (timetable) ) ⋈ π course_id, title (course) )
```

Expression trees for Query 2 (my addition — trees are read bottom-up):
```
        BEFORE                                  AFTER
     π name,title                            π name,title
          |                                       |
   σ dept=Maths ∧ year=2024                       ⋈
          |                                   /       \
          ⋈                                  ⋈      π course_id,title
      /       \                           /     \           |
  teacher      ⋈                  σ dept=Maths σ year=2024 course
             /    \                    |           |
      timetable  π course_id,title  teacher    timetable
                      |
                    course
```
**Heuristic summary:** do **selections first**, then **projections**, turn **× + σ into joins**, and join the **smallest results first**.

### Seeing it in PostgreSQL (my addition)
We write the filters **after** the join, but the optimizer **pushes them below the join** (Rule 7b). `COSTS OFF` hides the numbers so only the **plan shape** shows.
```sql
DROP TABLE IF EXISTS teacher, timetable CASCADE;
CREATE TABLE teacher   (id INT PRIMARY KEY, name TEXT, dept TEXT);
CREATE TABLE timetable (teacher_id INT REFERENCES teacher(id), course TEXT, year INT);

INSERT INTO teacher
SELECT g, 'Teacher ' || g, CASE WHEN g % 10 = 0 THEN 'Physics' ELSE 'Maths' END
FROM generate_series(1, 1000) AS g;
INSERT INTO timetable
SELECT (g % 1000) + 1, 'C' || g, 2020 + (g % 5)
FROM generate_series(1, 5000) AS g;
ANALYZE teacher;
ANALYZE timetable;

-- We write both filters AFTER the join (in WHERE) ...
EXPLAIN (COSTS OFF)
SELECT t.name, tt.course
FROM teacher t
JOIN timetable tt ON tt.teacher_id = t.id
WHERE t.dept = 'Physics' AND tt.year = 2023;

-- result (plan shape):
--  Hash Join
--    Hash Cond: (tt.teacher_id = t.id)
--    ->  Seq Scan on timetable tt
--          Filter: (year = 2023)
--    ->  Hash
--          ->  Seq Scan on teacher t
--                Filter: (dept = 'Physics'::text)
```
How to read it: each `Filter:` line sits **under** its own table scan, **below** the Hash Join. So each table is filtered first and only the surviving rows are joined. That is exactly σ pushed down through ⋈. The exact join method (hash, merge, nested loop) can change with data size; the pushed-down filters do not.

**One line to remember:** the optimizer rewrites a query into an equivalent, cheaper form — filter early, project early, join small results first.

## ===== RDBMS vs HBase =====
### RDBMS (Relational DBMS)
- Stores data in **tables** (rows and columns) and uses **SQL**. Examples: MySQL, PostgreSQL, Oracle.
- Data must be **structured**; tables are linked by keys.
- Follows the **three-level architecture**: external (user views), conceptual (logical structure), internal (physical storage). This gives **data abstraction** and **data independence**.
- **Advantages:** great for structured data; **ACID** transactions; integrity with **candidate, primary and foreign keys**; easy SQL.
- **Disadvantages:** hard to **scale horizontally** (across many servers); **fixed schema** makes changes hard; weak with **big data**.

### HBase (Hadoop Database)
- A **NoSQL**, column-family database with a **flexible schema**, running on top of **HDFS**.
- Built for **huge**, unstructured and semi-structured data spread over many machines.
- Practical only inside the **Hadoop ecosystem**.
- Related: **MapReduce** splits big data, processes parts in parallel (**Map**), then combines the results (**Reduce**).
- **Advantages:** scales to **petabytes**; flexible schema; distributed with high availability and fault tolerance.
- **Disadvantages:** complex to set up and run; **not fully ACID**; **no SQL** support of its own.

### When to use which
| Use RDBMS when … | Use HBase when … |
|---|---|
| Data is small/medium and fits one server | Data is huge and must spread over many servers |
| You need strong consistency and transactions (banking, shop orders) | Data is unstructured/semi-structured, not neat rows and columns |
| Data is well structured | You need real-time reads/analytics on very big data |

### Comparison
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

## ===== Challenges of Database Security =====
Databases hold **critical data**: customer records, money transactions, research. As data grows in size and sensitivity, threats grow too.

**Database security** = protecting data from **unauthorized access, misuse, corruption and loss**, while keeping the **CIA triad**:
- **Confidentiality**: only the right people can see it.
- **Integrity**: data stays correct and is not changed wrongly.
- **Availability**: data is there when needed.

### The challenges
#### 1. Authentication and authorization
- **Authentication** = proving **who you are** (password, biometrics, **multi-factor**).
- **Authorization** = deciding **what you may do**, based on your role.
- Weak setup → unauthorized access and **data breaches**.

#### 2. Encryption
- Protects data **in transit** (over the network) and **at rest** (on disk).
- Challenges: managing and **protecting keys**; keeping the **performance cost** low; stopping attackers from intercepting or decrypting.

#### 3. Access control
- Users should see **only the data they need** (least privilege).
- Challenges: rules too strict slow people down; **misconfigured** rules leak data; fine-grained rules need constant updates as roles change.

#### 4. Auditing and logging
- An **audit trail** records who touched which data, and when.
- Challenges: **huge** log volume; protecting logs from **tampering**; finding the suspicious events inside them.

#### 5. Database design weaknesses
- **SQL injection** from unsafe query building.
- Poor normalization or schema design that **exposes** data.
- Missing **indexes or constraints** that let bad data in (hurts integrity).

#### 6. Malicious attacks
- **Hacking and malware** that steal or damage data.
- **Phishing** that tricks users into giving their login.
- **Denial of Service (DoS)** that makes the database unreachable.
- Defenses: continuous monitoring, **firewalls**, **intrusion detection systems**, quick **patching**.

#### 7. Physical security
- Risks: stolen disks, tampering with servers, **power cuts**, natural disasters.
- Defenses: locked server rooms, cameras (surveillance), **backup power**.

### Features that improve security
| Feature | What it does |
|---|---|
| **Backup and recovery** | Regular backups let you restore after attack, corruption or failure |
| **Role-Based Access Control (RBAC)** | Privileges are given to **roles**, users get roles |
| **Auditing and testing tools** | Watch activity, find weak points |
| **Data masking** | Hide real sensitive values (e.g. show `XXXX-1234`) from third parties |

Related idea: store passwords as **salted hashes**, never as plain text.

### RBAC with GRANT / REVOKE (my addition)
```sql
DROP TABLE IF EXISTS patient CASCADE;
DROP ROLE IF EXISTS nurse_role;
DROP ROLE IF EXISTS neha_user;

CREATE TABLE patient (id INT PRIMARY KEY, name TEXT, diagnosis TEXT);
INSERT INTO patient VALUES (1, 'Ravi', 'Flu'), (2, 'Karan', 'Asthma');

-- 1. A ROLE groups privileges (RBAC)
CREATE ROLE nurse_role NOLOGIN;
GRANT SELECT ON patient TO nurse_role;          -- nurses may only read

-- 2. A user gets privileges by joining the role
CREATE ROLE neha_user LOGIN;
GRANT nurse_role TO neha_user;

SELECT has_table_privilege('neha_user', 'patient', 'SELECT') AS can_read,
       has_table_privilege('neha_user', 'patient', 'DELETE') AS can_delete;
-- result:
--  can_read | can_delete
--  t        | f

-- 3. Take the privilege away again
REVOKE SELECT ON patient FROM nurse_role;
SELECT has_table_privilege('neha_user', 'patient', 'SELECT') AS can_read_after_revoke;
-- result:
--  can_read_after_revoke
--  f

-- clean up (roles are cluster-wide in PostgreSQL)
DROP TABLE patient;
DROP ROLE neha_user;
DROP ROLE nurse_role;
```
Neha never got a privilege directly. She got it **through the role**, so one `REVOKE` on the role removes it for every nurse.

### SQL injection and parameterized queries (my addition)
**Unsafe:** the app glues user text into the SQL string.
```sql
-- no-run
-- app code builds:  "SELECT * FROM app_user WHERE username = '" + input + "'"
-- attacker types:   ' OR '1'='1
-- final SQL becomes:
SELECT * FROM app_user WHERE username = '' OR '1'='1';
-- '1'='1' is always true → every user row is returned
```
**Safe:** a **parameterized (prepared) query** sends the SQL and the value **separately**. The value can never become SQL code.
```sql
DROP TABLE IF EXISTS app_user CASCADE;
CREATE TABLE app_user (username TEXT PRIMARY KEY, full_name TEXT);
INSERT INTO app_user VALUES ('asha', 'Asha Verma'), ('ravi', 'Ravi Kumar');

-- Parameterized (prepared) statement: $1 is ONLY data, never SQL code
PREPARE find_user(TEXT) AS
  SELECT username, full_name FROM app_user WHERE username = $1;

EXECUTE find_user('asha');            -- normal input
-- result:
--  username | full_name
--  asha     | Asha Verma

EXECUTE find_user($$' OR '1'='1$$);   -- attack text is treated as a plain string
-- result: (0 rows)   no user is literally named  ' OR '1'='1

DEALLOCATE find_user;
```
In app code it is the same idea: JDBC `PreparedStatement` with `?`, or `pg` in Node with `$1` and a values array.

**One line to remember:** security = CIA; enforce it with authentication, least-privilege roles, encryption, auditing, backups — and always use parameterized queries.

## ===== Data Management Issues in Mobile Databases =====
A **mobile database** stores and manages data **on the device itself** (phone, tablet). Main pain points: **small storage**, **unreliable network**, and keeping data **in sync** with the central server. Good data management is needed for performance, consistency and security.

### Mobile computing is distributed computing
The database can be spread over two kinds of parts:
1. **Wired (fixed) components only**: the fixed servers hold the data with **replication** and full DBMS features.
2. **Wired + wireless components**: data management is shared between **base stations** (fixed) and **mobile units**.
```
   Central DB server  (fixed network)
          |
   +------+------+
   |             |
 Base station  Base station     ← fixed hosts with radio
   |   \           |
 phone  tablet    phone         ← mobile units, often disconnected
 (local DB + cache)
```

### Data management challenges
| # | Issue | Why it is hard |
|---|---|---|
| 1 | **Database design** | Devices disconnect often, so routing a query or resolving a name across the whole system is hard |
| 2 | **Security** | Phones get **lost or stolen** → need encryption and login control on the device |
| 3 | **Data distribution** | Data is split between devices and base stations; **caching** helps speed but cached copies must be kept in sync |
| 4 | **Replication** | Copies raise availability but make **updates expensive**; a moving device makes it harder |
| 5 | **Division of work** | Devices must work **offline** on their own and **reconcile** when they reconnect |
| 6 | **Transactions** | Long offline periods make **ACID** hard to keep |
| 7 | **Recovery / fault tolerance** | Must recover from device failure, dropped network, half-done transactions (battery died) |
| 8 | **Location-based services (LBS)** | Answers depend on location → privacy, continuous tracking, keeping location fresh |
| 9 | **Query processing** | Nodes move and resources change; **network cost often beats disk cost**, so optimization is different |
| 10 | **Other** | Small storage, weak network, **conflicting data** from many sources, **privacy laws** |

Example (mine): a field nurse edits a patient's address offline while the clinic edits it online. On reconnect the system must detect the **conflict** and pick a rule (last-writer-wins, merge, or ask the user).

**In short:** a mobile DB must live with disconnection — cache locally, sync later, resolve conflicts, and protect a device that can be lost.

## ===== Future Work in Geographic Information Systems (GIS) =====
A **GIS** stores, analyzes and shows **spatial data** (where things are) together with **non-spatial data** (facts about them). It combines maps, satellite images, GPS data and statistics to find **patterns and trends by location**. Used in urban planning, environment, agriculture, public health and transport.

### Areas for future work
1. **Artificial intelligence**: machine learning to auto-classify land/areas, spot patterns and **anomalies**, decide faster.
2. **Real-time data**: live feeds from **IoT sensors, drones** → live maps and quick response.
3. **3D and 4D mapping**: add **height (3D)** and **time (4D)** for realistic views (city planning, disasters, infrastructure).
4. **Mobile GIS**: field workers collect/update map data on phones and GPS devices in real time (surveys, navigation, emergencies).
5. **Big data processing**: satellites, sensors and social media make huge data; need **scalable algorithms** and **cloud** platforms.
6. **Interoperability and standards**: different GIS tools can't exchange data easily; standards bodies such as **ISO**, **OGC** and the US federal geographic data committee (FGDC) help.
7. **Cybersecurity**: location data is sensitive; protect it from hacking and leaks.
8. **Open-source GIS**: free tools (e.g. QGIS, PostGIS — my examples) help universities and developing countries.

### Emerging challenges and research directions
| Challenge | Meaning |
|---|---|
| **New architectures** | GIS must keep up with RDBMS, OODBMS and client/server designs; better workflow tools, data modeling, and mixing spatial + non-spatial data |
| **Many data sources** | GPS, **LIDAR**, aerial cameras, satellites → different accuracy and formats; need efficient integration |
| **Generalization and scale** | Same area stored at many scales/accuracies; **automatic generalization** should give the right detail level without losing quality |
| **Vector + raster integration** | **Vector** = points/lines/polygons, **raster** = pixel grids; today mostly handled separately, should be unified |
| **Modeling many aspects** | From environment monitoring to car navigation: boundaries, areas, terrain → need flexible multi-purpose platforms |

### Advantages and disadvantages of GIS
| Advantages | Disadvantages |
|---|---|
| Better decisions (spatial analysis + maps) | **High cost** to set up and maintain |
| More efficiency (automates mapping, data entry) | **Complex**, needs trained people |
| Better communication (maps are easy to understand) | **Data quality** is hard when sources differ |
| More accuracy (fewer manual errors) | **Privacy** risk (home addresses, health data) |
| Integrates with databases and business software | **Dependence on technology** (failure or obsolescence hurts) |

**In short:** GIS is moving towards AI, real-time feeds, 3D/4D, mobile and cloud — the big problems are integration, standards, scale and privacy.

## ===== Web Information Retrieval: Vector Space Model =====
**Web Information Retrieval (WIR)** = finding the **relevant** web content for a user's query. It uses ideas from **information retrieval, machine learning and NLP**. Goal: **rank** results by what the user really wants.

Ranking factors: **keyword match**, **link structure** (who links to the page), **content relevance**, **user behavior** (clicks, time on page).

### Preprocessing steps
1. **Tokenization**: split text into words (tokens).
2. **Stop-word removal**: drop very common words ("is", "the", "a").
3. **Stemming / lemmatization**: reduce words to a root ("indexing", "indexed" → "index").
4. **Term-document matrix**: rows = terms, columns = documents, cells = **TF-IDF** weights.

The **query** goes through the **same** steps, then is compared with each document using **cosine similarity**.

### The Vector Space Model (VSM)
- Every document and every query is a **vector**.
- The space has **one dimension per unique term** in the collection (N terms → N dimensions).
- Each component = the **weight** (importance) of that term in that document.
- Most components are 0 → the matrix is **sparse**, so sparse storage is used.

### TF-IDF weighting
**Term Frequency** (how often a term appears in one document, normalized by document length):
```
tf(i, j) = n(i, j) / Σk n(k, j)
   n(i, j)   = count of term i in document j
   Σk n(k,j) = total number of terms in document j
```
**Inverse Document Frequency** (rare terms are more useful) — standard formula (my addition, the page only names IDF):
```
idf(i) = log10( N / df(i) )
   N     = number of documents
   df(i) = number of documents that contain term i
```
**Weight:** `w(i, j) = tf(i, j) × idf(i)`

### Cosine similarity
```
              Σ a_i · b_i
cos(a, b) = ---------------------------
            √(Σ a_i²) · √(Σ b_i²)
```
- Top = **dot product**; bottom = product of the two **lengths**.
- Range **0 to 1** for non-negative weights; **near 1 = very similar**.
- Measures the **angle**, not the size, so a long document is not favored just for being long.
- For length-normalized vectors, ranking by cosine gives the same order as ranking by Euclidean distance.

### Worked example (my own data)
After preprocessing (stop words removed):
```
D1: database index speeds query
D2: database stores data
D3: query query data fast
Q : database query
```
**Step 1: document frequency and IDF** (N = 3)
| Term | df | idf = log10(3/df) |
|---|---|---|
| database | 2 | log10(1.5) = 0.1761 |
| query | 2 | 0.1761 |
| data | 2 | 0.1761 |
| index | 1 | log10(3) = 0.4771 |
| speeds | 1 | 0.4771 |
| stores | 1 | 0.4771 |
| fast | 1 | 0.4771 |

**Step 2: TF and weights** (w = tf × idf; only non-zero terms shown)
| Vector | Term: tf → w |
|---|---|
| D1 (4 words) | database 0.25 → 0.0440, index 0.25 → 0.1193, speeds 0.25 → 0.1193, query 0.25 → 0.0440 |
| D2 (3 words) | database 0.333 → 0.0587, stores 0.333 → 0.1590, data 0.333 → 0.0587 |
| D3 (4 words) | query 0.50 → 0.0880, data 0.25 → 0.0440, fast 0.25 → 0.1193 |
| Q (2 words) | database 0.50 → 0.0880, query 0.50 → 0.0880 |

**Step 3: lengths**
```
|Q|  = √(0.0880² + 0.0880²)                         = 0.1245
|D1| = √(0.0440² + 0.1193² + 0.1193² + 0.0440²)     = 0.1798
|D2| = √(0.0587² + 0.1590² + 0.0587²)               = 0.1794
|D3| = √(0.0880² + 0.0440² + 0.1193²)               = 0.1547
```
**Step 4: dot products with Q** (only shared terms count)
```
Q·D1 = 0.0880×0.0440 (database) + 0.0880×0.0440 (query) = 0.00775
Q·D2 = 0.0880×0.0587 (database)                          = 0.00517
Q·D3 = 0.0880×0.0880 (query)                             = 0.00775
```
**Step 5: cosine and ranking**
```
cos(Q, D1) = 0.00775 / (0.1245 × 0.1798) = 0.3462
cos(Q, D2) = 0.00517 / (0.1245 × 0.1794) = 0.2314
cos(Q, D3) = 0.00775 / (0.1245 × 0.1547) = 0.4026

Ranking: D3 (0.4026) > D1 (0.3462) > D2 (0.2314)
```
Why D3 wins: it says "query" twice and has fewer extra words, so its vector points **closer** to Q. D1 matches both query words, but its two rare words (index, speeds) pull its angle away.

The same calculation in SQL (my addition):
```sql
DROP TABLE IF EXISTS doc_term CASCADE;
-- one row per word occurrence, after stop words are removed
CREATE TABLE doc_term (doc TEXT, term TEXT);
INSERT INTO doc_term VALUES
  ('D1','database'),('D1','index'),('D1','speeds'),('D1','query'),
  ('D2','database'),('D2','stores'),('D2','data'),
  ('D3','query'),('D3','query'),('D3','data'),('D3','fast'),
  ('Q','database'),('Q','query');                      -- the user query

WITH tf AS (            -- tf = count of term / total words in that doc
  SELECT doc, term, COUNT(*)::numeric / SUM(COUNT(*)) OVER (PARTITION BY doc) AS tf
  FROM doc_term GROUP BY doc, term
),
idf AS (                -- idf = log10(N / df), N = 3 documents (query not counted)
  SELECT term, log(3.0 / COUNT(DISTINCT doc)) AS idf
  FROM doc_term WHERE doc <> 'Q' GROUP BY term
),
w AS (
  SELECT tf.doc, tf.term, tf.tf * idf.idf AS w
  FROM tf JOIN idf USING (term)
),
len AS (SELECT doc, sqrt(SUM(w * w)) AS len FROM w GROUP BY doc)
SELECT d.doc,
       round(SUM(d.w * q.w) / (ld.len * lq.len), 4) AS cosine
FROM w d
JOIN w q   ON q.term = d.term AND q.doc = 'Q'
JOIN len ld ON ld.doc = d.doc
JOIN len lq ON lq.doc = 'Q'
WHERE d.doc <> 'Q'
GROUP BY d.doc, ld.len, lq.len
ORDER BY cosine DESC;
-- result:
--  doc | cosine
--  D3  | 0.4026
--  D1  | 0.3462
--  D2  | 0.2314
```

### Pivoted document length normalization
- Problem: normal length normalization **favors short documents** too much.
- Fix: **pivoted normalization** tilts the normalization around a "pivot" length — it **lowers** the score boost of short documents and **raises** long documents that cover more topics.
- Result: fairer ranking across short and long documents.

### Limitations of VSM
- **Bag of words**: word order and grammar are ignored ("dog bites man" = "man bites dog").
- **No meaning**: synonyms are different dimensions, so "car" and "automobile" don't match.
- **Sparsity**: many terms appear in only a few documents.

### Improvement: Generalized VSM (GVSM)
Captures **semantic similarity** between terms using **term correlations** or a knowledge base like **WordNet**, so related words (synonyms) can still match.

### Advantages of WIR + VSM
- **Simple and effective**: easy to build and scale.
- **Fast**: vector math allows real-time retrieval.
- **Customizable**: filters and extra ranking signals can be added.
- **Scalable**: works for web-sized collections.

**One line to remember:** turn text into TF-IDF vectors, then rank documents by the cosine of the angle to the query vector.

### One line to remember
RAID protects disks, distribution spreads data over sites, the optimizer rewrites queries to be cheap, security guards CIA, and VSM ranks text by vector angle.

## Practice questions

**Q1.** You have 8 disks of 4 TB each. What is the usable capacity with RAID 5, RAID 6, RAID 10 and RAID 60 (two groups)? Which of them can survive any two disk failures?
<details><summary>Answer</summary>

- RAID 5: (8 − 1) × 4 = **28 TB**
- RAID 6: (8 − 2) × 4 = **24 TB**
- RAID 10: (8 / 2) × 4 = **16 TB**
- RAID 60: (8 − 2×2) × 4 = **16 TB**

Any two failures: **RAID 6** and **RAID 60** (RAID 60 survives two per group, so any two). RAID 10 survives two only if they hit different mirror pairs. RAID 5 survives only one.
</details>

**Q2.** In a RAID 4 row the data bits are 0, 1, 1, 1 and the parity bit is stored. Disk 1 (the first 1) fails. Show how it is rebuilt.
<details><summary>Answer</summary>

Parity = 0 XOR 1 XOR 1 XOR 1 = 1 (three 1s, odd).
Rebuild Disk 1 = 0 XOR 1 XOR 1 XOR parity(1) = **1**. Correct.
</details>

**Q3.** Rewrite `σ city='Pune' ∧ marks>80 (student ⋈ result)` so that each filter runs before the join, given `city` is in `student` and `marks` is in `result`. Which rule did you use?
<details><summary>Answer</summary>

`(σ city='Pune' (student)) ⋈ (σ marks>80 (result))` — **Rule 7(b)**: a conjunctive selection whose parts each use only one relation can be pushed into each side of the join.
</details>

**Q4.** Why does a parameterized query stop SQL injection while string concatenation does not?
<details><summary>Answer</summary>

With concatenation the user's text becomes **part of the SQL code**, so quotes and `OR '1'='1'` change the query's logic. With a parameterized query the SQL is parsed **first**, and the value is sent **separately** as pure data, so it can only ever be compared as a string — it can never change the query's structure.
</details>

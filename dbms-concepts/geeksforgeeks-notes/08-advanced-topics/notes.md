# Advanced DBMS Topics — quick view
> Source topics: GeeksforGeeks DBMS tutorial, section 8. Notes are in my own words.

A one-page summary of this section for revision. The full notes, with diagrams and worked examples, are in the topic files listed in [README.md](README.md).

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [RAID](01-raid.md) | Many disks act as one; striping, mirroring and parity trade speed, space and fault tolerance. |
| 02 | [Distributed database system](02-distributed-database-system.md) | Many sites, one logical database; replication copies data, fragmentation splits it. |
| 03 | [Query optimization](03-query-optimization.md) | Rewrite a query into an equivalent, cheaper form: filter early, project early, join small results first. |
| 04 | [RDBMS vs HBase](04-rdbms-vs-hbase.md) | Structured + ACID + SQL on one server vs flexible, huge, column-family data over many machines. |
| 05 | [Database security challenges](05-challenges-of-database-security.md) | Protect the **CIA** triad with authentication, least-privilege roles, encryption, auditing and parameterized queries. |
| 06 | [Mobile database issues](06-data-management-issues-in-mobile-databases.md) | Devices disconnect: cache locally, sync later, resolve conflicts, protect a phone that can be lost. |
| 07 | [Future work in GIS](07-future-work-in-geographic-information-systems.md) | GIS must integrate many spatial sources, vector + raster data and many scales, while guarding privacy. |
| 08 | [Web IR: vector space model](08-web-information-retrieval-vector-space-model.md) | Turn text into TF-IDF vectors and rank documents by cosine similarity to the query. |

## RAID levels at a glance

N = number of disks, B = size of one disk.

| Level | Idea | Usable space | Survives |
|---|---|---|---|
| RAID 0 | striping, no copy, no parity | N × B | 0 failures |
| RAID 1 | mirroring | (N × B) / 2 | at least 1 (more if in different pairs) |
| RAID 3 / 4 | striping + one **dedicated** parity disk | (N − 1) × B | 1 |
| RAID 5 | striping + **rotating** parity (min 3 disks) | (N − 1) × B | 1 |
| RAID 6 | two rotating parities P and Q (min 4 disks) | (N − 2) × B | 2 |
| RAID 10 | mirror pairs, then stripe | (N / 2) × B | 1 per mirror pair |
| RAID 50 / 60 | several RAID 5 / 6 groups, striped | (N − groups) × B / (N − 2 × groups) × B | 1 / 2 per group |

**Parity = XOR** of the data bits in a row (odd number of 1s → 1). To rebuild a lost block, XOR the surviving blocks with the parity.

## Distributed databases: key terms

| Term | Meaning |
|---|---|
| **Homogeneous / heterogeneous** | All sites run the same DBMS and OS / sites differ |
| **Replication** | Copies at many sites: more availability, but every update must reach all copies |
| **Horizontal fragmentation** | Split by **rows**; rebuild with **UNION** |
| **Vertical fragmentation** | Split by **columns**, each part keeps a candidate key; rebuild with **JOIN** |
| **Concurrency control** | Locking, timestamp ordering or optimistic control so parallel = some serial order |
| **Semantic heterogeneity** | Same name, different meaning or unit at different sites |

## Query optimization rules (relational algebra)

```
σ(c1 ∧ c2)(E)      = σc1(σc2(E))              cascade of selections
σc(E1 × E2)        = E1 ⋈c E2                 never build the full product
σc(E1 ⋈ E2)        = σc(E1) ⋈ E2              if c uses only E1's attributes
π cascade          only the outermost projection matters
E1 ⋈ E2            = E2 ⋈ E1                  joins commute
(E1 ⋈ E2) ⋈ E3     = E1 ⋈ (E2 ⋈ E3)           joins associate
```

**Heuristic order:** selections first → projections → turn × + σ into joins → join the smallest results first.

## Text retrieval formulas (VSM)

```
tf(i, j)  = count of term i in doc j / total terms in doc j
idf(i)    = log10(N / df(i))                 N = docs, df = docs containing term i
w(i, j)   = tf × idf
cos(a, b) = (a · b) / (|a| · |b|)            near 1 = very similar
```

**VSM limits:** bag of words (order ignored), no meaning (synonyms do not match), sparse vectors.

## Common confusions

- **Authentication** = who you are; **authorization** = what you may do.
- **RAID 4 vs RAID 5:** both single parity; RAID 4 keeps parity on one disk (a bottleneck), RAID 5 rotates it.
- **HBase** is NoSQL on HDFS: not fully ACID, no SQL of its own, no built-in foreign keys.
- **Mobile query cost:** network cost often beats disk cost, so optimization differs from a normal DB.
- Cosine measures the **angle**, so a long document is not favored just for being long.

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

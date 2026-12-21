# File Organization in DBMS
> Part of **File Organization, Indexing, B and B+ Trees** (GeeksforGeeks DBMS tutorial, section 7). Notes are in my own words.

**File organization** is the way **records are arranged and stored** in a file on disk, so that they can be found, added, changed and removed efficiently. It decides how records sit in physical storage and how we reach them.

## Objectives
1. Make **selecting (finding) records fast**.
2. Make **insert, delete and update** fast and simple.
3. Avoid creating **duplicate records** by mistake during these operations.
4. Store data **efficiently** and at **low cost**.

## Types of file organization
Every method is good at some kinds of access and bad at others. You pick the one that fits your workload.
1. **Sequential** file organization
2. **Heap** file organization
3. **Clustered** file organization
4. **ISAM** (Indexed Sequential Access Method)
5. **Hash** file organization
6. **B+ tree** file organization

This section covers sequential and heap in detail. Hash, ISAM and B+ tree ideas appear again under indexing below.

## Sequential file organization
The simplest method: records are stored **one after another**. There are two ways to do it.

### 1. Pile file method
- Records are stored **in the order they arrive** (insertion order).
- A new record is simply placed **at the end**.

```
Before:   [ R4 | R1 | R7 | R3 ]
Insert R5 →
After:    [ R4 | R1 | R7 | R3 | R5 ]      (just appended at the end)
```

### 2. Sorted file method
- Records are kept **sorted** (ascending or descending) on a key, usually the primary key.
- A new record is added (at the end, or in a free spot) and then the file is **re-sorted** so the order is kept.

```
Before:   [ R1 | R3 | R4 | R7 ]
Insert R5 →
Step 1:   [ R1 | R3 | R4 | R7 | R5 ]      (placed at the end)
Step 2:   [ R1 | R3 | R4 | R5 | R7 ]      (sorted again)
```

**Advantages**
- Fast and efficient for **large amounts of data** processed in order (e.g. a monthly salary run over every employee).
- **Simple** design.
- Can live on **magnetic tape**, which is cheap storage.

**Disadvantages**
- **No direct access**: to reach one record you must read the file **in order** until you find it.
- The **sorted** method spends extra **time and space** on re-sorting after changes.

## Heap file organization
- Works with **data blocks** (pages).
- **No ordering at all**. A new record goes into the **last block** if there is room.
- If the last block is full, the DBMS puts the record into **any block that has free space** — it does not have to be next to the others.
- The DBMS (not the user) decides and tracks where each record goes.

```
Block 1: [ R2 | R6 | ___ ]      <- free slot
Block 2: [ R9 | R1 | R5  ]
Block 3: [ R4 | R8 | R3  ]      <- last block, full

Insert R7 → last block is full → DBMS uses the free slot in Block 1
Block 1: [ R2 | R6 | R7  ]
```

**Searching, updating or deleting** a record means **scanning from the start** until the record is found. For a big table this is very slow.

**Advantages**
- Very fast **inserts**; fetching is quick when the database is **small**.
- Great for **bulk loading** lots of data at once.

**Disadvantages**
- **Wasted space**: free gaps in blocks can pile up.
- **Slow for large databases**, because every lookup is a full scan (unless you add an index).

(my addition) **PostgreSQL tables are heap files.** Every row has a physical address called `ctid` = `(block number, slot in block)`. After a row is deleted and the table is vacuumed, Postgres reuses the freed slot for a new row — exactly the "put it in any free space" rule:
```sql
DROP TABLE IF EXISTS heap_demo CASCADE;
CREATE TABLE heap_demo (id int, name text);
INSERT INTO heap_demo VALUES (1,'Asha'), (2,'Ravi'), (3,'Neha');
DELETE FROM heap_demo WHERE id = 2;      -- frees slot (0,2)
VACUUM heap_demo;                        -- marks the slot as reusable
INSERT INTO heap_demo VALUES (4,'Karan');
SELECT ctid, id, name FROM heap_demo ORDER BY ctid;
-- result:
--  ctid  | id | name
--  (0,1) |  1 | Asha
--  (0,2) |  4 | Karan     <- new row went into the freed slot, not at the end
--  (0,3) |  3 | Neha
```

**In short:** sequential = ordered and simple but no direct access; heap = "put it anywhere", fast inserts, slow searches.

---
[Section overview](README.md) · [Quick view](notes.md) | [Indexing in Databases](02-indexing-in-databases.md) →

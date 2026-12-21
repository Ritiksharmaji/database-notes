# Indexing in Databases
> Part of **File Organization, Indexing, B and B+ Trees** (GeeksforGeeks DBMS tutorial, section 7). Notes are in my own words.

**Indexing** is a data-structure technique that makes reading data faster by **cutting down the number of disk accesses** needed to find a record.

An index stores **copies of some column values** (the **search key**) together with **pointers** to the rows in the main table. A search looks in the small index first, then jumps straight to the row, instead of scanning the whole table.

```
Index entry:   [ search key | pointer ]
                     │           │
                     │           └── address of the block / row on disk
                     └── value of the indexed column (e.g. roll_no)
```
Think of the **index at the back of a textbook**: word → page number.

## Attributes used to judge an index
| Attribute | Meaning |
|---|---|
| **Access time** | Time to find one or more data items |
| **Insertion time** | Time to find the right place and add a new entry |
| **Deletion time** | Time to find and remove an item **and** update the index |
| **Space overhead** | Extra disk/memory the index itself uses |

## File organization of the index
How the index itself is stored.

### A. Ordered (sequential) indices
Index entries are kept **sorted** by key. Traditional and fast. Two kinds:

**1. Dense index** — one index entry for **every search-key value** in the file.
```
Index (dense)           Data file
 101 ──────────────►   101 | Asha
 102 ──────────────►   102 | Ravi
 103 ──────────────►   103 | Neha
 104 ──────────────►   104 | Karan
```
If a key value repeats (non-unique column), one index entry points to the **first** of those records (or to a list of them).

**2. Sparse index** — index entries for **only some** keys, usually **one per block**. Works only when the data file is **sorted** on that key.
```
Index (sparse)          Data file (sorted, 3 records per block)
 101 ──────────────►   Block 1: 101 Asha | 102 Ravi  | 103 Neha
 104 ──────────────►   Block 2: 104 Karan| 105 Meera | 106 Isha
 107 ──────────────►   Block 3: 107 Dev  | 108 Riya  | 109 Om
```
**To find key 105:**
1. In the index, find the **largest key ≤ 105** → that is 104.
2. Follow its pointer to Block 2.
3. Scan Block 2 sequentially → find 105.

| | Dense | Sparse |
|---|---|---|
| Entries | One per key value | One per block |
| Size | Bigger | Smaller |
| Lookup | Direct | Index + short scan in a block |
| Needs sorted data file? | No | Yes |

### B. Hash file organization
- A **hash function** turns a key into a **bucket** number. The record (or its pointer) is stored in that bucket.
- Excellent for **exact-match** lookups (`WHERE id = 42`).
- **Collisions** (two keys landing in the same bucket) must be handled (chaining, overflow buckets).
- **Bad for range queries** (`WHERE id BETWEEN 10 AND 20`) because keys are not kept in order.

```
h(key) = key mod 4
bucket 0: 104, 108
bucket 1: 101, 105, 109
bucket 2: 102, 106
bucket 3: 103, 107
```

## Types of indexing methods

### 1. Clustered indexing
- The **data records themselves** are physically ordered by the indexed key, so related records sit **next to each other**.
- Great for **range queries** and for fetching groups of related rows.
- Example (my own): student records stored grouped by `semester`. All semester-3 students are in neighbouring blocks, so "all semester-3 students" reads a few consecutive blocks.
- Only **one** clustered order is possible per table (data can be physically sorted only one way).

### 2. Primary indexing
- Built on the **key the data file is sorted on** — normally the primary key.
- Because the data is sorted, it is usually **sparse**: **one entry per block**, holding the **first key in that block** and a pointer to the block.
- So the index stays **small**.

### 3. Non-clustered (secondary) indexing
- The index only tells **where** the data is (pointers). The data is **not** stored in index order.
- The index's lowest (leaf) level holds the **references** to the rows.
- Like a book's **contents page**: topic → page number; the pages are not sorted by topic name.
- Usually **dense** (it must list every value, since the data is not sorted on this column).
- Finding a row may need an **extra lookup** (index → then table). Speed depends on the query and index design.
- A table can have **many** secondary indexes.

### 4. Multilevel indexing
- When an index becomes too big to fit in memory, we build an **index on the index**.
- **Outer (upper) levels** point to inner levels; the **innermost level** points to data blocks.
- Fewer index blocks need to be read per search. A **B+ tree is a multilevel index** that balances itself.

```
            Outer index
          [ 101 | 401 ]
           /         \
   Inner index      Inner index
 [101|201|301]     [401|501|601]
   |   |   |         |   |   |
  data blocks ...   data blocks ...
```

## Advantages of indexing
- Avoids **full table scans** → much faster reads.
- Speeds up **filtering, sorting and searching** (`WHERE`, `ORDER BY`, joins).
- Less **disk I/O**.
- A **unique index** protects **data integrity** by blocking duplicate keys.

## Limitations of indexing
- Takes **extra storage**.
- Makes **INSERT, UPDATE, DELETE slower**, because every index must be updated too.
- Needs **maintenance** (rebuilds, statistics) to stay efficient.
- Choosing the **right** indexes needs knowledge of the query patterns and data distribution.

## Indexes in PostgreSQL (runnable)
We need many rows, otherwise the planner just scans the tiny table. `generate_series` creates 100,000 orders. `EXPLAIN (COSTS OFF)` prints the **plan shape** without cost numbers, so the output is stable.

```sql
DROP TABLE IF EXISTS orders CASCADE;
CREATE TABLE orders (order_id int, customer text, city text, amount int);
INSERT INTO orders
SELECT g, 'cust_' || (g % 1000), (ARRAY['Pune','Delhi','Mumbai','Goa'])[1 + g % 4], (g * 37) % 5000
FROM generate_series(1, 100000) AS g;
ANALYZE orders;

-- 1) No index yet → the only option is to read the whole heap
EXPLAIN (COSTS OFF) SELECT * FROM orders WHERE order_id = 4242;
-- plan:
--  Seq Scan on orders
--    Filter: (order_id = 4242)
-- "Filter" = every row is read and tested.

-- 2) Add a B-tree index (the default index type)
CREATE INDEX idx_orders_id ON orders (order_id);
ANALYZE orders;
EXPLAIN (COSTS OFF) SELECT * FROM orders WHERE order_id = 4242;
-- plan:
--  Index Scan using idx_orders_id on orders
--    Index Cond: (order_id = 4242)
-- "Index Cond" = the B-tree is walked from root to leaf, then one heap row is fetched.

SELECT * FROM orders WHERE order_id = 4242;
-- result:
--  order_id | customer |  city  | amount
--      4242 | cust_242 | Mumbai |   1954

-- 3) A query that matches almost every row: the planner still prefers Seq Scan,
--    because reading the whole table in order is cheaper than 99,990 index jumps
EXPLAIN (COSTS OFF) SELECT * FROM orders WHERE order_id > 10;
-- plan:
--  Seq Scan on orders
--    Filter: (order_id > 10)

-- 4) Force the index (for learning only) by switching seq scans off
SET enable_seqscan = off;
EXPLAIN (COSTS OFF) SELECT * FROM orders WHERE order_id > 10;
-- plan:
--  Index Scan using idx_orders_id on orders
--    Index Cond: (order_id > 10)
RESET enable_seqscan;

-- 5) Range query with few matches uses the index (B-trees keep keys sorted)
SET enable_bitmapscan = off;   -- keep the plan shape simple and stable
EXPLAIN (COSTS OFF) SELECT * FROM orders WHERE order_id BETWEEN 100 AND 200;
-- plan:
--  Index Scan using idx_orders_id on orders
--    Index Cond: ((order_id >= 100) AND (order_id <= 200))
RESET enable_bitmapscan;

-- 6) Index-only scan: the index already holds every column we ask for
VACUUM orders;
EXPLAIN (COSTS OFF) SELECT order_id FROM orders WHERE order_id = 5;
-- plan:
--  Index Only Scan using idx_orders_id on orders
--    Index Cond: (order_id = 5)
```

Other index kinds in Postgres (my addition):
```sql
DROP TABLE IF EXISTS member CASCADE;
CREATE TABLE member (member_id int, email text, city text);
INSERT INTO member
SELECT g, 'user' || g || '@mail.com', (ARRAY['Pune','Delhi'])[1 + g % 2]
FROM generate_series(1, 50000) AS g;

-- UNIQUE index = integrity + speed
CREATE UNIQUE INDEX idx_member_email ON member (email);

-- HASH index: equality only, no ranges, no ordering
CREATE INDEX idx_member_id_hash ON member USING hash (member_id);
ANALYZE member;
SET enable_bitmapscan = off;
EXPLAIN (COSTS OFF) SELECT * FROM member WHERE member_id = 777;
-- plan:
--  Index Scan using idx_member_id_hash on member
--    Index Cond: (member_id = 777)
RESET enable_bitmapscan;

-- list the indexes on the table
SELECT indexname FROM pg_indexes WHERE tablename = 'member' ORDER BY indexname;
-- result:
--      indexname
--  idx_member_email
--  idx_member_id_hash

DROP INDEX idx_member_id_hash;   -- indexes can be dropped without touching the data
```

The unique index blocks duplicates:
```sql
-- no-run
INSERT INTO member VALUES (50001, 'user1@mail.com', 'Goa');
-- ERROR:  duplicate key value violates unique constraint "idx_member_email"
-- DETAIL:  Key (email)=(user1@mail.com) already exists.
```

**In short:** an index = sorted (or hashed) list of keys + pointers. Dense vs sparse, clustered vs non-clustered, and multilevel are the key words. Indexes speed reads and slow writes.

---
← [File Organization in DBMS](01-file-organization-in-dbms.md) | [Section overview](README.md) · [Quick view](notes.md) | [SQL Queries on Clustered and Non-Clustered Indexes](03-sql-queries-on-clustered-and-non-clustered-indexes.md) →

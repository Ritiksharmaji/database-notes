# File Organization, Indexing, B and B+ Trees
> Source topics: GeeksforGeeks DBMS tutorial, section 7. Notes are in my own words.

## ===== File Organization in DBMS =====
**File organization** is the way **records are arranged and stored** in a file on disk, so that they can be found, added, changed and removed efficiently. It decides how records sit in physical storage and how we reach them.

### Objectives
1. Make **selecting (finding) records fast**.
2. Make **insert, delete and update** fast and simple.
3. Avoid creating **duplicate records** by mistake during these operations.
4. Store data **efficiently** and at **low cost**.

### Types of file organization
Every method is good at some kinds of access and bad at others. You pick the one that fits your workload.
1. **Sequential** file organization
2. **Heap** file organization
3. **Clustered** file organization
4. **ISAM** (Indexed Sequential Access Method)
5. **Hash** file organization
6. **B+ tree** file organization

This section covers sequential and heap in detail. Hash, ISAM and B+ tree ideas appear again under indexing below.

### Sequential file organization
The simplest method: records are stored **one after another**. There are two ways to do it.

#### 1. Pile file method
- Records are stored **in the order they arrive** (insertion order).
- A new record is simply placed **at the end**.

```
Before:   [ R4 | R1 | R7 | R3 ]
Insert R5 →
After:    [ R4 | R1 | R7 | R3 | R5 ]      (just appended at the end)
```

#### 2. Sorted file method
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

### Heap file organization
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

## ===== Indexing in Databases =====
**Indexing** is a data-structure technique that makes reading data faster by **cutting down the number of disk accesses** needed to find a record.

An index stores **copies of some column values** (the **search key**) together with **pointers** to the rows in the main table. A search looks in the small index first, then jumps straight to the row, instead of scanning the whole table.

```
Index entry:   [ search key | pointer ]
                     │           │
                     │           └── address of the block / row on disk
                     └── value of the indexed column (e.g. roll_no)
```
Think of the **index at the back of a textbook**: word → page number.

### Attributes used to judge an index
| Attribute | Meaning |
|---|---|
| **Access time** | Time to find one or more data items |
| **Insertion time** | Time to find the right place and add a new entry |
| **Deletion time** | Time to find and remove an item **and** update the index |
| **Space overhead** | Extra disk/memory the index itself uses |

### File organization of the index
How the index itself is stored.

#### A. Ordered (sequential) indices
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

#### B. Hash file organization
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

### Types of indexing methods

#### 1. Clustered indexing
- The **data records themselves** are physically ordered by the indexed key, so related records sit **next to each other**.
- Great for **range queries** and for fetching groups of related rows.
- Example (my own): student records stored grouped by `semester`. All semester-3 students are in neighbouring blocks, so "all semester-3 students" reads a few consecutive blocks.
- Only **one** clustered order is possible per table (data can be physically sorted only one way).

#### 2. Primary indexing
- Built on the **key the data file is sorted on** — normally the primary key.
- Because the data is sorted, it is usually **sparse**: **one entry per block**, holding the **first key in that block** and a pointer to the block.
- So the index stays **small**.

#### 3. Non-clustered (secondary) indexing
- The index only tells **where** the data is (pointers). The data is **not** stored in index order.
- The index's lowest (leaf) level holds the **references** to the rows.
- Like a book's **contents page**: topic → page number; the pages are not sorted by topic name.
- Usually **dense** (it must list every value, since the data is not sorted on this column).
- Finding a row may need an **extra lookup** (index → then table). Speed depends on the query and index design.
- A table can have **many** secondary indexes.

#### 4. Multilevel indexing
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

### Advantages of indexing
- Avoids **full table scans** → much faster reads.
- Speeds up **filtering, sorting and searching** (`WHERE`, `ORDER BY`, joins).
- Less **disk I/O**.
- A **unique index** protects **data integrity** by blocking duplicate keys.

### Limitations of indexing
- Takes **extra storage**.
- Makes **INSERT, UPDATE, DELETE slower**, because every index must be updated too.
- Needs **maintenance** (rebuilds, statistics) to stay efficient.
- Choosing the **right** indexes needs knowledge of the query patterns and data distribution.

### Indexes in PostgreSQL (runnable)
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

## ===== SQL Queries on Clustered and Non-Clustered Indexes =====
Clustered and non-clustered indexes organise and reach table data in different ways. Both help the database find rows faster. Which one to use depends on how the table is shaped and how it is queried.

| Point | Clustered index | Non-clustered index |
|---|---|---|
| Row order on disk | Rows are **physically stored in index order** | Rows stay where they are |
| Structure | The index **is** (or defines) the table order | **Separate** structure: key + pointer to the row |
| How many per table | **Only one** | **Many** |
| Extra lookup | No (leaf = data row) | Yes: index → then the row |
| Best for | Range scans, ORDER BY on that key | Exact lookups on other columns |

(This table is my own summary of the page's two concepts.)

### Clustered index (SQL Server style)
- The table rows are stored in the order of the clustered key. That is why there can be **only one** per table.
- In SQL Server, a `PRIMARY KEY` becomes the clustered index by default.
- To cluster on another column, you must **first drop** the primary key's clustered index, then create the new one.

```sql
-- no-run
-- SQL Server (T-SQL) syntax, not PostgreSQL
CREATE TABLE employees (
  emp_id   INT PRIMARY KEY CLUSTERED,
  name     VARCHAR(50),
  dept     VARCHAR(50),
  salary   INT
);

-- switch the clustered index from emp_id to name
ALTER TABLE employees DROP CONSTRAINT PK__employees__xxxx;   -- name of the PK constraint
CREATE CLUSTERED INDEX ix_emp_name ON employees (name ASC);
EXEC sp_helpindex 'employees';                              -- list indexes

-- a non-clustered index on another column
CREATE NONCLUSTERED INDEX ix_emp_dept ON employees (dept ASC);
```

(my addition) **MySQL InnoDB** works the same way: the table **is** a B+ tree ordered by the primary key (the clustered index), and every secondary index stores the primary key value as its "pointer".

### Non-clustered index
- A **separate** structure holding the indexed values and **pointers** to the rows.
- It does **not** change the physical order of the rows.
- Useful for speeding up searches on columns like `name` or `email`.

### PostgreSQL: no automatic clustered index (my addition)
- In Postgres, **every** index — including the primary key — is a **secondary (non-clustered)** index. The table is always a **heap**.
- The `CLUSTER` command **rewrites the table once** in the order of an index. It is a **one-time** sort: new rows inserted later are **not** kept in that order. You must run `CLUSTER` again to re-sort.
- `CLUSTER` takes an exclusive lock on the table while it runs.

```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (emp_id int PRIMARY KEY, name text, dept text, salary int);
-- inserted in a random order
INSERT INTO employees VALUES
  (3,'Neha','IT',70000), (1,'Asha','HR',50000), (4,'Karan','Finance',65000), (2,'Ravi','IT',60000);

-- physical order = insertion order (it is a heap)
SELECT ctid, * FROM employees ORDER BY ctid;
-- result:
--  ctid  | emp_id | name  |  dept   | salary
--  (0,1) |      3 | Neha  | IT      |  70000
--  (0,2) |      1 | Asha  | HR      |  50000
--  (0,3) |      4 | Karan | Finance |  65000
--  (0,4) |      2 | Ravi  | IT      |  60000

-- a "clustered-style" index: create it, then physically reorder the table by it
CREATE INDEX idx_emp_name ON employees (name);
CLUSTER employees USING idx_emp_name;

SELECT ctid, * FROM employees ORDER BY ctid;
-- result (rows are now stored in name order):
--  ctid  | emp_id | name  |  dept   | salary
--  (0,1) |      1 | Asha  | HR      |  50000
--  (0,2) |      4 | Karan | Finance |  65000
--  (0,3) |      3 | Neha  | IT      |  70000
--  (0,4) |      2 | Ravi  | IT      |  60000

-- Postgres remembers which index was used for CLUSTER
SELECT indexrelid::regclass AS index_name, indisclustered
FROM pg_index WHERE indrelid = 'employees'::regclass ORDER BY 1;
-- result:
--    index_name   | indisclustered
--  employees_pkey | f
--  idx_emp_name   | t
```

### Using the indexes in queries
The page shows four kinds of queries that benefit from indexes: **SELECT with WHERE, UPDATE, JOIN, and views**. Here they are in Postgres. The table is small, so `enable_seqscan = off` is used to make the planner show the index path.

```sql
DROP TABLE IF EXISTS projects CASCADE;
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (emp_id int PRIMARY KEY, name text, dept text, salary int);
INSERT INTO employees VALUES
  (3,'Neha','IT',70000), (1,'Asha','HR',50000), (4,'Karan','Finance',65000), (2,'Ravi','IT',60000);
CREATE INDEX idx_emp_name ON employees (name);         -- non-clustered index on name
CREATE TABLE projects (project_id int PRIMARY KEY, emp_id int, project_name text);
INSERT INTO projects VALUES (101,1,'Payroll'), (102,3,'Website'), (103,2,'Mobile App'), (104,3,'Data Lake');
CREATE INDEX idx_proj_emp ON projects (emp_id);
ANALYZE employees; ANALYZE projects;
SET enable_seqscan = off;

-- 1) SELECT with WHERE on the indexed column
EXPLAIN (COSTS OFF) SELECT * FROM employees WHERE name = 'Karan';
-- plan:
--  Index Scan using idx_emp_name on employees
--    Index Cond: (name = 'Karan'::text)
SELECT * FROM employees WHERE name = 'Karan';
-- result: (4, Karan, Finance, 65000)

-- 2) UPDATE: the index finds the row to change
UPDATE employees SET dept = 'Finance' WHERE name = 'Asha';
SELECT name, dept FROM employees WHERE name = 'Asha';
-- result: (Asha, Finance)

-- 3) JOIN on emp_id (primary-key index on one side, idx_proj_emp on the other)
SELECT e.emp_id, e.name, p.project_name
FROM employees e JOIN projects p ON p.emp_id = e.emp_id
ORDER BY p.project_id;
-- result:
--  emp_id | name | project_name
--       1 | Asha | Payroll
--       3 | Neha | Website
--       2 | Ravi | Mobile App
--       3 | Neha | Data Lake

-- 4) VIEW: a view is a saved query, so it uses the base table's indexes
CREATE VIEW employee_view AS SELECT emp_id, name, dept, salary FROM employees;
EXPLAIN (COSTS OFF) SELECT * FROM employee_view WHERE name = 'Ravi';
-- plan:
--  Index Scan using idx_emp_name on employees
--    Index Cond: (name = 'Ravi'::text)
SELECT * FROM employee_view WHERE name = 'Ravi';
-- result: (2, Ravi, IT, 60000)
RESET enable_seqscan;
```

### Multi-column (composite) index (my addition)
An index on `(city, amount)` is sorted by `city` first, then by `amount` inside each city — like a phone book sorted by surname, then first name.
- Fast for `WHERE city = ?` and `WHERE city = ? AND amount = ?` (the **leftmost prefix**).
- Weak for `WHERE amount = ?` alone: the amounts are scattered across all cities, so the whole index must be scanned. Put the **most often filtered / most selective** column first.

```sql
DROP TABLE IF EXISTS orders CASCADE;
CREATE TABLE orders (order_id int, customer text, city text, amount int);
INSERT INTO orders
SELECT g, 'cust_' || (g % 1000), (ARRAY['Pune','Delhi','Mumbai','Goa'])[1 + g % 4], (g * 37) % 5000
FROM generate_series(1, 100000) AS g;
CREATE INDEX idx_city_amount ON orders (city, amount);
ANALYZE orders;
SET enable_bitmapscan = off;

-- both columns: the composite index is used for both conditions
EXPLAIN (COSTS OFF) SELECT * FROM orders WHERE city = 'Goa' AND amount = 7;
-- plan:
--  Index Scan using idx_city_amount on orders
--    Index Cond: ((city = 'Goa'::text) AND (amount = 7))

SELECT count(*) FROM orders WHERE city = 'Goa' AND amount = 7;
-- result: 20
RESET enable_bitmapscan;
```

**One line to remember:** clustered = the table is stored in index order (only one); non-clustered = separate key→pointer structure (many). Postgres only has the second kind, plus a one-time `CLUSTER`.

## ===== B-Tree =====
A **B-tree** is a **self-balancing m-way search tree** designed for data on **disk**.

- **Order m**: each node can have up to **m children** and **m − 1 keys**.
- m is chosen so that **one node fills one disk block** (it depends on block size and key size).
- Because each node holds **many keys**, the tree is **short and wide**. Fewer levels = fewer disk reads.
- It always stays **balanced**, so search, insert and delete all take predictable time.

```
A B-tree of order 4 (max 3 keys, max 4 children per node):

                    [ 30 | 60 ]
                 /       |       \
        [10 | 20]   [40 | 50]   [70 | 80 | 90]
```

### Properties of a B-tree of order m
1. **All leaves are at the same level.**
2. Keys inside every node are in **increasing order**.
3. Every **non-root internal node** has **at least ⌈m/2⌉ children**.
4. Every node **except the root** has **at least ⌈m/2⌉ − 1 keys**.
5. **Root:**
   - If the root is the only node (a leaf), it has **no children** and **at least 1 key**.
   - If the root is internal, it has **at least 2 children** and at least 1 key.
6. An internal node with **k keys** has exactly **k + 1 children**. No internal node has an empty child.

| Order m | Max keys | Max children | Min children (non-root) | Min keys (non-root) |
|---|---|---|---|---|
| 3 | 2 | 3 | 2 | 1 |
| 4 | 3 | 4 | 2 | 1 |
| 5 | 4 | 5 | 3 | 2 |

### Height facts (n = number of keys, height of a single root = 0)
- **Minimum height** (every node full, m children): `h_min = ⌈log_m (n + 1)⌉ − 1`
- **Maximum height** (every node at minimum, t = ⌈m/2⌉ children): `h_max = ⌊log_t ((n + 1) / 2)⌋`

Example: m = 3, n = 9 keys → `h_min = ⌈log₃ 10⌉ − 1 = 3 − 1 = 2`, `h_max = ⌊log₂ 5⌋ = 2`. So any 9-key order-3 B-tree has height exactly 2.

### Why we need B-trees
- **Better than plain m-way search trees:** a normal m-way tree can become **skewed** (like a linked list). A B-tree is **always balanced**, so it has fewer levels and fast access — ideal for external (disk) storage.
- **Built for huge data:** it handles millions of records with a small height, keeps keys in order (so in-order/sequential access is easy), and inserts/deletes stay simple.

### Time complexity
| Operation | Time |
|---|---|
| Search | O(log n) |
| Insert | O(log n) |
| Delete | O(log n) |
| Traverse (all keys in order) | O(n) |

### Search
It is like binary-search-tree search, but each node has several keys.
1. Start at the **root**.
2. In the current node, look for the key. If it is there, **return** it.
3. If not, go down into the child **just before the first key that is bigger** than the target (if the target is bigger than every key, take the last child).
4. If you reach a **leaf** and the key is not there, return **NULL / not found**.

The keys in a node act as **separation (limit) values**: they split the key range, so whole subtrees are skipped.

### Insertion (step by step)
Rule: insert into the correct **leaf**. If the node now has **m keys (overflow)**, **split** it: the **middle key moves up** to the parent; the left half and right half become two nodes. If the parent overflows, split it too. If the **root** splits, a **new root** is made and the tree grows **one level taller** (B-trees grow at the top, never at the bottom).

**Worked example (my own):** B-tree of **order 3** (max 2 keys per node). Insert: **40, 10, 60, 20, 50, 30, 70, 80, 25**.

```
Insert 40:                [40]

Insert 10:                [10 40]

Insert 60:                [10 40 60]   ← 3 keys = overflow
  split, 40 moves up:
                            [40]
                           /    \
                        [10]    [60]

Insert 20 (20 < 40 → left):
                            [40]
                           /    \
                      [10 20]   [60]

Insert 50 (50 > 40 → right):
                            [40]
                           /    \
                      [10 20]   [50 60]

Insert 30 (left leaf):  [10 20 30] overflow → 20 moves up
                          [20 40]
                         /   |   \
                      [10] [30] [50 60]

Insert 70 (right leaf): [50 60 70] overflow → 60 moves up
  parent becomes [20 40 60] → overflow again → 40 moves up → NEW ROOT
                             [40]
                           /      \
                       [20]        [60]
                      /    \      /    \
                   [10]   [30]  [50]   [70]

Insert 80 (80 > 40, 80 > 60):
                             [40]
                           /      \
                       [20]        [60]
                      /    \      /    \
                   [10]   [30]  [50]   [70 80]

Insert 25 (25 < 40, 25 > 20):
                             [40]
                           /      \
                       [20]        [60]
                      /    \      /    \
                   [10] [25 30] [50]   [70 80]
```
Total splits: 4 (at 60, 30, and two at 70). Final height = 2. All leaves are at the same level ✔.

**Search 25 in the final tree:** root [40]: 25 < 40 → left child [20]: 25 > 20 → right child [25 30]: found. **3 node reads.**

### Deletion (summary)
1. **Find** the key.
2. If it is in a **leaf**, remove it. If it is in an **internal node**, replace it with its **in-order predecessor** (largest key in the left subtree) or **successor**, then delete that one from the leaf.
3. If a node now has **fewer than ⌈m/2⌉ − 1 keys (underflow)**:
   - **Borrow** a key from a sibling that has a spare key (rotate through the parent), or
   - **Merge** with a sibling and pull the separating key down from the parent.
4. Merging can make the parent underflow → repeat upward. If the root becomes empty, its only child becomes the new root (the tree **shrinks** by one level).

Example (my own), delete 50 from the final tree above: leaf [50] becomes empty (underflow). Sibling [70 80] has a spare key → **borrow**: 60 comes down into the empty leaf, 70 goes up into the parent.
```
                             [40]
                           /      \
                       [20]        [70]
                      /    \      /    \
                   [10] [25 30] [60]   [80]
```

### Applications
- Large **databases** and **file systems** that read data from disk.
- **Fast searching** across large data sets.
- **Multilevel indexing**.
- **Servers** and storage engines.
- **CAD systems** (organising and searching geometric data).
- Also used in **NLP, computer networks and cryptography** tools.

### Advantages
- Guaranteed **O(log n)** search, insert and delete — good for big and real-time systems.
- **Self-balancing.**
- Supports **high concurrency and throughput** (many users at once).
- **Efficient use of storage** (nodes are at least half full).

### Disadvantages
- Designed around **disk**, so it can mean a lot of disk usage.
- **Not the best** for every situation.
- For **small data** in memory, it can be **slower than a simple binary search tree**, because each node holds several keys that must be compared.

**In short:** a B-tree is a short, fat, always-balanced tree where every node is one disk block; it grows by splitting at the top.

## ===== B+ Tree =====
A **B+ tree** is an extension of the B-tree used by almost every database and file system for indexing.
- **All real data (or record pointers) live only in the leaf nodes.**
- **Internal nodes hold only keys** used for navigation (signposts).
- **Leaves are linked** together like a linked list, so sorted and range reads are easy.

### Components
| Part | Holds |
|---|---|
| **Internal nodes** | Only search keys + child pointers (guide the search) |
| **Leaf nodes** | Keys + pointers to the actual records (or the records themselves) |
| **Leaf links** | Each leaf points to the **next leaf** → sequential / range scans |

### Features
- **Balanced** — stays balanced on every insert and delete.
- **Multi-level** — root, internal levels, leaves.
- **Ordered** — keys stay sorted, so range queries are simple.
- **High fan-out** — each node has many children, so the tree is very short.
- **Cache-friendly** — internal nodes are small and are reused a lot, so they stay in memory.
- **Disk-efficient** — one node = one block, few block reads per search.

### Structure rules
**Internal node (order a):**
```
[ P1 | K1 | P2 | K2 | ... | K(c-1) | Pc ]
```
- Pointers and keys **alternate**; keys are **strictly increasing**.
- Subtree under `Pi` holds values **≥ K(i−1) and < Ki**; the last pointer holds values **≥ the last key**.
- At most **a** pointers. The **root** has at least **2** pointers; other internal nodes have at least **⌈a/2⌉**.
- A node with **c** pointers has **c − 1** keys.

**Leaf node (order b):**
```
[ K1,Pr1 | K2,Pr2 | ... | Kn,Prn | Pnext ]
```
- Pairs of (key, record pointer), sorted, at most **b** pairs.
- At least **⌈b/2⌉** pairs (except when the leaf is the root).
- **All leaves are on the same level.**
- `Pnext` points to the next leaf → walking the leaves visits **all records in key order**.

### Search
1. Start at the **root**.
2. In each internal node, compare and follow the right pointer.
3. Always continue down to a **leaf** (even if the key appeared in an internal node — it is only a signpost).
4. If the key is in the leaf, return the record; otherwise report **not found**.

### Insertion
1. Search down to the correct **leaf**.
2. Insert the key there in **sorted order**.
3. If the leaf **overflows**, split it into two leaves and **copy** the first key of the new right leaf **up** to the parent (the key **stays** in the leaf as well).
4. If an **internal** node overflows, split it and **move** its middle key up (it does **not** stay in the internal node). This can go all the way up to the root, which makes the tree taller.

**Worked example (my own):** B+ tree, **max 3 keys per node** (order 4). Split rule: an overflowing node (4 keys) splits into 2 + 2 for leaves; for internal nodes the left keeps 2 keys, the 3rd key moves up, the right keeps the 4th.
Insert: **10, 20, 30, 40, 50, 15, 25, 35, 60, 70**.

```
Insert 10, 20, 30:
    [10 20 30]                                  (root is a leaf)

Insert 40 → [10 20 30 40] overflow → leaves [10 20] and [30 40], COPY 30 up:
              [30]
             /    \
      [10 20] ──► [30 40]

Insert 50 → right leaf:
              [30]
             /    \
      [10 20] ──► [30 40 50]

Insert 15 → left leaf:
              [30]
             /    \
   [10 15 20] ──► [30 40 50]

Insert 25 → [10 15 20 25] overflow → [10 15] [20 25], COPY 20 up:
                 [20 30]
               /    |    \
      [10 15] ► [20 25] ► [30 40 50]

Insert 35 → [30 35 40 50] overflow → [30 35] [40 50], COPY 40 up:
                   [20 30 40]
              /     |      |      \
      [10 15] ► [20 25] ► [30 35] ► [40 50]

Insert 60 → last leaf:
                   [20 30 40]
              /     |      |      \
      [10 15] ► [20 25] ► [30 35] ► [40 50 60]

Insert 70 → [40 50 60 70] overflow → [40 50] [60 70], COPY 60 up
   parent becomes [20 30 40 60] → internal overflow
   → left [20 30], MOVE 40 up (new root), right [60]:

                            [40]
                         /        \
                  [20 30]          [60]
                 /   |   \         /   \
        [10 15] ► [20 25] ► [30 35] ► [40 50] ► [60 70]
```
Notice: **40 is in the root and also in a leaf** (it was copied up at a leaf split, then moved up at an internal split). In a B-tree a key appears only once.
Total splits: 4 leaf splits + 1 internal split = **5**.

**Range query 25 to 45 on the final tree:**
1. Search for 25: root [40] → 25 < 40 → [20 30] → 20 ≤ 25 < 30 → leaf [20 25].
2. Read 25. Follow the leaf link → [30 35]: read 30, 35. Follow link → [40 50]: read 40; 50 > 45 → **stop**.
3. Result: 25, 30, 35, 40. Node reads: 3 (root-to-leaf) + 2 (extra leaves) = **5**.

### Deletion
1. Find the leaf and **remove** the key.
2. If the leaf underflows (< ⌈b/2⌉ keys), **borrow** from a sibling (and update the parent's separator key), or **merge** with a sibling (and delete the separator from the parent).
3. Repeat upward if a parent underflows. A key that still appears in an internal node after being deleted from the leaf can stay there as a signpost — the search still works.

### B tree vs B+ tree
| Point | B tree | B+ tree |
|---|---|---|
| Where data lives | In **every** node (keys + data together) | Only in **leaves**; internal nodes = keys only |
| Leaf links | Leaves are **not** linked | Leaves form a **linked list** |
| Order (fan-out) | Lower (data takes space in nodes) | **Higher** (more keys fit in an internal node) |
| Duplicate keys | A key appears once | Keys can be repeated (internal copy + leaf) |
| Search stops at | Any level where the key is found | Always a **leaf** |
| Disk access | More scattered reads | Sequential reads through leaves → less I/O |
| Range queries | Slow (in-order walk up and down the tree) | **Fast** (find start, then follow links) |
| Typical use | In-memory structures, general purpose | **Database indexes, file systems** |
| Performance | Balanced for search/insert/delete | Best for range queries and bulk reads |
| Memory | More compact (no duplicated keys) | Extra memory for internal keys and leaf links |

### Advantages of B+ trees
- For the **same height**, a B+ tree holds **more entries** than a B tree (bigger fan-out) → shorter searches.
- **Few levels + leaf links** → fast and efficient disk access.
- Data can be read **both sequentially and directly**.
- Every record fetch takes the **same number of disk reads** (root to leaf) → predictable.
- **No redundant data** — internal nodes hold only keys, not record data.

### Disadvantages of B+ trees
- **Exact matches can be slower** than a B tree, because the search must always reach a leaf.
- **More disk reads for a single record** for the same reason.
- **Insert and delete are complex** to implement.
- **Extra space** for leaf-link pointers (and repeated keys).

(my addition) PostgreSQL's default index (`CREATE INDEX` with no `USING`) is a **B+ tree** variant (Lehman–Yao "B-link" tree). It is called "btree" but stores tuples only in leaves and links pages at each level. MySQL InnoDB tables are also B+ trees.

**One line to remember:** B+ tree = B-tree where internal nodes are only signposts, all data sits in linked leaves — perfect for `WHERE ... BETWEEN` and `ORDER BY`.

## ===== Bitmap Indexing =====
A **bitmap index** stores, for **each distinct value** of a column, a **string of bits** — one bit per row. Bit = **1** if that row has the value, **0** if not.

- Best for **low-cardinality** columns: columns with **few distinct values**, e.g. a Yes/No flag, gender, a small set of job titles, a status column.
- Very useful on **large tables** in data warehouses, where queries combine many such conditions.

### Example (my own)
```
employee
row | name  | new_emp | job
 1  | Asha  | Yes     | Analyst
 2  | Ravi  | No      | Clerk
 3  | Neha  | No      | Sales
 4  | Karan | Yes     | Manager
 5  | Meera | No      | Sales
```
5 rows → every bitmap has **5 bits** (bit 1 = row 1 ... bit 5 = row 5).

```
Bitmap index on new_emp          Bitmap index on job
Yes : 1 0 0 1 0                  Analyst : 1 0 0 0 0
No  : 0 1 1 0 1                  Clerk   : 0 1 0 0 0
                                 Sales   : 0 0 1 0 1
                                 Manager : 0 0 0 1 0
```

### Answering a query with bit operations
*"Employees who are **not** new **and** work in **Sales**":*
```
No      : 0 1 1 0 1
Sales   : 0 0 1 0 1
AND     : 0 0 1 0 1   → rows 3 and 5 → Neha, Meera
```
*"Employees who are Analysts **or** Managers":* `10000 OR 00010 = 10010` → rows 1 and 4.

Bitwise AND/OR on bit strings is extremely fast for the CPU, which is why this works so well.

Postgres can do the same bit maths on bit strings (a simulation, my addition):
```sql
-- bitmaps as bit strings: No AND Sales, Analyst OR Manager
SELECT B'01101' & B'00101' AS no_and_sales,
       B'10000' | B'00010' AS analyst_or_manager,
       ~B'10010'           AS not_new;            -- NOT Yes = No
-- result:
--  no_and_sales | analyst_or_manager | not_new
--  00101        | 10010              | 01101
```

### Creating a bitmap index
```sql
-- no-run
-- Oracle syntax (PostgreSQL and MySQL do not have CREATE BITMAP INDEX)
CREATE BITMAP INDEX idx_emp_new ON employee (new_emp);
```
(my addition) Postgres has **no stored bitmap index**, but it builds bitmaps **on the fly**: a plan with **"Bitmap Index Scan"** turns B-tree results into an in-memory bitmap of row locations, and **BitmapAnd / BitmapOr** nodes combine several indexes exactly like the AND/OR above.

### Advantages (as given by the source)
- **Efficient** for insert, delete and update operations.
- **Fast retrieval** of records, especially when combining several conditions.
- (my addition) **Very small** for low-cardinality columns, and compresses well.

### Disadvantages
- Worth it only for **large tables**.
- **Building** the index takes time.
- (my addition) In practice, frequent **updates are costly**: changing one row's value touches bits in two bitmaps and may lock many rows at once. That is why bitmap indexes are used in **read-mostly data warehouses**, not busy OLTP tables. They are also a **bad fit for high-cardinality** columns (one bitmap per distinct value).

**In short:** one bit-string per value; AND/OR the bit-strings to answer multi-condition queries on low-cardinality columns.

## ===== Inverted Index =====
An **inverted index** maps each **term (word)** to the **list of documents** (or pages) that contain it. It is organised **by term, not by document** — like a hash map `word → [doc ids]`. It is the core of **search engines** and full-text search in databases.

Normal (forward) view: document → words. Inverted view: word → documents. Without it, a search would have to scan every document.

### Key features
1. **Fast search** — every term is indexed, so matching documents are found at once.
2. **Quick updates** — new documents can be added efficiently → near real-time search.
3. **Flexible** — supports **Boolean** queries (AND/OR/NOT) and **proximity/phrase** queries.
4. **Compression** — posting lists (the doc-id lists) are compressed with **delta, gamma, variable-byte** encoding.
5. **Stemming and synonyms** — improve accuracy and relevance.
6. **Multilingual** — one system can index many languages.

### Example (my own)
```
Doc 1: "the quick cat chased a mouse"
Doc 2: "a lazy cat slept in the sun"
```
Step 1 — tokenise both. Step 2 — map each term to its documents:
```
term     → documents
a        → 1, 2
cat      → 1, 2
chased   → 1
in       → 2
lazy     → 2
mouse    → 1
quick    → 1
slept    → 2
sun      → 2
the      → 1, 2
```
**Searching "cat sun":** look up `cat` → {1, 2}; look up `sun` → {2}; intersect (AND) → **{2}**; then **rank** the results by relevance.

### Types of inverted index
| Type | Stores | Trade-off |
|---|---|---|
| **Record-level** | term → list of documents | Small, simple |
| **Word-level** | term → list of (document, **position**) pairs | Supports phrase/proximity search, but needs more storage and processing |

Word-level example (my own):
```
T0: "data is power"     T1: "time is money"     T2: "power is time"

is    → (T0,1) (T1,1) (T2,1)
power → (T0,2) (T2,0)
time  → (T1,0) (T2,2)
data  → (T0,0)
money → (T1,2)
```
A word-level index may also store **weights, term frequencies** or other scores.

### Steps to build an inverted index
1. **Fetch documents and remove stop words** — very common words with little meaning (a, an, the, is, he...).
2. **Stem** the words to their root, so variants match: "cats", "catty" → "cat"; "running" → "run". The **Porter stemmer** is a standard tool.
3. **Record document ids**: if the term already exists in the index, add this document to its list; otherwise create a new entry. Optionally store **frequency and positions**.

```
Sample result:
  ant   → doc1
  demo  → doc2
  world → doc1, doc2
```

### Simple implementation idea (in steps, my own pseudocode)
```
docs = { 1: "...", 2: "..." }
index = empty map
for each doc_id, text in docs:
    for each word in lowercase(text).split():
        strip punctuation from word          # otherwise "dog." ≠ "dog"
        if word is a stop word: skip
        word = stem(word)
        add doc_id to index[word]            # use a set to avoid repeats
print index sorted by word
```
(The naive version without the strip/stop-word/stem steps leaves things like `"dog."` as a separate term — a common bug.)

### PostgreSQL full-text search with a GIN inverted index (my addition)
`GIN` (Generalized Inverted iNdex) is exactly an inverted index: lexeme → list of row ids. `to_tsvector` does the tokenising, stop-word removal and stemming.
```sql
DROP TABLE IF EXISTS docs CASCADE;
CREATE TABLE docs (id int PRIMARY KEY, body text);
INSERT INTO docs VALUES
  (1, 'The quick cat chased a mouse'),
  (2, 'A lazy cat slept in the sun'),
  (3, 'Dogs and cats are pets');

-- what goes into the index for one document: stop words gone, words stemmed, positions kept
SELECT to_tsvector('english', 'A lazy cat slept in the sun');
-- result: 'cat':3 'lazi':2 'slept':4 'sun':7

-- the whole inverted index: term → how many documents contain it
SELECT word, ndoc FROM ts_stat($$SELECT to_tsvector('english', body) FROM docs$$) ORDER BY word;
-- result:
--  word  | ndoc
--  cat   |    3      <- "cat" and "cats" stem to the same term
--  chase |    1
--  dog   |    1
--  lazi  |    1
--  mous  |    1
--  pet   |    1
--  quick |    1
--  slept |    1
--  sun   |    1

CREATE INDEX idx_docs_fts ON docs USING gin (to_tsvector('english', body));

SELECT id FROM docs WHERE to_tsvector('english', body) @@ to_tsquery('english', 'cat') ORDER BY id;
-- result: 1, 2, 3
SELECT id FROM docs WHERE to_tsvector('english', body) @@ to_tsquery('english', 'cat & sun') ORDER BY id;
-- result: 2

SET enable_seqscan = off;   -- table is tiny; force the planner to show the GIN path
EXPLAIN (COSTS OFF) SELECT id FROM docs WHERE to_tsvector('english', body) @@ to_tsquery('english', 'cat');
-- plan shape:
--  Bitmap Heap Scan on docs
--    Recheck Cond: (to_tsvector(...) @@ '''cat'''::tsquery)
--    ->  Bitmap Index Scan on idx_docs_fts
--          Index Cond: (to_tsvector(...) @@ '''cat'''::tsquery)
RESET enable_seqscan;
```

### Advantages
- Makes **full-text search fast**.
- Moves the work to **indexing time**: adding a document costs more, searching costs much less.
- **Easy to build** (the basic version is a map of lists).
- The standard structure in **document retrieval and big search engines**.

### Disadvantages
- Needs **a lot of storage**, and **maintenance is costly** on insert, update and delete.
- Results come back in **posting-list order**, not by usefulness, unless a separate **ranking** step is added (my addition: e.g. TF-IDF / BM25, or `ts_rank` in Postgres).

### Forward index vs inverted index (my addition)
| Forward index | Inverted index |
|---|---|
| document → list of words | word → list of documents |
| Easy to build while reading documents | Built by "inverting" the forward index |
| Slow to answer "which docs contain X?" | Fast to answer "which docs contain X?" |
| Used during indexing / for snippets | Used to answer search queries |

**In short:** inverted index = word → documents; it powers search engines and `tsvector` + GIN in Postgres.

## ===== Practice Problems on B and B+ Trees =====
These are my own problems in the same style as common exam (GATE) questions, with full solutions.

**Formulas used** (order p = max number of child pointers in a node):
| Quantity | Formula |
|---|---|
| Max children | p |
| Min children (non-root internal) | ⌈p/2⌉ |
| Max keys | p − 1 |
| Min keys (non-root) | ⌈p/2⌉ − 1 |
| Root (internal) | at least 2 children, 1 key |
| B-tree with **minimum degree t** (CLRS style) | max children 2t, max keys 2t − 1, min keys t − 1 |

### Problem 1 — order of a B+ tree from block size
Block size = **2048 bytes**, search key = **12 bytes**, block (tree) pointer = **8 bytes**, record pointer = **10 bytes**. Find the order of an internal node and of a leaf node.

**Internal node:** p pointers and (p − 1) keys must fit in one block.
```
8p + 12(p − 1) ≤ 2048
8p + 12p − 12 ≤ 2048
20p ≤ 2060
p ≤ 103          → internal order p = 103  (103 pointers, 102 keys)
```
**Leaf node:** n (key, record pointer) pairs + 1 next-leaf pointer.
```
(12 + 10) n + 8 ≤ 2048
22n ≤ 2040
n ≤ 92.7         → leaf order = 92 keys
```

### Problem 2 — how many records fit in 3 levels?
Using Problem 1 (internal p = 103, leaf holds 92), with **every node full**, how many records can a B+ tree of 3 levels (root → one internal level → leaves) index?
```
Level 1 (root):          1 node, 103 pointers
Level 2 (internal):      103 nodes, each with 103 pointers → 103 × 103 = 10,609 leaves
Level 3 (leaves):        10,609 leaves × 92 keys = 976,028 records
```
So about **one million records** are reachable with only **3 block reads** (plus 1 to fetch the record). This is why B+ trees are so shallow in practice.

### Problem 3 — min/max keys
A B-tree node can hold **at most 9 keys**. Find the order and the minimum number of keys in a non-root node. Also: a B-tree has minimum degree **t = 3** — what is its order?
```
max keys = p − 1 = 9           → p = 10
min children (non-root)        = ⌈10/2⌉ = 5
min keys (non-root)            = 5 − 1 = 4
root: at least 1 key, 2 children (if not a leaf)

t = 3 → max children = 2t = 6  → order 6, max keys 5, min keys t − 1 = 2
```

### Problem 4 — count the splits
Insert **1, 2, 3, 4, 5, 6, 7** (in this order) into an empty B-tree of **order 3** (max 2 keys). How many splits happen, and what is the final height?
```
Insert 1, 2:  [1 2]
Insert 3:     [1 2 3] overflow → split #1, 2 goes up
                  [2]
                 /   \
               [1]   [3]
Insert 4:     [3 4]
                  [2]
                 /   \
               [1]   [3 4]
Insert 5:     [3 4 5] overflow → split #2, 4 goes up
                 [2 4]
                /  |  \
              [1] [3] [5]
Insert 6:     [5 6]
Insert 7:     [5 6 7] overflow → split #3, 6 goes up → root [2 4 6] overflow → split #4, 4 goes up
                    [4]
                  /     \
               [2]       [6]
              /   \     /   \
            [1]  [3]  [5]   [7]
```
**4 splits**, final height **2** (3 levels). Sorted insertion causes many splits and leaves every node only half full — a known weak spot (my addition: databases use "fill factor" and bulk-loading to avoid it).

### Problem 5 — node reads for a range query
A B+ tree has **4 levels** (root to leaf). A query asks for keys 200 to 260. The matching keys are spread across **3 consecutive leaves**. How many node reads are needed? How would a B-tree compare?
```
B+ tree: 4 reads to go from root to the first leaf
       + 2 more reads to follow the leaf links to the 2nd and 3rd leaves
       = 6 node reads
```
In a **B-tree**, keys in the range can be in internal nodes **and** leaves, and there are no leaf links, so you must do an **in-order walk** going up and down the tree (or search each key separately). It needs **more** node reads and is more complex.

### One line to remember
Files are stored as **heap or sorted** sequences; an **index** (dense/sparse, clustered/non-clustered, multilevel) makes lookups fast; the **B+ tree** is the multilevel index everyone uses because it is short, balanced and has linked leaves for range scans; **bitmap** indexes suit low-cardinality columns and **inverted** indexes power text search.

## Practice questions

**Q1.** A data file is sorted on `roll_no` and stored 50 records per block, 10,000 records in total. How many entries are in (a) a dense primary index, (b) a sparse primary index?
<details><summary>Answer</summary>

(a) Dense = one entry per record = **10,000** entries.
(b) Sparse = one entry per block. Blocks = 10,000 / 50 = 200 → **200** entries.
</details>

**Q2.** Why can a table have only one clustered index but many non-clustered indexes? What does Postgres do instead?
<details><summary>Answer</summary>

A clustered index decides the **physical order of the rows**, and rows can be physically sorted in **only one** way. A non-clustered index is a separate key → pointer structure, so you can build as many as you like. Postgres has **no** automatic clustered index: tables are heaps and all indexes are secondary. `CLUSTER table USING index` reorders the table **once**; later inserts are not kept in order.
</details>

**Q3.** Insert **5, 15, 25, 35, 45** into an empty B+ tree with max **2 keys per node**. Split rule: an overflowing leaf (3 keys) keeps 2 keys on the left, 1 on the right, and copies the right leaf's first key up; an overflowing internal node (3 keys) moves its middle key up. Draw the final tree.
<details><summary>Answer</summary>

```
5, 15:   [5 15]
25:      [5 15 25] overflow → [5 15] [25], copy 25 up
              [25]
             /    \
        [5 15] ► [25]
35:      right leaf [25 35]
              [25]
             /    \
        [5 15] ► [25 35]
45:      [25 35 45] overflow → [25 35] [45], copy 45 up → root [25 45]
              [25 45]
             /   |    \
       [5 15] ►[25 35]► [45]
```
Final: root `[25 45]`, leaves `[5 15] → [25 35] → [45]`, all on one level, linked left to right.
</details>

**Q4.** Which index type would you choose for: (a) `WHERE email = ?` on 10 million users, (b) `WHERE gender = 'F' AND region = 'North' AND is_active = true` in a read-only warehouse, (c) "find articles containing *database* and *index*", (d) `WHERE order_date BETWEEN ? AND ?`?
<details><summary>Answer</summary>

(a) **B+ tree** (or hash) unique index on `email` — high cardinality, exact match.
(b) **Bitmap** indexes — low-cardinality columns combined with AND, read-mostly data.
(c) **Inverted** index (full-text; GIN on `tsvector` in Postgres).
(d) **B+ tree** on `order_date` (sorted keys + linked leaves); clustering the table by date helps even more. A hash index cannot do ranges.
</details>

# File Organization, Indexing, B and B+ Trees — quick view
> Source topics: GeeksforGeeks DBMS tutorial, section 7. Notes are in my own words.

A one-page summary of this section for revision. The full notes, with worked examples and runnable PostgreSQL index demos, are in the topic files listed in [README.md](README.md).

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [File organization](01-file-organization-in-dbms.md) | How records sit on disk: **sequential** (pile or sorted) or **heap** (put it anywhere). |
| 02 | [Indexing in databases](02-indexing-in-databases.md) | An index = keys + pointers that cut disk reads: dense/sparse, hash, clustered/primary/secondary, multilevel. |
| 03 | [Clustered vs non-clustered queries](03-sql-queries-on-clustered-and-non-clustered-indexes.md) | Clustered = rows stored in index order (only one); non-clustered = separate key → pointer (many). |
| 04 | [B-tree](04-b-tree.md) | A short, fat, always-balanced m-way tree; one node = one disk block; grows by splitting upward. |
| 05 | [B+ tree](05-b-tree.md) | Internal nodes are only signposts; all data sits in **linked leaves**, so range scans are fast. |
| 06 | [Bitmap indexing](06-bitmap-indexing.md) | One bit-string per value; AND/OR the bits to answer queries on low-cardinality columns. |
| 07 | [Inverted index](07-inverted-index.md) | Word → list of documents; the structure behind search engines and Postgres GIN full-text search. |
| 08 | [Practice problems on B/B+ trees](08-practice-problems-on-b-and-b-trees.md) | Order from block size, records in 3 levels, min/max keys, counting splits, range-query reads. |

## Key definitions

| Term | Meaning |
|---|---|
| **Heap file** | Records go wherever there is space: fast insert, slow search (full scan). |
| **Sorted (sequential) file** | Records kept in key order: good for ordered reads, no direct access, costly inserts. |
| **Dense index** | One entry per search-key value; works on unsorted data. |
| **Sparse index** | One entry per block; needs the data file **sorted** on that key. |
| **Primary index** | On the key the file is sorted by; usually sparse and small. |
| **Clustered index** | Data rows physically ordered by the key; only **one** per table. |
| **Secondary (non-clustered) index** | Separate key → pointer list; usually dense; many per table; extra lookup to reach the row. |
| **Multilevel index** | An index on the index; a B+ tree is a self-balancing multilevel index. |
| **Hash index** | `h(key)` → bucket; great for exact match, useless for ranges. |
| **Order m (or p)** | Max number of child pointers in a node. |

## Core formulas (order p = max children)

| Quantity | Value |
|---|---|
| Max keys in a node | p − 1 |
| Min children (non-root internal) | ⌈p/2⌉ |
| Min keys (non-root) | ⌈p/2⌉ − 1 |
| Root (if internal) | at least 2 children, 1 key |
| Minimum degree t (CLRS style) | max children 2t, max keys 2t − 1, min keys t − 1 |
| B-tree height, minimum | ⌈log_m (n + 1)⌉ − 1 |
| B-tree height, maximum | ⌊log_t ((n + 1) / 2)⌋ with t = ⌈m/2⌉ |
| Search / insert / delete | O(log n) |

**Sizing a B+ tree node from block size B** (key K, block pointer P, record pointer R):

```
internal node:  P·p + K·(p − 1) ≤ B      → largest whole p
leaf node:      (K + R)·n + P ≤ B        → largest whole n
records in 3 levels (all full) = p × p × n
```

Example from the topic file: B = 2048, K = 12, P = 8, R = 10 gives p = 103 and n = 92, so 3 levels reach about **976,028** records.

## B-tree vs B+ tree

```
 B-tree (data in every node)        B+ tree (data only in leaves)
        [30 | 60]                           [25 | 45]
       /    |    \                        /    |     \
   [10 20][40 50][70 80]            [5 15] ► [25 35] ► [45]
                                     leaves linked left → right
```

| Point | B-tree | B+ tree |
|---|---|---|
| Data lives in | every node | leaves only |
| Leaf links | no | yes (linked list) |
| Fan-out | lower | **higher** (internal nodes hold keys only) |
| Search ends at | any level | always a leaf |
| Range queries | slow (walk up and down) | **fast** (find start, follow links) |
| Typical use | in-memory, general purpose | **database indexes, file systems** |

**Insert:** put the key in the right leaf; if it overflows, **split** and push a key up (a B+ leaf split **copies** the key up; an internal split **moves** it up). The tree grows only at the root.
**Delete:** remove the key; on underflow **borrow** from a sibling, else **merge** and pull the separator down; the tree shrinks only at the root.

## Which index when

| Query or data | Pick |
|---|---|
| Exact match on a high-cardinality column (`email = ?`) | B+ tree (or hash) |
| Range / `ORDER BY` / `BETWEEN` | B+ tree; clustering by that key helps more |
| Many AND/OR conditions on low-cardinality columns, read-mostly warehouse | Bitmap |
| "Documents containing these words" | Inverted index (GIN on `tsvector` in Postgres) |

## Common confusions

- **Clustered ≠ primary key in Postgres:** Postgres tables are heaps and every index is secondary; `CLUSTER` reorders the table **once** only.
- **Sparse index needs sorted data;** a dense index does not.
- **Hash indexes cannot answer ranges** because keys are not kept in order.
- **Indexes speed reads but slow writes** and take extra space.
- **Sorted inserts** into a B+ tree cause many splits and leave nodes half full.
- In a B+ tree a key can appear **twice** (internal copy + leaf); in a B-tree each key appears once.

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

# B-Tree
> Part of **File Organization, Indexing, B and B+ Trees** (GeeksforGeeks DBMS tutorial, section 7). Notes are in my own words.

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

## Properties of a B-tree of order m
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

## Height facts (n = number of keys, height of a single root = 0)
- **Minimum height** (every node full, m children): `h_min = ⌈log_m (n + 1)⌉ − 1`
- **Maximum height** (every node at minimum, t = ⌈m/2⌉ children): `h_max = ⌊log_t ((n + 1) / 2)⌋`

Example: m = 3, n = 9 keys → `h_min = ⌈log₃ 10⌉ − 1 = 3 − 1 = 2`, `h_max = ⌊log₂ 5⌋ = 2`. So any 9-key order-3 B-tree has height exactly 2.

## Why we need B-trees
- **Better than plain m-way search trees:** a normal m-way tree can become **skewed** (like a linked list). A B-tree is **always balanced**, so it has fewer levels and fast access — ideal for external (disk) storage.
- **Built for huge data:** it handles millions of records with a small height, keeps keys in order (so in-order/sequential access is easy), and inserts/deletes stay simple.

## Time complexity
| Operation | Time |
|---|---|
| Search | O(log n) |
| Insert | O(log n) |
| Delete | O(log n) |
| Traverse (all keys in order) | O(n) |

## Search
It is like binary-search-tree search, but each node has several keys.
1. Start at the **root**.
2. In the current node, look for the key. If it is there, **return** it.
3. If not, go down into the child **just before the first key that is bigger** than the target (if the target is bigger than every key, take the last child).
4. If you reach a **leaf** and the key is not there, return **NULL / not found**.

The keys in a node act as **separation (limit) values**: they split the key range, so whole subtrees are skipped.

## Insertion (step by step)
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

## Deletion (summary)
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

## Applications
- Large **databases** and **file systems** that read data from disk.
- **Fast searching** across large data sets.
- **Multilevel indexing**.
- **Servers** and storage engines.
- **CAD systems** (organising and searching geometric data).
- Also used in **NLP, computer networks and cryptography** tools.

## Advantages
- Guaranteed **O(log n)** search, insert and delete — good for big and real-time systems.
- **Self-balancing.**
- Supports **high concurrency and throughput** (many users at once).
- **Efficient use of storage** (nodes are at least half full).

## Disadvantages
- Designed around **disk**, so it can mean a lot of disk usage.
- **Not the best** for every situation.
- For **small data** in memory, it can be **slower than a simple binary search tree**, because each node holds several keys that must be compared.

**In short:** a B-tree is a short, fat, always-balanced tree where every node is one disk block; it grows by splitting at the top.

---
← [SQL Queries on Clustered and Non-Clustered Indexes](03-sql-queries-on-clustered-and-non-clustered-indexes.md) | [Section overview](README.md) · [Quick view](notes.md) | [B+ Tree](05-b-tree.md) →

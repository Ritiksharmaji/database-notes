# B+ Tree
> Part of **File Organization, Indexing, B and B+ Trees** (GeeksforGeeks DBMS tutorial, section 7). Notes are in my own words.

A **B+ tree** is an extension of the B-tree used by almost every database and file system for indexing.
- **All real data (or record pointers) live only in the leaf nodes.**
- **Internal nodes hold only keys** used for navigation (signposts).
- **Leaves are linked** together like a linked list, so sorted and range reads are easy.

## Components
| Part | Holds |
|---|---|
| **Internal nodes** | Only search keys + child pointers (guide the search) |
| **Leaf nodes** | Keys + pointers to the actual records (or the records themselves) |
| **Leaf links** | Each leaf points to the **next leaf** → sequential / range scans |

## Features
- **Balanced** — stays balanced on every insert and delete.
- **Multi-level** — root, internal levels, leaves.
- **Ordered** — keys stay sorted, so range queries are simple.
- **High fan-out** — each node has many children, so the tree is very short.
- **Cache-friendly** — internal nodes are small and are reused a lot, so they stay in memory.
- **Disk-efficient** — one node = one block, few block reads per search.

## Structure rules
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

## Search
1. Start at the **root**.
2. In each internal node, compare and follow the right pointer.
3. Always continue down to a **leaf** (even if the key appeared in an internal node — it is only a signpost).
4. If the key is in the leaf, return the record; otherwise report **not found**.

## Insertion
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

## Deletion
1. Find the leaf and **remove** the key.
2. If the leaf underflows (< ⌈b/2⌉ keys), **borrow** from a sibling (and update the parent's separator key), or **merge** with a sibling (and delete the separator from the parent).
3. Repeat upward if a parent underflows. A key that still appears in an internal node after being deleted from the leaf can stay there as a signpost — the search still works.

## B tree vs B+ tree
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

## Advantages of B+ trees
- For the **same height**, a B+ tree holds **more entries** than a B tree (bigger fan-out) → shorter searches.
- **Few levels + leaf links** → fast and efficient disk access.
- Data can be read **both sequentially and directly**.
- Every record fetch takes the **same number of disk reads** (root to leaf) → predictable.
- **No redundant data** — internal nodes hold only keys, not record data.

## Disadvantages of B+ trees
- **Exact matches can be slower** than a B tree, because the search must always reach a leaf.
- **More disk reads for a single record** for the same reason.
- **Insert and delete are complex** to implement.
- **Extra space** for leaf-link pointers (and repeated keys).

(my addition) PostgreSQL's default index (`CREATE INDEX` with no `USING`) is a **B+ tree** variant (Lehman–Yao "B-link" tree). It is called "btree" but stores tuples only in leaves and links pages at each level. MySQL InnoDB tables are also B+ trees.

**One line to remember:** B+ tree = B-tree where internal nodes are only signposts, all data sits in linked leaves — perfect for `WHERE ... BETWEEN` and `ORDER BY`.

---
← [B-Tree](04-b-tree.md) | [Section overview](README.md) · [Quick view](notes.md) | [Bitmap Indexing](06-bitmap-indexing.md) →

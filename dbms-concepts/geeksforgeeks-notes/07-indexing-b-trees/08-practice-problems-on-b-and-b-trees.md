# Practice Problems on B and B+ Trees
> Part of **File Organization, Indexing, B and B+ Trees** (GeeksforGeeks DBMS tutorial, section 7). Notes are in my own words.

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

## Problem 1 — order of a B+ tree from block size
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

## Problem 2 — how many records fit in 3 levels?
Using Problem 1 (internal p = 103, leaf holds 92), with **every node full**, how many records can a B+ tree of 3 levels (root → one internal level → leaves) index?
```
Level 1 (root):          1 node, 103 pointers
Level 2 (internal):      103 nodes, each with 103 pointers → 103 × 103 = 10,609 leaves
Level 3 (leaves):        10,609 leaves × 92 keys = 976,028 records
```
So about **one million records** are reachable with only **3 block reads** (plus 1 to fetch the record). This is why B+ trees are so shallow in practice.

## Problem 3 — min/max keys
A B-tree node can hold **at most 9 keys**. Find the order and the minimum number of keys in a non-root node. Also: a B-tree has minimum degree **t = 3** — what is its order?
```
max keys = p − 1 = 9           → p = 10
min children (non-root)        = ⌈10/2⌉ = 5
min keys (non-root)            = 5 − 1 = 4
root: at least 1 key, 2 children (if not a leaf)

t = 3 → max children = 2t = 6  → order 6, max keys 5, min keys t − 1 = 2
```

## Problem 4 — count the splits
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

## Problem 5 — node reads for a range query
A B+ tree has **4 levels** (root to leaf). A query asks for keys 200 to 260. The matching keys are spread across **3 consecutive leaves**. How many node reads are needed? How would a B-tree compare?
```
B+ tree: 4 reads to go from root to the first leaf
       + 2 more reads to follow the leaf links to the 2nd and 3rd leaves
       = 6 node reads
```
In a **B-tree**, keys in the range can be in internal nodes **and** leaves, and there are no leaf links, so you must do an **in-order walk** going up and down the tree (or search each key separately). It needs **more** node reads and is more complex.

---
← [Inverted Index](07-inverted-index.md) | [Section overview](README.md) · [Quick view](notes.md)

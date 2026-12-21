# Indexing and B+ Trees
> Part of **DBMS Practice Questions** (GeeksforGeeks DBMS tutorial, section 11). Notes are in my own words.


**Q35.** Block size = 1024 bytes, search key = 12 bytes, block pointer = 8 bytes, record pointer = 8 bytes. Find (a) the order p of an internal node (max child pointers), (b) the max keys in a leaf node (each leaf also has one pointer to the next leaf).
<details><summary>Answer</summary>

(a) Internal node: p pointers + (p − 1) keys
```
8p + 12(p − 1) ≤ 1024
20p − 12       ≤ 1024
20p            ≤ 1036
p              ≤ 51.8   →  p = 51
```
(b) Leaf node: n (key + record pointer) pairs + 1 next-leaf pointer
```
n(12 + 8) + 8 ≤ 1024
20n           ≤ 1016
n             ≤ 50.8   →  n = 50
```
</details>

**Q36.** A sorted data file has 10,000 blocks. Each block-level index entry is 16 bytes and the block size is 1024 bytes. How many block accesses to find a record (a) by binary search on the data file, (b) using a single-level primary index (binary search on the index + 1 data block)?
<details><summary>Answer</summary>

(a) ⌈log₂ 10000⌉ = ⌈13.29⌉ = **14** block accesses.

(b) Primary index is **sparse**: one entry per data block → 10,000 entries.
1. Entries per index block = 1024 / 16 = 64.
2. Index blocks = ⌈10000 / 64⌉ = 157.
3. Binary search on the index = ⌈log₂ 157⌉ = 8.
4. Plus 1 access for the data block → **9** block accesses.
</details>

**Q37.** Insert 10, 20, 30, 40, 50, 60, 70 into an empty B+ tree where every node holds at most 3 keys. On a leaf split, the left leaf keeps 2 keys and the first key of the right leaf is **copied** up. Draw the final tree. How many splits happened?
<details><summary>Answer</summary>

1. Insert 10, 20, 30 → one leaf `[10 20 30]`.
2. Insert 40 → `[10 20 30 40]` overflows → split into `[10 20]` and `[30 40]`, copy 30 up:
```
        [30]
       /    \
 [10 20]   [30 40]
```
3. Insert 50 → `[30 40 50]` fits.
4. Insert 60 → `[30 40 50 60]` overflows → split `[30 40]` `[50 60]`, copy 50 up:
```
          [30 50]
        /    |    \
 [10 20] [30 40] [50 60]
```
5. Insert 70 → `[50 60 70]` fits.

Final tree:
```
            [30 50]
          /    |    \
   [10 20] -> [30 40] -> [50 60 70]      (leaves linked left to right)
```
**2 splits**, height 2 (root + leaves). Note that 30 and 50 appear both in the root and in the leaves, because B+ tree leaves hold all keys.
</details>

---
← [Transactions and Concurrency](07-transactions-and-concurrency.md) | [Section overview](README.md) · [Quick view](notes.md) | [Miscellaneous](09-miscellaneous.md) →

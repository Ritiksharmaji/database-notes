# What an Index Is
> Part of **Indexing** (GeeksforGeeks MongoDB tutorial, section 8). Notes are in my own words.

Without an index, MongoDB must do a **collection scan** (`COLLSCAN`): read every document and test it. With an index, it does an **index scan** (`IXSCAN`): walk the sorted index to the right place, then **fetch** only the matching documents.

```
 Collection "students" (stored in no special order)
 +-------------------------------------------------------------+
 | {_id:1, name:"Ravi"}  {_id:2, name:"Asha"}  {_id:3, name:"Neha"} ...
 +-------------------------------------------------------------+
          ^                    ^                   ^
          |                    |                   |       pointers (record ids)
 Index on { name: 1 }  (a B-tree, kept sorted)
                  [ "Karan" ]
                 /           \
        [ "Asha" | "Divya" ]   [ "Neha" | "Ravi" ]
             |                       |
     find({name:"Neha"}) walks the tree: Karan -> right -> Neha -> fetch _id:3
```

Key facts:
- Indexes make **reads faster**: fewer documents to look at.
- MongoDB indexes are **B-tree** structures (tree-shaped and sorted).
- Every collection gets an index on **`_id`** automatically. It is **unique** and cannot be dropped.
- The index stores **field values in sorted order** plus a reference to each document. So it also helps **sorting**.
- The cost: **extra storage**, and **slower writes**, because every insert/update/delete must update each index too.

---
[Section overview](README.md) · [Quick view](notes.md) | [Seeing the Difference with explain()](02-seeing-the-difference-with-explain.md) →

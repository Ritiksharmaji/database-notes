# Clustered and Non-Clustered Indexes
> Part of **SQL Indexes** (GeeksforGeeks SQL tutorial, section 11). Notes are in my own words.

These words come from **SQL Server** (and MySQL InnoDB). They describe **where the real rows live**.

## Clustered index
- The table rows are **physically stored in the order** of the index key. The index **is** the table: its leaf level holds the full rows.
- So a table can have **only one** clustered index (rows can be sorted only one way).
- It makes sense when the data can be kept in **sorted order** and the key is **unique** (e.g. an id).
- In SQL Server, a **PRIMARY KEY creates a clustered index by default**. Example: a `student` table with `roll_no` as primary key is stored sorted by `roll_no`.

```
 Clustered index on roll_no (SQL Server)

                [ 1 .. 50 | 51 .. 100 ]           <- root / upper levels (keys only)
                 /                    \
   leaf pages = the actual rows, in roll_no order
   +--------------------------+   +-----------------------------+
   | 1  Asha   Pune   ...     |   | 51  Karan  Jaipur  ...      |
   | 2  Ravi   Delhi  ...     |   | 52  Neha   Mumbai  ...      |
   | ...                      |   | ...                         |
   +--------------------------+   +-----------------------------+
```

## Non-clustered index
- Stored **separately** from the table.
- Holds a **copy of the indexed column(s)** plus a **pointer** (row locator) to the real row.
- A table can have **many** non-clustered indexes.

```
 Non-clustered index on name                 table rows (stored by roll_no)
 (sorted by name)
 +-------+--------------+                    +-----+---------+-------+--------+
 | name  | pointer      |                    | row | roll_no | name  | city   |
 +-------+--------------+                    +-----+---------+-------+--------+
 | Asha  | -> row A     |                    |  A  |    1    | Asha  | Pune   |
 | Karan | -> row C     |                    |  B  |    2    | Ravi  | Delhi  |
 | Neha  | -> row D     |                    |  C  |   51    | Karan | Jaipur |
 | Ravi  | -> row B     |                    |  D  |   52    | Neha  | Mumbai |
 +-------+--------------+                    +-----+---------+-------+--------+
 Find "Neha": search the small sorted index -> pointer D -> read row D.
```

```sql
-- no-run
-- SQL Server only
CREATE CLUSTERED INDEX cix_student_roll ON student (roll_no);
CREATE NONCLUSTERED INDEX nix_student_name ON student (name ASC);
```

## Clustered vs non-clustered
| Clustered index | Non-clustered index |
|---|---|
| Rows are stored in index order | Separate structure; rows stay where they are |
| **Only one** per table | **Many** per table |
| Leaf level = the **actual rows** | Leaf level = **key + pointer** to the row |
| Best for **range** queries and **ORDER BY** on the key | Best for lookups on **other (non-key) columns**, filters, joins |
| No extra copy of the data (less extra storage) | Needs **extra storage** for its own structure |
| Big (it holds all the data) | Usually small (only key columns + pointers) |
| Reading a row: one tree walk | Reading a row: tree walk **+ a jump** to the table (a "lookup"), unless all columns are in the index |

## What about PostgreSQL? (my addition)
- PostgreSQL stores tables as a **heap** (rows in no particular order). **Every** index, including the primary key, is like a **non-clustered** index: key + pointer (the row's `ctid`).
- There is a `CLUSTER` command that **reorders the table once** by an index. New rows are **not** kept in order afterwards, so you must run it again later.
- MySQL **InnoDB** always clusters the table by its primary key; secondary indexes store the **primary key value** as the pointer.

```sql
DROP TABLE IF EXISTS student CASCADE;
CREATE TABLE student (roll_no INT PRIMARY KEY, name TEXT, city TEXT);
INSERT INTO student VALUES (3, 'Neha', 'Mumbai'), (1, 'Asha', 'Pune'), (2, 'Ravi', 'Delhi');

CREATE INDEX idx_student_name ON student (name);   -- a normal (non-clustered-style) index
CLUSTER student USING student_pkey;                -- one-time physical reorder by roll_no

SELECT ctid, roll_no, name FROM student;           -- ctid = physical location (page, slot)
-- result:
--  ctid  | roll_no | name
-- -------+---------+------
--  (0,1) |       1 | Asha
--  (0,2) |       2 | Ravi
--  (0,3) |       3 | Neha
```

---
← [Altering, Rebuilding and Renaming an Index](07-altering-rebuilding-and-renaming-an-index.md) | [Section overview](README.md) · [Quick view](notes.md) | [When to Add an Index (and When Not To)](09-when-to-add-an-index.md) →

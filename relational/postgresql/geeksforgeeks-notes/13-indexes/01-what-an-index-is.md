# What an index is (quick start)
> Part of **Indexes** (GeeksforGeeks PostgreSQL tutorial, section 13). Notes are in my own words.

An **index** is a separate, sorted structure that Postgres keeps **next to a table**. It stores the values of one or more columns plus a pointer to the row where each value lives. With it, Postgres can **jump** to the rows it needs instead of reading the whole table.

Think of the index at the back of a book: you look up "trigger", it says "page 212", you go straight there.

```
Table "customers" (heap, rows in insert order)      Index on customer_name (sorted)
+-----+-----------+--------+                         +-----------+---------+
| ctid| name      | city   |                         | name      | pointer |
+-----+-----------+--------+                         +-----------+---------+
|(0,1)| Ravi      | Pune   |  <-------------------+  | Asha      | (0,3)   |
|(0,2)| Neha      | Delhi  |  <---------------+   |  | Karan     | (0,4)   |
|(0,3)| Asha      | Mumbai |  <-----------+   |   +--| Ravi      | (0,1)   |
|(0,4)| Karan     | Jaipur |              |   +------| Neha      | (0,2)   |
+-----+-----------+--------+              +----------| ...       |         |
                                                     +-----------+---------+
```
(`ctid` is the physical address of a row: page number, item number.)

## Cost of an index (the trade-off)
| Good | Bad |
|---|---|
| Fast `WHERE`, `JOIN`, `ORDER BY` on the indexed columns | Takes **disk space** |
| Can enforce **uniqueness** | Every `INSERT`, `UPDATE`, `DELETE` must **also update the index** (slower writes) |
| Can answer some queries from the index alone | Unused indexes are pure cost |

## How to read a plan: `EXPLAIN` (my addition)
`EXPLAIN` shows the **plan** Postgres picked, without running the query. `EXPLAIN (COSTS OFF)` hides the cost numbers so the plan shape is easy to read. `EXPLAIN ANALYZE` really runs the query and adds real row counts.

| Plan node | What it means |
|---|---|
| **Seq Scan** | Reads **every row** of the table and filters. No index used. |
| **Index Scan** | Walks the index, then fetches each matching row from the table. Good for **few rows**. |
| **Index Only Scan** | Gets everything from the index, **does not touch the table** (needs the visibility map to be up to date; `VACUUM` sets it). |
| **Bitmap Index Scan + Bitmap Heap Scan** | First collects all matching row addresses from the index into a bitmap, then reads the table pages **in physical order**. Good for a **medium** number of rows. `Recheck Cond` is the condition re-checked on the table rows. |
| **Index Scan Backward** | Same index, read from the end (used for `ORDER BY ... DESC`). |

Two rules for these notes:
1. Always run **`ANALYZE`** (or `VACUUM ANALYZE`) after loading data, so the planner has fresh statistics and the plan is stable.
2. On a tiny table Postgres will **prefer a Seq Scan** even when an index exists, because reading 1 page is cheaper than using an index. That is why the examples use `generate_series` to make 100,000+ rows.

## psql commands for indexes (my addition)
```bash
psql -d mydb -c '\di'                 # list all indexes in the current database
psql -d mydb -c '\di+'                # same, plus size
psql -d mydb -c '\d customers'        # table details; the "Indexes:" part lists its indexes
psql -d mydb -c '\di idx_customer*'   # indexes whose NAME matches the pattern
```
The same information is in the **`pg_indexes`** view (one row per index, with its full `CREATE INDEX` text in `indexdef`).

**In short:** an index is a sorted side-structure that trades disk space and write speed for faster reads. `EXPLAIN` tells you if it is used.

---
[Section overview](README.md) · [Quick view](notes.md) | [CREATE INDEX](02-create-index.md) →

# Bitmap Indexing
> Part of **File Organization, Indexing, B and B+ Trees** (GeeksforGeeks DBMS tutorial, section 7). Notes are in my own words.

A **bitmap index** stores, for **each distinct value** of a column, a **string of bits** — one bit per row. Bit = **1** if that row has the value, **0** if not.

- Best for **low-cardinality** columns: columns with **few distinct values**, e.g. a Yes/No flag, gender, a small set of job titles, a status column.
- Very useful on **large tables** in data warehouses, where queries combine many such conditions.

## Example (my own)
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

## Answering a query with bit operations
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

## Creating a bitmap index
```sql
-- no-run
-- Oracle syntax (PostgreSQL and MySQL do not have CREATE BITMAP INDEX)
CREATE BITMAP INDEX idx_emp_new ON employee (new_emp);
```
(my addition) Postgres has **no stored bitmap index**, but it builds bitmaps **on the fly**: a plan with **"Bitmap Index Scan"** turns B-tree results into an in-memory bitmap of row locations, and **BitmapAnd / BitmapOr** nodes combine several indexes exactly like the AND/OR above.

## Advantages (as given by the source)
- **Efficient** for insert, delete and update operations.
- **Fast retrieval** of records, especially when combining several conditions.
- (my addition) **Very small** for low-cardinality columns, and compresses well.

## Disadvantages
- Worth it only for **large tables**.
- **Building** the index takes time.
- (my addition) In practice, frequent **updates are costly**: changing one row's value touches bits in two bitmaps and may lock many rows at once. That is why bitmap indexes are used in **read-mostly data warehouses**, not busy OLTP tables. They are also a **bad fit for high-cardinality** columns (one bitmap per distinct value).

**In short:** one bit-string per value; AND/OR the bit-strings to answer multi-condition queries on low-cardinality columns.

---
← [B+ Tree](05-b-tree.md) | [Section overview](README.md) · [Quick view](notes.md) | [Inverted Index](07-inverted-index.md) →

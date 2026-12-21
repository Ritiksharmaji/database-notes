# What is an Index
> Part of **SQL Indexes** (GeeksforGeeks SQL tutorial, section 11). Notes are in my own words.

An **index** is an extra data structure that helps the database **find rows fast**, without reading the **whole table** (a **full table scan**).

Think of the index at the back of a book: to find "normalization" you look it up in the index and jump to page 112, instead of reading every page.

```
 table "students" (rows stored in any order)        index on name (kept sorted)
 +----+-------+                                     +-------+--------------+
 | id | name  |                                     | name  | row location |
 +----+-------+                                     +-------+--------------+
 |  7 | Ravi  |  <------------------------------    | Asha  | -> row of 3  |
 |  3 | Asha  |  <------------------------------    | Karan | -> row of 9  |
 |  9 | Karan |                                     | Neha  | -> row of 5  |
 |  5 | Neha  |                                     | Ravi  | -> row of 7  |
 +----+-------+                                     +-------+--------------+
```

Key points:
- An index is built on **one or more columns**.
- Creating an index **does not change** the table's columns or data.
- **PRIMARY KEY** and **UNIQUE** constraints **create an index automatically**.
- Indexes make reads faster, but they **cost disk space** and make **INSERT / UPDATE / DELETE slower**, because every index must also be updated.

## PRIMARY KEY and UNIQUE create indexes by themselves
```sql
DROP TABLE IF EXISTS students CASCADE;
CREATE TABLE students (
    student_id INT PRIMARY KEY,
    email      TEXT UNIQUE,
    name       TEXT
);

SELECT indexname, indexdef
FROM pg_indexes
WHERE tablename = 'students'
ORDER BY indexname;
-- result:
--      indexname      |                                   indexdef
-- --------------------+-------------------------------------------------------------------------------
--  students_email_key | CREATE UNIQUE INDEX students_email_key ON public.students USING btree (email)
--  students_pkey      | CREATE UNIQUE INDEX students_pkey ON public.students USING btree (student_id)
```

We never wrote `CREATE INDEX`, but there are already two indexes (both **B-tree**, the default type).

---
[Section overview](README.md) · [Quick view](notes.md) | [Creating an Index (CREATE INDEX)](02-creating-an-index.md) →

# When to Add an Index (and When Not To)
> Part of **SQL Indexes** (GeeksforGeeks SQL tutorial, section 11). Notes are in my own words.

Good candidates:
- Columns in **WHERE** filters that return **few rows** out of many.
- Columns used in **JOIN** conditions (especially **foreign keys**; PostgreSQL does **not** index FKs automatically (my addition)).
- Columns used in **ORDER BY** / **GROUP BY** on big tables.
- Columns that must be **unique** (unique index).

Avoid or think twice (my addition):
- **Small tables**: a full scan is already fast.
- Columns with **very few distinct values** (e.g. `gender`, `is_active`) on their own: the index rarely helps.
- Tables with **heavy writes** and few reads: every index slows each write.
- **Duplicate / overlapping** indexes, e.g. `(a)` when `(a, b)` already exists.
- Queries that wrap the column in a function, like `WHERE lower(email) = ...`, will **not** use a plain index on `email`; use an **expression index** `CREATE INDEX ... ON users (lower(email));`.

**In short:** index what you search by; drop what nobody uses.

---
← [Clustered and Non-Clustered Indexes](08-clustered-and-non-clustered-indexes.md) | [Section overview](README.md) · [Quick view](notes.md)

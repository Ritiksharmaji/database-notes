# Miscellaneous
> Part of **DBMS Practice Questions** (GeeksforGeeks DBMS tutorial, section 11). Notes are in my own words.


**Q38.** Compare DELETE, TRUNCATE and DROP. In PostgreSQL, can a TRUNCATE be rolled back?
<details><summary>Answer</summary>

| | DELETE | TRUNCATE | DROP |
|---|---|---|---|
| Type | DML | DDL | DDL |
| Removes | Chosen rows (WHERE) | All rows | The whole table (structure too) |
| Speed | Slower (row by row, fires row triggers) | Fast | Fast |
| Table remains? | Yes | Yes | No |

In **PostgreSQL**, TRUNCATE is **transactional**, so it **can** be rolled back inside `BEGIN ... ROLLBACK`. (In Oracle and MySQL, TRUNCATE auto-commits and cannot be rolled back.)
```sql
DROP TABLE IF EXISTS logs CASCADE;
CREATE TABLE logs (id INT);
INSERT INTO logs VALUES (1), (2), (3);

BEGIN;
TRUNCATE logs;
ROLLBACK;

SELECT COUNT(*) AS rows_back FROM logs;
-- result: rows_back = 3
```
</details>

**Q39.** In the three-schema architecture, which level does each change touch, and which data independence keeps the apps safe? (a) Add a `middle_name` column to `students`. (b) Rebuild the `students` table as a hash file instead of a heap.
<details><summary>Answer</summary>

(a) **Conceptual (logical) level** change → **logical data independence** keeps existing views and apps working.
(b) **Internal (physical) level** change → **physical data independence** keeps the logical schema (and so the apps) unchanged.
</details>

**Q40.** A college's mobile app talks directly to the MySQL server using a DB username and password stored inside the app. Name the architecture, give two problems, and the fix.
<details><summary>Answer</summary>

It is **2-tier** (client → database).
Problems:
1. **Security**: the DB credentials ship inside every phone and can be extracted; clients reach the DB directly.
2. **Scalability / coupling**: thousands of phones each hold a DB connection, and any schema change forces an app update.

Fix: move to **3-tier**: phone → **API / application server** → database. Only the server holds DB credentials, validates input and pools connections.
</details>

---
← [Indexing and B+ Trees](08-indexing-and-b-trees.md) | [Section overview](README.md) · [Quick view](notes.md)

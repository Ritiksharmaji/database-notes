# MERGE (PostgreSQL 15+) (my addition)
> Part of **Modifying Data** (GeeksforGeeks PostgreSQL tutorial, section 7). Notes are in my own words.

`MERGE` is the **SQL-standard** way to sync a **target** table from a **source** (a table, query or `VALUES` list). For each source row it checks a join condition and runs a different action:

```
                 source row
                     |
            ON t.key = s.key ?
           /                  \
      MATCHED               NOT MATCHED
   (row exists in t)      (row only in source)
   UPDATE / DELETE /         INSERT /
   DO NOTHING                DO NOTHING

   NOT MATCHED BY SOURCE (PG 17): row only in target -> UPDATE / DELETE / DO NOTHING
```

## Syntax
```sql
-- no-run
MERGE INTO target_table t
USING source_table s
ON t.key = s.key
WHEN MATCHED [AND condition] THEN
    UPDATE SET col = s.col            -- or DELETE, or DO NOTHING
WHEN NOT MATCHED [BY TARGET] [AND condition] THEN
    INSERT (cols) VALUES (s.cols)     -- or DO NOTHING
WHEN NOT MATCHED BY SOURCE [AND condition] THEN   -- PG 17
    DELETE                            -- or UPDATE SET ..., or DO NOTHING
[RETURNING merge_action(), t.*];      -- PG 17
```

Rules:
1. `WHEN` clauses are checked **in order**; the first one whose condition is true wins for that row.
2. One target row may be matched by **only one** source row, otherwise you get an error.
3. `MERGE` does **not** use a unique constraint, so unlike `ON CONFLICT` it is **not race-safe** by itself when two sessions insert the same new key at once. For simple "insert or update one row", `ON CONFLICT` is the better tool.

## Example
```sql
DROP TABLE IF EXISTS library CASCADE;
DROP TABLE IF EXISTS library_feed CASCADE;
CREATE TABLE library (isbn TEXT PRIMARY KEY, title TEXT, copies INT);
CREATE TABLE library_feed (isbn TEXT PRIMARY KEY, title TEXT, copies INT);

INSERT INTO library VALUES
 ('111', 'River Song',   3),
 ('222', 'Night Market', 2),
 ('333', 'Paper Kites',  5),
 ('444', 'Old Atlas',    1);
INSERT INTO library_feed VALUES
 ('111', 'River Song',   6),   -- exists, new count       -> update
 ('222', 'Night Market', 0),   -- exists, zero copies     -> delete
 ('555', 'Blue Hills',   4);   -- new                     -> insert
                               -- 333 and 444 are not in the feed

MERGE INTO library AS t
USING library_feed AS s
ON t.isbn = s.isbn
WHEN MATCHED AND s.copies = 0 THEN
    DELETE
WHEN MATCHED THEN
    UPDATE SET copies = s.copies
WHEN NOT MATCHED THEN
    INSERT (isbn, title, copies) VALUES (s.isbn, s.title, s.copies)
WHEN NOT MATCHED BY SOURCE AND t.copies < 2 THEN
    DELETE
RETURNING merge_action() AS action, t.isbn, t.title, t.copies;
--  action | isbn |    title     | copies
-- --------+------+--------------+--------
--  UPDATE | 111  | River Song   |      6
--  DELETE | 222  | Night Market |      2
--  DELETE | 444  | Old Atlas    |      1
--  INSERT | 555  | Blue Hills   |      4
-- (4 rows)

SELECT * FROM library ORDER BY isbn;
--  isbn |    title    | copies
-- ------+-------------+--------
--  111  | River Song  |      6
--  333  | Paper Kites |      5
--  555  | Blue Hills  |      4
-- (3 rows)
```

For a `DELETE` action, `RETURNING` shows the row **as it was before** it was removed (so `222` still shows 2 copies). `333` was only in the target but had 5 copies, so the `NOT MATCHED BY SOURCE AND t.copies < 2` rule did not fire and it stayed. `444` (1 copy) was removed.

| | `INSERT ... ON CONFLICT` | `MERGE` |
|---|---|---|
| Available | PG 9.5+ | PG 15+ (`RETURNING`, `BY SOURCE` in PG 17) |
| Needs a unique index | yes | no (any join condition) |
| Can delete | no | yes |
| Safe against concurrent inserts of same key | yes | no |
| Standard SQL | no (Postgres/SQLite) | yes |

## One line to remember
`MERGE` compares a source with a target and runs `UPDATE`/`DELETE`/`INSERT` per row; use it for multi-action syncs, use `ON CONFLICT` for simple upserts.

---
← [Upsert (INSERT ... ON CONFLICT)](04-upsert.md) | [Section overview](README.md) · [Quick view](notes.md) | [Mini project: inventory sync](06-mini-project-inventory-sync.md) →

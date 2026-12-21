# Modifying Data

GeeksforGeeks PostgreSQL tutorial — section 07. Notes are in my own words.

This section is about the four ways to **change** the rows inside a table:

| Statement | What it does | Postgres extras covered here |
|---|---|---|
| `INSERT` | adds new rows | `DEFAULT`, `INSERT ... SELECT`, `RETURNING` |
| `UPDATE` | changes values in rows that already exist | `UPDATE ... FROM`, `RETURNING` |
| `DELETE` | removes rows | `DELETE ... USING`, `RETURNING` |
| **Upsert** (`INSERT ... ON CONFLICT`) | inserts, or updates/skips if the row already exists | `EXCLUDED`, `DO NOTHING`, `DO UPDATE ... WHERE` |
| `MERGE` (my addition) | one statement that can insert, update and delete by comparing two tables | PG 15+, `RETURNING` and `merge_action()` in PG 17 |

These are the **DML** (Data Manipulation Language) statements. They change data, not the table structure.

## Topics

- [x] INSERT → [`01-insert.md`](01-insert.md)
- [x] UPDATE → [`02-update.md`](02-update.md)
- [x] DELETE → [`03-delete.md`](03-delete.md)
- [x] Upsert (INSERT ... ON CONFLICT) → [`04-upsert.md`](04-upsert.md)
- [x] MERGE (PostgreSQL 15+) (my addition) → [`05-merge.md`](05-merge.md)
- [x] Mini project: inventory sync → [`06-mini-project-inventory-sync.md`](06-mini-project-inventory-sync.md)

**Quick view / revision:** [`notes.md`](notes.md) — the whole section on one page, with practice questions.

# Constraints

GeeksforGeeks PostgreSQL tutorial — section 09. Notes are in my own words.

A **constraint** is a rule attached to a table. PostgreSQL checks the rule on every `INSERT` and `UPDATE` (and, for foreign keys, also on `DELETE`). If a row breaks the rule, the **whole statement fails** and nothing is changed.

| Constraint | What it promises | Many per table? |
|---|---|---|
| **PRIMARY KEY** | Each row has a unique, non-NULL identifier | Only **one** |
| **FOREIGN KEY** | A value must exist in another (parent) table | Many |
| **CHECK** | A condition must be true (or NULL) | Many |
| **UNIQUE** | No two rows have the same value | Many |
| **NOT NULL** | The column must always have a value | Many |
| **EXCLUDE** (my addition) | No two rows "conflict" by a chosen operator (for example, overlapping time ranges) | Many |

How to see constraints in psql (my addition):

| Command | Shows |
|---|---|
| `\d table_name` | Columns, `not null`, indexes (PK/UNIQUE), check and foreign-key constraints |
| `\d+ table_name` | Same, plus storage and comments |
| `SELECT ... FROM pg_constraint` | Every constraint as rows (see the last topic) |

In all the error demos below I catch the error inside a `DO ... EXCEPTION` block and print it with `RAISE NOTICE`. That way the block still **runs to the end** and you can see the real error text.

---

## Topics

- [x] PRIMARY KEY → [`01-primary-key.md`](01-primary-key.md)
- [x] FOREIGN KEY → [`02-foreign-key.md`](02-foreign-key.md)
- [x] CHECK Constraint → [`03-check-constraint.md`](03-check-constraint.md)
- [x] UNIQUE Constraint → [`04-unique-constraint.md`](04-unique-constraint.md)
- [x] NOT NULL Constraint → [`05-not-null-constraint.md`](05-not-null-constraint.md)
- [x] EXCLUDE Constraints (my addition) → [`06-exclude-constraints.md`](06-exclude-constraints.md)
- [x] DEFERRABLE INITIALLY DEFERRED (my addition) → [`07-deferrable-initially-deferred.md`](07-deferrable-initially-deferred.md)
- [x] NOT VALID + VALIDATE CONSTRAINT (my addition) → [`08-not-valid-validate-constraint.md`](08-not-valid-validate-constraint.md)
- [x] Listing Constraints from pg_constraint (my addition) → [`09-listing-constraints-from-pg-constraint.md`](09-listing-constraints-from-pg-constraint.md)
- [x] Mini project: Hostel Mess Booking → [`10-mini-project-hostel-mess-booking.md`](10-mini-project-hostel-mess-booking.md)

**Quick view / revision:** [`notes.md`](notes.md) — the whole section on one page, with practice questions.

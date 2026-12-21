# Constraints — quick view
> Source topics: GeeksforGeeks PostgreSQL tutorial, section 9. Notes are in my own words.

A one-page summary of this section for revision. The full notes, with runnable PostgreSQL examples, are in the topic files listed in [README.md](README.md).

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [PRIMARY KEY](01-primary-key.md) | One per table, `UNIQUE + NOT NULL`, may span columns, backed by the index `<table>_pkey`. |
| 02 | [FOREIGN KEY](02-foreign-key.md) | A child value must exist in the parent; `ON DELETE` decides what happens to children. |
| 03 | [CHECK Constraint](03-check-constraint.md) | The row must make a condition true (NULL slips through). |
| 04 | [UNIQUE Constraint](04-unique-constraint.md) | No repeated values; many per table; several NULLs allowed by default. |
| 05 | [NOT NULL Constraint](05-not-null-constraint.md) | Makes a column mandatory; `''` still passes. |
| 06 | [EXCLUDE Constraints (my addition)](06-exclude-constraints.md) | No two rows may clash, e.g. same room with overlapping time ranges. |
| 07 | [DEFERRABLE INITIALLY DEFERRED (my addition)](07-deferrable-initially-deferred.md) | Moves the check to COMMIT so a transaction can pass through a broken state. |
| 08 | [NOT VALID + VALIDATE CONSTRAINT (my addition)](08-not-valid-validate-constraint.md) | Add a CHECK/FK without scanning old rows, validate them later. |
| 09 | [Listing Constraints from pg_constraint (my addition)](09-listing-constraints-from-pg-constraint.md) | `\d table` for a quick look; `pg_constraint` + `pg_get_constraintdef()` as data. |
| 10 | [Mini project: Hostel Mess Booking](10-mini-project-hostel-mess-booking.md) | A meal-booking schema that uses every constraint above. |

## Syntax cheat sheet (PostgreSQL)

```sql
-- no-run  (templates)
CREATE TABLE child (
    id         INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    email      TEXT NOT NULL UNIQUE,
    parent_id  INT REFERENCES parent(id) ON DELETE CASCADE,
    price      NUMERIC CHECK (price > 0),
    start_at   date,
    end_at     date,
    CONSTRAINT chk_dates CHECK (end_at > start_at),          -- table-level CHECK
    UNIQUE (parent_id, start_at)                             -- multi-column UNIQUE
);
CREATE TABLE enrollments (student_id INT, course_id INT,
                          PRIMARY KEY (student_id, course_id));   -- composite key

ALTER TABLE t ADD CONSTRAINT pk_t PRIMARY KEY (id);
ALTER TABLE t ADD CONSTRAINT fk_t_p FOREIGN KEY (p_id) REFERENCES p(id);
ALTER TABLE t ADD CONSTRAINT chk_qty CHECK (qty > 0);
ALTER TABLE t ADD CONSTRAINT uq_code UNIQUE (code);
ALTER TABLE t ALTER COLUMN name SET NOT NULL;             -- or DROP NOT NULL
ALTER TABLE t DROP CONSTRAINT chk_qty;
CREATE INDEX ON t(p_id);                                   -- index the FK column yourself

phone TEXT UNIQUE NULLS NOT DISTINCT                       -- PG 15+: at most one NULL

CREATE EXTENSION IF NOT EXISTS btree_gist;
ALTER TABLE bookings ADD EXCLUDE USING gist (room WITH =, during WITH &&);

... REFERENCES p(id) DEFERRABLE INITIALLY DEFERRED         -- checked at COMMIT
SET CONSTRAINTS ALL DEFERRED;                              -- for INITIALLY IMMEDIATE ones

ALTER TABLE t ADD CONSTRAINT chk_pct CHECK (pct <= 100) NOT VALID;
ALTER TABLE t VALIDATE CONSTRAINT chk_pct;

SELECT conname, contype, pg_get_constraintdef(oid)
FROM pg_constraint WHERE conrelid = 't'::regclass;
```

## Which constraint when

| Constraint | Rule | NULL | Per table | Default name |
|---|---|---|---|---|
| `PRIMARY KEY` | unique row id | not allowed | one | `<table>_pkey` |
| `UNIQUE` | no repeats | many allowed | many | `<table>_<col>_key` |
| `NOT NULL` | value required | — | many | (column flag, not in `pg_constraint`) |
| `CHECK` | condition true | passes | many | `<table>_<col>_check` |
| `FOREIGN KEY` | value exists in parent | allowed ("no parent yet") | many | `<table>_<col>_fkey` |
| `EXCLUDE` | no two rows clash | — | many | — |

| `ON DELETE` action | Parent row deleted while children exist |
|---|---|
| `NO ACTION` (default) | error, checked at end of statement (can be deferred) |
| `RESTRICT` | error, checked immediately |
| `CASCADE` | children deleted (or key updated with `ON UPDATE`) |
| `SET NULL` | child FK becomes NULL |
| `SET DEFAULT` | child FK becomes its default (must exist in parent) |

| Deferral setting | Checked |
|---|---|
| `NOT DEFERRABLE` (default) | after each statement |
| `DEFERRABLE INITIALLY IMMEDIATE` | after each statement, unless `SET CONSTRAINTS ... DEFERRED` |
| `DEFERRABLE INITIALLY DEFERRED` | at COMMIT |

Error codes: `23505` unique, `23502` not null, `23503` foreign key, `23514` check, `23P01` exclusion.
`contype` letters: `p` PK, `f` FK, `u` unique, `c` check, `x` exclusion, `t` constraint trigger.

## Traps to remember

- **Adding PK / UNIQUE / FK / CHECK / NOT NULL later scans old rows** and fails on bad data; clean first, or use `NOT VALID` (CHECK and FK only).
- **CHECK passes NULL** (`NULL > 0` is unknown, not false). Add `NOT NULL` if required.
- **CHECK only sees its own row;** use PRIMARY KEY / UNIQUE to compare with other rows.
- **UNIQUE allows many NULLs** unless you add `NOT NULL` or `NULLS NOT DISTINCT`.
- **Postgres does not index the FK column** in the child; add the index yourself.
- **`RESTRICT` vs `NO ACTION`:** both error, but only NO ACTION can be deferred.
- **CHECK and NOT NULL are never deferrable.**
- **EXCLUDE with `=` on a plain column needs `btree_gist`;** `tsrange` defaults to `[)`, so touching ranges do not clash.
- **NOT NULL is not a row in `pg_constraint`** (PG 17); use `\d` or `information_schema`.
- **Name your constraints** so error messages and `DROP CONSTRAINT` are easy.

### Practice questions

1. A table has `PRIMARY KEY (student_id, course_id)`. Is the row `(5, NULL)` allowed? Is `(5, 7)` allowed twice?
<details><summary>Answer</summary>

No to both. Every column of a primary key is automatically NOT NULL, so `(5, NULL)` fails with a not-null error. The pair `(5, 7)` twice breaks uniqueness of the combination, so the second insert fails with `duplicate key value violates unique constraint "<table>_pkey"`.
</details>

2. What is the difference between `ON DELETE RESTRICT` and the default `NO ACTION`?
<details><summary>Answer</summary>

Both refuse to delete a parent that still has children. `NO ACTION` checks at the end of the statement and can be made `DEFERRABLE` (checked at COMMIT). `RESTRICT` checks immediately and can never be deferred.
</details>

3. You run `ALTER TABLE orders ADD CONSTRAINT chk_qty CHECK (qty > 0);` on a 50-million-row table and it is slow and fails because of 3 old bad rows. What should you do instead?
<details><summary>Answer</summary>

```sql
-- no-run
ALTER TABLE orders ADD CONSTRAINT chk_qty CHECK (qty > 0) NOT VALID;  -- instant, new rows checked
UPDATE orders SET qty = 1 WHERE qty <= 0;                             -- fix old rows
ALTER TABLE orders VALIDATE CONSTRAINT chk_qty;                       -- scan with a light lock
```
</details>

4. Why does `CHECK (amount > 0)` accept a NULL amount, and how do you stop it?
<details><summary>Answer</summary>

A CHECK rejects a row only when the condition is FALSE. `NULL > 0` gives NULL (unknown), which is not false, so the row passes. Add `NOT NULL` to the column (`amount NUMERIC NOT NULL CHECK (amount > 0)`).
</details>

### One line to remember
**Constraints are rules the database enforces for you: PRIMARY KEY identifies, FOREIGN KEY links, UNIQUE stops repeats, CHECK tests values, NOT NULL makes them required, and EXCLUDE stops clashes; `pg_constraint` lists them all.**

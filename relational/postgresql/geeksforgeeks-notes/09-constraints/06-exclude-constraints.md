# EXCLUDE Constraints (my addition)
> Part of **Constraints** (GeeksforGeeks PostgreSQL tutorial, section 9). Notes are in my own words.


UNIQUE says "no two rows are **equal**". An **exclusion constraint** is more general: "no two rows may make **all** these operators true". The classic use is **no overlapping bookings**.

```
Room R1   09:00 ---- 10:00
          09:30 -------- 11:00     <- overlaps, must be rejected
                10:00 --- 11:00    <- touches at 10:00 only, OK with [) ranges
```

- `&&` is the **overlap** operator for ranges.
- To also compare a plain column with `=` inside the same GiST index, you need the **`btree_gist`** extension.
- `tsrange(start, end)` builds a range; the default bounds are `[)` = start included, end excluded. That is why 10:00-11:00 does not clash with 09:00-10:00.

```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;
DROP TABLE IF EXISTS lab_bookings CASCADE;

CREATE TABLE lab_bookings (
    booking_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    lab        TEXT NOT NULL,
    booked_by  TEXT NOT NULL,
    slot       TSRANGE NOT NULL,
    CONSTRAINT no_double_booking
        EXCLUDE USING gist (lab WITH =, slot WITH &&)
);

INSERT INTO lab_bookings (lab, booked_by, slot) VALUES
    ('Chem lab', 'Asha',  tsrange('2026-12-01 09:00', '2026-12-01 10:00')),
    ('Chem lab', 'Ravi',  tsrange('2026-12-01 10:00', '2026-12-01 11:00')),  -- touches, OK
    ('Phy lab',  'Neha',  tsrange('2026-12-01 09:00', '2026-12-01 10:00'));  -- other lab, OK

DO $$
BEGIN
    INSERT INTO lab_bookings (lab, booked_by, slot)
    VALUES ('Chem lab', 'Karan', tsrange('2026-12-01 09:30', '2026-12-01 10:30'));
EXCEPTION WHEN exclusion_violation THEN
    RAISE NOTICE '%', SQLERRM;
END $$;
-- NOTICE:  conflicting key value violates exclusion constraint "no_double_booking"

SELECT lab, booked_by, lower(slot)::time AS from_t, upper(slot)::time AS to_t
FROM lab_bookings ORDER BY lab, from_t;
-- result:
--    lab    | booked_by |  from_t  |   to_t
-- ----------+-----------+----------+----------
--  Chem lab | Asha      | 09:00:00 | 10:00:00
--  Chem lab | Ravi      | 10:00:00 | 11:00:00
--  Phy lab  | Neha      | 09:00:00 | 10:00:00
```

`btree_gist` is a "trusted" extension in Postgres 13+, so a database owner can install it without being superuser.

**In short:** EXCLUDE = "no two rows may clash", where you define what a clash is (usually `=` on the resource plus `&&` on the time range).

---

---
← [NOT NULL Constraint](05-not-null-constraint.md) | [Section overview](README.md) · [Quick view](notes.md) | [DEFERRABLE INITIALLY DEFERRED (my addition)](07-deferrable-initially-deferred.md) →

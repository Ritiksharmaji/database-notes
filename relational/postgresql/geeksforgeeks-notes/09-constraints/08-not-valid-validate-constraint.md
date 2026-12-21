# NOT VALID + VALIDATE CONSTRAINT (my addition)
> Part of **Constraints** (GeeksforGeeks PostgreSQL tutorial, section 9). Notes are in my own words.


Adding a FOREIGN KEY or CHECK to a huge table scans every row while holding a strong lock. Postgres lets you split this in two:

1. `ALTER TABLE ... ADD CONSTRAINT ... NOT VALID;`
   - Added **instantly**, **no scan** of old rows.
   - **New** inserts/updates are checked from now on.
2. Fix old bad rows.
3. `ALTER TABLE ... VALIDATE CONSTRAINT name;`
   - Scans old rows with a lighter lock (normal reads and writes keep working).
   - Fails if a bad row is still there.

Only **CHECK** and **FOREIGN KEY** support `NOT VALID`.

```sql
DROP TABLE IF EXISTS attendance CASCADE;
CREATE TABLE attendance (student TEXT, percent INT);
INSERT INTO attendance VALUES ('Asha', 92), ('Ravi', 105), ('Neha', 78);   -- 105 is bad old data

-- 1) add without checking old rows
ALTER TABLE attendance
    ADD CONSTRAINT chk_percent CHECK (percent BETWEEN 0 AND 100) NOT VALID;

SELECT conname, convalidated FROM pg_constraint WHERE conname = 'chk_percent';
-- result:
--    conname   | convalidated
-- -------------+--------------
--  chk_percent | f

-- new rows ARE checked
DO $$
BEGIN
    INSERT INTO attendance VALUES ('Karan', 120);
EXCEPTION WHEN check_violation THEN
    RAISE NOTICE 'new row: %', SQLERRM;
END $$;
-- NOTICE:  new row: new row for relation "attendance" violates check constraint "chk_percent"

-- validating now fails because of Ravi's old row
DO $$
BEGIN
    ALTER TABLE attendance VALIDATE CONSTRAINT chk_percent;
EXCEPTION WHEN check_violation THEN
    RAISE NOTICE 'validate: %', SQLERRM;
END $$;
-- NOTICE:  validate: check constraint "chk_percent" of relation "attendance" is violated by some row

-- 2) fix, 3) validate
UPDATE attendance SET percent = 100 WHERE percent > 100;
ALTER TABLE attendance VALIDATE CONSTRAINT chk_percent;

SELECT conname, convalidated FROM pg_constraint WHERE conname = 'chk_percent';
-- result:
--    conname   | convalidated
-- -------------+--------------
--  chk_percent | t
```

**In short:** `NOT VALID` = "check new rows only, for now"; `VALIDATE CONSTRAINT` = "now check the old rows too".

---

---
← [DEFERRABLE INITIALLY DEFERRED (my addition)](07-deferrable-initially-deferred.md) | [Section overview](README.md) · [Quick view](notes.md) | [Listing Constraints from pg_constraint (my addition)](09-listing-constraints-from-pg-constraint.md) →

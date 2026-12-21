# DEFERRABLE INITIALLY DEFERRED (my addition)
> Part of **Constraints** (GeeksforGeeks PostgreSQL tutorial, section 9). Notes are in my own words.


Normally a constraint is checked **right after each statement**. Sometimes you need a short "broken" moment **inside a transaction**, for example two rows that point to each other, or swapping two unique values.

| Setting | When it is checked |
|---|---|
| `NOT DEFERRABLE` (default) | After each statement. Cannot be changed. |
| `DEFERRABLE INITIALLY IMMEDIATE` | After each statement, but a transaction may run `SET CONSTRAINTS ... DEFERRED`. |
| `DEFERRABLE INITIALLY DEFERRED` | At **COMMIT**. |

Works for UNIQUE, PRIMARY KEY, FOREIGN KEY and EXCLUDE. **Not** for CHECK or NOT NULL (they are always immediate).

## Example: a class and its monitor point at each other

```sql
DROP TABLE IF EXISTS pupils CASCADE;
DROP TABLE IF EXISTS classes CASCADE;

CREATE TABLE classes (
    class_id   INT PRIMARY KEY,
    monitor_id INT NOT NULL
);
CREATE TABLE pupils (
    pupil_id INT PRIMARY KEY,
    name     TEXT,
    class_id INT NOT NULL REFERENCES classes
                 DEFERRABLE INITIALLY DEFERRED
);
ALTER TABLE classes
    ADD CONSTRAINT fk_monitor FOREIGN KEY (monitor_id) REFERENCES pupils
    DEFERRABLE INITIALLY DEFERRED;

-- Neither row can go first without breaking an FK... unless checks wait for COMMIT.
BEGIN;
INSERT INTO classes VALUES (10, 1);           -- pupil 1 does not exist yet: fine for now
INSERT INTO pupils  VALUES (1, 'Asha', 10);
COMMIT;                                        -- both FKs are checked here: OK

SELECT c.class_id, p.name AS monitor
FROM classes c JOIN pupils p ON p.pupil_id = c.monitor_id;
-- result:
--  class_id | monitor
-- ----------+---------
--        10 | Asha
```

## Example: the check happens at COMMIT and fails there

```sql
DROP TABLE IF EXISTS houses CASCADE;
DROP TABLE IF EXISTS members CASCADE;
CREATE TABLE houses (house TEXT PRIMARY KEY);
CREATE TABLE members (
    name  TEXT,
    house TEXT REFERENCES houses DEFERRABLE INITIALLY DEFERRED
);
INSERT INTO houses VALUES ('Red');

DO $$
BEGIN
    INSERT INTO members VALUES ('Ravi', 'Blue');   -- no error yet
    RAISE NOTICE 'insert accepted for now';
    SET CONSTRAINTS ALL IMMEDIATE;                 -- force the check now (like COMMIT would)
EXCEPTION WHEN foreign_key_violation THEN
    RAISE NOTICE 'at check time: %', SQLERRM;
END $$;
-- NOTICE:  insert accepted for now
-- NOTICE:  at check time: insert or update on table "members" violates foreign key constraint "members_house_fkey"
```

In a normal script you would see that error on `COMMIT`, and the whole transaction would be rolled back.

## Example: swap two unique roll numbers

```sql
DROP TABLE IF EXISTS roll_list CASCADE;
CREATE TABLE roll_list (
    name    TEXT PRIMARY KEY,
    roll_no INT,
    CONSTRAINT uq_roll UNIQUE (roll_no) DEFERRABLE INITIALLY IMMEDIATE
);
INSERT INTO roll_list VALUES ('Asha', 1), ('Ravi', 2);

BEGIN;
SET CONSTRAINTS uq_roll DEFERRED;          -- only for this transaction
UPDATE roll_list SET roll_no = 2 WHERE name = 'Asha';   -- duplicate 2 for a moment
UPDATE roll_list SET roll_no = 1 WHERE name = 'Ravi';
COMMIT;

SELECT * FROM roll_list ORDER BY roll_no;
-- result:
--  name | roll_no
-- ------+---------
--  Ravi |       1
--  Asha |       2
```

**In short:** `DEFERRABLE INITIALLY DEFERRED` moves the check to COMMIT, which lets a transaction pass through a temporarily invalid state.

---

---
← [EXCLUDE Constraints (my addition)](06-exclude-constraints.md) | [Section overview](README.md) · [Quick view](notes.md) | [NOT VALID + VALIDATE CONSTRAINT (my addition)](08-not-valid-validate-constraint.md) →

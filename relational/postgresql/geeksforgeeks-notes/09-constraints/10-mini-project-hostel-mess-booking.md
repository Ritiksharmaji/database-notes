# Mini project: Hostel Mess Booking
> Part of **Constraints** (GeeksforGeeks PostgreSQL tutorial, section 9). Notes are in my own words.


My own small project that uses every constraint from this section. A hostel mess (dining hall) takes meal bookings from residents.

```
 residents (PK resident_id, UNIQUE email, CHECK year 1..4)
     |
     | 1 ---- * (FK, ON DELETE CASCADE)
     v
 meal_bookings (PK booking_id, FK resident_id, FK meal_code,
                CHECK plates 1..3, EXCLUDE same resident + overlapping time)
     ^
     | * ---- 1 (FK, ON DELETE RESTRICT)
 meals (PK meal_code, NOT NULL price, CHECK price > 0)
```

```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;
DROP TABLE IF EXISTS meal_bookings CASCADE;
DROP TABLE IF EXISTS meals CASCADE;
DROP TABLE IF EXISTS residents CASCADE;

CREATE TABLE residents (
    resident_id INT PRIMARY KEY,
    name        TEXT NOT NULL,
    email       TEXT NOT NULL UNIQUE,
    year        INT  NOT NULL CHECK (year BETWEEN 1 AND 4)
);

CREATE TABLE meals (
    meal_code TEXT PRIMARY KEY,
    meal_name TEXT NOT NULL,
    price     NUMERIC(6,2) NOT NULL CHECK (price > 0)
);

CREATE TABLE meal_bookings (
    booking_id  INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    resident_id INT  NOT NULL REFERENCES residents ON DELETE CASCADE,
    meal_code   TEXT NOT NULL REFERENCES meals ON DELETE RESTRICT,
    plates      INT  NOT NULL DEFAULT 1 CHECK (plates BETWEEN 1 AND 3),
    slot        TSRANGE NOT NULL,
    CONSTRAINT one_seat_at_a_time EXCLUDE USING gist (resident_id WITH =, slot WITH &&)
);

INSERT INTO residents VALUES
    (1, 'Asha',  'asha@hostel.test',  2),
    (2, 'Ravi',  'ravi@hostel.test',  3),
    (3, 'Neha',  'neha@hostel.test',  1),
    (4, 'Karan', 'karan@hostel.test', 4);

INSERT INTO meals VALUES
    ('BF', 'Breakfast', 40), ('LU', 'Lunch', 70), ('DI', 'Dinner', 80);

INSERT INTO meal_bookings (resident_id, meal_code, plates, slot) VALUES
    (1, 'BF', 1, '[2026-12-01 08:00, 2026-12-01 08:30)'),
    (1, 'LU', 2, '[2026-12-01 13:00, 2026-12-01 13:30)'),
    (2, 'LU', 1, '[2026-12-01 13:00, 2026-12-01 13:30)'),
    (2, 'DI', 3, '[2026-12-01 20:00, 2026-12-01 20:30)'),
    (3, 'BF', 1, '[2026-12-01 08:30, 2026-12-01 09:00)'),
    (4, 'DI', 2, '[2026-12-01 20:00, 2026-12-01 20:30)');

-- Q1. Bill per resident
SELECT r.name, sum(b.plates * m.price) AS bill
FROM residents r
JOIN meal_bookings b USING (resident_id)
JOIN meals m USING (meal_code)
GROUP BY r.name
ORDER BY bill DESC, r.name;
-- result:
--  name  |  bill
-- -------+--------
--  Ravi  | 310.00
--  Asha  | 180.00
--  Karan | 160.00
--  Neha  |  40.00

-- Q2. Plates per meal
SELECT meal_code, sum(plates) AS plates FROM meal_bookings GROUP BY meal_code ORDER BY meal_code;
-- result:
--  meal_code | plates
-- -----------+--------
--  BF        |      2
--  DI        |      5
--  LU        |      3

-- Q3. Every rule the data must follow, straight from the catalog
SELECT conrelid::regclass AS tbl, contype, count(*) AS how_many
FROM pg_constraint
WHERE conrelid IN ('residents'::regclass, 'meals'::regclass, 'meal_bookings'::regclass)
GROUP BY 1, 2 ORDER BY 1, 2;
-- result:
--       tbl      | contype | how_many
-- ---------------+---------+----------
--  residents     | c       |        1
--  residents     | p       |        1
--  residents     | u       |        1
--  meals         | c       |        1
--  meals         | p       |        1
--  meal_bookings | c       |        1
--  meal_bookings | f       |        2
--  meal_bookings | p       |        1
--  meal_bookings | x       |        1

-- Q4. Try to break each rule and collect the error names
DO $$
DECLARE
    tries TEXT[] := ARRAY[
      $q$INSERT INTO residents VALUES (5, 'Dev', 'asha@hostel.test', 2)$q$,                -- UNIQUE
      $q$INSERT INTO residents VALUES (5, 'Dev', 'dev@hostel.test', 7)$q$,                 -- CHECK
      $q$INSERT INTO meals VALUES ('SN', 'Snacks', NULL)$q$,                               -- NOT NULL
      $q$INSERT INTO meal_bookings (resident_id, meal_code, slot)
         VALUES (9, 'BF', '[2026-12-02 08:00, 2026-12-02 08:30)')$q$,                      -- FK
      $q$INSERT INTO meal_bookings (resident_id, meal_code, plates, slot)
         VALUES (1, 'BF', 5, '[2026-12-02 08:00, 2026-12-02 08:30)')$q$,                   -- CHECK plates
      $q$INSERT INTO meal_bookings (resident_id, meal_code, slot)
         VALUES (1, 'BF', '[2026-12-01 08:15, 2026-12-01 08:45)')$q$,                      -- EXCLUDE
      $q$DELETE FROM meals WHERE meal_code = 'LU'$q$                                       -- RESTRICT
    ];
    t TEXT;
    err_state TEXT;
BEGIN
    FOREACH t IN ARRAY tries LOOP
        BEGIN
            EXECUTE t;
            RAISE NOTICE 'accepted?!';
        EXCEPTION WHEN integrity_constraint_violation THEN
            GET STACKED DIAGNOSTICS err_state = RETURNED_SQLSTATE;
            RAISE NOTICE '% rejected', err_state;
        END;
    END LOOP;
END $$;
-- NOTICE:  23505 rejected
-- NOTICE:  23514 rejected
-- NOTICE:  23502 rejected
-- NOTICE:  23503 rejected
-- NOTICE:  23514 rejected
-- NOTICE:  23P01 rejected
-- NOTICE:  23503 rejected

-- Q5. A resident leaves: bookings cascade away
DELETE FROM residents WHERE resident_id = 2;
SELECT count(*) AS bookings_left FROM meal_bookings;
-- result: 4

-- Q6. Residents with no dinner booking
SELECT r.name
FROM residents r
WHERE NOT EXISTS (SELECT 1 FROM meal_bookings b
                  WHERE b.resident_id = r.resident_id AND b.meal_code = 'DI')
ORDER BY r.name;
-- result: Asha, Neha
```

---

---
← [Listing Constraints from pg_constraint (my addition)](09-listing-constraints-from-pg-constraint.md) | [Section overview](README.md) · [Quick view](notes.md)

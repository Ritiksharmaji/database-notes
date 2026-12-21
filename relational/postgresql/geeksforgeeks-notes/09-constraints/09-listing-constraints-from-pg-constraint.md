# Listing Constraints from pg_constraint (my addition)
> Part of **Constraints** (GeeksforGeeks PostgreSQL tutorial, section 9). Notes are in my own words.


Every constraint except NOT NULL (see above) is a row in the system catalog **`pg_constraint`**.

| Column | Meaning |
|---|---|
| `conname` | Constraint name |
| `conrelid` | The table (cast with `::regclass` to print the name) |
| `contype` | `p` primary key, `f` foreign key, `u` unique, `c` check, `x` exclusion, `t` constraint trigger |
| `confrelid` | For FKs: the parent table |
| `convalidated` | `f` if added `NOT VALID` and not yet validated |
| `condeferrable`, `condeferred` | Deferrable? Initially deferred? |
| `confdeltype` | FK delete action: `a` no action, `r` restrict, `c` cascade, `n` set null, `d` set default |

`pg_get_constraintdef(oid)` prints the constraint as SQL text.

```sql
DROP TABLE IF EXISTS marks CASCADE;
DROP TABLE IF EXISTS learners CASCADE;

CREATE TABLE learners (
    learner_id INT PRIMARY KEY,
    email      TEXT UNIQUE,
    age        INT CHECK (age >= 5)
);
CREATE TABLE marks (
    learner_id INT REFERENCES learners ON DELETE CASCADE,
    subject    TEXT,
    score      INT CHECK (score BETWEEN 0 AND 100),
    PRIMARY KEY (learner_id, subject)
);

SELECT conrelid::regclass AS table_name,
       conname,
       contype,
       pg_get_constraintdef(oid) AS definition
FROM pg_constraint
WHERE conrelid IN ('learners'::regclass, 'marks'::regclass)
ORDER BY table_name, contype, conname;
-- result:
--  table_name |        conname         | contype |                          definition
-- ------------+------------------------+---------+---------------------------------------------------------------
--  learners   | learners_age_check     | c       | CHECK ((age >= 5))
--  learners   | learners_pkey          | p       | PRIMARY KEY (learner_id)
--  learners   | learners_email_key     | u       | UNIQUE (email)
--  marks      | marks_score_check      | c       | CHECK (((score >= 0) AND (score <= 100)))
--  marks      | marks_learner_id_fkey  | f       | FOREIGN KEY (learner_id) REFERENCES learners(learner_id) ON DELETE CASCADE
--  marks      | marks_pkey             | p       | PRIMARY KEY (learner_id, subject)
```

Notice Postgres rewrote `BETWEEN 0 AND 100` as `(score >= 0) AND (score <= 100)`.

The SQL-standard way is `information_schema.table_constraints` (it also lists NOT NULL checks, with odd generated names):

```sql
DROP TABLE IF EXISTS learners CASCADE;
CREATE TABLE learners (learner_id INT PRIMARY KEY, email TEXT UNIQUE);

SELECT constraint_name, constraint_type
FROM information_schema.table_constraints
WHERE table_name = 'learners' AND constraint_type <> 'CHECK'
ORDER BY constraint_name;
-- result:
--   constraint_name   | constraint_type
-- --------------------+-----------------
--  learners_email_key | UNIQUE
--  learners_pkey      | PRIMARY KEY
```

And in psql, simply:

```bash
psql -d mydb -c '\d marks'
# Indexes:
#     "marks_pkey" PRIMARY KEY, btree (learner_id, subject)
# Check constraints:
#     "marks_score_check" CHECK (score >= 0 AND score <= 100)
# Foreign-key constraints:
#     "marks_learner_id_fkey" FOREIGN KEY (learner_id) REFERENCES learners(learner_id) ON DELETE CASCADE
```

**In short:** `\d table` for a quick look, `pg_constraint` + `pg_get_constraintdef()` when you need it as data.

See also: [SQL notes on constraints](../../../sql/geeksforgeeks-notes/04-data-constraints/notes.md)

---

---
← [NOT VALID + VALIDATE CONSTRAINT (my addition)](08-not-valid-validate-constraint.md) | [Section overview](README.md) · [Quick view](notes.md) | [Mini project: Hostel Mess Booking](10-mini-project-hostel-mess-booking.md) →

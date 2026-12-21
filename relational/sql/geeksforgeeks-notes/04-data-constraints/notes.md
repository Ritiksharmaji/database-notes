# Data Constraints — quick view
> Source topics: GeeksforGeeks SQL tutorial, section 4. Notes are in my own words.

A one-page summary of this section for revision. The full notes, with runnable PostgreSQL examples, are in the topic files listed in [README.md](README.md).

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [NOT NULL](01-not-null-constraint.md) | The column is required; duplicates are still allowed. |
| 02 | [PRIMARY KEY](02-primary-key-constraint.md) | The one row id: NOT NULL + UNIQUE, one per table, automatic index. |
| 03 | [FOREIGN KEY](03-foreign-key-constraint.md) | A child value must already exist in the parent table (referential integrity). |
| 04 | [Composite key](04-composite-key.md) | A primary key over 2+ columns; only the **combination** must be unique. |
| 05 | [UNIQUE](05-unique-constraint.md) | No duplicate values, but many NULLs are allowed; many per table. |
| 06 | [Alternate key](06-alternate-key.md) | A candidate key that was not picked as PK, enforced with `UNIQUE`. |
| 07 | [CHECK](07-check-constraint.md) | A row is accepted only if the condition is not false. |
| 08 | [DEFAULT](08-default-constraint.md) | A preset value used when the INSERT leaves the column out. |
| 09 | [Mini project: banking](09-mini-project-banking-database.md) | One bank schema that uses every constraint, then tries bad data. |

## Which constraint stops what

| Constraint | Stops | NULL allowed? | How many per table | Level |
|---|---|---|---|---|
| `NOT NULL` | missing values | no | any | column |
| `PRIMARY KEY` | duplicates **and** NULLs | no | exactly one | column or table |
| `FOREIGN KEY` | values not in the parent | yes | any | column or table |
| Composite PK | duplicate combinations | no | one (it is the PK) | table |
| `UNIQUE` | duplicate values | yes (many) | any | column or table |
| `CHECK` | values that fail a test | NULL result passes | any | column or table |
| `DEFAULT` | nothing (it only fills) | — | one per column | column |

Keys in one picture:

```
candidate keys = every column (or minimal set) that could identify a row
      |
      +-- the one you choose  -> PRIMARY KEY
      +-- the rest            -> ALTERNATE KEYS (written as UNIQUE)
```

## Syntax cheat sheet (PostgreSQL)

```sql
-- no-run  (templates)
CREATE TABLE child (
    id        INT PRIMARY KEY,                           -- simple PK
    name      VARCHAR(50) NOT NULL,                      -- required
    email     VARCHAR(100) UNIQUE,                       -- alternate key
    age       INT CHECK (age BETWEEN 18 AND 120),        -- column check
    city      VARCHAR(30) DEFAULT 'Pune',                -- default value
    parent_id INT REFERENCES parent (parent_id)
                  ON DELETE CASCADE ON UPDATE CASCADE,   -- foreign key
    CHECK (end_date >= start_date)                       -- row-level check
);

CREATE TABLE order_line (
    order_id   INT,
    product_id INT,
    PRIMARY KEY (order_id, product_id)                   -- composite key
);

ALTER TABLE t ADD CONSTRAINT pk_t     PRIMARY KEY (id);
ALTER TABLE t ADD CONSTRAINT uq_phone UNIQUE (phone);
ALTER TABLE t ADD CONSTRAINT chk_sal  CHECK (salary > 0);
ALTER TABLE t DROP CONSTRAINT chk_sal;
ALTER TABLE t ALTER COLUMN c SET NOT NULL;    -- DROP NOT NULL to remove
ALTER TABLE t ALTER COLUMN c SET DEFAULT 'x'; -- DROP DEFAULT to remove
```

## ON DELETE / ON UPDATE actions for a foreign key

| Action | When the parent row is deleted or its key changes |
|---|---|
| `NO ACTION` (default) | error, checked at the end of the statement |
| `RESTRICT` | error, checked at once |
| `CASCADE` | do the same to the child rows |
| `SET NULL` | child FK column becomes NULL |
| `SET DEFAULT` | child FK column gets its default |

## Same thing in other databases

| Task | PostgreSQL | MySQL | SQL Server |
|---|---|---|---|
| Add NOT NULL | `ALTER COLUMN c SET NOT NULL` | `MODIFY c INT NOT NULL` | `ALTER COLUMN c INT NOT NULL` |
| Add default | `ALTER COLUMN c SET DEFAULT v` | `ALTER COLUMN c SET DEFAULT v` | `ADD CONSTRAINT df_c DEFAULT v FOR c` |
| NULLs in a UNIQUE column | many | many | only one |

## Traps to remember

- **UNIQUE allows many NULLs** (NULL is never equal to NULL). PostgreSQL 15+ can block that with `UNIQUE NULLS NOT DISTINCT`.
- **CHECK passes on NULL:** if the test gives NULL, the row is accepted. Add `NOT NULL` if a value is needed.
- **One bad row fails the whole statement:** a multi-row INSERT with one failing row stores nothing.
- **Explicit NULL is a value:** it does not trigger the `DEFAULT`. Only leaving the column out (or writing `DEFAULT`) does.
- **Dropping a default** changes only future inserts; stored rows keep their values.
- **Adding NOT NULL fails** if old rows already hold NULL; fix those rows first.
- **Deleting a parent that is still used** fails by default (`NO ACTION`) unless the FK says `CASCADE` or `SET NULL`.
- **Name your constraints** (`ADD CONSTRAINT name ...`) so errors are readable and `DROP CONSTRAINT` is easy.

### One line to remember
NOT NULL = required, PRIMARY KEY = the one unique non-null id, FOREIGN KEY = must exist in the parent, composite key = unique combination, UNIQUE/alternate key = other unique columns (NULLs ok), CHECK = must pass a test, DEFAULT = value used when you leave it out.

## Practice questions

**1.** A table has `email VARCHAR(100) UNIQUE`. In PostgreSQL, can you insert three rows with `email = NULL`? Can you insert two rows with `'a@x.com'`?
<details><summary>Answer</summary>

Three NULLs: **yes** – NULLs are never equal to each other, so UNIQUE does not block them. Two `'a@x.com'`: **no** – the second fails with `duplicate key value violates unique constraint`. (To allow only one NULL in PostgreSQL 15+, write `UNIQUE NULLS NOT DISTINCT`.)
</details>

**2.** `account.balance` has `CHECK (balance >= 0)`. A 3-row INSERT has one row with `balance = -50`. How many rows are stored?
<details><summary>Answer</summary>

**Zero.** A statement is all-or-nothing: one failing row cancels the whole INSERT.
</details>

**3.** Table `enrolment(student_id INT REFERENCES student ON DELETE CASCADE)`. What happens to enrolments when a student is deleted? What if the FK had no ON DELETE clause?
<details><summary>Answer</summary>

With `ON DELETE CASCADE`, the student's enrolment rows are **deleted automatically**. Without it, the default is `NO ACTION`, so deleting a student who still has enrolments **fails** with a foreign key error.
</details>

**4.** `bank_customer` has `customer_id`, `email`, `pan_no` – all unique. Which are candidate, primary and alternate keys if `customer_id` is the PK? How do you declare them?
<details><summary>Answer</summary>

Candidate keys: all three. Primary key: `customer_id` (`PRIMARY KEY`). Alternate keys: `email` and `pan_no`, declared with `UNIQUE` (add `NOT NULL` if every customer must have them).
</details>

# Advanced SQL and Databases — quick view
> Source topics: GeeksforGeeks SQL tutorial, section 13. Notes are in my own words.

A one-page summary of this section for revision. The full notes, with runnable PostgreSQL examples, are in the topic files listed in [README.md](README.md).

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [ER model (recap)](01-er-model.md) | Entities (rectangles), attributes (ovals), relationships (diamonds) with cardinality and participation. |
| 02 | [Drawing an ER diagram](02-how-to-draw-an-er-diagram.md) | Eight steps: find and draw entities, attributes, relationships, then cardinality, then tidy. |
| 03 | [ER → relational (recap)](03-mapping-er-model-to-relational-model.md) | Entity → table, 1:N → FK on the many side, M:N → junction table. |
| 04 | [Normalization (recap)](04-normalization.md) | Split tables so each fact is stored once; removes insert/update/delete anomalies. |
| 05 | [FD and closure (recap)](05-functional-dependency-and-attribute-closure.md) | `X → Y` and X⁺; if X⁺ has every attribute, X is a superkey. |
| 06 | [Normal forms (recap)](06-normal-forms.md) | 1NF atomic → 2NF no partial → 3NF no transitive → BCNF every determinant a superkey. |
| 07 | [Types of FDs](07-types-of-functional-dependencies.md) | Trivial, non-trivial, semi non-trivial, multivalued, transitive, full, partial. |
| 08 | [Armstrong's axioms](08-rules-of-inference-for-functional-dependencies.md) | Reflexivity, augmentation, transitivity are sound and complete; union etc. follow from them. |
| 09 | [Database design](09-database-design-in-dbms.md) | Requirements → logical model (ER + normalization) → physical model → load and test. |
| 10 | [Denormalization (recap)](10-denormalization.md) | Add redundancy on purpose for faster reads; pay with harder writes and sync. |
| 11 | [Mini project: real-time reporting](11-mini-project-real-time-reporting-database.md) | A live sales dashboard with roles, a trigger-kept summary table and a materialized view. |
| 12 | [SQL injection](12-sql-injection.md) | User input glued into SQL text becomes code; fix with parameters and least privilege. |
| 13 | [Data encryption](13-sql-data-encryption.md) | TDE encrypts whole files at rest; column-level encrypts chosen values; hash passwords. |
| 14 | [Recovery techniques](14-database-recovery-techniques.md) | Log (WAL) undo/redo, checkpoints, shadow paging, and backups. |
| 15 | [SQL backup](15-sql-backup.md) | SQL Server `BACKUP DATABASE`; Postgres `pg_dump`, `pg_dumpall`, `pg_basebackup`. |
| 16 | [Restore from backup](16-restore-a-database-from-a-backup.md) | SQL Server `RESTORE DATABASE`; Postgres `pg_restore` or `psql -f`. |
| 17 | [ORM](17-object-relational-mapping.md) | Classes ↔ tables, objects ↔ rows, fields ↔ columns; the library writes the SQL. |
| 18 | [ORM vs ODM](18-orm-vs-odm.md) | ORM for relational tables, ODM for document databases like MongoDB. |
| 19 | [ODBC](19-odbc.md) | One standard API plus a driver per database: App → Driver Manager → Driver → Data source. |

## Design theory in one place

| Normal form | Rule |
|---|---|
| **1NF** | one atomic value per cell; no repeating groups |
| **2NF** | 1NF + no **partial** dependency (non-key on part of a composite key) |
| **3NF** | 2NF + no **transitive** dependency (non-key → non-key) |
| **BCNF** | every non-trivial `X → A` has X as a **superkey** |
| **4NF** | BCNF + no non-trivial **multivalued** dependency |
| **5NF** | no join dependency not implied by candidate keys |

| FD type | Condition | Example |
|---|---|---|
| Trivial | Y ⊆ X | `{roll_no, name} → name` |
| Non-trivial | Y ⊄ X | `roll_no → name` |
| Semi non-trivial | X ∩ Y ≠ ∅ and Y ⊄ X | `{roll_no, name} → {name, age}` |
| Transitive | X → Y → Z | `roll_no → dept → building` (breaks 3NF) |
| Partial | non-key on part of the key | `student_id → student_name` with key `{student_id, course_id}` (breaks 2NF) |
| Full | needs the whole determinant | `{student_id, course_id} → grade` |
| Multivalued | `X →→ Y`, independent sets | model →→ colour, model →→ case (4NF) |

**Armstrong's axioms ("RAT"):** Reflexivity (Y ⊆ X ⇒ X → Y), Augmentation (X → Y ⇒ XZ → YZ), Transitivity (X → Y, Y → Z ⇒ X → Z). Derived: **union**, **decomposition**, **pseudo-transitivity** (X → Y, WY → Z ⇒ WX → Z), composition.

**Closure steps:** start with X, add the right side of every FD whose left side is already inside, repeat until nothing changes. All attributes = superkey; minimal = candidate key.

**ER → tables:** strong entity → table; weak entity → PK = owner key + partial key; 1:1 → FK with `UNIQUE`; 1:N → FK on the many side; M:N → junction table; multivalued attribute → own table.

## Security cheat sheet (PostgreSQL)

```sql
-- no-run  (templates)
-- parameterized query: values never become SQL
PREPARE find_user(TEXT) AS SELECT username FROM site_user WHERE username = $1;
EXECUTE find_user('ravi');

-- dynamic SQL inside a function: placeholders + USING, never ||
EXECUTE 'SELECT count(*) FROM site_user WHERE username = $1' INTO n USING p_user;
-- identifiers (table/column names): allow-list or format('%I', name)

CREATE EXTENSION IF NOT EXISTS pgcrypto;
INSERT INTO users (username, pw_hash) VALUES ('asha', crypt('s3cret', gen_salt('bf', 8)));
SELECT pw_hash = crypt('typed_pw', pw_hash) AS ok FROM users WHERE username = 'asha';
SELECT pgp_sym_encrypt('CS-2024-017', 'key');      -- bytea; read back with pgp_sym_decrypt
```

| SQLi type | How data leaks | Extra defence |
|---|---|---|
| **Error-based** (in-band) | raw DB errors show structure | never show raw errors |
| **Union-based** (in-band) | `UNION SELECT` pulls another table (columns must match) | least privilege |
| **Boolean blind** | page changes on yes/no | same response for every failure |
| **Time-based blind** | response is slow on "yes" | statement timeouts, monitoring |

| | TDE | Column-level |
|---|---|---|
| Encrypts | whole DB files, logs, backups | chosen columns |
| Protects against | stolen disks/backups | stolen files **and** users without the key |
| App changes | none | encrypt/decrypt calls, key handling |
| In Postgres | no built-in TDE → disk encryption + TLS | `pgcrypto` |

## Recovery and backup

| Technique | Idea |
|---|---|
| **Log-based (WAL)** | write the log before the data; **undo** uncommitted (atomicity), **redo** committed (durability) |
| Immediate vs deferred update | immediate = undo + redo; deferred = redo only |
| **Checkpoint** | flush log + dirty pages, mark the log; recovery starts from the last checkpoint |
| **Shadow paging** | no log; commit = switch page-table pointer; no undo, no redo; causes fragmentation |
| **Backup** | full; differential = since last full; log = since last log backup (point-in-time) |

Restore order: **last full → latest differential → every log backup after it, in order** (last one `WITH RECOVERY`).

```bash
pg_dump -Fc -d db -f db.dump          # one database, custom archive
pg_dumpall -f all.sql                 # all databases + roles
pg_restore -l db.dump                 # list contents
pg_restore -C -d postgres db.dump     # recreate and restore
psql -d db -f db.sql                  # restore a plain SQL dump
```

## Traps to remember

- **Escaping quotes is not enough** — numeric inputs need no quotes. Use prepared statements.
- **Stored procedures are safe only** if they do not concatenate SQL inside; never name a parameter like a column.
- **Passwords are hashed, not encrypted**; never hard-code an encryption key in SQL.
- **`{student_id, course_id} → course_id` is trivial**, not semi non-trivial — the whole right side is on the left.
- **Normalize first**, denormalize only where measured reads need it.
- **ORM N+1 problem:** a loop touching a lazy relation fires one query per row; use a join fetch.
- **ODBC** adds a translation layer (slower on big data) and needs drivers and DSNs on every client.
- **Always test your restores**, not just the backups.

### One line to remember
Design with ER diagrams, FDs and normal forms; protect data with parameterized queries, least privilege, encryption, logs and tested backups; and connect apps through ORM/ODM layers or standard APIs like ODBC/JDBC.

## Practice questions
1. Given R(A, B, C, D, E) and F = { A → B, B → C, C → D }, use Armstrong's axioms to prove A → D and AE → BD. Is AE a candidate key?

<details><summary>Answer</summary>

```
A → D:   1. A → B (given)   2. B → C (given)   3. A → C (transitivity)
         4. C → D (given)   5. A → D (transitivity 3,4)
AE → BD: 6. A → BD          (union of A → B and A → D)
         7. AE → BDE        (augmentation of 6 with E)
         8. AE → BD         (decomposition of 7)
```
Closure: {A,E}⁺ = {A,E} → +B → +C → +D = {A,B,C,D,E} = all attributes. A⁺ = {A,B,C,D} (no E) and E⁺ = {E}, so no smaller set works: **AE is a candidate key**.
</details>

2. Classify each FD on STUDENT(roll_no, name, dept, building) where roll_no is the key and dept → building: (a) {roll_no, name} → name, (b) {roll_no, name} → {name, dept}, (c) roll_no → building, (d) roll_no → name.

<details><summary>Answer</summary>

(a) **Trivial** – name is on the left. (b) **Semi non-trivial** – name repeats, dept is new. (c) **Transitive** (roll_no → dept → building), also non-trivial. (d) **Non-trivial** (completely non-trivial; and full, because the determinant is a single attribute).
</details>

3. A login page builds `"... WHERE email = '" + email + "'"`. Explain why `' OR '1'='1` works, which SQLi type it is, and list three fixes.

<details><summary>Answer</summary>

The quote in the input ends the string literal early, so `OR '1'='1'` becomes part of the SQL; the condition is always true, so rows come back without a valid email. Because the result is shown directly it is an **in-band** attack (if the app showed nothing but behaved differently it would be **blind boolean-based**). Fixes: (1) **parameterized query / prepared statement** (`WHERE email = $1`), (2) **least-privilege** DB account, (3) **allow-list validation** of the email format and **generic error messages** (no raw DB errors). An ORM with bound parameters also helps.
</details>

4. Backups: full on Sunday 23:00, differentials every night at 23:00, log backups every hour. The disk fails Wednesday 10:20. Which backups do you restore, in what order? What is the Postgres way to do a logical backup and restore of one database?

<details><summary>Answer</summary>

Restore the **Sunday full** (`WITH NORECOVERY`), then **only the latest differential** (Tuesday 23:00, `NORECOVERY`), then **every log backup after Tuesday 23:00** in order (Wed 00:00 … 10:00), the last one `WITH RECOVERY` (plus a tail-log backup if the log disk survived). Postgres logical: `pg_dump -Fc -d db -f db.dump` to back up, then `pg_restore -C -d postgres db.dump` (or `createdb new && pg_restore -d new db.dump`); plain dumps are restored with `psql -f`.
</details>

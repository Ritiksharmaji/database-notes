# Interview Questions
> Part of **PostgreSQL Exercises, Interview Questions and Cheat Sheet** (GeeksforGeeks PostgreSQL tutorial, section 15). Notes are in my own words.

Short answers – say them in your own words in the interview.

## MVCC
**1. What is MVCC in PostgreSQL?**
Multi-Version Concurrency Control. An `UPDATE` does not overwrite a row; it writes a **new version** and marks the old one as expired. Each transaction sees the versions that were committed when its **snapshot** was taken. Result: **readers never block writers and writers never block readers**.

**2. What are `xmin` and `xmax`?**
Hidden system columns on every row version. `xmin` = id of the transaction that **created** the version; `xmax` = id of the transaction that **deleted/updated** it (0 if still live). Visibility checks compare them with your snapshot. You can see them: `SELECT xmin, xmax, * FROM t;`.

**3. What is a dead tuple, and why does it matter?**
An old row version that no running transaction can see any more. It still takes space in the table and indexes (**bloat**) until `VACUUM` removes it. Many updates/deletes + slow vacuum = big, slow tables.

**4. What is transaction ID wraparound?**
Transaction ids are 32-bit, so after about 2 billion transactions they wrap around and old rows could look like they're "in the future". Vacuum **freezes** old rows (marks them visible to everyone) to prevent this. If freezing falls too far behind, Postgres refuses new writes to protect the data. Watch `age(datfrozenxid)` in `pg_database`.

## VACUUM and autovacuum
**5. What does VACUUM do?**
Marks space of dead tuples as **reusable**, updates the **visibility map** (helps index-only scans), and **freezes** old rows. It does not usually give space back to the OS and does not block normal reads/writes.

**6. VACUUM vs VACUUM FULL?**
`VACUUM` – online, reuses space inside the file. `VACUUM FULL` – rewrites the whole table into a new compact file and returns space to the OS, but takes an **ACCESS EXCLUSIVE lock** (no reads or writes) for the whole time. Tools like `pg_repack` do it online.

**7. What is autovacuum and when does it run on a table?**
A background launcher with workers that run `VACUUM` and `ANALYZE` automatically. A table is vacuumed when dead tuples > `autovacuum_vacuum_threshold` (50) + `autovacuum_vacuum_scale_factor` (0.2) × rows. For big tables, lower the scale factor per table: `ALTER TABLE t SET (autovacuum_vacuum_scale_factor = 0.02);`.

**8. What does ANALYZE do?**
Samples the table and stores **statistics** (`pg_statistic`, readable via `pg_stats`): null fraction, distinct values, most common values, histograms. The planner uses them to estimate row counts. Bad stats → bad plans.

## WAL
**9. What is the WAL?**
Write-Ahead Log. Every change is first written to the WAL (in `pg_wal/`) and flushed to disk at `COMMIT`; the data files are updated later. After a crash, Postgres **replays** the WAL from the last checkpoint. It gives **durability** and is also the base of replication and point-in-time recovery.

**10. What is a checkpoint?**
A point where all dirty pages in shared buffers are written to the data files, so WAL before that point is no longer needed for crash recovery. Controlled by `checkpoint_timeout` and `max_wal_size`. Too frequent → lots of I/O; too rare → long recovery.

**11. What does `synchronous_commit = off` do?**
`COMMIT` returns before the WAL is flushed. Much faster for many small transactions; a crash may lose the last fraction of a second of commits, but the database **stays consistent** (no corruption). Can be set per transaction.

## Isolation levels
**12. Which isolation levels does PostgreSQL support, and what's the default?**
Read Committed (**default**), Repeatable Read, Serializable. Read Uncommitted is accepted but behaves as Read Committed – Postgres never shows dirty reads.

**13. Read Committed vs Repeatable Read?**
Read Committed takes a **new snapshot for every statement**, so two identical `SELECT`s in one transaction may differ. Repeatable Read takes **one snapshot for the whole transaction**. In Postgres Repeatable Read also prevents phantoms.

**14. What does Serializable add?**
It uses **SSI** (Serializable Snapshot Isolation): it watches read/write dependencies and aborts one transaction if the result could not happen in some serial order (e.g. write skew). The app must **retry** on SQLSTATE `40001`.

**15. What is a lost update and how do you prevent it?**
Two transactions read the same value, both compute, the second write overwrites the first. Fix: do it in one statement (`SET qty = qty - 1`), lock the row with `SELECT ... FOR UPDATE`, use Repeatable Read/Serializable (and retry), or optimistic locking with a version column.

## Index types
**16. Which index types does Postgres have?**
- **B-tree** (default): `=`, `<`, `>`, `BETWEEN`, `ORDER BY`, `LIKE 'abc%'` (with C collation or `text_pattern_ops`)
- **Hash**: only `=`
- **GIN**: "contains" searches – `jsonb`, arrays, full-text `tsvector`, `pg_trgm`
- **GiST**: geometric/range/nearest-neighbour, PostGIS, exclusion constraints
- **SP-GiST**: space-partitioned data (quad-trees, IP ranges)
- **BRIN**: tiny "block range" summary index for huge, naturally ordered tables (time-series)

**17. What is a partial index and an expression index?**
Partial: has a `WHERE` – only indexes some rows (`WHERE status = 'open'`). Expression: indexes a computed value (`lower(email)`); the query must use the **same expression**, and the function must be IMMUTABLE.

**18. What is a covering index / index-only scan?**
`CREATE INDEX ... (a) INCLUDE (b)` stores extra columns in the index leaves. If a query needs only indexed columns and the visibility map says the pages are all-visible, Postgres answers **from the index alone** (Index Only Scan) without touching the table.

**19. Why create indexes with CONCURRENTLY?**
`CREATE INDEX` blocks writes to the table until it finishes. `CREATE INDEX CONCURRENTLY` lets writes continue (takes longer, can't run in a transaction block, may leave an `INVALID` index if it fails – drop and retry).

## EXPLAIN ANALYZE
**20. EXPLAIN vs EXPLAIN ANALYZE?**
`EXPLAIN` shows the **planned** tree with **estimated** costs and rows. `EXPLAIN ANALYZE` **really runs** the query and adds **actual** time, rows and loops. Careful: it really executes `INSERT/UPDATE/DELETE` – wrap in `BEGIN; ... ROLLBACK;`.

**21. What do you look for in a plan?**
1. Big gap between **estimated rows** and **actual rows** → stale stats or correlated columns (`ANALYZE`, extended statistics).
2. **Seq Scan** on a large table with a selective filter → missing index.
3. **Nested Loop** with many loops over a big inner side.
4. Sort or hash **spilling to disk** ("external merge", "Batches: 4") → raise `work_mem`.
5. With `BUFFERS`: many `read` pages = I/O-bound.

**22. Name the scan and join types.**
Scans: Seq Scan, Index Scan, Index Only Scan, Bitmap Index Scan + Bitmap Heap Scan. Joins: Nested Loop (small/indexed inner side), Hash Join (big unsorted equality joins), Merge Join (both inputs sorted).

## Roles and security
**23. User vs role?**
In Postgres they are the same object. A **role** with `LOGIN` is what other systems call a user (`CREATE USER` = `CREATE ROLE ... LOGIN`). Roles can be members of other roles (groups) and inherit their privileges.

**24. How do you give read-only access to a schema, including future tables?**
`GRANT USAGE ON SCHEMA app TO reader; GRANT SELECT ON ALL TABLES IN SCHEMA app TO reader; ALTER DEFAULT PRIVILEGES IN SCHEMA app GRANT SELECT ON TABLES TO reader;` – or since PG 14 just grant the built-in role `pg_read_all_data`.

**25. What are pg_hba.conf and Row-Level Security?**
`pg_hba.conf` decides **who may connect** from where and with what auth method (`scram-sha-256`, `peer`, `cert`...). **RLS** (`ALTER TABLE ... ENABLE ROW LEVEL SECURITY` + `CREATE POLICY`) decides **which rows** a role can see or change – e.g. each tenant only sees its own rows.

## Extensions
**26. What is an extension? Name useful ones.**
A packaged add-on (types, functions, operators, indexes) installed with `CREATE EXTENSION name;`. Useful: `pg_stat_statements` (query stats), `pg_trgm` (fuzzy/LIKE search), `postgis` (geo), `pgcrypto` (hashing/encryption), `uuid-ossp`, `hstore`, `citext` (case-insensitive text), `pgvector` (vector similarity), `postgres_fdw` (query other servers).

**27. How do you find slow queries?**
Enable `pg_stat_statements` (add it to `shared_preload_libraries`, restart, `CREATE EXTENSION`), then sort `pg_stat_statements` by `total_exec_time` or `mean_exec_time`. Also `log_min_duration_statement` and `auto_explain` for the plans.

## Replication and HA
**28. Streaming vs logical replication?**
**Streaming (physical)**: the standby replays the primary's WAL byte by byte – a full copy of the **whole cluster**, read-only, same major version. **Logical**: publishes row changes of **chosen tables** (`CREATE PUBLICATION` / `CREATE SUBSCRIPTION`); the subscriber is writable and can be another major version – used for upgrades and partial copies.

**29. Synchronous vs asynchronous replication?**
Async (default): the primary commits without waiting – a failover may lose the latest commits. Sync (`synchronous_standby_names`): commit waits until a standby confirms – no data loss, but higher commit latency and writes stall if the standby is down.

**30. What is a replication slot?**
A server object that remembers how far a replica/subscriber has consumed WAL, so the primary **keeps** the WAL it still needs. Danger: an abandoned slot keeps WAL forever and can fill the disk – monitor `pg_replication_slots`.

## Partitioning
**31. What is declarative partitioning and which types exist?**
One logical table split into child tables by a key: `PARTITION BY RANGE` (dates), `LIST` (region codes), `HASH` (spread evenly). Queries see one table; the planner skips irrelevant partitions (**partition pruning**).

**32. Why partition?**
Very large tables: faster queries that hit one partition, cheap removal of old data (`DROP`/`DETACH PARTITION` instead of a huge `DELETE`), smaller indexes and vacuum per partition. Not a fix for small tables – it adds planning overhead.

**33. Limits to remember?**
Primary keys / unique constraints must **include the partition key**. Rows with no matching partition fail unless a `DEFAULT` partition exists. Too many partitions slow down planning.

## Connection pooling
**34. Why is a pooler needed with Postgres?**
Each connection is a separate **OS process** with its own memory; thousands of connections waste RAM and CPU on context switches. A pooler like **PgBouncer** keeps a few real server connections and shares them among many clients.

**35. Session vs transaction pooling?**
Session mode: a client keeps one server connection until it disconnects (safe, little gain). Transaction mode: the server connection is returned after each transaction (big gain), but session state does not survive – `SET`, advisory locks, `LISTEN`, temp tables and (older PgBouncer) prepared statements can break.

## JSON vs JSONB
**36. json vs jsonb?**
`json` stores the **exact text** (keeps spaces, key order, duplicate keys) and re-parses on every use. `jsonb` stores a **parsed binary** form: removes duplicates (last key wins), doesn't keep key order, is slightly slower to insert but much faster to query, and supports **GIN indexes** and operators like `@>`, `?`, `?|`. Use `jsonb` unless you must keep the original text.

**37. How do you index jsonb?**
`CREATE INDEX ON t USING gin (doc);` (supports `@>`, `?`, `?|`, `?&`) or `gin (doc jsonb_path_ops)` (smaller/faster, only `@>`). For one hot key, a B-tree **expression index**: `CREATE INDEX ON t ((doc ->> 'email'));`.

## Sequences vs identity
**38. SERIAL vs IDENTITY?**
`serial` is shorthand that creates a sequence + `DEFAULT nextval(...)` – old, not SQL-standard, and permissions/ownership of the sequence must be handled separately. `GENERATED { ALWAYS | BY DEFAULT } AS IDENTITY` is SQL-standard, tied to the column, and `ALWAYS` blocks accidental manual values (unless `OVERRIDING SYSTEM VALUE`). Prefer identity.

**39. Why do sequence values have gaps?**
`nextval()` is **never rolled back** (so concurrent transactions don't wait for each other). A rolled-back insert, a failed insert, or cached values lost at crash leave gaps. Never rely on ids being gap-free; use a separate counter table if you truly need that.

**40. How do you fix a sequence after loading data with explicit ids?**
`SELECT setval(pg_get_serial_sequence('t', 'id'), (SELECT max(id) FROM t));` – otherwise the next insert collides with existing ids. For identity you can also use `ALTER TABLE t ALTER COLUMN id RESTART WITH n;`.

---
← [Exercises](01-exercises.md) | [Section overview](README.md) · [Quick view](notes.md) | [Cheat Sheet](03-cheat-sheet.md) →

# Projects to Build
> Part of **PostgreSQL Exercises, Interview Questions and Cheat Sheet** (GeeksforGeeks PostgreSQL tutorial, section 15). Notes are in my own words.

1. **Library system with PL/pgSQL rules** – borrow/return procedures, a trigger that blocks a 4th active loan, and an overdue-fine function using `generate_series` for the calendar.
2. **Multi-tenant SaaS notes app** – every table has `tenant_id`, Row-Level Security policies per tenant, and a roles setup tested with `SET ROLE`.
3. **Event analytics on jsonb** – store raw click events in a monthly-partitioned `jsonb` table with a GIN index, then build daily funnels and retention with window functions.
4. **Audit-everything module** – one generic trigger that logs `INSERT/UPDATE/DELETE` diffs to an `audit` schema, with an "undo" function that rebuilds old rows.
5. **Job queue in Postgres** – a `jobs` table consumed by many workers with `SELECT ... FOR UPDATE SKIP LOCKED`, retries with back-off, and `LISTEN/NOTIFY` to wake workers.
6. **Query-performance lab** – load 1M rows with `generate_series`, record `EXPLAIN (ANALYZE, BUFFERS)` before and after B-tree, partial, BRIN and covering indexes, and watch `pg_stat_statements`.

---
← [Cheat Sheet](03-cheat-sheet.md) | [Section overview](README.md) · [Quick view](notes.md)

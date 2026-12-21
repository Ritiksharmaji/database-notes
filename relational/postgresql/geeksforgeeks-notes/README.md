# GeeksforGeeks PostgreSQL tutorial: my notes

One `notes.md` per section of the tutorial, in my own words with my own examples. Every section is full standalone notes (even where the topic also appears in my [SQL notes](../../sql/geeksforgeeks-notes/)). Every runnable ```sql block is tested on PostgreSQL 17 in a fresh database; blocks that can't run alone (syntax templates, deliberate errors, commands needing a second session) start with `-- no-run`, and their quoted output comes from real runs.

- [x] 01 Basics (first query, introduction, WAL/MVCC, installing on Windows/Mac/Linux, loading a database, data types, MySQL vs PostgreSQL) + mini project: library → [`01-basics/notes.md`](01-basics/notes.md)
- [x] 02 Database management (create, show, alter, rename, drop) + mini project: database lifecycle → [`02-database-management/notes.md`](02-database-management/notes.md)
- [x] 03 Table management (create, alter, drop, truncate) + mini project: course registration → [`03-table-management/notes.md`](03-table-management/notes.md)
- [x] 04 Querying and filtering (SELECT, WHERE, ORDER BY, GROUP BY, HAVING, LIMIT, IN, IS NULL, LIKE/ILIKE, NOT LIKE, BETWEEN, DISTINCT ON, WITH TIES) + mini project: cafe orders → [`04-querying-filtering/notes.md`](04-querying-filtering/notes.md)
- [x] 05 Set operators (UNION, INTERSECT, EXCEPT and their ALL forms) + mini project: gym branches → [`05-set-operators/notes.md`](05-set-operators/notes.md)
- [x] 06 Subqueries (types, EXISTS, ANY, ALL, arrays, LATERAL) + mini project: online courses → [`06-subqueries/notes.md`](06-subqueries/notes.md)
- [x] 07 Modifying data (INSERT, UPDATE, DELETE, RETURNING, UPSERT with ON CONFLICT, MERGE) + mini project: inventory sync → [`07-modifying-data/notes.md`](07-modifying-data/notes.md)
- [x] 08 Conditionals and control flow (CASE, COALESCE, NULLIF, CAST, PL/pgSQL IF, LOOP, WHILE, FOR, EXIT, CONTINUE) + mini project: exam results → [`08-conditionals-control-flow/notes.md`](08-conditionals-control-flow/notes.md)
- [x] 09 Constraints (primary/foreign key, CHECK, UNIQUE, NOT NULL, EXCLUDE, deferrable, NOT VALID) + mini project: hostel mess booking → [`09-constraints/notes.md`](09-constraints/notes.md)
- [x] 10 Joins and schemas (all joins, schemas, search_path, create/alter/drop schema) + mini project: multi-schema college → [`10-joins-schemas/notes.md`](10-joins-schemas/notes.md)
- [x] 11 Roles and permissions (create/alter/drop role, GRANT, REVOKE, membership, default privileges, row-level security) + mini project: exam portal access → [`11-roles-permissions/notes.md`](11-roles-permissions/notes.md)
- [x] 12 Built-in functions (aggregates, ROW_NUMBER, dates, EXTRACT, CONCAT, FORMAT, UPPER/LOWER, REPLACE, FILTER, string_agg) + mini project: coaching fees → [`12-built-in-functions/notes.md`](12-built-in-functions/notes.md)
- [x] 13 Indexes (create, drop, unique, multicolumn, B-tree/Hash/GIN/GiST/BRIN, partial, expression, covering, CONCURRENTLY, unused indexes) + mini project: food-delivery tuning → [`13-indexes/notes.md`](13-indexes/notes.md)
- [x] 14 Advanced (PL/pgSQL blocks, variables, constants, procedures vs functions, CTEs, transactions, triggers, errors and messages) + mini project: audit-log triggers → [`14-advanced/notes.md`](14-advanced/notes.md)
- [x] 15 Exercises, interview questions and cheat sheet (30 exercises, 40 interview Q&As, own cheat sheet with admin queries; all original) → [`15-exercises-interview/notes.md`](15-exercises-interview/notes.md)

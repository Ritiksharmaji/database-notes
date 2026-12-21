# Advanced PostgreSQL

GeeksforGeeks PostgreSQL tutorial — section 14. Notes are in my own words.

Topics in this file:
1. PL/pgSQL and the `DO` block (my addition, needed for everything below)
2. Block structure
3. Variables
4. Constants
5. Stored procedures
6. Functions vs procedures, `RETURNS TABLE`, volatility (my addition)
7. Common Table Expressions (CTE)
8. Transactions
9. Triggers: creating them (my addition) and `DROP TRIGGER`
10. Errors and messages: `RAISE`, `EXCEPTION WHEN`, SQLSTATE, `GET STACKED DIAGNOSTICS`, `ASSERT`
11. Mini project: audit-log trigger system

How to read the outputs: when a block uses `RAISE NOTICE`, psql prints a line like `psql:file.sql:7: NOTICE:  hello`. In these notes I write only the part after the file name, as a comment: `-- NOTICE:  hello`. Every output was checked against a real run on PostgreSQL 17.

## Topics

- [x] PL/pgSQL and the DO Block (my addition) → [`01-pl-pgsql-and-the-do-block.md`](01-pl-pgsql-and-the-do-block.md)
- [x] Block Structure → [`02-block-structure.md`](02-block-structure.md)
- [x] Variables → [`03-variables.md`](03-variables.md)
- [x] Constants → [`04-constants.md`](04-constants.md)
- [x] Stored Procedures → [`05-stored-procedures.md`](05-stored-procedures.md)
- [x] Functions vs Procedures, RETURNS TABLE and Volatility (my addition) → [`06-functions-vs-procedures-returns-table-and.md`](06-functions-vs-procedures-returns-table-and.md)
- [x] Common Table Expressions (CTE) → [`07-common-table-expressions.md`](07-common-table-expressions.md)
- [x] Transactions → [`08-transactions.md`](08-transactions.md)
- [x] Triggers: Creating Them (my addition) → [`09-triggers-creating-them.md`](09-triggers-creating-them.md)
- [x] DROP TRIGGER → [`10-drop-trigger.md`](10-drop-trigger.md)
- [x] Errors and Messages → [`11-errors-and-messages.md`](11-errors-and-messages.md)
- [x] Mini project: Audit-log trigger system → [`12-mini-project-audit-log-trigger-system.md`](12-mini-project-audit-log-trigger-system.md)

**Quick view / revision:** [`notes.md`](notes.md) — the whole section on one page, with practice questions.

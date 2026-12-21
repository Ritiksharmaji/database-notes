# Querying and Filtering Data

GeeksforGeeks PostgreSQL tutorial — section 04. Notes are in my own words.

This section is about **reading data**: `SELECT` and the clauses that shape its result (`WHERE`, `ORDER BY`, `GROUP BY`, `HAVING`, `LIMIT`) and the filter operators (`IN`, `IS NULL`, `LIKE`, `NOT LIKE`, `BETWEEN`).

All runnable examples are for **PostgreSQL 17**. Every ```sql block drops and creates its own tables, so you can paste any block alone into `psql`. Output is shown in comments under each query.

## Topics

- [x] How Postgres runs a SELECT (my addition) → [`01-how-postgres-runs-a-select.md`](01-how-postgres-runs-a-select.md)
- [x] SELECT → [`02-select.md`](02-select.md)
- [x] WHERE Clause → [`03-where-clause.md`](03-where-clause.md)
- [x] ORDER BY Clause → [`04-order-by-clause.md`](04-order-by-clause.md)
- [x] GROUP BY Clause → [`05-group-by-clause.md`](05-group-by-clause.md)
- [x] HAVING Clause → [`06-having-clause.md`](06-having-clause.md)
- [x] LIMIT Clause → [`07-limit-clause.md`](07-limit-clause.md)
- [x] IN Operator → [`08-in-operator.md`](08-in-operator.md)
- [x] IS NULL Operator → [`09-is-null-operator.md`](09-is-null-operator.md)
- [x] LIKE Operator → [`10-like-operator.md`](10-like-operator.md)
- [x] NOT LIKE Operator → [`11-not-like-operator.md`](11-not-like-operator.md)
- [x] BETWEEN Operator → [`12-between-operator.md`](12-between-operator.md)
- [x] Mini project: Cafe orders analysis → [`13-mini-project-cafe-orders-analysis.md`](13-mini-project-cafe-orders-analysis.md)

**Quick view / revision:** [`notes.md`](notes.md) — the whole section on one page, with practice questions.

# Subquery or JOIN? (my addition)
> Part of **SQL Subqueries** (GeeksforGeeks SQL tutorial, section 12). Notes are in my own words.

Many subqueries can be rewritten as joins, and the result is the same.

| Use a subquery when | Use a JOIN when |
|---|---|
| you only **filter** by another table (`IN`, `EXISTS`) | you need **columns from both** tables in the output |
| you compare with an **aggregate** (avg, max) | the relationship is a simple key match |
| "does **not** exist" questions (`NOT EXISTS`) | you want to avoid repeated work on big tables |

Watch out: a `JOIN` to a "many" side can **duplicate** rows; `IN` / `EXISTS` never duplicates the outer row.

---
← [Nested Queries and Their Operators](06-nested-queries-and-their-operators.md) | [Section overview](README.md) · [Quick view](notes.md) | [Mini project: Employee Performance Analysis](08-mini-project-employee-performance-analysis.md) →

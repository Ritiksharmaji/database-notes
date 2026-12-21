# Rules shared by all set operators
> Part of **Set Operators** (GeeksforGeeks PostgreSQL tutorial, section 5). Notes are in my own words.

1. Every SELECT must return the **same number of columns**.
2. Columns in the same **position** must have **compatible data types** (`int` with `bigint` or `numeric` is fine; `int` with `text` is not).
3. Columns are matched **by position, not by name**. The **output column names come from the first SELECT**.
4. `ORDER BY` (and `LIMIT`) go **once, at the very end**, and sort the **combined** result.
5. Without `ALL`, duplicates are removed (the result is a true "set"). With `ALL`, duplicates are kept.
6. For duplicate checking, two NULLs count as **equal** (unlike `=` in WHERE) (my addition).

## Syntax template
```sql
-- no-run
SELECT column_1, column_2, ... FROM table_1 [WHERE ...]
{ UNION | UNION ALL | INTERSECT | INTERSECT ALL | EXCEPT | EXCEPT ALL }
SELECT column_1, column_2, ... FROM table_2 [WHERE ...]
[ORDER BY ...]
[LIMIT ...];
```

---
[Section overview](README.md) · [Quick view](notes.md) | [UNION Operator](02-union-operator.md) →

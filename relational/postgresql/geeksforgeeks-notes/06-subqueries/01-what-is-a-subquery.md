# What is a Subquery
> Part of **Subqueries** (GeeksforGeeks PostgreSQL tutorial, section 6). Notes are in my own words.

```
SELECT employee_name                          <- outer query
FROM   employees
WHERE  salary > ( SELECT AVG(salary)          <- inner query (subquery)
                  FROM   employees );
                  \___________________/
                   runs first, gives one number,
                   the outer query compares each row with it
```

With subqueries you can:
- Use **aggregate** results (`SUM()`, `COUNT()`, `AVG()`, `MIN()`, `MAX()`) inside a row-level condition, e.g. "salary above the average".
- **Update** or **delete** rows based on data in **another table**.
- Break a hard question into smaller steps.

Rules (my addition):
1. A subquery is always inside **parentheses**.
2. A subquery in `FROM` **must have an alias** in most databases (Postgres 16+ allows leaving it out, but an alias is still good style).
3. A subquery used with `=`, `<`, `>` must return **at most one row and one column**.
4. A subquery used with `IN`, `ANY`, `ALL` must return **one column** (any number of rows).

---
[Section overview](README.md) · [Quick view](notes.md) | [Where a Subquery Can Go](02-where-a-subquery-can-go.md) →

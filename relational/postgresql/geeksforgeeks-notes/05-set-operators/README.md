# Set Operators

GeeksforGeeks PostgreSQL tutorial — section 05. Notes are in my own words.

**Set operators** join the **results of two (or more) SELECT queries** into one result, **row by row**. They do not join tables side by side like `JOIN` does; they stack or compare whole rows.

| Operator | Returns | Picture (A = first query, B = second) |
|---|---|---|
| `UNION` | rows in A **or** B (duplicates removed) | everything in both circles |
| `UNION ALL` | rows in A **plus** rows in B (duplicates kept) | everything, counted twice if in both |
| `INTERSECT` | rows in A **and** B | only the overlap |
| `EXCEPT` | rows in A but **not** in B | left circle minus the overlap |

```
      A           B              UNION       = [###(###)###]
   +-----+     +-----+           INTERSECT   =     (###)
   |  ###|#####|###  |           A EXCEPT B  = [###]
   |  ###|#####|###  |           B EXCEPT A  =           [###]
   +-----+     +-----+
       only A | both | only B
```

All runnable examples are for **PostgreSQL 17**. Every ```sql block drops and creates its own tables.

## Topics

- [x] Rules shared by all set operators → [`01-rules-shared-by-all-set-operators.md`](01-rules-shared-by-all-set-operators.md)
- [x] UNION Operator → [`02-union-operator.md`](02-union-operator.md)
- [x] UNION ALL → [`03-union-all.md`](03-union-all.md)
- [x] INTERSECT Operator → [`04-intersect-operator.md`](04-intersect-operator.md)
- [x] EXCEPT Operator → [`05-except-operator.md`](05-except-operator.md)
- [x] Combining several set operators (my addition) → [`06-combining-several-set-operators.md`](06-combining-several-set-operators.md)
- [x] Mini project: Gym branch membership → [`07-mini-project-gym-branch-membership.md`](07-mini-project-gym-branch-membership.md)

**Quick view / revision:** [`notes.md`](notes.md) — the whole section on one page, with practice questions.

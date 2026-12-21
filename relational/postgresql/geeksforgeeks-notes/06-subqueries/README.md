# Subqueries

GeeksforGeeks PostgreSQL tutorial — section 06. Notes are in my own words.

A **subquery** (also called an **inner query** or **nested query**) is a `SELECT` written **inside another SQL statement**, inside parentheses. The outer statement uses the subquery's result to **filter**, **compare** or **calculate**.

This section covers subqueries in general, then the four operators that are made for them: **EXISTS**, **ANY**, **ALL** (and **IN**, from section 4). It ends with two Postgres extras: **ANY/ALL with arrays** and **LATERAL** subqueries.

All runnable examples are for **PostgreSQL 17**. Every ```sql block drops and creates its own tables. NULLs are shown as `(null)`.

## Topics

- [x] What is a Subquery → [`01-what-is-a-subquery.md`](01-what-is-a-subquery.md)
- [x] Where a Subquery Can Go → [`02-where-a-subquery-can-go.md`](02-where-a-subquery-can-go.md)
- [x] Types of Subqueries → [`03-types-of-subqueries.md`](03-types-of-subqueries.md)
- [x] Subquery Examples: WHERE, UPDATE, DELETE, FROM → [`04-subquery-examples-where-update-delete-from.md`](04-subquery-examples-where-update-delete-from.md)
- [x] EXISTS Operator → [`05-exists-operator.md`](05-exists-operator.md)
- [x] ANY Operator → [`06-any-operator.md`](06-any-operator.md)
- [x] ALL Operator → [`07-all-operator.md`](07-all-operator.md)
- [x] ANY and ALL with arrays (my addition) → [`08-any-and-all-with-arrays.md`](08-any-and-all-with-arrays.md)
- [x] LATERAL subqueries (my addition) → [`09-lateral-subqueries.md`](09-lateral-subqueries.md)
- [x] Mini project: Online course platform → [`10-mini-project-online-course-platform.md`](10-mini-project-online-course-platform.md)
- [x] Practice questions → [`11-practice-questions.md`](11-practice-questions.md)

**Quick view / revision:** [`notes.md`](notes.md) — the whole section on one page, with practice questions.

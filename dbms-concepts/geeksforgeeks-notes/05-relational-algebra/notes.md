# Relational Algebra and Calculus — quick view
> Source topics: GeeksforGeeks DBMS tutorial, section 5. Notes are in my own words.

A one-page summary of this section for revision. The full notes, with worked tables and runnable PostgreSQL versions of every operator, are in the topic files listed in [README.md](README.md).

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [Introduction to Relational Algebra](01-introduction-to-relational-algebra.md) | A procedural, table-in table-out query language; the theory under SQL. |
| 02 | [Basic Operators](02-basic-operators-in-relational-algebra.md) | σ filters rows, π keeps columns, ∪ / − need union compatibility, × pairs everything, ρ renames. |
| 03 | [Extended (Derived) Operators](03-extended-operators.md) | Joins (theta, equi, natural, outer), ∩ and ÷, all buildable from the basic six. |
| 04 | [Inner Join vs Outer Join](04-inner-join-vs-outer-join.md) | Inner keeps only matches; outer also keeps leftovers padded with NULL. |
| 05 | [Join vs Nested Query](05-join-operation-vs-nested-query.md) | Joins for many tables and big data; subqueries for computed filters and readability. |
| 06 | [Relational Calculus and TRC](06-relational-calculus-and-tuple-relational-calculus.md) | Declarative `{ t \| P(t) }` with ∃ and ∀; says what, not how. |
| 07 | [Row vs Column Stores](07-row-oriented-vs-column-oriented-data-stores.md) | Row store for OLTP whole-row work; column store for OLAP scans over few columns. |

## Operator cheat sheet

| Op | Name | Kind | Meaning | SQL idea |
|---|---|---|---|---|
| **σ** | Selection | basic, unary | keep rows matching a condition | `WHERE` |
| **π** | Projection | basic, unary | keep listed columns, **remove duplicates** | `SELECT DISTINCT cols` |
| **∪** | Union | basic, binary | rows in R or S | `UNION` |
| **−** | Set difference | basic, binary | rows in R, not in S | `EXCEPT` |
| **×** | Cartesian product | basic, binary | every pair: n × m rows | `CROSS JOIN` |
| **ρ** | Rename | basic, unary | new name for relation / attributes | `AS` alias |
| **⋈θ** | Theta join | derived | `σθ (R × S)` | `JOIN ... ON <cond>` |
| **⋈** | Natural join | derived | join on all same-named columns, shown once | `NATURAL JOIN` / `USING` |
| **⟕ ⟖ ⟗** | Left / right / full outer | derived | keep unmatched rows with NULL | `LEFT / RIGHT / FULL JOIN` |
| **∩** | Intersection | derived | rows in both; `R − (R − S)` | `INTERSECT` |
| **÷** | Division | derived | "related to **all**" | double `NOT EXISTS` |

**Union compatibility** (for ∪, −, ∩): same number of attributes, matching domains.

## Key formulas

```
R ⋈θ S   = σθ (R × S)
R ⋈ S    = π distinct cols (σ R.x = S.x (R × S))
R ∩ S    = R − (R − S)
R ÷ S    = π X (R) − π X ((π X (R) × S) − R)          X = attributes of R not in S
∀ x (P)  = ¬ ∃ x (¬ P)                                 → NOT EXISTS (... NOT ...)
```

Division in four steps: all pairs → pairs that are missing → who misses something → everyone minus them.

## Algebra vs calculus

| Point | Relational algebra | Relational calculus (TRC / DRC) |
|---|---|---|
| Style | Procedural: **how** | Declarative: **what** |
| Written as | Sequence of operators | Logic formula `{ t \| P(t) }` |
| Variables | — | TRC: whole rows; DRC: single column values |
| Role | Basis of execution plans / optimizer | Theory basis of query languages |

- **Codd's theorem** (my addition in the topic file): safe calculus and algebra have the **same power** = relationally complete.
- **Safe query:** always a finite answer. `{ t | ¬ (t ∈ loan) }` is unsafe.

## Which to use when

| Choice | Pick | When |
|---|---|---|
| Inner vs outer join | Inner | only related rows needed |
| | Outer | keep every row of one/both sides; find "rows with no partner" |
| Join vs subquery | Join | columns from many tables, large indexed data |
| | Subquery | filter on a computed value (above average), small remote subsets |
| Row vs column store | Row | OLTP: many small writes, whole rows |
| | Column | OLAP: big scans of few columns, heavy compression |

## Traps to remember

- **π removes duplicates**, but plain SQL `SELECT` works on bags; use `DISTINCT` for true projection.
- **− is not commutative:** `R − S ≠ S − R`.
- A theta join can never return more rows than `R × S`.
- **Natural join** silently changes if a new same-named column is added; prefer `ON` / `USING`.
- An **inner join drops** unmatched rows (a student with no course disappears).
- In Postgres, `IN (subquery)` is planned as a **semi-join**, usually as fast as a join.
- HBase and Cassandra are **wide-column** stores; pure analytic column stores are Redshift, ClickHouse, BigQuery and similar.

### One line to remember
Relational algebra says **how** (σ, π, ∪, −, ×, ρ, plus derived ⋈, ∩, ÷); relational calculus says **what** ({t | P(t)}, ∃, ∀); SQL borrows from both — and joins, subqueries and storage layout decide how fast it runs.

## Practice questions

**Q1.** Relations `R(A, B)` has 5 tuples and `S(C, D)` has 4 tuples. How many tuples are in `R × S`? What is the maximum number of tuples in `R ⋈ (R.B = S.C) S`?
<details><summary>Answer</summary>

`R × S` has 5 × 4 = **20** tuples. A theta/equi join is `σ (R × S)`, so it can never be larger than the product: maximum **20** (when every B value equals every C value, e.g. all B = all C = 7). Minimum is 0.
</details>

**Q2.** Write relational algebra for: "names of students enrolled in **every** course taught by Prof. Rao", given `enrolled(sid, cid)`, `course(cid, prof)`, `student(sid, name)`.
<details><summary>Answer</summary>

```
rao_courses = π cid (σ prof = 'Rao' (course))
rao_all     = enrolled ÷ rao_courses                 -- gives sid
answer      = π name (student ⋈ rao_all)
```
In SQL use `NOT EXISTS (rao course c WHERE NOT EXISTS (enrolled row for this student and c))`.
</details>

**Q3.** `R = {(1), (2), (3)}` and `S = {(2), (3), (4)}`, both on attribute A. Find `R ∪ S`, `R − S`, `S − R`, `R ∩ S`, and check that `R ∩ S = R − (R − S)`.
<details><summary>Answer</summary>

- `R ∪ S = {1, 2, 3, 4}`
- `R − S = {1}`, `S − R = {4}` (different, so − is not commutative)
- `R ∩ S = {2, 3}`
- `R − (R − S) = {1,2,3} − {1} = {2, 3}` ✔
</details>

**Q4.** Convert to SQL: `{ t | t ∈ customer ∧ ¬ ∃ d ∈ depositor ( d[cname] = t[cname] ) }`. What does it mean?
<details><summary>Answer</summary>

"Customers who have **no** account."
```
SELECT * FROM customer t
WHERE NOT EXISTS (SELECT 1 FROM depositor d WHERE d.cname = t.cname);
```
With the bank data above, the answer is **Ravi**. Same result: `customer LEFT JOIN depositor ... WHERE d.cname IS NULL`.
</details>

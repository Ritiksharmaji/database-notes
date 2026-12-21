# DBMS Practice Questions — quick view
> Source topics: GeeksforGeeks DBMS tutorial, section 11. Notes are in my own words.

A one-page guide to this practice section. The questions and full answers are in the topic files listed in [README.md](README.md).

## What this section contains

- **40 practice questions (Q1–Q40)**, all written in my own words, covering what exams and interviews usually test.
- Each question has a hidden answer: try it first, then open the answer.
- One **last-minute revision table** ([01](01-last-minute-revision.md)) that packs the whole DBMS course into one row per idea.

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [Last-minute revision](01-last-minute-revision.md) | One table of rules: ER → tables, keys, closure, normal forms, algebra, SQL order, ACID, schedules, B+ trees. |
| 02 | [ER model](02-er-model.md) | Minimum number of tables for M:N, 1:N and 1:1 relationships, weak entities, composite and multivalued attributes. |
| 03 | [Keys and functional dependencies](03-keys-and-functional-dependencies.md) | Candidate keys, closures, counting super keys, canonical cover, FD-set equivalence, Armstrong proofs. |
| 04 | [Normalization](04-normalization.md) | Highest normal form, 3NF vs BCNF, lossless join, dependency preservation, update anomalies. |
| 05 | [Relational algebra](05-relational-algebra.md) | Row and column counts for ×, joins and outer joins; division ("for all"); π removes duplicates. |
| 06 | [SQL](06-sql.md) | Second-highest salary, WHERE vs HAVING, NULLs in aggregates, anti-joins, correlated subqueries, duplicates. |
| 07 | [Transactions and concurrency](07-transactions-and-concurrency.md) | ACID mechanisms, conflict and view serializability, recoverability, timestamp ordering and Thomas write rule. |
| 08 | [Indexing and B+ trees](08-indexing-and-b-trees.md) | Node order from block size, block accesses with and without an index, B+ tree insertion and splits. |
| 09 | [Miscellaneous](09-miscellaneous.md) | DELETE vs TRUNCATE vs DROP, data independence levels, two-tier vs three-tier architecture. |

## Topic map (question → skill)

| Questions | Skill being tested |
|---|---|
| Q1–Q5 | Convert an ER diagram to the **minimum** number of tables |
| Q6–Q11 | **Closure**, candidate keys, super-key counting, minimal cover, Armstrong's axioms |
| Q12–Q17 | Find the **highest normal form**, decompose, check lossless and dependency-preserving |
| Q18–Q22 | Count tuples for **×, ⋈, ⟕, ⟗, π**; write **division** in algebra and SQL |
| Q23–Q29 | Write SQL and spot **NULL** and grouping traps |
| Q30–Q34 | **Serializability** tests, recoverability classes, timestamp protocols |
| Q35–Q37 | **B+ tree** sizing, index block accesses, insertion with splits |
| Q38–Q40 | DDL vs DML commands, three-schema architecture, client–server design |

## The 10 points to revise first

1. **ER → tables:** M:N gets its own table; 1:N puts the FK on the "N" side; 1:1 with total participation on both sides merges into one table; a multivalued attribute gets its own table.
2. **Weak entity key** = owner's primary key + its partial key (discriminator).
3. **Closure X+:** keep adding the RHS of every FD whose LHS is inside the set; if X+ = all attributes, X is a super key. Attributes never on any RHS must be in every candidate key.
4. **Normal forms:** 2NF = no partial dependency on a candidate key; 3NF = for every X → A, X is a super key **or** A is prime; BCNF = X is always a super key.
5. **Lossless join (two parts):** R1 ∩ R2 must be a key of R1 or R2. 3NF can always be lossless + dependency preserving; BCNF not always.
6. **Relational algebra:** |R × S| = |R|·|S|; π removes duplicates (SQL `SELECT` does not); ÷ means "for all".
7. **SQL order of execution:** FROM → WHERE → GROUP BY → HAVING → SELECT → DISTINCT → ORDER BY → LIMIT. WHERE filters rows, HAVING filters groups.
8. **NULL traps:** `COUNT(col)` skips NULLs; `x = NULL` is never true; `NOT IN` a list containing NULL returns no rows.
9. **Schedules:** conflict serializable ⇔ the precedence graph has no cycle; every conflict-serializable schedule is view serializable, not the reverse (blind writes). 2PL gives conflict serializability but can deadlock.
10. **B+ tree order:** p·(block pointer) + (p − 1)·(key) ≤ block size; all data pointers sit in linked leaves; only one clustered index per table.

### One line to remember
**Find keys with closure, check normal forms with "is the LHS a super key / is the RHS prime", test serializability with a precedence graph, size B+ tree nodes with the pointer-plus-key inequality, and always watch for NULLs in SQL.**

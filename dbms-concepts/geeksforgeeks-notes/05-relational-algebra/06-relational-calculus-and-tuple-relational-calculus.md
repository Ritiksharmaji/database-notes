# Relational Calculus and Tuple Relational Calculus (TRC)
> Part of **Relational Algebra and Calculus** (GeeksforGeeks DBMS tutorial, section 5). Notes are in my own words.

**Relational calculus** is a **non-procedural (declarative)** query language. You describe **what** you want, not **how** to get it. Queries are written as **logical formulas** (first-order predicate logic).

| | Relational Algebra | Relational Calculus |
|---|---|---|
| Style | Procedural — "how" | Non-procedural — "what" |
| Written as | Sequence of operators | Logical formula |

Two kinds of relational calculus:
1. **Tuple Relational Calculus (TRC)** — variables stand for **whole rows (tuples)**.
2. **Domain Relational Calculus (DRC)** — variables stand for **single column values (domains)**.

## TRC syntax
```
{ t | P(t) }

t    = tuple variable (a placeholder for one row)
P(t) = predicate: the condition the row must satisfy
{ }  = "the set of all t such that P(t) is true"
```
- `t ∈ R` or `R(t)` means "t is a row of relation R".
- `t.A` or `t[A]` means "the value of attribute A in row t".

**Logical connectives:** `∧` (AND), `∨` (OR), `¬` (NOT), and `⇒` (implies, my addition).

**Quantifiers:**
| Quantifier | Written | Meaning |
|---|---|---|
| **Existential** | `∃ t ∈ r (Q(t))` | there is **at least one** row t in r for which Q(t) is true |
| **Universal** | `∀ t ∈ r (Q(t))` | Q(t) is true for **every** row t in r |

A variable bound by ∃ or ∀ is a **bound variable**; the result variable t is **free** (my addition).

## Simple example
```
employee(emp_id, name, salary, dept_id)

Names of employees earning more than 60000:
{ t.name | employee(t) ∧ t.salary > 60000 }
```
Read it as: *"give me t.name for every row t of employee where salary > 60000."*

## DRC form (for contrast)
```
{ <a1, a2, ..., an> | P(a1, a2, ..., an) }

Same query in DRC:
{ <n> | ∃ i, s, d ( <i, n, s, d> ∈ employee ∧ s > 60000 ) }
```
In DRC you list the **column values** you return, one variable per column.

## Worked examples on a bank database (my own data)
```
customer(cname, city)          loan(loan_no, branch, amount)       borrower(cname, loan_no)
Asha   | Pune                  L1 | Andheri | 15000                Asha  | L1
Ravi   | Delhi                 L2 | Kothrud |  8000                Ravi  | L2
Neha   | Pune                  L3 | Andheri | 25000                Neha  | L3
Karan  | Mumbai                L4 | Kothrud | 12000                Asha  | L4

account(acc_no, branch, balance)     depositor(cname, acc_no)
A1 | Andheri | 5000                  Asha  | A1
A2 | Kothrud | 9000                  Karan | A2
A3 | Andheri | 2000                  Neha  | A3
```

**Example 1 — full rows of loans of 10000 or more**
```
{ t | t ∈ loan ∧ t[amount] ≥ 10000 }
→ (L1, Andheri, 15000), (L3, Andheri, 25000), (L4, Kothrud, 12000)
```

**Example 2 — only the loan numbers**
```
{ t | ∃ s ∈ loan ( t[loan_no] = s[loan_no] ∧ s[amount] ≥ 10000 ) }
short form often seen:  { t[loan_no] | t ∈ loan ∧ t[amount] ≥ 10000 }
→ L1, L3, L4
```

**Example 3 — customers who have both a loan and an account**
```
{ t | ∃ b ∈ borrower ( t[cname] = b[cname] )
    ∧ ∃ d ∈ depositor ( t[cname] = d[cname] ) }
→ Asha, Neha
```

**Example 4 — customers with a loan at the Andheri branch** (needs a join between borrower and loan inside ∃)
```
{ t | ∃ b ∈ borrower ( t[cname] = b[cname]
        ∧ ∃ l ∈ loan ( l[loan_no] = b[loan_no] ∧ l[branch] = 'Andheri' ) ) }
→ Asha (L1), Neha (L3)
```

**Example 5 (my addition) — universal quantifier: borrowers whose loans are ALL 10000 or more**
```
{ t | t ∈ customer ∧ ∃ b ∈ borrower ( b[cname] = t[cname] )
    ∧ ∀ b ∈ borrower ( b[cname] = t[cname] ⇒ ∃ l ∈ loan ( l[loan_no] = b[loan_no] ∧ l[amount] ≥ 10000 ) ) }
→ Asha (L1, L4 both ≥ 10000), Neha (L3).   Ravi fails (L2 = 8000).
```
SQL has no `∀`, so we write `∀ x (P)` as `¬ ∃ x (¬ P)` → `NOT EXISTS (... NOT ...)`.

The same five queries in SQL (SQL is closest to TRC: `FROM loan t` declares a tuple variable):
```sql
DROP TABLE IF EXISTS customer CASCADE;
DROP TABLE IF EXISTS loan CASCADE;
DROP TABLE IF EXISTS borrower CASCADE;
DROP TABLE IF EXISTS account CASCADE;
DROP TABLE IF EXISTS depositor CASCADE;
CREATE TABLE customer  (cname text PRIMARY KEY, city text);
CREATE TABLE loan      (loan_no text PRIMARY KEY, branch text, amount int);
CREATE TABLE borrower  (cname text, loan_no text);
CREATE TABLE account   (acc_no text PRIMARY KEY, branch text, balance int);
CREATE TABLE depositor (cname text, acc_no text);
INSERT INTO customer  VALUES ('Asha','Pune'), ('Ravi','Delhi'), ('Neha','Pune'), ('Karan','Mumbai');
INSERT INTO loan      VALUES ('L1','Andheri',15000), ('L2','Kothrud',8000), ('L3','Andheri',25000), ('L4','Kothrud',12000);
INSERT INTO borrower  VALUES ('Asha','L1'), ('Ravi','L2'), ('Neha','L3'), ('Asha','L4');
INSERT INTO account   VALUES ('A1','Andheri',5000), ('A2','Kothrud',9000), ('A3','Andheri',2000);
INSERT INTO depositor VALUES ('Asha','A1'), ('Karan','A2'), ('Neha','A3');

-- Ex 1: { t | t ∈ loan ∧ t[amount] ≥ 10000 }
SELECT * FROM loan t WHERE t.amount >= 10000 ORDER BY loan_no;
-- result: (L1,Andheri,15000) (L3,Andheri,25000) (L4,Kothrud,12000)

-- Ex 2: loan numbers only
SELECT t.loan_no FROM loan t WHERE t.amount >= 10000 ORDER BY 1;
-- result: L1, L3, L4

-- Ex 3: has a loan AND an account (two ∃)
SELECT c.cname FROM customer c
WHERE EXISTS (SELECT 1 FROM borrower b  WHERE b.cname = c.cname)
  AND EXISTS (SELECT 1 FROM depositor d WHERE d.cname = c.cname)
ORDER BY 1;
-- result: Asha, Neha

-- Ex 4: has a loan at Andheri (nested ∃)
SELECT c.cname FROM customer c
WHERE EXISTS (SELECT 1 FROM borrower b
              WHERE b.cname = c.cname
                AND EXISTS (SELECT 1 FROM loan l
                            WHERE l.loan_no = b.loan_no AND l.branch = 'Andheri'))
ORDER BY 1;
-- result: Asha, Neha

-- Ex 5: borrowers ALL of whose loans are >= 10000  (∀ = NOT EXISTS ... NOT)
SELECT c.cname FROM customer c
WHERE EXISTS (SELECT 1 FROM borrower b WHERE b.cname = c.cname)
  AND NOT EXISTS (SELECT 1 FROM borrower b JOIN loan l ON l.loan_no = b.loan_no
                  WHERE b.cname = c.cname AND NOT (l.amount >= 10000))
ORDER BY 1;
-- result: Asha, Neha
```

## TRC vs Relational Algebra
| Point | TRC | Relational Algebra |
|---|---|---|
| Type | Non-procedural (declarative) | Procedural |
| Focus | **What** to get | **How** to get it |
| Written with | Logic formulas, quantifiers | Set-based operators (σ, π, ⋈ ...) |
| Execution | Abstract, not run directly | Maps directly to an execution plan |
| Role in DBMS | Theory base for query languages (SQL) | Base for query execution / optimization |

(my addition) **Codd's theorem:** safe relational calculus and relational algebra have **the same expressive power** — any query in one can be written in the other. A language with this power is called **relationally complete**.

## Important points
- TRC is **declarative**; tuple variables stand for **rows**.
- Logical connectives + quantifiers make it flexible.
- It looks like **set-builder notation** from maths.
- It has **no built-in operators** like join or division — everything is a formula.
- Each query defines **a set of tuples** that make the predicate true.
- **Safe queries** (domain-independent) always give a **finite, meaningful** answer, whatever data is in the database. Example of an **unsafe** query (my addition): `{ t | ¬ (t ∈ loan) }` — "every tuple that is not a loan" is infinite.
- TRC is mostly used in **theory, formal methods and exams (GATE)**, not typed into real systems.

**In short:** TRC = "give me every row t such that P(t)". ∃ becomes `EXISTS`, ∀ becomes `NOT EXISTS (... NOT ...)`.

---
← [Join Operation vs Nested Query](05-join-operation-vs-nested-query.md) | [Section overview](README.md) · [Quick view](notes.md) | [Row-Oriented vs Column-Oriented Data Stores](07-row-oriented-vs-column-oriented-data-stores.md) →

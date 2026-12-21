# Introduction to Relational Algebra
> Part of **Relational Algebra and Calculus** (GeeksforGeeks DBMS tutorial, section 5). Notes are in my own words.

**Relational algebra** is a formal, mathematical **query language** for relational databases. You give it one or two tables (relations) as input, and you get **a new table** as output.

- It is the **theory behind SQL**. Most SQL queries can be translated into relational algebra steps.
- It is **procedural**: you say **which operations to apply and in what order**.
- Knowing it helps you **understand and optimize** queries. The query optimizer inside a DBMS works on a relational-algebra-like tree. (my addition: this tree is what `EXPLAIN` shows you in Postgres.)

## Key terms
| Term | Meaning | Example (my own) |
|---|---|---|
| **Relation** | A table with a unique name, made of rows and columns | `student` |
| **Tuple** | One row = one record, one value per attribute | `(1, Asha, Pune, 20)` |
| **Attribute** | One column = one property | `name`, `city`, `age` |
| **Domain** | The set of allowed values for an attribute | `age` is a positive integer, `city` is text |

## Groups of operators
| Group | Operators | Note |
|---|---|---|
| **Basic (fundamental)** | Selection σ, Projection π, Union ∪, Set difference −, Cartesian product ×, Rename ρ | Cannot be built from the others |
| **Derived (extended)** | Join ⋈ (theta, equi, natural, outer), Intersection ∩, Division ÷ | Can be written using the basic ones |

**Unary** operators work on one relation (σ, π, ρ). **Binary** operators work on two relations (∪, −, ×, ⋈, ∩, ÷).

## My sample tables for this file
```
student                                 staff
+------+-------+--------+-----+         +--------+-------+--------+-----+
| roll | name  | city   | age |         | emp_no | name  | city   | age |
+------+-------+--------+-----+         +--------+-------+--------+-----+
|  1   | Asha  | Pune   | 20  |         |   1    | Asha  | Pune   | 20  |
|  2   | Ravi  | Delhi  | 18  |         |   5    | Meera | Pune   | 35  |
|  3   | Neha  | Pune   | 22  |         |   4    | Karan | Mumbai | 21  |
|  4   | Karan | Mumbai | 21  |         +--------+-------+--------+-----+
+------+-------+--------+-----+
```
(Asha and Karan are students who also work part-time as staff.)

**In short:** relational algebra = a small set of table-in, table-out operators. SQL is built on top of it.

---
[Section overview](README.md) · [Quick view](notes.md) | [Basic Operators in Relational Algebra](02-basic-operators-in-relational-algebra.md) →

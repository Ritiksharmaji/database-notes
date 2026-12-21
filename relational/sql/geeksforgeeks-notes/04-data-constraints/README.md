# Data Constraints

GeeksforGeeks SQL tutorial — section 04. Notes are in my own words.

A **constraint** is a rule that the database checks every time you `INSERT` or `UPDATE` a row. If the new row breaks the rule, the database **rejects the statement** and the bad data never gets in.

Quick map of this section:

| Constraint | What it stops | Where you write it |
|---|---|---|
| `NOT NULL` | empty (NULL) values | column level |
| `PRIMARY KEY` | duplicates **and** NULLs in the row id | column or table level |
| `FOREIGN KEY` | values that do not exist in the parent table | column or table level |
| Composite key | duplicate **combinations** of 2+ columns | table level |
| `UNIQUE` | duplicate values (NULLs are allowed) | column or table level |
| Alternate key | (a design idea) other unique columns, made with `UNIQUE` | column or table level |
| `CHECK` | values that fail a condition | column or table level |
| `DEFAULT` | (not a stop rule) fills a value when you leave it out | column level |

How I show errors in these notes: a **runnable** `DO` block that catches the error with `EXCEPTION` and prints it with `RAISE NOTICE`, or a `-- no-run` block with the real PostgreSQL 17 error message copied from my terminal.

## Topics

- [x] NOT NULL Constraint → [`01-not-null-constraint.md`](01-not-null-constraint.md)
- [x] PRIMARY KEY Constraint → [`02-primary-key-constraint.md`](02-primary-key-constraint.md)
- [x] FOREIGN KEY Constraint → [`03-foreign-key-constraint.md`](03-foreign-key-constraint.md)
- [x] Composite Key → [`04-composite-key.md`](04-composite-key.md)
- [x] UNIQUE Constraint → [`05-unique-constraint.md`](05-unique-constraint.md)
- [x] Alternate Key → [`06-alternate-key.md`](06-alternate-key.md)
- [x] CHECK Constraint → [`07-check-constraint.md`](07-check-constraint.md)
- [x] DEFAULT Constraint → [`08-default-constraint.md`](08-default-constraint.md)
- [x] Mini project: Banking Database → [`09-mini-project-banking-database.md`](09-mini-project-banking-database.md)

**Quick view / revision:** [`notes.md`](notes.md) — the whole section on one page, with practice questions.

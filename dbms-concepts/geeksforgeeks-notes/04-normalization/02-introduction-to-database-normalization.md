# Introduction to Database Normalization
> Part of **Normalization** (GeeksforGeeks DBMS tutorial, section 4). Notes are in my own words.


**Normalization** is the process of organizing data into **well-structured tables** so that:
- **redundancy** (repeated data) is reduced,
- **anomalies** (insert, update, delete problems) are prevented.

It does this by **splitting a large table into smaller related tables** and linking them with keys (foreign keys).

## Before and after

```
BEFORE (one big table)                     AFTER (related tables)
+------------------------------------+     +-------------------+     +--------------------------+
| roll | name | college | rank | ... |     | STUDENT           |     | COLLEGE                  |
| repeated college + rank per row    | --> | roll | name |  cid | --> | cid | college_name | rank |
| -> redundancy + anomalies          |     +-------------------+     +--------------------------+
+------------------------------------+       each fact stored once, linked by cid
```

## Why we need normalization
It solves the problems caused by storing the same data again and again:
1. **Insertion anomaly** - cannot add a fact without unrelated data.
2. **Update anomaly** - one fact lives in many rows, so many rows must change.
3. **Deletion anomaly** - removing one record loses other important information.

## Features of normalization
- **Reduces redundancy** - less repeated data.
- **Improves consistency** - a fact has one value across the database.
- **Reduces anomalies** in insert, update and delete.
- **Improves structure** - easier to maintain.
- **Maintains integrity** - keeps relationships and dependencies between data correct.

## Normal forms at a glance

| Normal form | Rule (in my words) |
|---|---|
| **1NF** | Every cell holds a single (atomic) value; no repeating groups |
| **2NF** | 1NF + every non-prime attribute depends on the **whole** candidate key (no partial dependency) |
| **3NF** | 2NF + no non-prime attribute depends on a candidate key **through another non-key attribute** (no transitive dependency) |
| **BCNF** | For every non-trivial FD X -> Y, **X is a superkey** |
| **4NF** | BCNF + no non-trivial **multivalued dependency** X ->> Y unless X is a superkey |
| **5NF** | 4NF + no non-trivial **join dependency** (the table cannot be split further losslessly except by keys) |

Terms used again and again (my addition, quick recap):
- **Functional dependency (FD) X -> Y**: if two rows have the same X, they must have the same Y.
- **Candidate key**: minimal set of attributes that determines all attributes.
- **Prime attribute**: an attribute that is part of **some** candidate key. **Non-prime**: part of no candidate key.
- **Superkey**: any set of attributes that contains a candidate key.

**In short:** Normalization = split big tables into smaller linked tables so each fact is stored once and anomalies disappear.

---

---
← [The Problem of Redundancy](01-the-problem-of-redundancy.md) | [Section overview](README.md) · [Quick view](notes.md) | [Normal Forms in DBMS](03-normal-forms-in-dbms.md) →

# NoSQL Data Models

GeeksforGeeks NoSQL tutorial — section 02. Notes are in my own words.

A **data model** is the **shape** in which a database keeps data. Relational databases have one shape (tables). NoSQL has several. This section covers:

| Topic | Shape of the data |
|---|---|
| Aggregate data model | a **unit of related data** kept together (the idea behind most NoSQL models) |
| Key-value data model | **key → value** pairs |
| Document data model | **JSON/BSON documents** in collections |
| JSON databases | document databases that speak JSON, with CRUD steps |
| Columnar (column-family) data model | **row key → column families → columns** |
| Graph data model | **nodes**, **relationships** and **properties** |
| One data set, four models (my addition) | the same students and courses drawn in each model |

## The sample data used in this file (my addition)
To compare the models fairly, most examples use the **same small data set**:

```text
Students                     Courses                       Enrolments (who takes what)
S1  Asha   Pune   21         C1  DBMS               4 cr   Asha -> DBMS     (grade A)
S2  Ravi   Delhi  22         C2  Operating Systems  3 cr   Asha -> OS       (grade B)
S3  Neha   Pune   20         C3  Networks           3 cr   Ravi -> DBMS     (grade A)
                                                           Neha -> OS       (grade A)
                                                           Neha -> Networks (grade B)
Friendships: Asha - Ravi, Ravi - Neha
```

In a relational database this is three tables (`students`, `courses`, `enrolments`) joined by keys. The rest of the file shows how each NoSQL model stores it instead.

## Topics

- [x] Aggregate Data Model → [`01-aggregate-data-model.md`](01-aggregate-data-model.md)
- [x] Key-Value Data Model → [`02-key-value-data-model.md`](02-key-value-data-model.md)
- [x] Document Data Model (Document Databases) → [`03-document-data-model.md`](03-document-data-model.md)
- [x] JSON Databases (Why NoSQL JSON Databases Are Useful) → [`04-json-databases.md`](04-json-databases.md)
- [x] Columnar (Column-Family) Data Model → [`05-columnar-data-model.md`](05-columnar-data-model.md)
- [x] Graph Data Model (Graph Databases) → [`06-graph-data-model.md`](06-graph-data-model.md)
- [x] One Data Set, Four Models (my addition) → [`07-one-data-set-four-models.md`](07-one-data-set-four-models.md)

**Quick view / revision:** [`notes.md`](notes.md) — the whole section on one page, with practice questions.

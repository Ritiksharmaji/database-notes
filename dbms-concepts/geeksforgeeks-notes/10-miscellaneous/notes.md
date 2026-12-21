# Miscellaneous DBMS Topics — quick view
> Source topics: GeeksforGeeks DBMS tutorial, section 10. Notes are in my own words.

A one-page summary of this section for revision. The full notes, with examples and PostgreSQL demos, are in the topic files listed in [README.md](README.md).

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [Interfaces in DBMS](01-interfaces-in-dbms.md) | Seven ways to reach data (menu, forms, GUI, natural language, speech, parametric, DBA), each hiding SQL to a different degree. |
| 02 | [Categories of end users](02-categories-of-end-users.md) | Casual, naive/parametric, application programmer, sophisticated, standalone and specialised users. |
| 03 | [Data abstraction and independence](03-data-abstraction-and-data-independence.md) | Three levels (physical, logical, view); changing a lower level should not break the one above. |
| 04 | [Database objects](04-database-objects.md) | Anything you `CREATE`: table stores, view shows, sequence counts, index speeds up, synonym renames. |
| 05 | [Impedance mismatch](05-impedance-mismatch.md) | The gap between nested objects in code and flat tables in the DB; ORMs and PL/SQL-style languages bridge it. |

## Interfaces and users

| Interface | Who uses it | Key point |
|---|---|---|
| Menu-based | casual users, browsers | pick options, no syntax |
| Forms-based | naive users | fill fields; input is restricted |
| GUI | most users | schema diagram, point and click |
| Natural language | non-technical users | plain English; may need clarification |
| Speech | phone users, people who cannot type | small vocabulary works best |
| Parametric | clerks, tellers | same few commands, very fast, not flexible |
| DBA | administrators | privileged: users, rights, schema, storage |

| User category | Skill | How they use data | Example |
|---|---|---|---|
| **Casual** | medium | query tool, new questions each time | manager checking monthly results |
| **Naive / parametric** | low | **canned transactions** | bank teller, railway clerk |
| **Application programmer** | high | writes the programs others use | backend developer |
| **Sophisticated** | high | uses most DBMS features directly | data analyst, scientist |
| **Standalone** | low-medium | ready-made package | tax software user |
| **Specialised** | high | own special-purpose programs | engineer building a CAD data app |

## Three-level architecture

```
 View level (external)        many user views of the same data
        ^  logical data independence
 Logical level (conceptual)   tables, columns, keys, relationships   (DBA works here)
        ^  physical data independence
 Physical level (internal)    files, blocks, B+ trees, hashing, disks
```

| Point | Physical independence | Logical independence |
|---|---|---|
| Change made at | internal level | conceptual level |
| Protects | logical schema | views and applications |
| Typical change | new index, file organization, device | add/remove column, change relationship |
| Difficulty | easier | **harder** |

## Database objects cheat sheet

| Object | Stores data? | Main purpose |
|---|---|---|
| Table | yes | store rows |
| View | no (only the query) | simplify or restrict what users see |
| Sequence | only its counter | generate unique numbers |
| Index | yes (keys + pointers) | faster lookups; created by you or automatically for PRIMARY KEY / UNIQUE |
| Synonym | no | short or alternate name (Oracle; Postgres has none) |

```sql
-- no-run  (templates)
CREATE TABLE t (col type [DEFAULT value], ...);
CREATE [OR REPLACE] VIEW v AS SELECT ... [WITH CHECK OPTION];
CREATE SEQUENCE s INCREMENT BY 10 START WITH 200;   -- use with nextval('s')
CREATE INDEX idx ON t (col [, col] ...);
CREATE [PUBLIC] SYNONYM syn FOR object;             -- Oracle only
```

## Impedance mismatch in one table

| Problem | What happens | Usual fix |
|---|---|---|
| **Data type mismatch** | SQL `VARCHAR`, `NUMERIC` vs `String`, `int`, `float` | bindings / type mapping |
| **Structural mismatch** | SQL returns a **set**; code handles one record at a time | cursors / iterators (`ResultSet.next()`) |
| **ORM complexity** | inheritance and lists must be flattened into tables | mapping strategies (Hibernate, Entity Framework, SQLAlchemy) |

## Common confusions

- **Casual vs naive:** casual users ask **new** questions; naive users repeat the **same** canned transactions.
- **Physical vs logical independence:** a new index is physical; a new column is logical.
- **A view stores no data,** only its query; `WITH CHECK OPTION` stops changes that would fall outside the view.
- **An index is independent** of its table: you can create or drop it without touching the table.

## Practice questions
**Q1.** A railway booking clerk uses the same "check seat / book seat" screens all day. Which end-user category is this, and which interface type suits them?
<details><summary>Answer</summary>

**Naive (parametric) end user**, using **canned transactions** through an **interface for parametric users** (fixed commands, few inputs, very fast).
</details>

**Q2.** The DBA moves the `orders` table to faster SSDs and adds a hash index. No application changes are needed. Which kind of data independence is this?
<details><summary>Answer</summary>

**Physical data independence**: the internal level changed, the logical schema and apps did not.
</details>

**Q3.** Which database object would you use to: (a) hand out unique invoice numbers to many users, (b) hide the salary column from interns, (c) speed up search by email?
<details><summary>Answer</summary>

(a) **Sequence**, (b) **View** (select only the allowed columns and grant interns access to it), (c) **Index** on `email`.
</details>

**Q4.** A Java `Order` object has a `List<Item> items`. Why is saving it to a relational DB an example of impedance mismatch, and what tool reduces the pain?
<details><summary>Answer</summary>

A list inside an object cannot be stored in a single row; it must be flattened into a separate `order_items` table with a foreign key, and rebuilt with a join when reading. This **structural mismatch** is impedance mismatch. An **ORM** like **Hibernate** maps the one-to-many list to the table automatically.
</details>

### One line to remember
**Interfaces and user types decide how people reach data; abstraction gives 3 levels and data independence; tables, views, sequences, indexes and synonyms are the objects you create; impedance mismatch is the object-vs-table gap that ORMs bridge.**

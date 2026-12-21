# Impedance Mismatch
> Part of **Miscellaneous DBMS Topics** (GeeksforGeeks DBMS tutorial, section 10). Notes are in my own words.

**Impedance mismatch** = the **gap** between how **application code** holds data (objects, classes, lists) and how a **relational database** holds it (tables, rows, columns).

The gap comes from three places:
- **Data types** differ.
- **Organization** differs (nested objects vs flat rows).
- **Relationships and access** differ (object references vs foreign keys and joins).

Results: lots of **conversion code**, **performance** issues, and risk of **inconsistent** data.

## Example: a Student object
In Java, a student **contains** an address object:
```java
class Address { String city; String pin; }
class Student {
    int id;
    String name;
    Address address;          // nested object
}
```
In the database, the same thing is **split** into two flat tables linked by a foreign key:
```sql
DROP TABLE IF EXISTS student CASCADE;
DROP TABLE IF EXISTS address CASCADE;

CREATE TABLE address (address_id INT PRIMARY KEY, city VARCHAR(20), pin VARCHAR(6));
CREATE TABLE student (id INT PRIMARY KEY, name VARCHAR(20), address_id INT REFERENCES address(address_id));

INSERT INTO address VALUES (1, 'Indore', '452001');
INSERT INTO student VALUES (7, 'Asha', 1);

-- to rebuild ONE Student object, the program must join and then copy each column into fields
SELECT s.id, s.name, a.city, a.pin
FROM student s JOIN address a ON a.address_id = s.address_id;
-- result:
--  id | name | city   | pin
--  7  | Asha | Indore | 452001
```
That extra join-and-copy work to turn rows back into objects **is** the mismatch.

## Relational model parts involved
- **Attributes + data types** → what each column can hold.
- **Tuples** → single rows/records.
- **Tables (relations)** → the structure holding tuples.

Fitting these onto classes, fields and object references is where the friction appears.

## Problems it causes
| Problem | What happens | Usual fix |
|---|---|---|
| **Data type mismatch** | SQL `CHAR`, `VARCHAR`, `NUMERIC` vs language `int`, `float`, `String` | **Bindings / type mapping** to avoid conversion errors |
| **Structural mismatch** | SQL returns a **set** of rows; programs handle **one record at a time** | **Cursors / iterators** (e.g., JDBC `ResultSet.next()`) |
| **ORM complexity** | Class hierarchies, **inheritance**, one-to-many lists must be flattened into tables | Mapping strategies; but they add complexity and can slow queries and updates |

## Solutions
1. **ORM (Object-Relational Mapping) tools** - convert automatically, **generate SQL**, keep objects and rows in sync:
   - **Hibernate** (Java), **Entity Framework** (C#/.NET), **SQLAlchemy** (Python).
2. **Database programming languages** - mix procedural logic **inside** the database with SQL, so less data travels back and forth:
   - **Oracle PL/SQL**, **PostgreSQL PL/pgSQL**.

```
 Java objects  <-->  ORM (Hibernate)  <-->  SQL  <-->  tables
  Student.address      maps fields,          JOINs     student, address
                       writes SQL for you
```

## Benefits (of using your own object structures on top of the DB)
- **Flexibility**: apps can use whatever data structures suit them.
- **Performance**: custom structures can allow optimized handling / faster queries.
- **Easier development**: developers work with **object APIs** instead of writing SQL all the time.

## Limitations
- **More complexity**: two models plus the mapping between them to maintain.
- **Higher error risk**: conversions can produce wrong or inconsistent mappings.
- **Limited features**: some DBMS features are hard to use fully through an object layer → less efficient and costlier to maintain.

**One line to remember:** objects are nested graphs, tables are flat sets; ORMs and PL/SQL-style languages bridge the gap.

---
← [Database Objects](04-database-objects.md) | [Section overview](README.md) · [Quick view](notes.md)

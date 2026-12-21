# Introduction of ER Model
> Part of **Entity Relationship (ER) Model** (GeeksforGeeks DBMS tutorial, section 2). Notes are in my own words.

The **Entity-Relationship (ER) model** is a **conceptual design model**. It describes the **logical structure** of a database before we build any tables.

It talks about three things:

| Term | Meaning | Example (college database) |
|---|---|---|
| **Entity** | A thing we want to store data about | Student, Course, Hostel |
| **Attribute** | A property that describes an entity | RollNo, CourseTitle, StudentEmail |
| **Relationship** | A link between entities | Student **joins** Course |

The picture form of the ER model is called an **ER Diagram (ERD)**.

## ER model in the database design process
1. **Collect requirements** – talk to the future users, find out what data they need and what they will do with it.
2. **Conceptual (logical) design** – draw the ER diagram. This is where the ER model is used. It is the most popular way to show a conceptual design.
3. **Physical and external design** – decide indexes, storage (physical), and views for different users (external).

## Why use ER diagrams
- They **convert easily into tables** (relations).
- They model **real-world objects**, so they feel natural.
- You do **not need to know any particular DBMS** to read or draw one.
- A picture makes complex data and links **easier to understand**.

## Symbols used in ER diagrams
```
 +---------+        +=========+        (  attr  )      ( _key_ )
 | Entity  |        || Weak  ||         oval             underlined oval
 +---------+        +=========+         = attribute      = key attribute
 rectangle          double rectangle
 = strong entity    = weak entity

 ((  phone  ))      ( - age - )         < rel >          << rel >>
 double oval        dashed oval         diamond          double diamond
 = multivalued      = derived           = relationship   = identifying relationship

 ======  double line = total participation      ------ single line = partial participation
```

## Entity
An **entity** is a real-world object, idea or thing whose data we keep.
- Real objects: Person, Bike, Employee
- Ideas / concepts: Course, Exam, Booking
- Things: Product, Invoice, Laptop

Entities are the **building blocks**. In a relational database, an entity type becomes a **table**.
- **Entity type** = the definition / structure (for example `Student` with RollNo, Name ...).
- **Entity instance** = one actual student, for example "Asha, roll 101".

### Types of entity
**1. Strong entity**
- Has its own **key attribute**, so each instance can be found without help from another entity.
- Has a primary key. Drawn as a **single rectangle**.

**2. Weak entity**
- Can **not** be uniquely identified by its own attributes. It depends on a strong entity called the **identifying (owner) entity**.
- Drawn as a **double rectangle**.
- Its participation is **always total** (every weak instance must belong to some owner).
- The link to the owner is an **identifying relationship**, drawn as a **double diamond**.
- Example: an employee's **Dependents** (child, spouse, parent). A dependent record has no meaning without the employee, so `Dependent` is weak and `Employee` is strong.

```
+-----------+          /\\          +=============+
| Employee  |=========<<Has>>=======||  Dependent ||
+-----------+          \\/          +=============+
   (_EmpId_)                           (_DepName_)   <- partial key (dashed underline in books)
```

### Entity set
- An **entity set** is the collection of all entities of one type at a given time (for example, all students in the college right now).
- An ER diagram shows **entity types and structure**, not the actual rows. One entity is like **one row** of a table, and rows are not drawn.
- Terminology note: some books use "entity set" for both the type and the collection. Here: **entity type = definition**, **entity set = collection**.

## Attributes
**Attributes** are the properties of an entity type. Drawn as **ovals**.
Example: `Student` has RollNo, Name, DOB, Age, Address, PhoneNo.

### Types of attributes
| Type | Meaning | Example | Symbol |
|---|---|---|---|
| **Key attribute** | Uniquely identifies each entity | RollNo | underlined oval |
| **Composite attribute** | Made of smaller attributes | Address = Street + City + State + Country | oval with child ovals |
| **Multivalued attribute** | Can have many values for one entity | PhoneNo (Ravi has 2 phones) | double oval |
| **Derived attribute** | Calculated from other attributes | Age (from DOB) | dashed oval |

Full Student example with all attribute types:
```
                 (_RollNo_)      ( Name )
                        \          /
   (( PhoneNo ))------ +-----------+ ------( DOB )
                       |  Student  |
    ( - Age - )------- +-----------+
                             |
                        ( Address )
                       /   |    |    \
               (Street) (City) (State) (Country)
```

## Relationship type and relationship set
- A **relationship type** is an association between entity types. Example: `Student` **Joins** `Course`.
- Drawn as a **diamond** joined to the entities with lines.
- A **relationship set** is the collection of all relationships of one type. Example: {Asha–DBMS, Ravi–DBMS, Neha–Java}.

```
   Student set        Joins set         Course set
   Asha  ----------- r1 ------------- DBMS
   Ravi  ----------- r2 ------------/
   Neha  ----------- r3 ------------- Java
```

## Degree of a relationship set
Degree = **number of entity sets** taking part.

| Degree | Name | Example |
|---|---|---|
| 1 | **Unary (recursive)** | Employee *mentors* Employee |
| 2 | **Binary** | Student *joins* Course |
| 3 | **Ternary** | Teacher *teaches* Subject *in* Classroom |
| n | **N-ary** | n entity sets in one relationship |

(Recursive relationships have their own topic below.)

## Cardinality
**Cardinality** = the **maximum** number of times an entity can take part in a relationship.

| Cardinality | Meaning | Example |
|---|---|---|
| **1 : 1** | each entity on both sides appears at most once | one citizen – one Aadhaar card |
| **1 : M** | one entity on the left links to many on the right | one department – many teachers |
| **M : 1** | many on the left link to one on the right | many orders – placed by one customer (each order has only one customer) |
| **M : N** | both sides can appear many times | employees work on many projects, a project has many employees |

```
 1:1                1:M                 M:1                 M:N
 a1 --- b1          a1 --- b1           a1 ---\             a1 --- b1
 a2 --- b2             \-- b2           a2 ----- b1         a1 --- b2
 a3 --- b3          a2 --- b3           a3 --- b2           a2 --- b1
```

## Participation constraints
Tells whether **every** entity of a set must take part.
1. **Total participation** – every entity must take part. Drawn with a **double line**. Example: every student must join at least one course.
2. **Partial participation** – some entities may not take part. Single line. Example: a new course may have no students yet.

```
 +---------+          /\         +--------+
 | Student |=========<Joins>-----| Course |
 +---------+          \/         +--------+
  total (double line)        partial (single line)

 Asha -- DBMS
 Ravi -- Java
 Neha -- DBMS
          Python   <- no student joined yet, allowed because Course is partial
```

## How to draw an ER diagram
1. **Find the entities** – draw rectangles, name them.
2. **Find the relationships** – draw diamonds between entities. Do **not** connect one relationship directly to another relationship.
3. **Add attributes** – ovals attached to their entity.
4. **Mark primary keys** – underline them.
5. **Remove redundancy** – delete repeated or unneeded entities/relationships.
6. **Review** – check that the diagram clearly shows what you mean.

**In short:** ER model = entities (rectangles) + attributes (ovals) + relationships (diamonds), plus cardinality and participation rules.

---
[Section overview](README.md) · [Quick view](notes.md) | [Enhanced ER (EER) Model](02-enhanced-er-model.md) →

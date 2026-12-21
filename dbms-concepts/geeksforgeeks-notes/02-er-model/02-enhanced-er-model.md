# Enhanced ER (EER) Model
> Part of **Entity Relationship (ER) Model** (GeeksforGeeks DBMS tutorial, section 2). Notes are in my own words.

As data becomes more complex, the basic ER model is not enough. The **Enhanced ER (EER) model** adds extra ideas on top of it:
- **Supertypes and subtypes** – general entity and its special versions.
- **Generalization and specialization** – grouping entities by common or special attributes.
- **Inheritance** – subtypes get the attributes and relationships of their supertype.
- **Aggregation** – treating a relationship plus its entities as one higher-level entity.

## Quick recap: the basic ER model
The ER model is an abstract picture of the database. It defines:
- which **entities** exist,
- which **attributes** each entity has,
- which **relationships** connect them.

## Superclass and subclass
- **Superclass** – a higher-level entity set that holds the **common** attributes.
- **Subclass** – a lower-level entity set that **inherits** from the superclass and adds its **own** attributes/relationships.
- Example: `Vehicle` is a superclass; `Car`, `Bus`, `Bike` are subclasses.

## Generalization and specialization (in EER)
- These are object-oriented-style additions to the classic ER model.
- They are shown as **IS-A** relationships: *Driver IS-A Employee*, *Tablet IS-A Device*.
- Example: `Staff` (superclass) with subclasses `Clerk`, `Driver`, `Engineer`. Each subclass is a subset of Staff.
  - Staff 501 (Karan) is a Clerk with typing speed 55.
  - Staff 507 (Neha) is an Engineer with branch "Civil".
  - Karan as a Clerk has **all** Staff attributes (staff_no, name, salary) **plus** typing_speed.

```
                 +---------+
                 |  Staff  |  staff_no, name, salary
                 +---------+
                      |
                     (d)        d = disjoint, o = overlapping
               /      |      \
        +-------+ +--------+ +----------+
        | Clerk | | Driver | | Engineer |
        +-------+ +--------+ +----------+
      typing_speed licence_no   branch
```

### Constraints on subclasses
**A. Total vs partial**
| Constraint | Meaning | Example |
|---|---|---|
| **Total** | every superclass entity is in **at least one** subclass | every staff member is either *Permanent* or *Contract* |
| **Partial** | some superclass entities are in **no** subclass | a Staff member may be neither Clerk, Driver nor Engineer (e.g., a peon) |

**B. Disjoint vs overlapping**
| Constraint | Meaning | Example |
|---|---|---|
| **Disjoint** | an entity can be in **only one** subclass | a staff member is Permanent **or** Contract, not both |
| **Overlapping** | an entity can be in **several** subclasses | a Person can be both Student and Employee |

Both the job-type split (Clerk/Driver/Engineer) and pay-type split (Permanent/Contract) above are **disjoint**.

## Category or union type
- A **category (union type)** is a subclass made from **two or more superclasses** that may not be related to each other.
- A member belongs to **one** of those superclasses at a time.
- Examples:
  - `LibraryMember` = union of `Teacher`, `Student`, `NonTeachingStaff`. Each member is exactly one of these.
  - `AccountHolder` (of a bank) = union of `Person` and `Company`.
  - `RegisteredVehicle` (at the transport office) = union of `Car` and `Truck`.
- Point of confusion: normally `Vehicle` is the superclass of `Car` and `Truck` (inheritance, downward). In a **union**, `Car` and `Truck` are the superclasses and `RegisteredVehicle` is the category built from them; Car and Truck keep their own separate attributes.

```
 +--------+   +-------+
 | Person |   |Company|
 +--------+   +-------+
       \         /
          ( U )          U = union
            |
     +---------------+
     | AccountHolder |
     +---------------+
```

## Attribute and relationship inheritance
- A subclass inherits **all attributes and relationships** of its superclass.
- Benefit: **reuse** and **consistency** – common attributes are defined only once.
- **Multiple inheritance**: a subclass can have several superclasses; its attributes are the **union** of all their attributes.
- Example: `Staff` has name and staff_no; `Manager` and `Engineer` get both automatically, plus their own (Manager: department, Engineer: project).

**In short:** EER = ER + superclass/subclass, IS-A, constraints (total/partial, disjoint/overlap), union types and inheritance.

---
← [Introduction of ER Model](01-introduction-of-er-model.md) | [Section overview](README.md) · [Quick view](notes.md) | [Minimization of ER Diagrams](03-minimization-of-er-diagrams.md) →

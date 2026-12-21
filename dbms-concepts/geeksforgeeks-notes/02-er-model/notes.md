# Entity Relationship (ER) Model — quick view
> Source topics: GeeksforGeeks DBMS tutorial, section 2. Notes are in my own words.

A one-page summary of this section for revision. The full notes, with diagrams and runnable PostgreSQL examples, are in the topic files listed in [README.md](README.md).

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [Introduction of ER Model](01-introduction-of-er-model.md) | Conceptual design: entities (rectangles), attributes (ovals), relationships (diamonds), with cardinality and participation. |
| 02 | [Enhanced ER (EER) Model](02-enhanced-er-model.md) | ER plus superclass/subclass (IS-A), subclass constraints, union types and inheritance. |
| 03 | [Minimization of ER Diagrams](03-minimization-of-er-diagrams.md) | Fewest tables with no redundancy: 1:1 → 1 (or 2), 1:N → 2, M:N → 3. |
| 04 | [Generalization, Specialization and Aggregation](04-generalization-specialization-and-aggregation.md) | Bottom-up merge, top-down split, and a relationship treated as an entity. |
| 05 | [Recursive Relationships](05-recursive-relationships-in-er-diagrams.md) | One entity in two roles (manager/employee), built with a self-referencing FK. |

## Symbols

```
 +--------+   rectangle         = strong entity
 +========+   double rectangle  = weak entity
 ( attr )     oval              = attribute        ( _key_ )   underlined = key
 (( attr ))   double oval       = multivalued      ( - attr -) dashed     = derived
 < rel >      diamond           = relationship     << rel >>   double     = identifying relationship
 ======       double line       = total participation
 ------       single line       = partial participation
```

## Key definitions

| Term | Meaning |
|---|---|
| **Entity type / instance** | The definition (`Student`) vs one actual row ("Asha, roll 101"). |
| **Entity set** | All entities of one type at a given time. |
| **Strong entity** | Has its own key. |
| **Weak entity** | Needs its owner's key; participation always **total**; linked by an **identifying relationship**. Key = owner PK + **partial key**. |
| **Key / composite / multivalued / derived attribute** | Unique id / made of parts (Address) / many values (PhoneNo) / computed (Age from DOB). |
| **Degree** | Number of entity sets in a relationship: unary (1), binary (2), ternary (3), n-ary. |
| **Cardinality** | The **maximum** times an entity can take part: 1:1, 1:M, M:1, M:N. |
| **Participation** | **Total** (every entity must take part, double line) or **partial** (single line). |

## EER constraints and abstraction

| Idea | Meaning | Example |
|---|---|---|
| **Total** subclassing | Every superclass entity is in at least one subclass | Staff is Permanent or Contract |
| **Partial** subclassing | Some are in no subclass | A peon is not Clerk/Driver/Engineer |
| **Disjoint** | Only one subclass | Permanent **or** Contract |
| **Overlapping** | Several subclasses allowed | Person is Student and Employee |
| **Union / category** | Subclass built from **unrelated** superclasses; member is one of them | AccountHolder = Person ∪ Company |
| **Generalization** | **Bottom-up**: common attributes → higher entity | Student + Teacher → Person |
| **Specialization** | **Top-down**: split by special features | Employee → Designer, Tester |
| **Aggregation** | Wrap a relationship + its entities into one box to relate it further | Guides(Teacher, Project) **uses** Lab |

**Inheritance** kinds: attribute, relationship, overriding, participation (only the constraint is inherited).

## Minimization rules

| Case | Min tables | Rule |
|---|---|---|
| 1:1, total both sides | 1 | Merge everything |
| 1:1, total one side | 1 | Merge, key = PK of the partner entity (never NULL) |
| 1:1, partial both sides | 2 | Put the FK in either entity |
| 1:N / N:1 | 2 | Fold the relationship into the **"many"** side |
| M:N | 3 | Junction table with key (PK1, PK2) |

## Common confusions

- **Cardinality is a maximum; participation is a minimum** (must take part or not).
- **Degree of a recursive relationship is 1**, even though the entity appears twice.
- In a recursive 1:N, the subordinate max is 1 (one manager), the top boss has **NULL** manager, so neither side is total.
- **Union vs inheritance:** in a union the arrows go up from several unrelated superclasses into one category.
- ER diagrams **cannot** join a relationship to a relationship directly — that is why aggregation exists.

### One line to remember
**ER = entities + attributes + relationships (with cardinality and participation); EER adds subclass/superclass, union types and inheritance; generalization goes up, specialization goes down, aggregation wraps a relationship; minimize to 1/2/3 tables by cardinality; recursive = self-referencing FK.**

## Practice questions

**Q1.** A `Room` entity can only be identified together with the `Hostel` it belongs to (room 12 exists in many hostels). What kind of entity is `Room`, and how is it drawn?
<details><summary>Answer</summary>

`Room` is a **weak entity** (double rectangle). `Hostel` is its identifying (strong) entity, the link is an **identifying relationship** (double diamond), and Room's participation is **total**. Its key = Hostel's PK + Room's partial key (room_no).
</details>

**Q2.** How many tables are needed minimum for: (a) 1:1 with partial participation on both sides, (b) 1:N, (c) M:N?
<details><summary>Answer</summary>

(a) **2**, (b) **2**, (c) **3**.
</details>

**Q3.** Every `Account` is either a `Savings` or a `Current` account, never both. Name the two constraints.
<details><summary>Answer</summary>

**Total** (every account is in some subclass) and **disjoint** (only one subclass).
</details>

**Q4.** In the ReportsTo relationship on Employee, what is the degree, and why is the subordinate's maximum 1?
<details><summary>Answer</summary>

Degree is **1** (unary) – only one entity set. The subordinate maximum is 1 because each employee has **at most one** manager (the CEO has zero).
</details>

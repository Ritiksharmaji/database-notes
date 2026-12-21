# ER Model
> Part of **DBMS Practice Questions** (GeeksforGeeks DBMS tutorial, section 11). Notes are in my own words.


**Q1.** Entities `Student(roll, name)` and `Course(code, title)` are linked by a many-to-many relationship `Enrolls` that has an attribute `grade`. What is the minimum number of tables?
<details><summary>Answer</summary>

**3 tables.** An M:N relationship cannot be absorbed into either side, so it becomes its own table:
```
student(roll PK, name)
course(code PK, title)
enrolls(roll FK, code FK, grade)   PK = (roll, code)
```
</details>

**Q2.** `Employee(eid, name)` works in exactly one `Department(did, dname)`; a department has many employees. Some departments have no employees. Minimum tables?
<details><summary>Answer</summary>

**2 tables.** It is many-to-one (Employee → Department). Put the FK on the "many" side:
```
department(did PK, dname)
employee(eid PK, name, did FK)
```
No separate relationship table is needed.
</details>

**Q3.** `Person(pid, name)` and `Passport(pno, expiry)` have a 1:1 relationship `Holds`, and participation is **total on both sides** (every person has a passport and every passport has a person). Minimum tables?
<details><summary>Answer</summary>

**1 table.** With 1:1 and total participation on both sides, the two entities can be merged:
```
person_passport(pid PK, name, pno UNIQUE NOT NULL, expiry)
```
</details>

**Q4.** `Room(room_no)` exists only inside a `Hostel(hostel_id)`; room 101 exists in many hostels. What kind of entity is `Room`, and what is its key?
<details><summary>Answer</summary>

`Room` is a **weak entity**; `room_no` alone is only a **partial key (discriminator)**. Its key is **(hostel_id, room_no)** = owner's primary key + partial key. `Room` has **total participation** in the identifying relationship with `Hostel`.
</details>

**Q5.** Entity `Teacher(tid, name{first, last}, phones)` where `name` is composite and `phones` is multivalued. Convert to tables.
<details><summary>Answer</summary>

- Composite → keep only the **simple parts** as columns.
- Multivalued → **separate table** with the owner's key.
```
teacher(tid PK, first_name, last_name)
teacher_phone(tid FK, phone)    PK = (tid, phone)
```
So **2 tables**.
</details>

---
← [Last-minute revision](01-last-minute-revision.md) | [Section overview](README.md) · [Quick view](notes.md) | [Keys and Functional Dependencies](03-keys-and-functional-dependencies.md) →

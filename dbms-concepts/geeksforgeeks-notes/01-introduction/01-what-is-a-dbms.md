# What is a DBMS?
> Part of **Introduction to DBMS** (GeeksforGeeks DBMS tutorial, section 1). Notes are in my own words.

A **DBMS (Database Management System)** is software that **stores, organizes and gives back data** in a structured way. It sits **in the middle**: on one side is the central database, on the other side are the **clients** (apps and people) that want the data.

```
  [ Web app ]   [ Mobile app ]   [ Asha using a report tool ]
        \             |              /
         \            |             /
          +----------------------------+
          |           DBMS             |   <- checks rights, runs queries,
          |  (PostgreSQL, MySQL, ...)  |      handles many users at once
          +----------------------------+
                      |
              [ Database files on disk ]
```

What a DBMS does for you:
- **Connects** one central database to many clients.
- Lets users **create, change and query** data quickly.
- Keeps data **correct (integrity)**, **the same everywhere (consistency)** and **safe (security)**.
- Cuts down **duplicate** and **conflicting** data because control is in one place.
- Allows **many users at the same time** (concurrency), manages **transactions**, and takes **backups**.
- Serves requests through **APIs / drivers** (for example JDBC), so access is controlled and fast.

**In short:** the DBMS is the "manager" between your data and everyone who wants to use it.

---
[Section overview](README.md) · [Quick view](notes.md) | [Components of a DBMS](02-components-of-a-dbms.md) →

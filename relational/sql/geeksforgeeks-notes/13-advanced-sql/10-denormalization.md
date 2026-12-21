# Denormalization (recap)
> Part of **Advanced SQL and Databases** (GeeksforGeeks SQL tutorial, section 13). Notes are in my own words.

- **Denormalization** = adding redundancy **on purpose** (extra copied columns, pre-joined or summary tables) to make reads faster.
- Used for **read-heavy** systems: reports, dashboards, data warehouses.
- Cost: more storage, slower and more complex writes, and a risk of **inconsistent copies** that must be kept in sync (triggers, batch jobs, materialized views).
- Normalize first, then denormalize only where measured performance needs it.

Full notes: [Denormalization](../../../../dbms-concepts/geeksforgeeks-notes/04-normalization/notes.md) (section "Denormalization"). The mini project below uses a trigger-maintained summary table and a materialized view – both are denormalization.

---
← [Database Design in DBMS](09-database-design-in-dbms.md) | [Section overview](README.md) · [Quick view](notes.md) | [Mini project: Real-Time Reporting Database](11-mini-project-real-time-reporting-database.md) →

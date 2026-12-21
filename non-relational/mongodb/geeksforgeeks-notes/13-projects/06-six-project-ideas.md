# Six Project Ideas
> Part of **MongoDB Projects** (GeeksforGeeks MongoDB tutorial, section 13). Notes are in my own words.

1. **Student result portal** — `students`, `courses`, `results`; aggregation for toppers per course, grade distribution with `$bucket`, a `$jsonSchema` validator on marks.
2. **URL shortener with analytics** — unique index on the short code, a `clicks` time-series collection, daily click charts with `$dateTrunc` + `$group`.
3. **Food-ordering backend** — menu embedded in restaurants, orders referencing customers, stock decrement + order insert in a **transaction**, order status via **change streams**.
4. **Expense tracker** — monthly totals per category, `Decimal128` for money, a TTL index for temporary import files.
5. **Nearby-places finder** — `2dsphere` index, `$near` / `$geoWithin` to find shops within 2 km, text search on names.
6. **Blog with comments and tags** — subset pattern (latest 5 comments embedded, all comments in a separate collection), tag cloud with `$unwind` + `$sortByCount`, full-text search.

---
← [Career Skills Summary](05-career-skills-summary.md) | [Section overview](README.md) · [Quick view](notes.md)

# Aggregation

GeeksforGeeks MongoDB tutorial — section 07. Notes are in my own words.

**Aggregation** means taking many documents and producing a **summary** or a **reshaped result** from them: totals, averages, counts, top-N lists, joined data, reports. In MongoDB this work is done **inside the database server**, so the application receives only the final answer.

What this section covers:

| Topic | Main idea |
|---|---|
| Aggregation in MongoDB | the three ways to aggregate, and the pipeline basics |
| Update with an aggregation pipeline | `updateMany(filter, [ stages ])` to compute new values |
| Pipeline stages | `$addFields`, `$set`, `$unset`, `$project`, `$count`, `$unwind`, `$limit`, `$sort`, `$sortByCount`, `$skip` |
| `$limit` and pipeline limits | top-N, pagination, optimisation tips |
| Aggregation commands | `aggregate()`, `mapReduce()`, single-purpose methods, accumulators |
| `$out` | save the result into a collection |
| `count()` | the old count method, and what to use now |
| `$group` | group documents and compute per-group values |
| `$lookup` | left outer join with another collection |
| `$first` | first value in each group |
| Map-Reduce | the old JavaScript way, and its pipeline replacement |
| Extra stages (my addition) | `$facet`, `$bucket`, `$merge`, `$setWindowFields`, more `$unwind` / `$project` / `$addFields` |
| Mini project (my addition) | a small sales-analytics report |

## Topics

- [x] The pipeline picture → [`01-the-pipeline-picture.md`](01-the-pipeline-picture.md)
- [x] Aggregation in MongoDB → [`02-aggregation-in-mongodb.md`](02-aggregation-in-mongodb.md)
- [x] Update with an Aggregation Pipeline → [`03-update-with-an-aggregation-pipeline.md`](03-update-with-an-aggregation-pipeline.md)
- [x] Aggregation Pipeline Stages → [`04-aggregation-pipeline-stages.md`](04-aggregation-pipeline-stages.md)
- [x] $limit and Pipeline Limits → [`05-limit-and-pipeline-limits.md`](05-limit-and-pipeline-limits.md)
- [x] Aggregation Commands → [`06-aggregation-commands.md`](06-aggregation-commands.md)
- [x] $out → [`07-out.md`](07-out.md)
- [x] count() Method → [`08-count-method.md`](08-count-method.md)
- [x] $group → [`09-group.md`](09-group.md)
- [x] $lookup → [`10-lookup.md`](10-lookup.md)
- [x] $first → [`11-first.md`](11-first.md)
- [x] Map-Reduce → [`12-map-reduce.md`](12-map-reduce.md)
- [x] Extra Stages (my addition) → [`13-extra-stages.md`](13-extra-stages.md)
- [x] Mini Project: Sales Analytics (my addition) → [`14-mini-project-sales-analytics.md`](14-mini-project-sales-analytics.md)

**Quick view / revision:** [`notes.md`](notes.md) — the whole section on one page, with practice questions.

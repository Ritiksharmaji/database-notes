# Hashed Sharding
> Part of **Replication and Sharding** (GeeksforGeeks MongoDB tutorial, section 10). Notes are in my own words.

**Hashed sharding** places documents using a **hash** of the shard key value instead of the value itself. Similar values (like 1001, 1002, 1003) get very different hashes, so they land on different shards.

Benefits:
- Data and queries spread **evenly**; no hotspots from skewed or **sequential** values.
- Better read and write performance at scale because the load is balanced.
- Data is still stored as **chunks**, spread across the shards.

```
 value:      1001        1002        1003        1004
   │           │           │           │           │
   ▼ hash()    ▼           ▼           ▼           ▼
 -8812…       4021…      -1290…       7733…
   │           │           │           │
 Shard C     Shard B     Shard A     Shard C      ← neighbours end up far apart
```

## The hashed shard key
- A hash function is applied to the shard key → data is spread evenly.
- Reads and writes are spread → fewer hotspots.
- Still, choosing the field matters a lot for balance and speed.
- First study your **access patterns**, **query types** and **data**.

### 1. Single-field hashed index
- The hash of **one** field is the shard key, e.g. `{ orderId: "hashed" }`.
- Spreads data evenly; great for **write-heavy** loads (especially with ever-increasing ids).
- Better write scaling and load balance.
- **Simple** to set up.
- **Weakness:** **range queries** (`$gt`, `$lt`) and **sorting** by the key cannot be targeted — they go to all shards, because the order is lost by hashing.

### 2. Compound hashed index
- **One** hashed field combined with one or more **normal** fields, e.g. `{ country: 1, customerId: "hashed" }` (supported since MongoDB 4.4 — my addition).
- Supports more complex, multi-condition queries (e.g. all orders of one country go to a known set of shards, while customers inside a country are spread by hash).
- Keeps related data balanced over the shards.
- **Careful:** if the non-hashed field has low cardinality or skewed values, the distribution can still become uneven.

## Implementing hashed sharding (example)
```javascript
// no-run
// connected to mongos
// Step 1: enable sharding and shard with a hashed key
sh.enableSharding("shop");
sh.shardCollection("shop.orders", { orderId: "hashed" });
// compound version (my addition):
// sh.shardCollection("shop.orders", { country: 1, orderId: "hashed" });

// Step 2: insert; mongos hashes orderId and picks the shard
use shop
db.orders.insertOne({ orderId: 50017, customer: "Ravi", amount: 820 });

// Step 3: equality on the shard key is targeted to one shard
db.orders.find({ orderId: 50017 });
// result: [ { _id: ObjectId('...'), orderId: 50017, customer: 'Ravi', amount: 820 } ]
```

The hashed index itself works on a normal server, so you can see what "hashing" looks like (my addition):
```javascript
db.orders.drop();
db.orders.createIndex({ orderId: "hashed" });
db.orders.insertMany([
  { _id: 1, orderId: 50017, customer: "Ravi" },
  { _id: 2, orderId: 50018, customer: "Neha" }
]);

// equality can use the hashed index
printjson(db.orders.find({ orderId: 50017 }, { _id: 0, customer: 1 }).toArray());
// result: [ { customer: 'Ravi' } ]
print(db.orders.find({ orderId: 50017 }).explain().queryPlanner.winningPlan.inputStage.stage);
// result: IXSCAN

// the hashed value stored in the index for 50017
print(convertShardKeyToHashed(50017));
// result: Long('-6428243442859305767')

// neighbouring values give far-apart hashes
print(convertShardKeyToHashed(50017).toString() !== convertShardKeyToHashed(50018).toString());
// result: true

// a range query cannot use the hashed index -> collection scan
print(db.orders.find({ orderId: { $gt: 50000 } }).explain().queryPlanner.winningPlan.stage);
// result: COLLSCAN
```

## Advantages of hashed sharding
- **Even distribution** — hashing spreads the data; no skewed load.
- **Predictable placement** — the same key value always hashes to the same value, so it always maps to the same chunk.
- **Write scalability** — inserts go to all shards, raising throughput.
- **Balanced read/write load** across the cluster.
- **Fewer hotspots** — sequential or skewed keys don't overload one shard.

## Hashed vs ranged sharding
| Point | Hashed | Ranged |
|---|---|---|
| How data is placed | by **hash** of the key | by **ranges** of key values |
| Balance | uniform, few hotspots | can be uneven if ranges/keys are poorly chosen |
| Strong at | **equality** lookups and **high-volume inserts** | **range** queries that match shard ranges |
| Range queries | weak — results spread over all shards | good — ordered data within shards |
| Flexibility for ranges | limited | more flexible |
| Management | simpler | more work to manage ranges |
| Best for | unpredictable access, write-heavy apps | frequent range or ordered reads |

## One line to remember
**Hash** the key to spread writes evenly; you pay with **untargeted range queries**.

---
← [Shard Keys](06-shard-keys.md) | [Section overview](README.md) · [Quick view](notes.md) | [Ranged Sharding](08-ranged-sharding.md) →

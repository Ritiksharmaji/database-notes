# Redis
> Part of **Popular NoSQL Databases** (GeeksforGeeks NoSQL tutorial, section 3). Notes are in my own words.

**Redis** (**RE**mote **DI**ctionary **S**erver) is an **in-memory data store** built for very fast data access.
- It supports many **data structures**: strings, hashes, lists, sets and more.
- It offers **persistence** (saving to disk), **key expiry** and **replication**.

## How Redis caching works
Redis keeps **frequently used data** in memory for a short time, so the app makes **fewer database queries** and answers faster.

Example: an online shop caches the details of popular products.
1. A customer asks for a product. The app **checks Redis first**.
2. If the data is there, return it at once: a **cache hit**.
3. If not, the app reads it from the main database: a **cache miss**.
4. The app **stores** that data in Redis (usually with an expiry) and returns it.

This is the **cache-aside** (lazy loading) pattern.

```text
            1. GET product:42
   App ---------------------------> Redis
    |  <--- 2. hit: return data ---   |
    |                                  |
    |  3. miss: read from DB           |
    +-----------> Database             |
    |  <--------- row                  |
    |  4. SET product:42 ... EX 600    |
    +--------------------------------->+
    returns data to the customer
```

### Cache-aside, simulated with MongoDB as the "cache" (my addition)
Here a `cache` collection with a **TTL index** plays Redis, and `products` plays the main database. (A TTL index deletes documents after a time; MongoDB's TTL monitor runs about once a minute, so it is coarser than Redis.)

```javascript
db.products.drop()
db.cache.drop()
db.products.insertOne({ _id: 42, name: "Scientific calculator", price: 950 })
db.cache.createIndex({ createdAt: 1 }, { expireAfterSeconds: 600 })   // like EX 600

function getProduct(id) {
  const hit = db.cache.findOne({ _id: "product:" + id })
  if (hit) { print("cache hit"); return hit.value }
  print("cache miss")
  const row = db.products.findOne({ _id: id })
  db.cache.insertOne({ _id: "product:" + id, value: row, createdAt: new Date() })
  return row
}

printjson(getProduct(42))
// result:
// cache miss
// { _id: 42, name: 'Scientific calculator', price: 950 }
printjson(getProduct(42))
// result:
// cache hit
// { _id: 42, name: 'Scientific calculator', price: 950 }
```

## Redis example in Python
Redis has client libraries for many languages. The basic steps in Python:

**Step 1: install and run Redis**, listening on `localhost`, port **6379**, then install the client:
```bash
# no-run (Redis is not installed here)
brew install redis        # macOS (Linux: apt install redis-server)
redis-server              # starts on port 6379
pip install redis         # Python client
```

**Step 2: the code** (my own values):
```python
# no-run (needs a Redis server)
import redis

r = redis.Redis(host="localhost", port=6379, db=0, decode_responses=True)

r.set("student", "Asha")                 # create
print("Stored:", r.get("student"))       # Stored: Asha

r.set("student", "Neha")                 # same key -> overwrite
print("Updated:", r.get("student"))      # Updated: Neha

r.set("otp:9876", "481516", ex=300)      # expires after 300 seconds
print("OTP:", r.get("otp:9876"))         # OTP: 481516

r.delete("student")
print("After delete:", r.get("student")) # After delete: None
```

What each call does:
| Call | Meaning |
|---|---|
| `redis.Redis(host, port, db=0, decode_responses=True)` | connect to the local server, database number 0, and return **strings** instead of raw bytes |
| `set(key, value)` | create **or update** a key |
| `get(key)` | read the value (`None` if missing) |
| `ex=300` | expire the key after **300 seconds** |
| `delete(key)` | remove the key |

The same in the `redis-cli` shell:
```bash
# no-run (redis-cli)
SET student "Asha"
GET student            # "Asha"
SET otp:9876 481516 EX 300
TTL otp:9876           # (integer) 300, counting down
DEL student
GET student            # (nil)
```

## Common Redis data structures
| Structure | Holds | Typical use | Example command (my addition) |
|---|---|---|---|
| **String** | text, number or binary data | caching, **counters** | `INCR views:article7` |
| **Hash** | field → value pairs under one key | **user profiles** | `HSET user:S1 name Asha city Pune` |
| **List** | ordered sequence | **queues** | `LPUSH jobs "email:42"` / `RPOP jobs` |
| **Set** | unique, unordered items | **membership** checks | `SADD course:C1 S1 S2` / `SISMEMBER course:C1 S1` |
| **Sorted set** | unique members ranked by a **score** | **leaderboards** | `ZADD quiz 91 Neha 82 Asha` / `ZREVRANGE quiz 0 2` |
| **Stream** | append-only log of event records | **event processing** | `XADD clicks * user S1 page /home` |

## Expiration and TTL
- **TTL (Time To Live)** = how long a key stays valid.
- When the time is up, the key **expires** and can no longer be read.
- Useful for **temporary sessions**, **OTPs** and **cached data**.

## Eviction policies
When Redis reaches its **memory limit** (`maxmemory`), it uses an **eviction policy** to free space:

| Policy | Removes |
|---|---|
| **LRU** (Least Recently Used) | keys not used for the longest time |
| **LFU** (Least Frequently Used) | keys used the fewest times |
| **Random** | random keys |
| **TTL-based** (`volatile-ttl`) | keys with expiry that will expire soonest |
| **noeviction** | nothing; instead **new writes are rejected** with an error |

(my addition) Real config names: `allkeys-lru`, `volatile-lru`, `allkeys-lfu`, `volatile-lfu`, `allkeys-random`, `volatile-random`, `volatile-ttl`, `noeviction`. "volatile" means "only keys that have an expiry".

## Why Redis is fast
1. **Data lives in RAM** (my addition: the biggest reason) and uses **optimised data structures**.
2. Commands run **mostly on a single thread**, so there is no locking or synchronisation cost.
3. **Pipelining** sends many commands in one batch, saving network round trips.

## Persistence
Redis can rebuild its data after a restart in two ways:

| Method | How | Trade-off (my addition) |
|---|---|---|
| **RDB** (Redis Database) | saves **point-in-time snapshots** of all data to disk | compact, fast restart, but you lose writes since the last snapshot |
| **AOF** (Append Only File) | **logs every write**; replays the log on restart | loses little or nothing, but the file is bigger |

You can use **one, the other, or both**, depending on how much data loss is acceptable.

```text
   RAM (live data)
     |          \
     | every N   \ every write
     | minutes    \
     v             v
  dump.rdb     appendonly.aof
  (snapshot)   (write log)
```

## Real-world uses
- **E-commerce**: cache product info, manage **shopping carts**.
- **Social media**: notifications, like/view **counters**, live activity.
- **Gaming**: **leaderboards** and **matchmaking queues**.

## Limitations
1. **RAM is expensive** for very large data sets.
2. **Bad cache invalidation** can serve **stale** (old) data.
3. **Data loss is possible**, depending on the persistence and replication settings.
4. **No complex relational queries or joins**.

**One line to remember:** Redis is an in-memory key-value server with rich data types, used mostly as a cache, session store, counter and leaderboard.

---
← [Apache Cassandra](02-apache-cassandra.md) | [Section overview](README.md) · [Quick view](notes.md) | [CouchDB](04-couchdb.md) →

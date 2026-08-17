# Distributed Cache (like Redis)

---

## 1. Problem

Application databases cannot serve every request at sub-millisecond latency. Without a caching layer, distributed systems at scale hit fundamental walls:

- **Database read throughput:** A single PostgreSQL instance handles ~10,000–50,000 reads/second. At millions of RPS, every request hitting the DB is impossible. The DB becomes the bottleneck for the entire system.
- **DB latency is too high:** A DB query involves disk I/O, query parsing, and network round-trip — typically 1–10ms. For user-facing requests requiring < 1ms response, this is 10–100× too slow.
- **Repeated computation:** Session lookups, user profile fetches, feed counts — the same data is fetched thousands of times per second. Without caching, the DB re-executes the same queries in a tight loop.
- **Hot keys / hotspot data:** Popular content (trending articles, viral posts) is read millions of times per minute. A single DB row becomes a hotspot that no amount of replication resolves.
- **Horizontal scaling without state sharing:** Stateless app servers need a shared place to store session data, rate limit counters, and distributed locks. Individual server memory cannot be shared.
- **Memory is finite, keys can be unbounded:** A cache that accepts unlimited keys will exhaust memory and crash. Eviction policy is not optional — it determines which data stays warm and which gets ejected.
- **Durability vs performance tension:** A pure in-memory cache loses all data on restart. A fully durable cache that flushes every write to disk is too slow. The trade-off between durability, latency, and data loss must be explicit.
- **Single-node capacity limit:** One cache node has bounded memory. Horizontally scaling a cache means distributing keys across nodes without requiring a central lookup — consistent hashing or a slot-based scheme is required.

---

## 2. Solutions

### Solution A — Core In-Memory Data Structures

The cache is a hash table mapping string keys to values. Redis extends this with richer types that avoid client-side aggregation:

```
"user:42"       → Hash map  { name: "Alice", email: "alice@..." }
"session:abc"   → String    "user_42"
"counter:views" → String    "100342"   (atomic INCR)
"cart:42"       → List      ["item1", "item2", "item3"]
"online_users"  → Set       {"user:1", "user:42", "user:77"}
"leaderboard"   → Sorted Set [(100, "alice"), (90, "bob")]   (ZADD / ZREVRANGE)
```

**Internal encoding (memory optimization):**

| Logical Type | Small (few elements) | Large (many elements) |
|-------------|---------------------|----------------------|
| Hash | ziplist (compact array) | hashtable |
| List | quicklist (linked list of ziplists) | — |
| Set (all integers) | intset | hashtable |
| Sorted Set | ziplist | skiplist + hashtable |

Small structures use compact encodings that save memory — most real-world keys are small.

### Solution B — TTL and Key Expiry

Two complementary strategies run simultaneously:

**Passive (lazy) expiry:** On every `GET`, check `expires_at`; if expired, delete and return null. Zero scanning overhead; expired keys persist until accessed.

**Active expiry:** Background task runs every 100ms, samples 20 random keys with TTLs, deletes expired ones. Repeats until < 25% of sampled keys are expired.

```python
# Every 100ms (simplified Redis active expiry):
for _ in range(20):
    key = random_key_with_ttl()
    if is_expired(key):
        delete(key)
# If > 25% expired: repeat immediately (burst mode)
```

Combining both ensures expired keys don't accumulate while keeping CPU overhead low.

### Solution C — Eviction Policies

When memory is full and a new key must be stored:

| Policy | Behavior | Use When |
|--------|---------|---------|
| `noeviction` | Return error on writes | Cache must not silently drop data |
| `allkeys-lru` | Evict least recently used (all keys) | Pure cache — evict cold data |
| `volatile-lru` | LRU eviction from TTL-set keys only | Mix of cache and persistent keys |
| `allkeys-lfu` | Evict least frequently used (all keys) | Skewed access patterns (hot keys) |
| `volatile-ttl` | Evict key with shortest remaining TTL | Session cache |
| `allkeys-random` | Evict a random key | Uniform access distribution |

**LRU approximation:** True LRU requires a linked list scan over all keys — expensive. Redis instead samples N random keys (configurable, default 5) and evicts the least recently used among the sample. Close enough in practice; tunable via `maxmemory-samples`.

### Solution D — Persistence

**RDB (Snapshot):** Fork process, child serializes full dataset to binary file atomically.

```
save 900 1       # snapshot if ≥1 key changed in 15 minutes
save 60 10000    # snapshot if ≥10,000 keys changed in 60 seconds
```

Pros: Fast restarts (load single file), compact file, point-in-time backup.  
Cons: Data loss between snapshots; fork is expensive on large datasets (copy-on-write pages).

**AOF (Append-Only File):** Log every write command. Replay on restart.

```
fsync: always    # max durability, max latency (every write synced to disk)
fsync: everysec  # at most 1 second data loss  (recommended)
fsync: no        # OS decides; fastest; most data loss risk
```

AOF rewrite (compaction): periodically replay state and write minimal command set, discarding redundant operations (SET then DEL reduces to nothing).

Pros: Better durability than RDB.  
Cons: Larger files; slower restart (replay entire log).

**Production recommendation:** Enable both — RDB for fast restarts and backup; AOF `everysec` for durability. Redis uses AOF on restart if it exists, falls back to RDB.

### Solution E — Replication (High Availability)

**Master-Replica:**

```
Write  → Master ──replication stream──> Replica 1
                                     → Replica 2
Read   → Any Replica (or Master for strong consistency)
```

Replication is asynchronous — master acks write before replica confirms. Replica may lag by milliseconds.

**Sentinel (automatic failover):**

```
Sentinel 1 \
Sentinel 2  ─→ Monitor master; vote for failover (quorum: 2 of 3)
Sentinel 3 /

Master fails:
  → Sentinels agree: master is down
  → Elect best replica (highest replication offset)
  → Reconfigure replicas to follow new master
  → Notify clients of new master address
```

Clients connect to Sentinel, not master directly. Sentinel returns current master address.

### Solution F — Redis Cluster (Horizontal Scale)

**Hash slots:** 16,384 slots total. Each key maps to a slot: `slot = CRC16(key) % 16384`.

```
Node 1 (master): slots    0–5460   + Replica 1a, 1b
Node 2 (master): slots 5461–10922  + Replica 2a, 2b
Node 3 (master): slots 10923–16383 + Replica 3a, 3b
```

**Cluster-aware client:**
```python
slot = crc16(key) % 16384
node = slot_to_node_map[slot]
connection = pool.get_connection(node)
result = connection.get(key)
# On MOVED error: update local slot map, retry on correct node
```

**Resharding (adding a node):** Move slots from existing nodes to the new node. During migration, keys in a moving slot exist on both nodes; `MIGRATING` / `IMPORTING` states handle in-flight requests transparently.

---

## 3. Trade-offs

| Decision | Benefit | Risk |
|----------|---------|------|
| In-memory only | Sub-millisecond latency | Full data loss on restart without persistence |
| RDB snapshots | Fast restart; compact backup | Data loss equal to snapshot interval |
| AOF `everysec` | At most 1-second data loss | Larger files; slower restart |
| AOF `always` | Zero data loss | Each write waits for fsync; 10× slower |
| Sentinel HA | Automatic failover without manual ops | Split-brain possible during network partition; false failovers |
| Redis Cluster | Horizontal scale; petabyte capacity | No cross-slot transactions; multi-key ops restricted to same slot |
| Hash slots vs consistent hashing | Explicit ownership; easy verification | Fixed slot count (16,384) limits cluster granularity |
| Async replication | High write throughput | Replica may lag; data loss on master failure before replication |
| LRU approximation (sampling) | O(1) eviction decision | Not true LRU; some less-optimal evictions |

**Sentinel vs Cluster:**
- **Sentinel:** HA for a single master with replicas. Failover is automatic, but capacity is bounded by one master's memory.
- **Cluster:** Horizontal scaling across many masters. Required when data exceeds one server's memory.

**Redis Cluster consistency (AP by default):**
- Writes acked before replication to replicas
- On network partition: both sides may accept writes (split-brain)
- `min-replicas-to-write` forces replica acknowledgment before ack (more CP, lower availability)

---

## 4. Best Industrial Approach

**Twitter:** Uses Redis heavily for timeline caches (pre-built feeds as sorted sets), session storage, and rate limiting counters. Twemproxy (their Redis proxy) shards across many Redis nodes — replaced by Redis Cluster in newer deployments.

**GitHub:** Uses Redis for caching Rails fragment caches, session data, and pub/sub for real-time notifications (Action Cable).

**Stripe:** Redis for idempotency key storage with TTL-based eviction. Each payment API call stores its idempotency key in Redis; duplicates return cached results.

**Production configuration:**

| Concern | Configuration | Reason |
|---------|--------------|--------|
| Persistence | AOF `everysec` + RDB `save 60 10000` | Balance durability and performance |
| Eviction | `allkeys-lru` (pure cache) or `volatile-lru` (mixed) | Evict cold data before exhausting memory |
| Memory | Set `maxmemory` to 75% of available RAM | Leave headroom for AOF rewrite, fork overhead |
| HA | Redis Sentinel (3 sentinels, quorum = 2) | Automatic failover without manual intervention |
| Scale-out | Redis Cluster (3+ masters, 1+ replica each) | When data exceeds single-node memory |
| LRU samples | `maxmemory-samples 10` | Better LRU accuracy at minimal CPU cost |
| Slow log | `slowlog-log-slower-than 1000` | Alert on commands taking > 1ms |

**Managed services — when to use:**

| Service | Use When |
|---------|---------|
| AWS ElastiCache (Redis) | AWS-native apps; managed patching, failover, backup |
| Google Cloud Memorystore | GCP workloads; Valkey/Redis compatible |
| Azure Cache for Redis | Azure-native; enterprise tiers with geo-replication |
| Self-hosted Redis Cluster | Need Redis Cluster Mode, custom plugins, or data residency control |

**Scalability playbook:**
1. Start with a single Redis node + AOF `everysec` — handles most production loads
2. Add Sentinel when downtime on node failure is unacceptable — 3 sentinels, quorum 2
3. Add Redis Cluster when data exceeds one node's RAM or write throughput exceeds one master
4. Use pipelining and multi/exec for batch operations — reduces round trips by 10–100×
5. Use hash tags `{user_id}` to co-locate related keys on the same slot — enables multi-key atomic operations in Cluster mode
6. Monitor `keyspace_hits` / `keyspace_misses` ratio — target > 90% hit rate; tune `maxmemory-samples` and TTLs if below

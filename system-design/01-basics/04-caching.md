# Caching

---

## 1. Problem

Every database query or computation has a cost — latency, CPU, I/O. Without caching:

- **Repeated identical reads hammer the database** — a product page loaded 1M times runs 1M identical DB queries.
- **Latency is bounded by the slowest component** — a 50ms DB round-trip dominates response time even when the app logic is 1ms.
- **Database becomes the single chokepoint** — all traffic funnels through one system under full load.
- **Expensive recomputation** — aggregations, report generation, recommendation scores recalculated on every request.
- **Thundering herd on cold start** — all servers start cold after a deploy; every request misses cache and floods the DB simultaneously.

---

## 2. Solutions

### Solution A — Cache-Aside (Lazy Loading)
Application code manages the cache explicitly: check cache → on miss, read from DB → populate cache.

```python
def get_user(user_id):
    user = cache.get(f"user:{user_id}")
    if user is None:                             # cache miss
        user = db.query("SELECT * FROM users WHERE id=?", user_id)
        cache.set(f"user:{user_id}", user, ttl=3600)
    return user
```

Only data that is actually requested gets cached. Cache starts empty and warms organically.

### Solution B — Write-Through
Every write goes to cache AND database in the same operation. Cache is always consistent.

```
Write → Cache (sync) → DB (sync) → Ack
Read  → Cache hit → return (always fresh)
```

### Solution C — Write-Back (Write-Behind)
Write only to cache; asynchronously flush to database later.

```
Write → Cache (sync, fast) → Ack immediately
                    ↓ async
                   DB (eventual)
```

### Solution D — Write-Around
Write directly to DB, bypassing cache. Cache is populated only on subsequent reads.

### Eviction Policies

| Policy | Evicts | Best For |
|--------|--------|---------|
| LRU | Least recently accessed | Most workloads — temporal locality |
| LFU | Least frequently accessed | Stable hot data that is accessed in bursts |
| TTL | Entries past their expiry | Time-sensitive data (sessions, rate limits) |
| Random | Random entry | Large caches where tracking overhead matters |

### Handling Critical Failure Modes

**Cache Stampede** — Many requests miss the same expired key simultaneously, all hitting DB.
- Fix: Mutex lock (only one request fetches; others wait), or probabilistic early recomputation before TTL expires.

**Cache Avalanche** — Mass expiry of many keys at the same time spikes DB load.
- Fix: Add jitter to TTL: `ttl = base + random(0, spread)`.

**Cache Penetration** — Requests for keys that don't exist in cache or DB (e.g., `user:-1`). Every request hits DB.
- Fix: Cache null results with a short TTL, or use a Bloom filter as a gate.

---

## 3. Trade-offs

| Strategy | Consistency | Write Speed | Complexity | Data Loss Risk |
|----------|-------------|-------------|------------|----------------|
| Cache-Aside | Eventual | Normal DB speed | Low | None (DB is source) |
| Write-Through | Strong | Slower (two writes) | Low | None |
| Write-Back | Eventual | Very fast | Medium | Yes (if cache crashes before flush) |
| Write-Around | Eventual | Normal | Low | None (first read is always a miss) |

**The fundamental tension:** Caching improves read performance but creates consistency risk. Every caching decision is really a decision about how much staleness is acceptable.

| Redis | Memcached |
|-------|-----------|
| Rich data structures (lists, sorted sets, hashes, streams) | Strings only |
| Persistence (RDB + AOF) | No persistence |
| Clustering + replication built-in | Client-side sharding only |
| Pub/Sub, Lua scripting | None |
| Slightly more memory overhead | Slightly more memory-efficient |

**Choose Redis** for almost everything new. Memcached only makes sense for pure high-throughput string caching on a very large existing fleet.

---

## 4. Best Industrial Approach

**Cache-aside is the universal pattern.** Used by Netflix, Airbnb, Uber, and essentially every large-scale web system. It is simple, safe (DB is always authoritative), and lets the cache warm naturally.

**Redis is the industrial-standard cache layer.** ElastiCache for Redis (AWS) or Memorystore (GCP) provide managed, clustered Redis with automatic failover.

**Multi-layer caching in production:**
```
L1: In-process cache (Guava/Caffeine in Java, functools.lru_cache in Python)
    → nanosecond lookup, tiny capacity, per-instance
L2: Redis Cluster (ElastiCache)
    → < 1ms lookup, gigabytes of capacity, shared across all app servers
L3: CDN (CloudFront, Cloudflare)
    → global edge cache for HTTP responses and static assets
L4: Database read replicas
    → buffer pool caches hot pages in memory
```

**Cache invalidation at scale:** Stripe and other fintechs use event-driven invalidation — when a DB record changes, an event triggers cache key deletion across all relevant cache keys. More reliable than TTL alone for financial data.

**Snowflake pattern:** Keys include version or content hash for immutable caching with guaranteed freshness: `product:42:v7` — when product changes, bump version; old key expires naturally.

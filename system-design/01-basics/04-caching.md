# Caching

## Why Cache?

Caching stores copies of frequently accessed data in fast storage (memory) to reduce latency and backend load. The core trade-off: **speed vs. consistency**.

```
Without cache:  Client → App → Database (10–50ms per query)
With cache:     Client → App → Cache    (< 1ms for cache hit)
                                ↓ miss
                            Database
```

**Key metric**: **Cache hit rate** = hits / (hits + misses). Aim for > 90% for effective caching.

## Cache Hit, Miss, and Eviction

- **Cache Hit**: Data found in cache. Serve directly — fast.
- **Cache Miss**: Data not in cache. Fetch from source, optionally store in cache.
- **Cache Eviction**: Removal of entries to make room for new ones (when cache is full).
- **Cache Invalidation**: Deliberately removing or updating stale entries.

## Eviction Policies

### LRU (Least Recently Used) — Most Common
Evict the entry that hasn't been accessed the longest.

```
Cache capacity: 3
Access: A, B, C, D (evicts A), A (evicts B), E (evicts C)
```
Good for temporal locality — recently used items are likely to be used again.

### LFU (Least Frequently Used)
Evict the entry accessed the fewest times. Tracks access frequency.  
Good for stable hot data; can keep stale popular items too long.

### FIFO (First In, First Out)
Evict in the order items were added. Simple, but ignores access patterns.

### Random Replacement
Evict a random entry. Surprisingly effective; no overhead of tracking.

### TTL (Time To Live)
Entries expire after a set time regardless of access patterns. Not an eviction policy per se, but pairs with any of the above.

## Write Strategies

### Write-Through
Write to cache and database simultaneously. Every write goes to both.

```
Client → Cache (write) → Database (write)
         Cache (read) ← Cache hit
```

**Pros**: Cache always consistent with DB  
**Cons**: Write latency = DB latency; no write performance benefit

### Write-Back (Write-Behind)
Write only to cache; asynchronously flush to database later.

```
Client → Cache (write)
                ↓ async
            Database
```

**Pros**: Very fast writes  
**Cons**: Risk of data loss if cache dies before flush; complexity

### Write-Around
Write directly to database, bypassing cache. Cache populated on read miss.

```
Client → Database (write)
Client → Cache miss → Database (read) → Cache (populate)
```

**Pros**: Avoids caching write-heavy data that's rarely read  
**Cons**: First read after write is always a miss

## Cache Placement

### Client-Side Cache
Browser cache, mobile app cache. Reduces network calls entirely.  
Controlled via HTTP headers: `Cache-Control`, `ETag`, `Last-Modified`.

### CDN Cache
Edge caches for static assets: images, JS, CSS, video. Reduces origin server load and user latency.

### Application-Level Cache
In-process (e.g., Guava Cache in Java, in-memory dict in Python) or remote (Redis, Memcached).

### Database Cache
Query result cache (MySQL Query Cache, PostgreSQL's shared buffers), buffer pool for hot pages.

## Redis vs Memcached

| Feature | Redis | Memcached |
|---------|-------|-----------|
| Data structures | Rich (strings, lists, sets, sorted sets, hashes, streams) | Simple key-value (strings only) |
| Persistence | Yes (RDB snapshots, AOF log) | No |
| Replication | Yes (master-replica) | No native support |
| Clustering | Yes (Redis Cluster) | Client-side sharding |
| Pub/Sub | Yes | No |
| Lua scripting | Yes | No |
| Multi-threading | Single-threaded (I/O on multiple threads in v6+) | Multi-threaded |
| Use when | Rich data types, persistence needed, pub/sub | Simple caching, max throughput |

## Cache Invalidation Strategies

Phil Karlton: *"There are only two hard things in Computer Science: cache invalidation and naming things."*

### TTL-Based
Set expiry on every cached item. Simple; acceptable staleness depends on TTL.

### Event-Driven Invalidation
When data changes, publish an event. Cache listener invalidates or updates the entry.

```
DB write → "user:123 updated" event → Cache invalidate user:123
```

### Write-Through (as above)
Update cache on every DB write. Keeps cache consistent.

### Cache-Aside (Lazy Loading)
Application code: check cache → miss → read DB → populate cache.

```python
def get_user(user_id):
    user = cache.get(f"user:{user_id}")
    if user is None:
        user = db.query("SELECT * FROM users WHERE id = ?", user_id)
        cache.set(f"user:{user_id}", user, ttl=3600)
    return user
```
Most common pattern. Cache only what's actually requested.

## Problems and Solutions

### Cache Stampede (Thundering Herd)
**Problem**: Cache entry expires; many concurrent requests all miss and hit DB simultaneously.

**Solutions**:
- **Mutex/Lock**: Only one request fetches from DB; others wait for cache to populate
- **Probabilistic Early Expiration**: Start refreshing before TTL expires
- **Stale-While-Revalidate**: Serve stale data while refreshing in background

### Cache Penetration
**Problem**: Requests for keys that don't exist in cache or DB (e.g., `user:-1`). Every request hits DB.

**Solutions**:
- Cache null results with a short TTL
- **Bloom filter**: Probabilistic data structure to check if a key possibly exists before querying DB

### Cache Avalanche
**Problem**: Many cache entries expire at the same time → massive DB load spike.

**Solutions**:
- Add jitter to TTL values: `TTL = base_ttl + random(0, jitter)`
- Pre-warm cache on startup
- Circuit breaker on DB to shed load

## Cache Hierarchy (Multi-Level)

```
L1: In-process cache (nanoseconds, tiny)
L2: Redis / Memcached (< 1ms, medium size)
L3: CDN (network hop, large, for static content)
L4: Database (10–50ms, source of truth)
```

## Interview Tips

- Always ask: what's the acceptable staleness? This determines your eviction/invalidation strategy.
- Cache-aside is the most common pattern — describe it fluently.
- Mention cache stampede proactively; it's a common failure mode that interviewers look for.
- Redis sorted sets are used for leaderboards; Redis lists for job queues; Redis sets for unique visitors — know specific data structures.
- For high-read, low-write scenarios: cache everything. For high-write scenarios: be careful about write-through overhead.

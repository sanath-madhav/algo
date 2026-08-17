# URL Shortener (like bit.ly)

---

## 1. Problem

Building a URL shortener at scale surfaces several hard problems:

- **Short code uniqueness at scale:** Generating billions of non-colliding short codes without a central bottleneck is non-trivial. Hash-based approaches produce collisions; sequential IDs are predictable and reveal usage volume.
- **Redirect latency is user-visible:** Every click on a short URL is a blocking redirect. A 500ms redirect feels broken. At 116,000 redirects/second, serving from a database is impossible.
- **Write/read ratio mismatch:** Reads outnumber writes 100:1. Optimizing for writes hurts reads and vice versa. The two paths must be separated.
- **Analytics without slowing the redirect:** Recording click events (referrer, geography, device) synchronously on each redirect would add hundreds of milliseconds to the critical path.
- **Expiry and cleanup at scale:** Hundreds of millions of URLs with optional expiry dates require efficient cleanup — neither full table scans nor per-row checks work at this scale.
- **Global availability:** Users in Tokyo clicking a link shortened in New York should not feel a 200ms RTT. GeoDNS and regional replication are required.
- **Capacity is large:** 100M new URLs/day × 200 bytes × 5 years = 36 TB of data. Storage and DB sharding must be planned.

---

## 2. Solutions

### Solution A — Short Code Generation

**Option 1: Base62 Encoding of Auto-Increment ID**

Encode the database's auto-incrementing ID in base62 (`[0-9a-zA-Z]`).

```
ID = 12345678
Base62(12345678) = "5QLR5"  →  5 characters
62⁶ = 56 billion unique codes with 6 characters
```

Pros: Simple, no collision, sequential DB queries possible.  
Cons: Predictable/guessable, reveals usage volume, auto-increment creates a write bottleneck at scale.

**Option 2: Hash-Based (MD5/SHA1 truncated)**

Hash the long URL, take the first 7 base62 characters.

```
MD5("https://example.com/very/long/url") → "1a2b3c4d..."
base62(1a2b3c4d) → "7xKpQ3R"
```

Collision handling: if code exists for a different URL, append a counter and re-hash.  
Pros: Same URL always yields same code (deduplication).  
Cons: Collision handling adds complexity, hash computation per request.

**Option 3: Pre-generated Key Pool (Recommended)**

A Key Generation Service (KGS) pre-generates random unique 6-char codes offline and stores them in a `keys_available` table. URL shortening atomically moves a key from available to used.

```
keys_available: [abc123, xyz789, p3q7r2, ...]
keys_used:      { abc123 → "https://long.url/..." }
```

KGS instances each hold a batch of 1000 keys in memory. If a KGS crashes, that batch is lost — acceptable given 56B total keys.

### Solution B — System Architecture

```
Client ──────────> Load Balancer (L7)
                        │
         ┌──────────────┼──────────────┐
         ↓              ↓              ↓
    Write Path      Read Path      Analytics
   (Shortening)    (Redirect)
         │              │
  ┌──────▼──────┐  ┌────▼──────┐  ┌──────────────┐
  │ URL Service │  │   Redis   │  │ Analytics Svc│
  │(gets key    │  │  Cache    │  │(async, Kafka)│
  │  from KGS,  │  └────┬──────┘  └──────────────┘
  │  stores URL)│       │ miss
  └──────┬──────┘  ┌────▼──────┐
         └─────────> DB Cluster │
                    │(PostgreSQL│
                    └───────────┘
```

### Solution C — Redirect Flow (Critical Path)

```
1. Client: GET /abc123
2. Load Balancer → URL Read Service
3. Check Redis cache for key "abc123"
4a. HIT:  return 302 immediately  (<10ms)
4b. MISS: query DB, return 302, populate cache async, publish event to Kafka
5. Kafka → Analytics Service increments counts async
```

**301 vs 302:**
- `301 Permanent` — browser caches redirect; future clicks skip shortener. No analytics.
- `302 Temporary` — browser always hits shortener. Full per-click analytics. **Use 302 when analytics matter.**

### Solution D — Database Schema

```sql
CREATE TABLE urls (
    short_code   VARCHAR(8) PRIMARY KEY,
    long_url     TEXT NOT NULL,
    user_id      BIGINT,
    created_at   TIMESTAMP DEFAULT NOW(),
    expires_at   TIMESTAMP,
    click_count  BIGINT DEFAULT 0
);

CREATE INDEX idx_urls_expires_at ON urls(expires_at);

CREATE TABLE key_pool (
    short_code   VARCHAR(8) PRIMARY KEY,
    used         BOOLEAN DEFAULT FALSE
);
```

### Solution E — Analytics (Async)

Never increment `click_count` synchronously on the redirect path — it's a write to a hot row at 116K RPS.

```
On redirect: publish event to Kafka (non-blocking, < 1ms)
Kafka consumer: aggregate counts in stream processor (Flink)
Every 60s: flush batch counts to DB / ClickHouse
```

### Solution F — Expiry Cleanup

Two strategies:
- **Lazy deletion:** Check `expires_at` at redirect time; return 404 if expired. Zero background load; stale rows persist.
- **Batch cleanup:** Background job runs `DELETE FROM urls WHERE expires_at < NOW()` in small batches (avoid table lock).

---

## 3. Trade-offs

| Approach | Benefit | Risk |
|----------|---------|------|
| Base62 auto-increment ID | Simple, no collision | Predictable URLs; sequential write bottleneck |
| Hash-based generation | Deduplication of same URL | Collision handling complexity; hash overhead |
| Pre-generated key pool (KGS) | Random, collision-free, fast | Extra service to maintain; small key loss on crash |
| 302 redirect | Per-click analytics | Every redirect hits server; higher load |
| 301 redirect | Browser caches; zero repeat load | No analytics after first click |
| Sync click_count increment | Immediate consistency | Write to hot row; DB bottleneck at 116K RPS |
| Async Kafka analytics | Non-blocking redirect path | Eventual consistency; small count lag |
| Lazy expiry | Zero background load | Expired keys linger in DB |
| Batch delete expiry | Clean DB | Background job competes with live traffic |

**Capacity math:**
- Writes: 100M/day = 1,160 writes/second
- Reads: 10B redirects/day = 116,000 requests/second
- Storage: 100M × 200 bytes × 365 × 5 = **36 TB** over 5 years
- Cache: Top 20% URLs handle 80% of traffic → 400 GB Redis covers peak load

---

## 4. Best Industrial Approach

**bit.ly** — the canonical URL shortener. Uses a combination of pre-generated keys and Redis for sub-10ms redirects. Stores click events in a dedicated analytics pipeline separate from the redirect path.

**Production stack:**

| Component | Tool | Why |
|-----------|------|-----|
| Key generation | Pre-generated pool (KGS) | Collision-free, random, no write-time computation |
| Redirect cache | Redis Cluster | Sub-millisecond lookups; handles 100K+ RPS |
| Primary database | PostgreSQL (sharded by short_code hash) | Durable, consistent, ACID for writes |
| Analytics pipeline | Kafka + Flink + ClickHouse | Async ingestion, real-time aggregation, OLAP queries |
| CDN | CloudFront / Fastly | Cache permanent redirects at edge (301s only) |
| Global routing | GeoDNS (Route 53 latency-based) | Route Tokyo users to Tokyo PoP |
| Expiry cleanup | Partitioned deletes (range by expires_at) | Avoid full-table scan; drop expired partitions |

**Scalability playbook:**
1. Cache handles 80%+ of reads — size Redis accordingly (400 GB for top URLs)
2. DB shards by short_code hash — even write distribution across shards
3. KGS pre-generates 500M+ keys offline; vended to URL services in 1000-key batches
4. Analytics is a completely separate write path — redirect latency is never sacrificed for counting clicks
5. Deploy in 3+ regions; replicate DB with active-passive; use 302 for analytics, 301 only for "permanent" branded links

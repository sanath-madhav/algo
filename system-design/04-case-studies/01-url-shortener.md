# Case Study: Design a URL Shortener (like bit.ly)

## Step 1: Requirements Clarification

### Functional Requirements
- Given a long URL, generate a short URL (e.g., `https://short.ly/abc123`)
- Redirect short URL to original long URL
- Custom aliases (optional): user can specify the short code
- Link expiry (optional): short URLs expire after a configured period
- Analytics: click count, referrer, geography (optional)

### Non-Functional Requirements
- **High availability**: Service must be up 99.99%
- **Low latency**: Redirection < 10ms (users are waiting on every redirect)
- **High read throughput**: Reads >> Writes (100:1 ratio typical)
- **Durability**: Short URLs must not be lost
- **Scale**: 100M URLs shortened per day; 10B redirects per day

## Step 2: Capacity Estimation

### Write (URL shortening)
- 100M new URLs/day = ~1,160 writes/second
- Average long URL size: 100 bytes
- Storage per URL: 100 bytes (long URL) + 10 bytes (short code) + metadata ≈ 200 bytes
- Daily storage: 100M × 200 bytes = 20 GB/day
- 5 years: 20 GB × 365 × 5 = **36 TB**

### Read (Redirects)
- 100:1 read:write ratio → 10B redirects/day
- 10B / 86,400s = **~116,000 requests/second** peak
- Cache 20% of most popular URLs → 80% of traffic served from cache
- Cache size: 10B × 20% × 200 bytes = **400 GB/day** (fit top URLs in memory)

## Step 3: API Design

```
POST /api/shorten
Request:  { "long_url": "https://...", "custom_alias": "mylink", "expires_in": 86400 }
Response: { "short_url": "https://short.ly/abc123", "expires_at": "..." }

GET /{short_code}
Response: 302 Redirect → long URL
          (or 301 if permanent — but 302 allows analytics per-request)

GET /api/analytics/{short_code}
Response: { "clicks": 1234, "unique_visitors": 890, "top_countries": [...] }

DELETE /api/links/{short_code}
Response: 204 No Content
```

**301 vs 302 Redirect**:
- `301 Permanent`: Browser caches redirect; future clicks skip the shortener. Lower server load; no analytics.
- `302 Temporary`: Browser always hits the shortener. Full analytics; higher load.
- Choose **302** if analytics matter (most cases).

## Step 4: Short Code Generation

### Option 1: Base62 Encoding of Auto-Increment ID

Use auto-incrementing database ID. Encode in base62 (`[0-9a-zA-Z]`).

```
ID = 12345678
Base62(12345678) = "5QLR5"  → 5 characters
```

6 characters of base62 = 62⁶ = **56 billion** unique codes. Enough.

**Pros**: Simple; no collision; sequential (can range query)  
**Cons**: Predictable/guessable URLs; auto-increment bottleneck at scale; reveals usage volume

### Option 2: Hash-Based (MD5/SHA1, truncated)

Hash the long URL. Take first 7 characters of base62-encoded hash.

```
MD5("https://example.com/very/long/url") → "1a2b3c4d..."
base62(1a2b3c4d) → "7xKpQ3R"
```

**Collision handling**: If the generated code exists (different URL), append counter and re-hash.

**Pros**: Not predictable; same long URL always gives same short code (deduplication)  
**Cons**: Collision handling adds complexity; longer hash computation

### Option 3: Pre-generated Key Pool (Recommended at Scale)

**Key Generation Service (KGS)**: Offline process pre-generates random unique 6-char codes and stores them in a "keys_available" table. When a URL is shortened, atomically move a key from "available" to "used."

```
keys_available: [abc123, xyz789, p3q7r2, ...]
keys_used:      {abc123: "https://...", xyz789: "https://..."}
```

**Pros**: No collision; fast; no computation at request time; keys are random  
**Cons**: KGS is another service to maintain; need to pre-generate keys

**KGS is stateless**: Multiple KGS instances can each hold a batch of keys in memory (e.g., 1000 keys). If KGS crashes, that batch is lost — acceptable (56B keys, losing 1000 is fine).

## Step 5: System Architecture

```
                    ┌─────────────────────────────────────┐
Client ──────────> │         Load Balancer (L7)           │
                    └──────────────┬──────────────────────┘
                                   │
              ┌────────────────────┼────────────────────┐
              ↓                    ↓                    ↓
         Write Path           Read Path             Analytics
         (Shortening)         (Redirect)
              │                    │                    │
    ┌─────────▼──────────┐  ┌──────▼───────┐  ┌───────▼────────┐
    │   URL Service      │  │ Redis Cache  │  │ Analytics Svc  │
    │  (validates URL,   │  │ (short→long) │  │ (async via     │
    │   gets key from    │  └──────┬───────┘  │  Kafka)        │
    │   KGS, stores)     │         │ miss      └────────────────┘
    └──────────┬─────────┘  ┌──────▼───────┐
               │             │  DB Cluster  │
               └────────────>│ (PostgreSQL) │
                              └──────────────┘

  KGS (Key Gen Service):
    Pre-generates base62 keys → stores in keys_available table
    URL Service requests a key batch → atomically marks as used
```

## Step 6: Database Schema

```sql
-- Main URL table
CREATE TABLE urls (
    short_code   VARCHAR(8) PRIMARY KEY,
    long_url     TEXT NOT NULL,
    user_id      BIGINT,
    created_at   TIMESTAMP DEFAULT NOW(),
    expires_at   TIMESTAMP,
    click_count  BIGINT DEFAULT 0
);

CREATE INDEX idx_urls_user_id ON urls(user_id);
CREATE INDEX idx_urls_expires_at ON urls(expires_at);

-- Pre-generated keys (used by KGS)
CREATE TABLE key_pool (
    short_code   VARCHAR(8) PRIMARY KEY,
    used         BOOLEAN DEFAULT FALSE
);
```

## Step 7: Redirect Flow (Critical Path)

```
1. Client: GET /abc123
2. Load Balancer → URL Read Service
3. URL Read Service: check Redis cache for key "abc123"
4a. Cache HIT: return 302 to long URL immediately
4b. Cache MISS: query DB for short_code="abc123"
    → Return 302; asynchronously populate cache; async increment click count
5. Publish analytics event to Kafka (non-blocking)
```

**Target latency**: < 10ms (cache hit), < 50ms (cache miss)

## Step 8: Scaling Considerations

### Read Scaling
- Redis cluster caches 80% of traffic (hot URLs)
- Read replicas for DB (eventual consistency acceptable for reads)
- CDN can cache redirects at edge (use 301 for truly permanent links)

### Write Scaling
- URL shortening is infrequent (1,160/s) — single primary DB handles this
- KGS pre-generates keys offline — no latency at write time

### Analytics
- Async: publish to Kafka on each redirect
- Stream processor (Flink, Kafka Streams) aggregates counts
- Write aggregated stats to analytical DB (ClickHouse, BigQuery)
- Don't increment click_count synchronously — it's a write to a hot row

### Expiry Cleanup
- Background job: `DELETE FROM urls WHERE expires_at < NOW()` (batch)
- Or: lazy deletion — check `expires_at` at redirect time; return 404 if expired

### Global Deployment
- Deploy in multiple regions; use GeoDNS to route to nearest region
- Replicate URL DB across regions (active-active with conflict resolution, or active-passive)
- Use consistent short codes globally (no region-specific codes)

## Interview Tips

- Start by asking: "Is custom alias required? Is analytics required?" These change the design significantly.
- The 302 vs 301 question always comes up — have a clear answer.
- Mention the KGS pre-generation approach as a cleaner alternative to hash-based generation.
- Analytics must be async — never slow down the redirect path for analytics writes.
- Capacity estimation numbers (116K RPS, 36TB) show you can do back-of-envelope math.

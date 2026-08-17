# News Feed / Twitter Timeline

---

## 1. Problem

Building a news feed for a social network at scale exposes fundamental tensions that cannot be resolved with naive approaches:

- **Write amplification vs read amplification:** If you pre-build feeds (push model), one celebrity tweet triggers 100M cache writes simultaneously. If you build feeds at read time (pull model), fetching from 1,000 followees on every timeline load is 1,000 DB reads per user.
- **Celebrity/hotspot problem:** Taylor Swift tweets → 100M followers → 100M Redis operations in seconds → Redis cluster overloaded. Standard fan-out cannot handle accounts with tens of millions of followers.
- **Timeline freshness:** Pre-built cached feeds go stale the moment a followee tweets. Purely dynamic feeds are always fresh but always expensive.
- **Storage at scale:** Pre-building timelines for 300M daily active users with ordered tweet IDs requires petabytes of Redis storage. Most users are inactive; storing their timelines wastes memory.
- **Global time ordering without a central clock:** Tweets from different writers must be globally sortable by creation time without a shared sequence number. A central counter is a write bottleneck and SPOF.
- **Engagement metrics at scale:** `UPDATE tweets SET like_count = like_count + 1` at 5,800 tweets/second with thousands of concurrent likes per tweet — direct DB writes immediately cause hot-row contention.
- **Read throughput:** 1000:1 read-to-write ratio. 300M DAU × several timeline refreshes/day = tens of billions of reads. A single database tier cannot serve this.

---

## 2. Solutions

### Solution A — Fan-out on Write (Push Model)

When a user tweets, immediately push the tweet ID to all followers' cached timelines.

```
User A tweets
    ↓
Fan-out Service reads A's follower list
    ↓
For each follower: ZADD feed:follower_id tweet_id timestamp (Redis sorted set)
    ↓
Timeline read: ZREVRANGE feed:user_id 0 19  →  instant, O(1)
```

**Data structure per user:**
```
feed:user_42 → sorted set: [(tweet_id_1, ts_1), (tweet_id_2, ts_2), ...]
```

Pros: Timeline reads are O(1) — pre-built, just read from cache.  
Cons: Write amplification — 1 celebrity tweet = 10M+ cache writes. Storage cost for pre-built feeds.

### Solution B — Fan-out on Read (Pull Model)

When a user opens their timeline, dynamically fetch tweets from all followees.

```
User B opens app
    ↓
Fetch B's following list [A, C, D, E, ...]
    ↓
For each followee: fetch their recent tweets
    ↓
Merge all results, sort by timestamp, return top N
```

Pros: No write amplification — celebrity tweets are cheap to write.  
Cons: Read is O(followings × DB_lookups). Slow for users following thousands of accounts.

### Solution C — Hybrid Model (Actual Production Approach)

Apply fan-out on write for regular users; apply fan-out on read for celebrities (accounts above a follower threshold — e.g., 1M followers).

```
Regular user (< 1M followers) tweets:
    → Fan-out on write → push tweet_id to all followers' Redis sorted sets

Celebrity (> 1M followers) tweets:
    → Store in their own timeline only (no fan-out)

User opens timeline:
    1. Read pre-built feed from Redis (contains regular user tweets)
    2. Fetch each celebrity the user follows → get their N recent tweets
    3. Merge celebrity tweets into the pre-built feed in memory
    4. Return merged, sorted timeline
```

### Solution D — Tweet Creation Pipeline

```
POST /tweets {content, media}
    ↓
Write Service
    ├── Write tweet to Tweet DB (Snowflake ID)
    ├── Upload media to S3 (async)
    ├── Publish "TweetCreated" event to Kafka
    └── Return tweet_id to client

Kafka consumer: Fan-out Service
    ├── Read author's follower list from Social Graph Service
    ├── For non-celebrity followers: ZADD feed:follower_id tweet_id timestamp
    └── (Skip celebrity fans — handled at read time)
```

### Solution E — Snowflake ID (Time-Ordered Global IDs)

```
64-bit ID layout:
  [1 unused][41-bit timestamp ms][10-bit machine ID][12-bit sequence]

  → 69 years of millisecond timestamps
  → 1024 machines × 4096 IDs/machine/ms = 4M IDs/ms globally
  → IDs are sortable by creation time without querying a DB
```

### Solution F — Tweet Storage and Hydration

Separate tweet IDs in feed caches from tweet content. Storing full tweet objects per follower wastes memory.

```
Feed cache: [tweet_id_1, tweet_id_2, ...tweet_id_20]   (only IDs, 8 bytes each)
Tweet Service: tweet_id → full tweet object             (cached per tweet_id once)
```

One tweet cached once in Tweet Cache serves all followers — no duplication.

### Solution G — Storage Architecture

| Service | Storage | Reason |
|---------|---------|--------|
| Tweets | Cassandra | High write throughput; partition by user_id |
| Social Graph | MySQL / Cassandra | Follower/following lists; read-heavy |
| Feed Cache | Redis (sorted sets) | Pre-built timelines; O(1) reads |
| Tweet Cache | Memcached / Redis | Hot tweet objects; no structure needed |
| Media | S3 + CDN | Blob storage; global delivery |
| Search Index | Elasticsearch | Full-text search of tweets |
| Trending | Kafka → Flink → Redis | Real-time 5-minute window aggregation |

---

## 3. Trade-offs

| Approach | Pros | Cons |
|----------|------|------|
| Fan-out on write | O(1) timeline reads; low read latency | Write amplification; celebrity problem; storage cost |
| Fan-out on read | No write amplification; no stale feeds | Read amplification; slow for high-following users |
| Hybrid model | Balances write and read cost | Complex logic; celebrity threshold is arbitrary |
| Snowflake ID | Time-ordered without central counter | Weak time ordering (not monotone across machines) |
| Tweet ID in feed (not content) | Memory-efficient; tweet updates reflected everywhere | Extra hydration step per timeline load |
| Cassandra for tweets | High write throughput; linear scale | Eventual consistency; no JOIN support |

**Write amplification math:**
- 1 celebrity tweet × 100M followers = 100M Redis ZADD operations
- At 100K ops/second per Redis node = ~17 minutes to fan out one tweet
- With 1000 fan-out workers in parallel = ~6 seconds — still a spike

**Read amplification math:**
- User follows 1000 accounts
- Fan-out on read = 1000 DB lookups per timeline load
- At 300M DAU × 5 loads/day = 1.5T DB lookups/day — impossible without parallelism

---

## 4. Best Industrial Approach

**Twitter's actual architecture (as documented in their engineering blog):**
- Uses the **hybrid model** — fan-out on write for regular users, fan-out on read for celebrities
- Timelines pre-built as Redis sorted sets per user; tweet IDs only (not content)
- **Flock** service manages social graph; partitioned by user_id
- **Gizzard** (now deprecated) and later Cassandra for tweet storage
- **Snowflake** for globally unique time-ordered IDs — open-sourced and widely adopted
- Analytics and trending: Kafka + Heron (storm successor) for real-time stream processing

**Instagram's approach:**
- Fan-out on write for all users initially
- Switched to hybrid at scale when celebrity accounts caused write storms
- Uses Cassandra for feed storage; PostgreSQL for user and follow data

**Facebook's approach:**
- Ranked feed (EdgeRank / ML ranking) — not purely chronological
- Graph API for social connections
- TAO (The Associations and Objects) as a distributed graph cache on top of MySQL

**Production stack for a new system:**

| Component | Tool | Why |
|-----------|------|-----|
| Tweet storage | Cassandra | Partition by user_id; 5800 writes/sec; linear scale |
| Social graph | Redis + MySQL | In-memory for fan-out speed; MySQL for durability |
| Feed cache | Redis Cluster (sorted sets) | O(1) pre-built timeline reads |
| Tweet cache | Memcached | Pure cache; no structure needed |
| Fan-out | Kafka + workers (horizontal) | Decouple tweet write from feed write; replay |
| Time-ordered IDs | Snowflake / UUID v7 | Monotone within a shard; no central counter |
| Trending | Kafka → Flink 5-min windows → Redis | Real-time aggregation; top-N by growth rate |
| Media | S3 + CloudFront | CDN delivery; content-addressed URLs |
| Search | Elasticsearch | Full-text; relevance scoring with engagement signals |

**Scalability playbook:**
1. Start with fan-out on write; add celebrity special-casing when the top-0.1% accounts cause >10% of write traffic
2. Shard social graph by user_id — all follow relationships for a user on the same shard
3. Fan-out workers are stateless and horizontally scalable — add workers during traffic spikes
4. Never update `like_count` / `retweet_count` synchronously — batch aggregate via Redis INCR, flush periodically to Cassandra
5. Inactive user timelines expire from Redis; rebuilt on next login (lazy fan-out on first access)

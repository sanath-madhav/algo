# Case Study: Design a News Feed / Twitter Timeline

## Requirements

### Functional
- User can post tweets (280 characters + media)
- User can follow/unfollow other users
- Home timeline: see tweets from people you follow, in reverse chronological order
- User timeline: see a specific user's tweets
- Notifications: likes, retweets, mentions

### Non-Functional
- High availability (99.99%)
- Timeline loads in < 200ms
- Support 500M users; 300M daily active users
- 500M tweets/day (~5,800 writes/second)
- Read-heavy: 1000:1 read:write

## The Core Challenge: Feed Generation

The fundamental design question: **Fan-out on Write** vs **Fan-out on Read**.

### Fan-out on Write (Push Model)

When a user tweets, immediately push the tweet to all followers' home timelines.

```
User A tweets
    ↓
Fan-out Service reads A's follower list (100 followers)
    ↓
For each follower: insert tweet_id into follower's feed cache
    ↓
When followers load timeline: just read from their pre-built feed cache
```

**Data structure**: Each user has a sorted set in Redis:
```
feed:user_42 → [(tweet_id_1, timestamp_1), (tweet_id_2, timestamp_2), ...]
```

**Pros**:
- Timeline read is O(1) — pre-built, just read from cache
- Very fast timeline delivery

**Cons**:
- Write amplification: celebrity with 10M followers → 10M cache writes per tweet
- Celebrity tweets slow down the system
- Follower list must be read on every write
- Cache storage is large (all users' timelines cached)

### Fan-out on Read (Pull Model)

When a user requests their timeline, dynamically fetch and merge tweets from everyone they follow.

```
User B opens app
    ↓
Fetch B's following list [A, C, D, E, ...]
    ↓
For each followed user: fetch their recent tweets
    ↓
Merge all tweet lists, sort by time, return top N
```

**Pros**:
- No write amplification — celebrity tweets are cheap
- Always up-to-date (no stale cache)
- No wasted storage for inactive users

**Cons**:
- Read is expensive: O(followings × db_lookups)
- Slow for users who follow thousands of people
- DB must handle massive read load at peak

### Hybrid Model (Twitter's Actual Approach)

Use fan-out on write for most users; fan-out on read for celebrities (accounts with >N followers).

```
Regular user (< 1M followers) tweets:
    → Fan-out on write → push to all followers' caches immediately

Celebrity (> 1M followers) tweets:
    → Store tweet in their own timeline only (no push)

User opens timeline:
    → Load from pre-built feed cache (contains regular user tweets)
    → For each celebrity they follow: fetch celebrity's recent tweets
    → Merge celebrity tweets with cached feed
    → Deliver merged timeline
```

**This is Twitter's actual architecture** (they call it "die fanout" + celebrity special-casing).

## Architecture Deep Dive

### Tweet Creation

```
POST /tweets {content, media}
    ↓
Write Service
    ├── Write tweet to Tweet DB (Snowflake ID for ordering)
    ├── Upload media to blob store (S3) asynchronously
    ├── Publish "TweetCreated" event to Kafka
    └── Return tweet_id to client

Kafka consumer: Fan-out Service
    ├── Read author's follower list from Social Graph Service
    ├── For each non-celebrity follower: ZADD feed:follower_id tweet_id timestamp
    └── (Skip celebrities — they're handled at read time)
```

### Timeline Read

```
GET /timeline?user_id=42&count=20
    ↓
Timeline Service
    ├── ZREVRANGE feed:42 0 19 from Redis (pre-built feed)
    ├── For each celebrity user_42 follows:
    │   └── Fetch their recent tweets from Tweet Cache/DB
    ├── Merge all tweet IDs, sort by timestamp, take top 20
    ├── Hydrate tweets: GET tweet details for each tweet_id
    │   (from Tweet cache or DB)
    └── Return hydrated timeline
```

### Tweet Hydration

Separate fetching tweet IDs from fetching tweet content. Tweet IDs are tiny; content is larger.

```
Feed cache: [tweet_id_1, tweet_id_2, ...] (just IDs, tiny)
Tweet Service: tweet_id → full tweet object (cached per tweet_id)
```

Caching tweet objects separately means the same tweet content isn't duplicated across every follower's feed in Redis.

## Data Model

### Tweet

```sql
CREATE TABLE tweets (
    id          BIGINT PRIMARY KEY,   -- Snowflake ID (timestamp + worker + seq)
    user_id     BIGINT NOT NULL,
    content     VARCHAR(280),
    media_url   TEXT,
    in_reply_to BIGINT,               -- nullable, for reply threads
    retweet_of  BIGINT,               -- nullable, for retweets
    like_count  BIGINT DEFAULT 0,
    reply_count BIGINT DEFAULT 0,
    created_at  TIMESTAMP
);

CREATE INDEX idx_tweets_user_id_created ON tweets(user_id, created_at DESC);
```

### Social Graph

```sql
CREATE TABLE follows (
    follower_id  BIGINT,
    followee_id  BIGINT,
    created_at   TIMESTAMP,
    PRIMARY KEY (follower_id, followee_id)
);

-- For "who follows user X" queries (fan-out reads):
CREATE INDEX idx_follows_followee ON follows(followee_id, follower_id);
```

**At scale**: Social graph lives in a distributed graph store or in Cassandra (follower_id → set of followee_ids, followee_id → set of follower_ids).

### Snowflake ID

Twitter's globally unique, roughly time-ordered ID generator:

```
64 bits total:
  [1 bit unused][41 bits timestamp][10 bits machine ID][12 bits sequence]
  
  - ~69 years of timestamps (millisecond resolution)
  - 1024 machines
  - 4096 IDs per machine per millisecond
  - Sortable by ID = sortable by creation time (approximately)
```

IDs are sortable by time without querying a central DB.

## Storage Architecture

```
Service          Storage              Why
───────────────────────────────────────────────────────
Tweets           Cassandra            High write throughput; wide-column for timeline
Social Graph     MySQL / Cassandra    Follower/following lists; read-heavy
Feed Cache       Redis (sorted sets)  Pre-built timelines; O(1) reads
Tweet Cache      Memcached / Redis    Hot tweet objects; no structure needed
Media            S3 + CDN             Blob storage; global CDN delivery
Search Index     Elasticsearch        Full-text search of tweets
Notifications    Kafka + DB           Async fan-out for likes/mentions
```

## Trending Topics

### Real-time Trending
1. Stream all tweets through Kafka
2. Extract hashtags and phrases
3. Aggregate counts in 5-minute windows (Flink/Kafka Streams)
4. Surface top-N by growth rate (not just count — "emerging" trends)
5. Filter spam, adult content

```
Raw tweets → Kafka → NLP extraction → Aggregator → TopN → Trending API
```

### Personalized Trending
Filter trending to topics relevant to you:
- Your followed topics
- Location-based trends
- Language-based trends

## The Celebrity Problem in Detail

**Problem**: Taylor Swift tweets → 100M followers → 100M Redis ZADD operations at once → Redis overloaded

**Solutions**:
1. **Batch fan-out**: Process celebrity fan-out in smaller batches with rate limiting
2. **Skip fan-out entirely**: Fetch celebrity tweets at read time (hybrid model above)
3. **Cached celebrity timelines**: Cache celebrity's own recent tweets separately; merge at read time
4. **Shard fan-out workers**: Parallel fan-out across many workers

## Interview Tips

- The fan-out question is the core of this design — know all three models cold.
- Snowflake IDs solve the time-ordering problem without a central counter — mention this for any feed design.
- Distinguish tweet storage from feed storage — the feed is just an ordered list of IDs; tweet content is stored separately.
- Read amplification (fan-out on read) vs write amplification (fan-out on write) — the fundamental trade-off.
- Sharding social graph: partition by user_id; all follow relationships for a user on the same shard (avoids cross-shard joins).
- For any news feed design (Instagram, Facebook): the same fan-out trade-off applies.

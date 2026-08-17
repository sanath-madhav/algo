# Case Study: Design a Distributed Cache (like Redis)

## Requirements

### Functional
- `set(key, value, ttl?)` — store a key-value pair with optional expiry
- `get(key)` → value or null — retrieve value
- `delete(key)` — remove a key
- Support for richer data structures: lists, sets, sorted sets, hash maps
- TTL-based expiry: automatically remove keys after configured time
- Pub/Sub: publish messages to channels; subscribe to channels
- Persistence options: survive restarts

### Non-Functional
- < 1ms latency for get/set operations
- High availability: survive node failures without data loss
- Horizontal scalability: add nodes to increase capacity
- Millions of operations per second throughput

## Core Data Structures

### In-Memory Hash Table

The foundation: a hash table mapping string keys to values.

```
hash_table: {
  "user:42": { name: "Alice", email: "alice@..." },   // String (JSON)
  "session:abc": "user_42",                            // String
  "counter:page_views": "100342",                      // String (integer as string)
  "cart:42": ["item1", "item2", "item3"],               // List
  "online_users": {"user:1", "user:42", "user:77"},    // Set
  "leaderboard": [(100, "alice"), (90, "bob")],         // Sorted Set (score, member)
}
```

### Internal Data Structure Selection

Redis is smart about internal representations:

| Logical Type | Small (few elements) | Large |
|-------------|---------------------|-------|
| Hash | ziplist (compact) | hashtable |
| List | quicklist (linked list of ziplists) | — |
| Set | intset (if all integers) / listpack | hashtable |
| Sorted Set | ziplist | skiplist + hashtable |

This saves memory for small structures (most real-world keys are small).

## TTL and Expiry

Keys can have an expiry time. Two strategies for expiry:

### Lazy Expiry (Passive)
Don't scan for expired keys. On every `get()`, check if the key is expired — if so, delete and return null.

**Pros**: No overhead for scanning  
**Cons**: Expired keys linger in memory until accessed

### Active Expiry (Active)
Periodically sample random keys with TTLs. If a key is expired, delete it. Repeat until < X% of sampled keys are expired.

```python
# Every 100ms:
for _ in range(20):          # sample 20 random keys with TTLs
    key = random_key_with_ttl()
    if is_expired(key):
        delete(key)
```

**Real Redis**: Combines both — lazy + active sampling. Ensures expired keys don't accumulate while keeping CPU overhead low.

## Eviction Policies

When memory is full and a new key must be stored:

| Policy | Behavior |
|--------|---------|
| `noeviction` | Return error on writes when memory full |
| `allkeys-lru` | Evict least recently used key from all keys |
| `volatile-lru` | Evict LRU key, only from keys with TTL set |
| `allkeys-lfu` | Evict least frequently used key |
| `volatile-lfu` | Evict LFU key, only from keys with TTL |
| `allkeys-random` | Evict a random key |
| `volatile-ttl` | Evict key with shortest remaining TTL |

**LRU approximation**: Redis doesn't maintain a true LRU list (expensive). Instead, it samples a configurable number of random keys (default 5) and evicts the one least recently used. Good enough in practice.

## Persistence

### RDB (Redis Database) Snapshots
Periodically fork the process and write the entire dataset to disk as a binary snapshot file.

```
Fork:  Parent continues serving requests (copy-on-write pages)
       Child serializes full dataset → writes rdb file atomically
```

**Config**: `save 900 1` (save if at least 1 key changed in 900s), `save 60 10000` (if 10k changes in 60s)

**Pros**: Compact; fast restart (load snapshot)  
**Cons**: Potential data loss (last snapshot minus current time); forking is expensive for large datasets

### AOF (Append-Only File)
Log every write operation. On restart, replay the log.

```
AOF log:
  *3\r\n$3\r\nSET\r\n$6\r\nuser42\r\n$5\r\nAlice\r\n    ← SET user42 Alice
  *2\r\n$3\r\nDEL\r\n$6\r\nuser42\r\n                    ← DEL user42
```

**fsync strategies**:
- `always`: fsync on every write. Maximum durability; maximum latency.
- `everysec`: fsync every second. At most 1 second data loss. (Recommended)
- `no`: Let OS decide. Fastest; most data loss risk.

**AOF rewrite**: AOF file grows indefinitely. Periodically compact: replay + write minimal set of commands to reconstruct current state.

**Pros**: Better durability than RDB  
**Cons**: Larger files; slower restart (replay log)

**Recommended**: Use both — RDB for fast restarts, AOF for durability. Redis will use AOF on restart if it exists.

## Replication

### Master-Replica Architecture

One primary (master) accepts writes; replicas receive replication stream.

```
Write → Master → replication stream → Replica 1
                                    → Replica 2
                                    → Replica 3
Read  → Any Replica (or Master for strong consistency)
```

**Replication process**:
1. Replica connects to master
2. Master sends full RDB snapshot to replica (full sync)
3. During snapshot transfer, buffer new commands
4. After snapshot loaded: stream buffered commands + ongoing commands (partial sync)
5. On reconnect: partial resync from last offset (no full sync needed if replica is not too far behind)

**Replication is asynchronous**: Master acks write before replica confirms. Replica may lag.

### Sentinel (High Availability)

Sentinel monitors master. On master failure: elect new master from replicas; repoint replicas and clients.

```
Sentinel 1
Sentinel 2   → Monitor master, vote for failover
Sentinel 3

Master fails:
  → Sentinels agree (quorum): master is down
  → Elect new master (best replica by replication offset)
  → Notify other replicas to follow new master
  → Notify clients of new master address
```

**Clients must support Sentinel**: Connect to Sentinel, not directly to master. Sentinel returns current master address.

## Clustering (Redis Cluster)

For horizontal scaling beyond one master.

### Hash Slots

Redis Cluster uses 16,384 hash slots. Each key is assigned to a slot: `slot = CRC16(key) % 16384`.

Slots distributed across master nodes:

```
Node 1 (master): slots 0–5460     + Replica 1a, 1b
Node 2 (master): slots 5461–10922 + Replica 2a, 2b
Node 3 (master): slots 10923–16383 + Replica 3a, 3b
```

**Clients must be cluster-aware**: Map key → slot → node. Smart clients cache this mapping.

```python
slot = crc16(key) % 16384
node = slot_to_node_map[slot]
connection = pool.get_connection(node)
result = connection.get(key)
```

**MOVED redirect**: If a client sends a command to the wrong node, that node returns `MOVED <slot> <host:port>`. Client redirects to correct node and updates its slot map.

### Resharding (Adding/Removing Nodes)

Move slots from one node to another:
```
redis-cli --cluster reshard 127.0.0.1:7000
  → Move 1000 slots from Node 1 to Node 4 (new node)
  → During migration: keys in moved slot exist on both nodes
  → MIGRATING / IMPORTING states handle in-progress slot moves
```

### Cluster Consistency

Redis Cluster is **AP** by default:
- Writes acked before replication to replicas
- On partition: both sides may accept writes (split-brain)
- Can configure `min-replicas-to-write` to require replica sync before acking (more CP, lower availability)

## Pub/Sub

Redis supports publish/subscribe messaging:

```
Publisher: PUBLISH channel "message"
Subscriber: SUBSCRIBE channel → blocks, receives messages

Channels: Exact name match
Pattern subscribe: PSUBSCRIBE news.* → receives news.sports, news.tech, etc.
```

**Limitation**: No persistence — messages are lost if there are no subscribers. For durable messaging, use Streams (Redis 5.0+).

## Redis Streams (Kafka-lite)

Append-only log, like Kafka but simpler:

```
XADD stream_name * field1 value1 field2 value2
XREAD COUNT 10 STREAMS stream_name 0    ← read from beginning
XREAD COUNT 10 STREAMS stream_name $    ← read only new messages

Consumer groups (like Kafka consumer groups):
XGROUP CREATE stream_name mygroup $ MKSTREAM
XREADGROUP GROUP mygroup consumer1 COUNT 10 STREAMS stream_name >
XACK stream_name mygroup message_id     ← acknowledge processing
```

## Interview Tips

- Know the internal data structures (skiplist for sorted sets, ziplist for small collections) — shows depth.
- Explain lazy vs active expiry — classic follow-up question.
- Replication + Sentinel vs Cluster: use Sentinel for HA with one primary; Cluster for horizontal scaling.
- Hash slot design (16,384 slots) is cleaner than consistent hashing for Redis — explain why: slot ownership is explicit and verifiable.
- Persistence: RDB for recovery speed, AOF for durability, use both in production.
- Eviction policy: `allkeys-lru` for pure cache; `volatile-lru` if you mix cache and persistent data in the same Redis.

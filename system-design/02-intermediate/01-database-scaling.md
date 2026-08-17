# Database Scaling

## The Problem

A single database server has finite CPU, RAM, disk I/O, and network bandwidth. As traffic grows, you hit walls — first on reads, then on writes. Each wall requires a different solution.

## Vertical Scaling (Scale Up)

Add more resources to the existing machine: more CPU, RAM, faster SSDs.

**Ceiling**: Limited by the largest available machine. Expensive, requires downtime, single point of failure.

**When to use**: As the first step; often the cheapest and lowest-risk for moderate growth.

## Horizontal Read Scaling: Read Replicas

Add read-only replicas that receive a continuous replication stream from the primary (writer).

```
Writes ──> Primary (Master)
                │
                ├──replicate──> Replica 1 (Read)
                ├──replicate──> Replica 2 (Read)
                └──replicate──> Replica 3 (Read)

Reads ──> Replica 1 | 2 | 3 (round-robin or random)
```

**Replication types**:
- **Synchronous**: Primary waits for replica to confirm write before acknowledging client. Strong consistency; higher write latency.
- **Asynchronous**: Primary acknowledges immediately; replica catches up later. Lower latency; replication lag risk.

**Replication lag**: Replica may be milliseconds (or more under load) behind primary. Read-your-own-writes consistency requires routing fresh reads to primary or handling lag explicitly.

### Master-Slave vs Master-Master (Active-Active)

| | Master-Slave | Master-Master |
|-|-------------|--------------|
| Writes | Primary only | Both nodes |
| Reads | Any node | Both nodes |
| Conflict resolution | None needed | Required (complex) |
| Use case | Read-heavy workloads | Multi-region writes |

## Horizontal Write Scaling: Sharding (Partitioning)

Split the dataset across multiple database servers (shards). Each shard owns a subset of the data.

```
Shard 1: user_id 1–1M        Shard 2: user_id 1M–2M      Shard 3: user_id 2M–3M
 ┌──────────┐                  ┌──────────┐                 ┌──────────┐
 │ DB Node 1│                  │ DB Node 2│                 │ DB Node 3│
 └──────────┘                  └──────────┘                 └──────────┘
```

Each shard can have its own read replicas.

### Sharding Strategies

#### Range-Based Sharding
Partition by value range of a key (e.g., user_id, date).

```
Shard 1: user_id [1, 1,000,000)
Shard 2: user_id [1,000,000, 2,000,000)
Shard 3: user_id [2,000,000, ...)
```

**Pros**: Simple; supports range queries on the shard key  
**Cons**: Hotspot risk — new users all go to the latest shard; time-based sharding hits the current shard hardest

#### Hash-Based Sharding
Hash the shard key; assign to shard by `hash(key) % num_shards`.

```
shard = hash(user_id) % 3
user_id=42  → hash→ 1234 → shard 2
user_id=43  → hash→ 5678 → shard 0
```

**Pros**: Even distribution; no hotspots  
**Cons**: Range queries span all shards; resharding requires moving data (mitigated by consistent hashing)

#### Directory-Based Sharding
A lookup table (directory service) maps keys to shards.

```
Directory: { user_id → shard_id }
```

**Pros**: Flexible; easy to rebalance by updating the directory  
**Cons**: Directory is itself a scaling bottleneck and single point of failure

#### Geo-Based Sharding
Shard by geographic region. Users in EU on EU shard; users in US on US shard.

**Pros**: Data residency compliance; lower latency for regional queries  
**Cons**: Cross-region operations are complex; uneven growth across regions

### The Hotspot Problem

A hotspot occurs when one shard receives disproportionate traffic (e.g., a celebrity's user_id hits one shard for every follower lookup).

**Solutions**:
- Add random suffix to hot keys to spread across shards: `user:celeb_42:1`, `user:celeb_42:2`, ...
- Use consistent hashing with virtual nodes for even distribution
- Separate the hot entity into a dedicated shard with more replicas

### Cross-Shard Queries

Queries that span multiple shards are expensive — you must query all shards and merge results (scatter-gather).

```
SELECT * FROM orders WHERE status = 'pending'
→ Query Shard 1 || Query Shard 2 || Query Shard 3
→ Merge + sort results
```

**Solutions**:
- Design schema so most queries target a single shard (align shard key with query patterns)
- Denormalize: store aggregates per shard, merge at application layer
- Use a separate OLAP database (BigQuery, Redshift, Snowflake) for analytics queries

### Resharding

Adding shards after the fact (when you run out of capacity) requires moving data between shards — a complex, live migration.

**Consistent hashing** (see dedicated file) minimizes data movement when resharding: only `1/n` of data moves when adding a new node.

## Federation (Functional Partitioning)

Split different tables/features to different database clusters, not different shards of the same table.

```
User DB cluster       Order DB cluster      Product DB cluster
  users table            orders table          products table
  sessions table         payments table        inventory table
```

**Pros**: Each cluster can be scaled independently; fault isolation  
**Cons**: Joins across clusters require application-level merging; eventual consistency between clusters

## Connection Pooling at Scale

Each app server maintains database connections. Without pooling, you overwhelm the DB with connections.

```
1000 app servers × 10 connections each = 10,000 DB connections
→ Use PgBouncer / ProxySQL as a connection pool proxy

1000 app servers → PgBouncer (few thousand logical connections) → DB (100 real connections)
```

## Interview Tips

- Always lead with: "First, vertical scaling. Then read replicas for read-heavy load. Then sharding if write capacity is the bottleneck."
- Mention the shard key selection is critical — it determines query efficiency, distribution evenness, and hotspot risk.
- Cross-shard queries are the #1 operational pain of sharding — design your shard key to avoid them.
- Replication lag is a real problem: in your design, always say which reads can tolerate lag and which need primary consistency.
- For NoSQL (Cassandra, DynamoDB), sharding is automatic and built into the architecture — mention this when those databases come up.

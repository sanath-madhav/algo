# Database Scaling

---

## 1. Problem

A single database server hits physical limits as traffic grows — in a predictable, sequential order:

- **Read bottleneck (first):** More users → more concurrent reads → DB CPU and I/O maxed out. Writes are fine; reads are the problem.
- **Write bottleneck (later):** Write throughput exceeds what one primary can handle. Backlog grows; write latency spikes.
- **Storage limit:** Dataset grows beyond one machine's disk.
- **Memory pressure:** Working set (hot data) no longer fits in DB buffer pool → cache miss rate rises → I/O spikes.
- **Cross-table JOINs at scale:** Queries that were fast on 10M rows become slow on 1B rows even with indexes.
- **Replication lag amplification:** One slow replica makes reads inconsistent; one network blip creates a replication backlog.

---

## 2. Solutions

### Solution A — Vertical Scaling (Scale Up)
Add more CPU, RAM, faster NVMe SSDs to the existing machine. No code changes.

- Ceiling: Largest available cloud instance (e.g., `db.r6g.16xlarge` on AWS = 512GB RAM).
- Cost escalates non-linearly. One machine = one SPOF.

### Solution B — Read Replicas

Primary handles all writes and replicates to one or more read-only replicas. Application routes read queries to replicas.

```
All writes  → Primary
Read queries → Replica 1 | Replica 2 | Replica 3 (round-robin or random)
```

**Replication types:**

| Type | Primary Acks Write When | Lag | Risk |
|------|------------------------|-----|------|
| Synchronous | Replica confirms | ~0 | Higher write latency |
| Asynchronous | Immediately | Milliseconds to seconds | Replica serves stale data |
| Semi-synchronous | At least one replica confirms | ~0 | One replica required |

**Replication lag** is the critical operational issue. Reads immediately after writes may return stale data. Handle by:
- Routing reads-after-writes to the primary for a grace period
- Using monotonic read guarantees (route each user's reads to the same replica)
- Accepting eventual consistency where it's safe (read-heavy analytics)

### Solution C — Sharding (Horizontal Partitioning)

Split data across multiple primary databases (shards). Each shard owns a subset of keys and has its own replicas.

**Sharding Strategies:**

| Strategy | How | Pros | Cons |
|----------|-----|------|------|
| Hash-based | `shard = hash(user_id) % N` | Even distribution; no hotspots | Range queries span all shards; hard resharding |
| Range-based | User IDs 1–1M on shard 1, 1M–2M on shard 2 | Supports range queries on shard key | New-data hotspot (all new users hit last shard) |
| Directory-based | Lookup table maps key → shard | Flexible; easy rebalance | Lookup table is SPOF and bottleneck |
| Geo-based | EU users on EU shards, US on US shards | Data residency; lower latency | Uneven growth across regions |

### Solution D — Federation (Functional Partitioning)

Split different tables to different database clusters based on functionality, not rows.

```
User DB cluster   → users, sessions, preferences
Order DB cluster  → orders, payments, invoices
Product DB cluster → products, inventory, categories
```

### Solution E — Connection Pooling

Database connections are expensive (~1MB RAM each; slow to create). Pool maintains open connections and reuses them.

```
1000 app servers × 10 connections each = 10,000 DB connections (too many)
→ PgBouncer sits between app and DB
1000 app servers → PgBouncer → DB (100 real connections, multiplexed)
```

---

## 3. Trade-offs

| Solution | Solves | Doesn't Solve | New Problem Introduced |
|----------|--------|--------------|----------------------|
| Vertical scaling | Read + write bottleneck | Capacity ceiling, SPOF | Cost, downtime during upgrade |
| Read replicas | Read bottleneck | Write bottleneck | Replication lag, consistency |
| Sharding | Write + storage limits | Cross-shard queries | Distributed transactions, resharding complexity |
| Federation | Team/domain isolation | Hot table within a domain | Cross-domain joins need app-layer merge |
| Connection pooling | Connection exhaustion | Query performance | Pooler is a new dependency |

**Sharding anti-patterns:**
- **Choosing wrong shard key:** Key with low cardinality (e.g., status = active/inactive) creates hot shards.
- **Cross-shard JOIN:** Forces scatter-gather across all shards — O(shards) network calls.
- **Distributed transactions across shards:** No ACID — use Saga pattern instead.

---

## 4. Best Industrial Approach

**Scaling ladder (apply in order, stop when solved):**
1. Add read replicas → solves 80% of read-heavy bottlenecks
2. Add connection pooler (PgBouncer/ProxySQL) → trivially fixes connection exhaustion
3. Add caching layer (Redis) in front of DB → eliminates repeated reads
4. Vertical scale → buy time before architectural changes
5. Federation → clean separation by domain
6. Shard → last resort; accept the operational complexity

**AWS Aurora** — the industrial default for relational workloads at scale:
- Aurora global database: primary in one region, read replicas in 5 others with ~1s replication lag
- Aurora Serverless v2: automatically scales capacity; eliminates capacity planning
- Aurora PostgreSQL compatible: drop-in replacement, 3× throughput of standard PostgreSQL on same hardware

**Vitess** (used by YouTube, Slack, GitHub): open-source sharding middleware for MySQL that makes sharding transparent to the application. Handles resharding, query routing, and connection pooling.

**Citus** (PostgreSQL extension): transparent sharding of PostgreSQL. Supports distributed SQL including cross-shard queries and distributed transactions. Used by Microsoft Azure for distributed PostgreSQL.

**The shard key rule:** Choose the key whose natural access pattern keeps queries within a single shard. For a multi-tenant SaaS: `tenant_id`. For a social app: `user_id`. For an e-commerce: `order_id`. The shard key is essentially permanent — choose carefully.

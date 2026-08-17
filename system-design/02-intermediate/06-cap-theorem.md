# CAP Theorem & PACELC

---

## 1. Problem

Distributed databases make promises about three properties simultaneously. The problem is that you **cannot fully guarantee all three at once** when the network is unreliable:

- **The network lies:** Packets get dropped, links fail, routers misbehave. Any distributed system must assume network partitions will occur.
- **Strong consistency costs availability:** If Node A can't reach Node B during a partition, and you require Node B's confirmation before responding — you stop responding. System becomes unavailable.
- **High availability costs consistency:** If you respond despite the partition, you may serve stale or conflicting data. Nodes diverge.
- **Normal operation has a cost too:** Even without failures, synchronizing writes across replicas adds latency. This is the real everyday trade-off — not the partition case.
- **Business requirements differ:** A banking transaction must be consistent. A Facebook like can be eventually consistent. No single setting is correct.

---

## 2. Solutions

### Solution A — Choose CP (Consistency + Partition Tolerance)

During a network partition, refuse to serve requests that could return stale data. Clients get errors or timeouts until the partition heals and nodes re-synchronize.

```
During partition:
  Node A (isolated): "I can't confirm Node B's data → I refuse reads"
  Client → Node A → ERROR: "Service unavailable"
  (correct data, zero availability)
```

**When partition heals:** Normal operation resumes. All nodes consistent.

**CP systems:** ZooKeeper, etcd, HBase, Spanner, CockroachDB

**Use for:** Leader election, configuration management, distributed locks, financial ledgers — anything where serving wrong data is worse than serving no data.

### Solution B — Choose AP (Availability + Partition Tolerance)

During a network partition, continue serving requests even if data may be stale. After partition heals, nodes reconcile and converge.

```
During partition:
  Node A (isolated): "I'll serve my local data even if stale"
  Client → Node A → stale data (wrong but available)
  (partition heals) → nodes sync → eventually consistent
```

**AP systems:** Cassandra, DynamoDB (default), CouchDB, DNS, Riak

**Use for:** Social feeds, product catalogs, user preferences, shopping carts — anything where brief staleness is acceptable and availability is paramount.

### The Consistency Spectrum

CAP's "C" (linearizability) is the strongest possible guarantee. Real systems offer a spectrum:

| Level | Guarantee | Example |
|-------|----------|---------|
| Linearizable | Operations appear instantaneous and globally ordered | Spanner, etcd |
| Sequential | All nodes see the same global order (not necessarily real-time) | Multi-Paxos |
| Causal | Causally related ops are ordered; concurrent ops may differ | MongoDB causal sessions |
| Read-your-own-writes | You always see your writes immediately | Most DB defaults |
| Monotonic reads | You never see older data in subsequent reads | Session consistency |
| Eventual | All replicas converge, eventually, with no time bound | Cassandra, DNS |

### Solution C — PACELC (Extended Model)

CAP only describes partition behavior. PACELC adds the normal-operation trade-off:

```
P: During Partition → A (availability) or C (consistency)
E: Else (no partition) → L (latency) or C (consistency)
```

| System | During Partition | Normal Operation |
|--------|----------------|-----------------|
| DynamoDB (default) | Availability | Low Latency |
| DynamoDB (strong reads) | Availability | Consistency |
| Cassandra | Availability | Low Latency |
| Spanner | Consistency | Consistency (minimized via TrueTime) |
| MySQL (single node) | N/A | Consistency |

### Solution D — Quorum-Based Tuning

Configure the trade-off numerically with read quorum (R) and write quorum (W) out of N replicas:

```
N = 3 replicas

Strong consistency: W + R > N → W=2, R=2 (read from 2 nodes, must overlap with write quorum)
High availability:  W=1, R=1 (writes/reads complete immediately from one node)
Write-optimized:    W=1, R=3 (fast writes; reads check all replicas for freshness)
```

Used in: Cassandra (configurable per query), DynamoDB (strong vs eventual read), Riak.

---

## 3. Trade-offs

| Choice | Benefit | Cost |
|--------|---------|------|
| CP (strong consistency) | No stale reads; always correct | Lower availability; higher latency; partition → downtime |
| AP (eventual consistency) | Always available; low latency | Clients may read stale data; conflicts must be resolved |
| Quorum (tunable) | Flexible per use case | Complexity in configuring and reasoning about guarantees |
| PACELC-aware design | Optimizes both failure and normal cases | Requires per-operation consistency level decisions |

**Conflict resolution for AP (critical problem):**
- **Last-Write-Wins (LWW):** Highest timestamp wins. Simple; may silently discard concurrent writes.
- **Vector clocks:** Track causality; detect true concurrent writes; require application-level merge.
- **CRDTs:** Data structures that merge deterministically with no conflicts (G-Counter, OR-Set, LWW-Register). Used in Riak, Redis CRDT types, collaborative editors.
- **Application merge:** Shopping cart merges by taking the union of items from all replicas.

---

## 4. Best Industrial Approach

**Google Spanner** — the gold standard for global CP: external consistency (linearizability) across regions using GPS + atomic clocks (TrueTime). Used for Google's global ad bidding and financial systems.

**Amazon DynamoDB** — the dominant AP choice at massive scale. Default: eventual consistency (PA/EL). Per-request: strong read consistency (at 2× read cost). Global Tables provide multi-region AP with last-write-wins conflict resolution.

**Apache Cassandra** — tunable consistency per query:
```
CONSISTENCY QUORUM     → Strong (requires W+R > N)
CONSISTENCY ONE        → Eventual (fastest, one node responds)
CONSISTENCY LOCAL_QUORUM → Strong within one data center
```

**CockroachDB / TiDB** — distributed SQL with serializable consistency and automatic sharding. Designed for CP at global scale. Used when you need relational ACID with horizontal scale.

**Production decision framework:**
- Money, inventory, access control → CP (strong consistency required)
- User feeds, recommendations, search index → AP (eventual consistency, lower cost)
- Per-operation granularity → DynamoDB strong reads or Cassandra per-query consistency
- Global, multi-region, relational → Spanner or CockroachDB (accept the latency cost)

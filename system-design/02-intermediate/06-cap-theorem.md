# CAP Theorem & PACELC

## CAP Theorem

In a distributed system, you can guarantee at most **two** of the following three properties:

| Property | Meaning |
|----------|---------|
| **C**onsistency | Every read returns the most recent write (or an error). All nodes see the same data at the same time. |
| **A**vailability | Every request receives a response (not an error). The system is always operational. |
| **P**artition Tolerance | The system continues operating when network partitions occur (some messages between nodes are lost). |

**The hard truth**: Network partitions happen in real distributed systems (cable cuts, node crashes, packet loss). You cannot eliminate P. Therefore the real choice is:

**When a partition occurs: do you sacrifice C or A?**

```
      C
     / \
    /   \
   /     \
  A───────P

  CA: Impossible in distributed systems (can't guarantee P never happens)
  CP: Sacrifice availability; wait for consistency to be restored
  AP: Sacrifice consistency; serve stale data rather than returning errors
```

## CP Systems (Consistency + Partition Tolerance)

When a partition occurs, the system refuses to return potentially stale data. Clients get errors or blocks until the network heals and consistency is restored.

**Behavior**: Some nodes become unavailable during partition rather than serve stale data.

**Examples**:
- **HBase**: Refuses writes without quorum
- **Zookeeper / etcd**: Leader election; only leader can write; non-leaders refuse stale reads
- **MongoDB** (with strong read concern): Will refuse reads if majority not available

**Use when**: Correctness is critical — financial transactions, inventory counts, leader election.

## AP Systems (Availability + Partition Tolerance)

When a partition occurs, nodes continue serving requests even if they can't guarantee the latest data. After partition heals, nodes reconcile and eventually converge.

**Behavior**: Stale data is served; conflicts resolved later.

**Examples**:
- **Cassandra**: Every node can accept writes; resolves conflicts with last-write-wins
- **DynamoDB**: High availability; eventual consistency by default
- **CouchDB**: Multi-master replication; conflict resolution in application
- **DNS**: Returns cached (potentially stale) records

**Use when**: High availability matters more than absolute freshness — social feeds, user preferences, shopping carts.

## CA Systems (Consistency + Availability)

Only possible without partition tolerance — i.e., on a single node or reliable network. Traditional SQL databases on a single server are effectively CA.

**Reality**: As soon as you distribute across nodes, network partitions become possible and CA is unachievable.

## Consistency Models (Spectrum, not binary)

CAP's "consistency" is linearizability. Real systems offer a spectrum:

```
Strong ←─────────────────────────────────────────────→ Weak
  │                                                      │
Linearizable  Sequential  Causal  Read-your-writes  Eventual
  │               │          │          │                │
 Slowest       Strong      Middle    Common          Fastest
 (Spanner)     (Paxos)    (Kafka)   (Most DBs)      (DNS, caches)
```

### Linearizability
Operations appear instantaneous and globally ordered. The strongest guarantee. (CP databases).

### Read-Your-Own-Writes
After writing, you always see your write when you read (even if others may see stale). Common in social apps — you see your own post immediately.

### Monotonic Reads
Once you read a value, you never read an older value in subsequent reads.

### Causal Consistency
Causally related operations are seen in order. "If A happened before B because B observed A's result, everyone sees A before B."

### Eventual Consistency
Given no new updates, all replicas eventually converge to the same value. No time bound on when. (AP databases).

## PACELC (Extension of CAP)

CAP only addresses behavior during partitions. PACELC adds the **normal operation** trade-off:

**During Partition (P):** choose between A (availability) and C (consistency)  
**Else (normal operation, no partition):** choose between L (latency) and C (consistency)

```
P → A or C
E → L or C
```

**Examples**:

| System | Partition | Normal |
|--------|-----------|--------|
| DynamoDB (default) | A | L (low latency, eventual) |
| DynamoDB (strong reads) | A | C (higher latency) |
| Cassandra | A | L (eventual) |
| HBase | C | C (strong) |
| PostgreSQL (single node) | C (not distributed) | C |
| Google Spanner | C | C (uses TrueTime to minimize latency cost) |

## Practical Implications

### Conflict Resolution for AP Systems

When two nodes accept concurrent writes during a partition, they diverge. How to resolve?

- **Last-Write-Wins (LWW)**: Highest timestamp wins. Simple; may lose data.
- **Vector clocks**: Track causality; detect true conflicts (require application resolution).
- **CRDTs** (Conflict-free Replicated Data Types): Data structures designed so concurrent updates can be merged without conflict. Examples: G-Counter, LWW-Register, OR-Set.
- **Application-level merge**: Let application code decide (e.g., shopping cart: union of items).

### Quorum-Based Consistency

Tune between strong and eventual with quorum reads/writes:

```
N = total replicas
W = write quorum (must confirm)
R = read quorum (must respond)

Strong consistency: W + R > N
High availability:  W + R ≤ N (faster, but may read stale)

Typical: N=3, W=2, R=2 → strong consistency + tolerates 1 failure
```

Used by: Cassandra, DynamoDB, Riak

## Interview Tips

- CAP is a thinking tool, not a design rule. Real choice: "When partition happens, do I serve stale data or refuse requests?"
- Know which DBs are CP vs AP and why you'd choose each.
- PACELC is a more nuanced framework — mentioning it shows depth. Bring it up when discussing latency trade-offs in normal (non-fault) operation.
- Eventual consistency doesn't mean "broken" — most social features are fine with eventual consistency. Financial transactions are not.
- CRDTs are the sophisticated answer for conflict-free AP systems — they're used in production at AWS (DynamoDB), Redis (CRDT-based data types), and collaborative editors (Figma, Google Docs).

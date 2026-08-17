# Consistent Hashing

---

## 1. Problem

When distributing data or requests across N servers using simple modulo hashing (`server = hash(key) % N`):

- **Adding a server:** N changes from 3 to 4. `hash(key) % 3 ≠ hash(key) % 4` for almost all keys. ~75% of all keys remap to different servers.
- **Removing a server:** Same problem. ~67% of keys remap on a 3→2 node reduction.
- **Cache invalidation at scale:** In a 100-node Memcached cluster, adding one node invalidates ~99% of the cache. Every cache miss hits the DB — the thundering herd problem kills the DB.
- **Data migration chaos:** In a database sharding context, moving ~(N-1)/N of data on every topology change is catastrophically expensive.
- **Uneven load with simple partitioning:** Without careful planning, some servers get 3× the load of others due to non-uniform hash distribution.

---

## 2. Solutions

### Solution A — Hash Ring (Consistent Hashing)

Map both servers and keys to positions on a conceptual ring (hash space 0 to 2³²). Each key is assigned to the first server found clockwise on the ring.

```
                  0
              ┌───────┐
          Node A   Node B
         (90°)     (180°)
              └───────┘
               Node C
               (270°)

Key hashes to 120° → go clockwise → lands on Node B
Key hashes to 210° → go clockwise → lands on Node C
Key hashes to 350° → go clockwise → wraps around → lands on Node A
```

**Adding Node D at 150°:** Only keys between Node A (90°) and Node D (150°) move to Node D. Everything else stays. ~1/N keys remapped.

**Removing Node B at 180°:** Node B's keys move to Node C (next clockwise). ~1/N keys remapped.

### Solution B — Virtual Nodes (VNodes)

A single physical node maps to multiple ring positions. Each physical node owns many spread-out ring segments.

```
Physical Node A → VNode A1 (30°), A2 (120°), A3 (200°), A4 (290°), ...
Physical Node B → VNode B1 (80°), B2 (155°), B3 (240°), B4 (320°), ...
```

With 100–150 VNodes per physical node:
- Load distribution becomes very even (statistical smoothing)
- When a node leaves, its VNodes are distributed to multiple other nodes (not just one neighbor)
- Heterogeneous hardware: powerful nodes get more VNodes → proportionally more data

### Solution C — Replication on the Ring

Store each key on the next R servers clockwise from its primary position. Replication factor R=3.

```
Key at 120° → Primary: Node B (180°), Replica 1: Node C (270°), Replica 2: Node A (wraps to 90°)
```

On node failure, a replica becomes primary automatically.

### Python Implementation

```python
import hashlib, bisect

class ConsistentHashRing:
    def __init__(self, nodes=[], vnodes=150):
        self.vnodes = vnodes
        self.ring = {}          # position → node
        self.sorted_keys = []
        for node in nodes:
            self.add_node(node)

    def _hash(self, key):
        return int(hashlib.sha256(key.encode()).hexdigest(), 16)

    def add_node(self, node):
        for i in range(self.vnodes):
            h = self._hash(f"{node}:vnode:{i}")
            self.ring[h] = node
            bisect.insort(self.sorted_keys, h)

    def remove_node(self, node):
        for i in range(self.vnodes):
            h = self._hash(f"{node}:vnode:{i}")
            del self.ring[h]
            self.sorted_keys.remove(h)

    def get_node(self, key):
        h = self._hash(key)
        idx = bisect.bisect(self.sorted_keys, h) % len(self.sorted_keys)
        return self.ring[self.sorted_keys[idx]]
```

---

## 3. Trade-offs

| Approach | Keys Remapped on Change | Load Balance | Implementation |
|----------|------------------------|--------------|----------------|
| Modulo hashing | ~(N-1)/N ≈ almost all | Even (if uniform hash) | Trivial |
| Consistent hashing (no VNodes) | ~1/N | Uneven (random positions) | Simple |
| Consistent hashing + VNodes | ~1/N | Very even (statistical) | Moderate |
| Redis Cluster (hash slots) | Only moved slots | Even (manually tuned) | Built-in |

**VNode count trade-off:**
- More VNodes → better load balance → more memory to store the ring → slower node add/remove
- 100–150 VNodes per node is the sweet spot used in production (Cassandra default)

**Hotspot problem:** Consistent hashing distributes keys evenly on average, but a specific key can still become a hot spot if it receives disproportionate traffic (a celebrity's user_id). Consistent hashing alone doesn't solve access pattern hotspots — only key distribution.

---

## 4. Best Industrial Approach

**Apache Cassandra:** Uses consistent hashing with VNodes natively. Each node owns a token range. Replication factor configured per keyspace. The definitive production implementation.

**Amazon DynamoDB:** Partition key is hashed onto a ring internally. AWS manages VNodes and rebalancing transparently.

**Redis Cluster:** 16,384 hash slots (`CRC16(key) % 16384`). Slots are manually assigned to nodes. Moving slots (resharding) migrates only the keys in moved slots.

```
Node 1: slots 0–5460
Node 2: slots 5461–10922
Node 3: slots 10923–16383

Add Node 4: move some slots from each existing node to Node 4
→ Only keys in moved slots migrate — everything else unchanged
```

**Memcached clients:** Client-side consistent hashing in client libraries (spymemcached, libmemcached). Server is unaware — client computes the ring.

**Why 150 VNodes (Cassandra default):** Empirically validated. At 150 VNodes per node, standard deviation of load across a 10-node cluster is < 5%. At 10 VNodes, it's ~25%. Beyond 200 VNodes, memory and gossip overhead increase with diminishing returns on balance.

**Production recommendation:** Don't implement consistent hashing yourself. Use Cassandra, Redis Cluster, or DynamoDB — they implement it correctly and handle all edge cases (node gossip, replication, resharding) for you.

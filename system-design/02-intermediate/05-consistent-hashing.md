# Consistent Hashing

## The Problem with Naive Hashing

When distributing keys across N servers using `server = hash(key) % N`:

- Adding or removing a server changes N
- Nearly all keys remap to different servers: `hash(key) % 3 ≠ hash(key) % 4`
- Massive cache invalidation or data migration needed

```
3 nodes: key "alice" → hash=1234 → 1234 % 3 = 1 → Node 1
4 nodes: key "alice" → hash=1234 → 1234 % 4 = 2 → Node 2 (different!)
```

When nodes change, ~(N-1)/N keys must be remapped. For a 100-node cache, 99% of keys move when adding one node. This causes a thundering herd on the origin.

## Consistent Hashing: The Idea

Map both servers and keys to positions on a ring (a hash space from 0 to 2³²-1, conceptually circular). Each key is assigned to the first server encountered clockwise on the ring.

```
           0 (= 2^32)
         ──────
        │      │
  Node A│      │Node B
  (hash │      │(hash
  = 90°)│      │= 180°)
        │      │
         ──────
           Node C
           (hash = 270°)

Key "user:42" hashes to 120° → clockwise → Node B
Key "user:77" hashes to 210° → clockwise → Node C
Key "user:99" hashes to 350° → clockwise → Node A (wraps around)
```

## Adding/Removing Nodes

When a node is added at position X, only keys between the previous node and X need to move — to the new node. All other keys stay.

When a node is removed, only its keys need to move — to the next node clockwise.

**Result**: Adding/removing a node redistributes only ~1/N keys, not all keys.

```
Before: A, B, C (3 nodes, each owns ~1/3 of keys)
Add D between A and B:
  - D takes over some keys from B (~1/4 of B's keys)
  - A and C unchanged
```

## Virtual Nodes (VNodes)

A single physical node is represented by multiple points on the ring (virtual nodes). Each physical node "owns" many ring positions.

**Why**: Without VNodes, distribution is uneven — actual positions are random and some nodes may get much more of the ring than others. VNodes smooth this out.

```
Physical Node A → VNode A1, A2, A3, A4, A5 (spread around ring)
Physical Node B → VNode B1, B2, B3, B4, B5
Physical Node C → VNode C1, C2, C3, C4, C5
```

With 100-150 VNodes per physical node, the load is very evenly distributed. When a node joins or leaves, it gains/loses VNodes from/to multiple other nodes, spreading the data movement load.

**Another benefit**: Heterogeneous hardware — a more powerful node gets more VNodes, receives proportionally more keys.

## Replication

For fault tolerance, each key is stored on the next R servers clockwise (replication factor R).

```
Key "user:42" maps to Node B (primary)
Replicated to: Node C (replica 1), Node A (replica 2)
Replication factor R = 3
```

When Node B fails: Node C becomes primary, Node D becomes replica, rebalance.

## Real-World Use Cases

| System | Use |
|--------|-----|
| **Amazon DynamoDB** | Partition key hashed onto consistent hash ring; VNodes for replication |
| **Apache Cassandra** | Each node owns token ranges on the ring; configurable replication |
| **Memcached** (client-side) | Client hashes keys across cache nodes consistently |
| **Akamai CDN** | Consistent hashing for edge server selection |
| **Chord (P2P DHT)** | Distributed hash tables in peer-to-peer networks |
| **Redis Cluster** | Hash slots (16,384 slots) distributed across nodes — similar concept |

## Redis Cluster: Hash Slots

Redis Cluster uses a simplified variant: 16,384 hash slots, each slot assigned to a node. `slot = CRC16(key) % 16384`.

```
Node 1: slots 0–5460
Node 2: slots 5461–10922
Node 3: slots 10923–16383
```

Moving slots between nodes (resharding) only migrates keys in moved slots. Nodes coordinate slot ownership via gossip protocol.

## Implementation Sketch

```python
import hashlib
import bisect

class ConsistentHashRing:
    def __init__(self, nodes=None, vnodes=150):
        self.vnodes = vnodes
        self.ring = {}      # hash_position → node
        self.sorted_keys = []
        for node in (nodes or []):
            self.add_node(node)

    def _hash(self, key):
        return int(hashlib.md5(key.encode()).hexdigest(), 16)

    def add_node(self, node):
        for i in range(self.vnodes):
            vkey = f"{node}:vnode:{i}"
            h = self._hash(vkey)
            self.ring[h] = node
            bisect.insort(self.sorted_keys, h)

    def remove_node(self, node):
        for i in range(self.vnodes):
            vkey = f"{node}:vnode:{i}"
            h = self._hash(vkey)
            del self.ring[h]
            self.sorted_keys.remove(h)

    def get_node(self, key):
        if not self.ring:
            return None
        h = self._hash(key)
        idx = bisect.bisect(self.sorted_keys, h) % len(self.sorted_keys)
        return self.ring[self.sorted_keys[idx]]
```

## Interview Tips

- Lead with the problem: naive modulo hashing causes massive remapping when cluster size changes.
- Consistent hashing limits remapping to ~1/N keys on topology change.
- VNodes are required in practice — mention them; they solve uneven distribution and enable gradual load transfer.
- Know the replication strategy: next R nodes clockwise.
- In real systems (Cassandra, DynamoDB), consistent hashing is a core building block — mention it when these databases come up.

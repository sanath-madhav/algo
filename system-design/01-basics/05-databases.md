# Databases

## SQL vs NoSQL: The Core Decision

The choice isn't "SQL is old" vs "NoSQL is modern." It's a trade-off between the guarantees you need and the access patterns you have.

## Relational Databases (SQL)

Structured data in tables with schemas. Relations via foreign keys. Query with SQL.

**Examples**: PostgreSQL, MySQL, SQLite, Oracle, SQL Server

### ACID Properties

Every transaction in a relational DB provides:

| Property | Meaning | Example |
|----------|---------|---------|
| **Atomicity** | All operations succeed or all fail together | Bank transfer: debit + credit succeed or neither does |
| **Consistency** | DB moves from one valid state to another | Foreign key constraints enforced |
| **Isolation** | Concurrent transactions don't interfere | Two users buying last ticket don't both succeed |
| **Durability** | Committed transactions survive crashes | Data on disk, not just memory |

### Isolation Levels (common source of bugs)

| Level | Dirty Reads | Non-repeatable Reads | Phantom Reads |
|-------|------------|---------------------|--------------|
| Read Uncommitted | Possible | Possible | Possible |
| Read Committed | Safe | Possible | Possible |
| Repeatable Read | Safe | Safe | Possible |
| Serializable | Safe | Safe | Safe |

PostgreSQL default: Read Committed. MySQL (InnoDB) default: Repeatable Read.

### Indexing

An index is a data structure (usually B-tree) that speeds up lookups at the cost of write overhead and storage.

```sql
-- Without index: full table scan O(n)
SELECT * FROM users WHERE email = 'user@example.com';

-- With index: B-tree lookup O(log n)
CREATE INDEX idx_users_email ON users(email);
```

**Types**:
- **B-tree**: Default; good for range queries, sorting, equality
- **Hash**: Only equality; faster than B-tree for exact matches
- **Composite**: Index on multiple columns; order matters
- **Partial**: Index only rows matching a condition
- **Full-text**: Inverted index for text search (GIN/GiST in Postgres)

**Covering index**: Index contains all columns needed by the query — no table lookup needed.

### When to Use SQL
- Complex relationships and joins
- Need for ACID transactions
- Schema is well-defined and stable
- Need for complex ad-hoc queries
- Financial systems, inventory, user data

## NoSQL Databases

Broad category of databases that don't use relational tables. Each sub-type optimizes for different access patterns.

### BASE Properties (NoSQL trade-off)

| Property | Meaning |
|----------|---------|
| **Basically Available** | System remains available even during partial failures |
| **Soft state** | State may change over time even without input (replication lag) |
| **Eventually consistent** | All replicas converge to the same value, eventually |

### NoSQL Categories

#### 1. Key-Value Stores
Simplest model: dictionary of keys to values. Extremely fast.

**Examples**: Redis, DynamoDB, etcd  
**Use cases**: Sessions, caching, counters, feature flags, leaderboards

```
SET user:session:abc123 "{user_id: 42, exp: 1700000000}"
GET user:session:abc123
```

#### 2. Document Stores
Store documents (usually JSON/BSON). Rich queries within documents; flexible schema.

**Examples**: MongoDB, CouchDB, Firestore  
**Use cases**: Content management, catalogs, user profiles, event logging

```json
{
  "_id": "user_42",
  "name": "Alice",
  "preferences": { "theme": "dark", "lang": "en" },
  "tags": ["premium", "verified"]
}
```

**Key feature**: Embed related data in one document → single query; no joins needed.

#### 3. Wide-Column Stores (Column Family)
Data stored in rows with dynamic columns. Optimized for massive write throughput and time-series data.

**Examples**: Apache Cassandra, HBase, Google Bigtable  
**Use cases**: Time series, analytics, IoT, messaging, recommendation systems

```
Row key: user_42
Columns: event:1700000001 | event:1700000002 | event:1700000003
```

**Key feature**: Write anywhere in the cluster; linear scale; no single point of failure.

#### 4. Graph Databases
Data as nodes and edges. Optimized for relationship traversal.

**Examples**: Neo4j, Amazon Neptune, ArangoDB  
**Use cases**: Social networks, recommendation engines, fraud detection, knowledge graphs

```
(Alice)-[:FOLLOWS]->(Bob)
(Alice)-[:LIKES]->(Post:123)
(Bob)-[:AUTHORED]->(Post:123)
```

**Key feature**: Graph traversal queries are far more efficient than recursive SQL JOINs.

#### 5. Search Engines
Inverted indexes for full-text search, faceting, aggregations.

**Examples**: Elasticsearch, OpenSearch, Apache Solr  
**Use cases**: Site search, log analysis, product search with filters

## SQL vs NoSQL Decision Matrix

| Consideration | Favor SQL | Favor NoSQL |
|--------------|-----------|-------------|
| Schema | Fixed, well-defined | Flexible, evolving |
| Relationships | Complex, many joins | Minimal or embedded |
| Transactions | Multi-entity ACID needed | Single-entity ops OK |
| Scale | Vertical (mostly) | Horizontal, massive |
| Query pattern | Ad-hoc, complex | Known access patterns |
| Consistency | Strong required | Eventual OK |
| Operational maturity | High (decades of tooling) | Varies by DB |

## Common Database Patterns

### Read Replicas
Primary handles writes; replicas handle reads. Scales read throughput linearly.

```
Write → Primary
Read  → Replica 1 (or 2 or 3...)
```

**Risk**: Replication lag — replica may be milliseconds behind primary.

### Connection Pooling
Database connections are expensive to create. Pool maintains open connections and reuses them.

**Tools**: PgBouncer (Postgres), ProxySQL (MySQL)

### Denormalization
Intentionally duplicate data to avoid joins at query time. Common in NoSQL and read-heavy systems.

### Polyglot Persistence
Use different databases for different parts of the system based on access pattern.

```
User profiles    → PostgreSQL (relational, ACID)
Product catalog  → Elasticsearch (full-text search)
Sessions         → Redis (fast key-value)
Activity logs    → Cassandra (time-series, high write)
Recommendations  → Graph DB
```

## Interview Tips

- Know ACID cold. Walk through each property with an example — examiners test this.
- The real question is always: **what are the access patterns?** Let that drive the DB choice, not hype.
- Polyglot persistence is a mature answer — it shows you don't think one DB fits all.
- Mention indexes proactively when discussing read performance. Know that indexes slow writes.
- For any social/recommendation feature: mention graph traversal limitations of SQL and suggest a graph DB or materialized adjacency lists.
- Cassandra is the canonical answer for time-series/IoT/high-write scenarios.

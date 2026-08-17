# Databases

---

## 1. Problem

Every application needs to persist data. The challenge is not just storage — it is choosing the right storage model for each use case:

- **Consistency vs. speed:** Financial transactions demand zero inconsistency. A social feed can tolerate 1-second lag.
- **Structure vs. flexibility:** User profiles change shape over time. Orders have a rigid, auditable schema.
- **Read patterns vs. write patterns:** Analytics reads scan billions of rows. OLTP writes hit narrow rows millions of times a second.
- **Relation vs. scale:** Relational joins are powerful but don't distribute easily. NoSQL scales horizontally but loses join capabilities.
- **Durability vs. latency:** Guaranteed-durable writes are slower. Fast writes risk data loss.

---

## 2. Solutions

### Solution A — Relational Databases (SQL)

Tables with fixed schemas. Rows related via foreign keys. Query with SQL.

**ACID guarantees:**

| Property | Meaning | Why It Matters |
|----------|---------|---------------|
| Atomicity | All operations in a transaction succeed or all fail | A payment debit + credit never partially apply |
| Consistency | Every transaction brings DB from one valid state to another | Foreign key constraints always enforced |
| Isolation | Concurrent transactions don't interfere with each other | Two users can't both buy the last item |
| Durability | Committed data survives crashes | Data written to disk WAL before ack |

**When to use SQL:** Complex relationships, multi-entity ACID transactions, ad-hoc queries, financial or inventory systems.

### Solution B — Key-Value Stores

Dictionary: key → value. Simplest model, highest throughput, lowest latency.

**Examples:** Redis, DynamoDB, etcd  
**Use for:** Sessions, caches, counters, feature flags, distributed locks, rate limit counters.

### Solution C — Document Stores

Store JSON/BSON documents. Flexible schema. Rich queries within a document. No joins needed if you embed related data.

**Examples:** MongoDB, Firestore, CouchDB  
**Use for:** User profiles, product catalogs, content management, event logs.

### Solution D — Wide-Column Stores

Rows with dynamic column sets. Optimized for massive write throughput across a distributed cluster.

**Examples:** Apache Cassandra, HBase, Google Bigtable  
**Use for:** Time-series data, activity logs, IoT sensor data, messaging, recommendations.

### Solution E — Graph Databases

Data as nodes and directed edges. Optimized for traversal queries across relationships.

**Examples:** Neo4j, Amazon Neptune  
**Use for:** Social graphs, recommendation engines, fraud detection, knowledge graphs.

### Solution F — Search Engines

Inverted indexes for full-text search, faceting, aggregations.

**Examples:** Elasticsearch, OpenSearch  
**Use for:** Product search, log analysis, site search, geospatial queries.

---

## 3. Trade-offs

| Database Type | Strength | Weakness | Consistency |
|---------------|---------|----------|-------------|
| SQL (PostgreSQL) | ACID, complex queries, joins | Vertical scale ceiling | Strong |
| Key-Value (Redis) | Sub-millisecond latency, simplicity | No structure, no queries | Varies (eventual to strong) |
| Document (MongoDB) | Flexible schema, no joins needed | Denormalization drift, no cross-doc ACID | Tunable |
| Wide-Column (Cassandra) | Massive write throughput, linear scale | No joins, limited queries, eventual | Tunable (quorum) |
| Graph (Neo4j) | Relationship traversal efficiency | Niche tooling, harder to scale horizontally | Strong |
| Search (Elasticsearch) | Full-text, facets, aggregations | Not a primary store; eventual consistency | Eventual |

**SQL isolation levels matter:**
- **Read Committed** (PostgreSQL default): Prevents dirty reads. Non-repeatable reads possible.
- **Repeatable Read** (MySQL InnoDB default): Prevents non-repeatable reads. Phantom reads possible.
- **Serializable**: Prevents all anomalies. Slowest.

**Indexes are a write-read trade-off:** Every index speeds up reads but slows down writes (index must be updated on every INSERT/UPDATE). Never over-index a write-heavy table.

---

## 4. Best Industrial Approach

**Polyglot persistence** is the universal answer at scale — different databases for different access patterns within the same system.

**Standard production stack:**
```
User auth/profiles   → PostgreSQL  (ACID, complex queries)
Sessions/cache       → Redis        (sub-ms, TTL-based expiry)
Product catalog      → Elasticsearch (search, facets, geo)
Activity/events      → Cassandra    (time-series, high write)
Social graph         → PostgreSQL or Neo4j (depends on traversal depth)
Analytics/reporting  → BigQuery / Redshift / Snowflake (OLAP)
```

**Amazon** uses: DynamoDB (orders, catalog), RDS Aurora (transactional), ElastiCache Redis (session/cache), OpenSearch (product search).

**PostgreSQL** is the most capable open-source RDBMS and the default choice for any relational workload. JSONB column type gives document-store flexibility within a relational model.

**DynamoDB** at AWS scale: designed for single-digit millisecond latency at any scale. Requires careful access-pattern-driven design (no ad-hoc queries). Used by Amazon, Lyft, Snap.

**Cassandra** is the production choice for time-series/high-write: Discord processes billions of messages, Netflix handles metadata for 200M subscribers. Always define your partition key around your primary read pattern.

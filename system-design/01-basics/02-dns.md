# DNS — Domain Name System

## What It Does

DNS translates human-readable domain names (`www.example.com`) into IP addresses (`93.184.216.34`) that machines use to route traffic. It is a distributed, hierarchical, globally replicated system.

## DNS Resolution Process

```
Browser          Local DNS       Root NS       TLD NS (.com)    Authoritative NS
  |                Resolver          |                |               |
  |-- www.example.com? -->|          |                |               |
  |                       |-- ? ---->|                |               |
  |                       |<-- .com NS addr ---------|               |
  |                       |-- ? ------------------>  |               |
  |                       |<-- example.com NS -------|               |
  |                       |-- ? ------------------------------------------->|
  |                       |<-- 93.184.216.34 -------------------------------|
  |<-- 93.184.216.34 -----|
```

**Steps**:
1. Browser checks its local cache → OS cache → hosts file
2. If not found, query goes to the **Recursive Resolver** (usually your ISP's or a public one like 8.8.8.8)
3. Resolver queries a **Root Name Server** — returns the address of the TLD name server (`.com`, `.org`, etc.)
4. Resolver queries the **TLD Name Server** — returns the address of the authoritative name server
5. Resolver queries the **Authoritative Name Server** — returns the actual IP
6. Resolver caches the result and returns it to the client

## DNS Record Types

| Record | Purpose | Example |
|--------|---------|---------|
| `A` | Domain → IPv4 address | `example.com → 93.184.216.34` |
| `AAAA` | Domain → IPv6 address | `example.com → 2606:2800::1` |
| `CNAME` | Alias → another domain | `www.example.com → example.com` |
| `MX` | Mail server for domain | Priority + mail server hostname |
| `TXT` | Arbitrary text (SPF, DKIM, verification) | `"v=spf1 include:..."` |
| `NS` | Name servers for the domain | `ns1.example.com` |
| `SOA` | Start of Authority — zone metadata | Serial, refresh, retry, expire |
| `PTR` | Reverse lookup (IP → domain) | Used for spam filtering |
| `SRV` | Service location (host + port) | `_http._tcp.example.com` |

## TTL (Time To Live)

Each DNS record has a TTL in seconds. Resolvers cache the record for that duration before re-querying.

- **Low TTL** (60s): Good for fast failover; bad for DNS server load and latency on every request.
- **High TTL** (86400s = 1 day): Good for performance; bad for quick changes.

**Best practice**: Lower TTL before planned changes (e.g., from 3600s to 60s several hours before migration), then raise it afterward.

## DNS Caching Hierarchy

```
Browser cache  →  OS cache  →  Resolving Resolver cache  →  TLD NS cache  →  Authoritative NS
(short TTL)        (short)        (respects TTL)
```

## GeoDNS / Latency-Based Routing

DNS can return different IPs based on the client's location. Used for:
- Directing users to the nearest data center
- Compliance (data residency requirements)
- Disaster recovery failover

```
User in Europe → DNS returns EU server IP
User in US     → DNS returns US server IP
```

## DNS Load Balancing

DNS can return multiple A records for the same domain. Clients typically use the first one returned, but resolvers may rotate them (round-robin DNS). This is a coarse form of load balancing — no health checking, no session affinity.

## DNS Failover

Combine low TTL with health checks:
1. Monitor primary server
2. On failure, update DNS record to point to backup
3. Wait for TTL to expire so clients pick up new record

**Limitation**: TTL must expire before clients see the change. For faster failover, use Anycast or a smart load balancer instead.

## Interview Tips

- DNS is always the starting point of any request — mention it when walking through "what happens when you type a URL."
- TTL is a key lever for reliability vs. performance. In a migration or DR scenario, reducing TTL is step one.
- GeoDNS is a simple way to achieve multi-region routing without complex application-level logic.
- DNS is eventually consistent by design — don't use it for sub-minute failover.
- Negative caching (NXDOMAIN) also has a TTL — failed lookups are cached too.

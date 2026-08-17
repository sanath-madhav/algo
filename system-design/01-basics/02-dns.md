# DNS — Domain Name System

---

## 1. Problem

Machines communicate via IP addresses (e.g., `93.184.216.34`). Humans use domain names (`www.example.com`). The gap creates several hard problems:

- **Name resolution at scale:** Billions of devices must translate names to IPs. A single central lookup server would collapse immediately.
- **Change propagation:** When a server's IP changes (new datacenter, failover), all clients need to update — without manual intervention.
- **Geographic routing:** Users in Tokyo and New York hitting `google.com` should reach different servers — but DNS returns the same name.
- **Resilience:** If name resolution fails, the entire internet appears broken to the user.
- **TTL vs. freshness trade-off:** Caching accelerates resolution but delays updates.

---

## 2. Solutions

### Solution A — Hierarchical Distributed DNS

DNS is a tree of servers, not one central database. Resolution is delegated down the tree.

```
Resolution chain for www.example.com:
  1. Browser cache → OS cache → /etc/hosts
  2. Recursive Resolver (ISP or 8.8.8.8)
  3. Root Name Server → returns .com TLD NS address
  4. TLD Name Server (.com) → returns example.com NS address
  5. Authoritative NS for example.com → returns IP
  6. Resolver caches result (for TTL duration) → returns to client
```

No single point of failure. Root servers are replicated globally (13 logical root servers, thousands of physical instances via Anycast).

### Solution B — Record Types for Different Use Cases

| Record | Resolves | Example Use |
|--------|---------|------------|
| `A` | Domain → IPv4 | `example.com → 93.184.216.34` |
| `AAAA` | Domain → IPv6 | Dual-stack servers |
| `CNAME` | Alias → another domain | `www → example.com` (CDN aliasing) |
| `MX` | Mail server for domain | Email routing |
| `TXT` | Arbitrary text | SPF, DKIM, site verification |
| `NS` | Which servers are authoritative | Delegation |
| `SRV` | Service location (host + port) | Service discovery |

### Solution C — TTL for Caching Control

Every record has a TTL in seconds. Resolvers cache the answer for that duration.

- **Low TTL (60s):** Changes propagate quickly. High resolver query load.
- **High TTL (86400s = 1 day):** Fast cached responses. Changes take 24h to propagate everywhere.

**Migration pattern:** Drop TTL to 60s hours before a planned change. After migration succeeds, raise TTL back to 3600s+.

### Solution D — GeoDNS / Latency-Based Routing

DNS returns different IPs based on the client resolver's location. The same name resolves to different endpoints globally.

```
User in EU  → DNS returns Frankfurt IP
User in US  → DNS returns Virginia IP
User in Asia → DNS returns Singapore IP
```

Used by AWS Route 53 (latency-based routing, geolocation routing), Cloudflare, Akamai.

### Solution E — DNS Failover

Combine health checks with DNS automation: monitor primary; on failure, update DNS record to point to backup. Requires low TTL (60s) to be useful.

---

## 3. Trade-offs

| Decision | Faster | Slower | Risk |
|----------|--------|--------|------|
| Low TTL | Failover speed | Every lookup hits resolver | High resolver load |
| High TTL | Most lookups served from cache | Slow change propagation | Stale records during incidents |
| GeoDNS | Users routed to nearest region | Complexity in DNS config | Client resolver location ≠ user location (VPN, NAT) |
| DNS failover | No app-level change needed | TTL delay makes it slow | Not suitable for < 1-minute failover |

**Fundamental limit:** DNS is eventually consistent. It is unsuitable for sub-minute failover or session-level routing decisions. Use a load balancer or service mesh for that.

---

## 4. Best Industrial Approach

**AWS Route 53** is the dominant cloud-native DNS:
- Latency-based routing (routes to lowest-latency AWS region)
- Health-check-based failover (automatic failover within minutes)
- Geolocation and geoproximity routing
- Alias records (for AWS resources — no extra DNS lookup)

**Cloudflare DNS** (1.1.1.1 public resolver): fastest public DNS globally; also provides authoritative DNS with DDoS protection and Anycast routing.

**Production multi-region DNS pattern:**
1. Route 53 with latency-based routing per region
2. Low TTL (60s) on failover-critical records
3. Health checks on all endpoints — Route 53 removes unhealthy targets automatically
4. `CNAME` to CloudFront/CDN distributions for static content (zero-downtime swaps)
5. Separate DNS records for internal service discovery (use Consul or Kubernetes DNS internally, not public DNS)

# Rate Limiting

---

## 1. Problem

Without rate limiting, any open system is vulnerable to:

- **DDoS (Distributed Denial of Service):** Attackers flood the API with requests until it collapses.
- **Brute force attacks:** Credential stuffing against `/login` — millions of password attempts per minute.
- **Runaway clients:** A misconfigured client sends requests in a tight loop, consuming all server capacity.
- **API abuse:** Scrapers harvest your entire product catalog or user database.
- **Fairness violation:** One heavy user consumes resources at the expense of all others (noisy neighbor problem).
- **Backend overload:** Downstream services (DB, email provider, payment gateway) have their own limits. Without rate limiting upstream, you cause cascading failures.
- **Cost explosions:** SMS, email, and push notification providers charge per message. A runaway job can generate millions in unexpected cost.

---

## 2. Solutions

### Solution A — Fixed Window Counter

Divide time into fixed windows (e.g., every 60 seconds). Count requests in the current window. Reject when count exceeds limit.

```
Window [00:00–01:00]: limit=100
Requests 1–100 → allow
Request 101 → reject (429)
[01:00]: counter resets
```

**Problem:** Burst at boundary — 100 requests in last second of one window + 100 in first second of next = 200 in 2 seconds while appearing compliant.

### Solution B — Sliding Window Log

Record the timestamp of every request. On each new request: remove timestamps older than the window; count remaining; allow or reject.

```
Window: 60s, Limit: 100
On request at t=65: remove all timestamps < 5 → count remaining → compare to 100
```

Exact. No boundary burst. High memory cost: stores one entry per request per user.

### Solution C — Sliding Window Counter (Hybrid)

Approximate sliding window using two fixed windows with a weighted average.

```
Approximate count = (current_window_count) + (previous_window_count × overlap_fraction)
```

Low memory, good approximation, no boundary burst. Standard production choice.

### Solution D — Token Bucket (Most Common in Practice)

Bucket holds N tokens. Each request consumes one token. Tokens refill at rate R/second up to capacity N.

```
Capacity: 100 tokens, Refill: 10 tokens/sec

Burst: Can handle 100 requests instantly (if bucket is full)
Sustained: Can sustain 10 req/s continuously
```

**Redis atomic implementation:**
```lua
-- Lua script (executes atomically in Redis)
local tokens = tonumber(redis.call('GET', key) or capacity)
local now = tonumber(ARGV[1])  -- current timestamp
local last = tonumber(redis.call('GET', key..':ts') or now)
tokens = math.min(capacity, tokens + (now - last) * rate)
if tokens >= 1 then
  tokens = tokens - 1
  redis.call('SET', key, tokens)
  redis.call('SET', key..':ts', now)
  return 1  -- allow
else
  return 0  -- reject
end
```

### Solution E — Leaky Bucket

Requests enter a queue (the bucket). They drain out at a fixed rate. Excess overflows (rejected).

Smooth, constant output rate. Good for protecting downstream services that need steady input. No bursting.

### Rate Limit Dimensions

Apply limits per:
- **IP address** — prevents DDoS from single source
- **API key / user ID** — per-customer quota enforcement
- **Endpoint** — `/api/login` has stricter limits than `/api/products`
- **Combined** — `(IP + user_id)` to prevent distributed credential stuffing

---

## 3. Trade-offs

| Algorithm | Burst Allowed | Memory | Accuracy | Best For |
|-----------|:---:|:---:|:---:|---------|
| Fixed Window | At boundary | Low | Low | Simple, low-stakes endpoints |
| Sliding Window Log | No | High (per-request) | Exact | Strict SLA enforcement |
| Sliding Window Counter | Slight | Low | Good approx | General API rate limiting |
| Token Bucket | Yes (up to capacity) | Low | High | API rate limiting, allows bursts |
| Leaky Bucket | No | Low | High | Protecting downstream at fixed rate |

**Token bucket vs leaky bucket:** Token bucket is best for user-facing APIs — it allows short bursts (good UX for legitimate clients). Leaky bucket is best for protecting downstream systems that can't handle bursts.

**Distributed rate limiting trade-off:** Redis-based shared counters are accurate but add network RTT (~1ms) to every request. Local approximate counters (each node enforces N/shards limit) are faster but can allow N × nodes requests in a burst before syncing.

---

## 4. Best Industrial Approach

**Token bucket via Redis** is the universal production standard. AWS API Gateway, Stripe, GitHub, and Cloudflare all use variants of it.

**Stripe's approach:** Token bucket per API key with per-endpoint overrides. Low-cost endpoints (GET /customers) get higher limits than high-cost ones (POST /charges). Returns `Retry-After` header on 429.

**Cloudflare's approach:** Rate limiting at the edge — before requests reach origin. Uses sliding window counters distributed across Cloudflare's global network.

**AWS API Gateway:** Built-in token bucket throttling. Configurable per-method. Integrates with AWS WAF for IP-based blocking.

**Production headers standard:**
```
HTTP/1.1 429 Too Many Requests
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1700000060
Retry-After: 30
```

**Defense layering:**
1. CDN/WAF layer — block known malicious IPs, volumetric DDoS
2. API Gateway — token bucket per API key/endpoint
3. Application layer — business rule limits (5 login attempts/15min per username)
4. Database query limits — per-connection query rate, circuit breakers on downstream

**For auth endpoints specifically:** Rate limit on both IP AND username/email independently. Credential stuffing comes from thousands of IPs (bypasses per-IP limits) targeting one account. Rate limiting on username/email catches this.

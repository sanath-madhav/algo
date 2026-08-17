# Rate Limiting

## Why Rate Limit?

- Protect backend services from overload (DDoS, traffic spikes)
- Enforce fair usage across tenants
- Prevent abuse (credential stuffing, scraping, spam)
- Monetization: different limits for different pricing tiers

Rate limits are typically applied per: API key, IP address, user ID, or combination.

## Algorithms

### Fixed Window Counter
Divide time into fixed windows (e.g., 1 minute). Count requests per window. Reset at window boundary.

```
Window: [00:00 – 01:00]  Limit: 100 req/min
Requests: 1, 2, 3... 100 → allow
Request 101 → reject (429 Too Many Requests)
[01:00 – 02:00] → counter resets
```

**Problem: Boundary burst** — 100 requests in last second of window 1 + 100 in first second of window 2 = 200 requests in 2 seconds while each window shows ≤100.

### Sliding Window Log
Log timestamp of every request. On new request: remove timestamps older than window; count remaining; allow or reject.

```
Window: 60s, Limit: 100
Timestamps: [59.1s, 59.5s, 59.8s, 60.2s, ...]
On request at t=60.5: remove timestamps < 0.5; count remaining
```

**Pros**: Precise — no boundary burst  
**Cons**: Memory-intensive: stores every request timestamp per user

### Sliding Window Counter (Hybrid)
Approximate sliding window using two fixed windows and weighted average.

```
Current window: 40 requests (30s elapsed of 60s window)
Previous window: 80 requests
Weight of previous = (60-30)/60 = 0.5
Estimated count = 40 + 80 * 0.5 = 80 → allow (limit: 100)
```

**Pros**: Low memory; approximates sliding window well  
**Cons**: Small inaccuracy near boundaries

### Token Bucket (Most Common)
Bucket holds tokens. Each request consumes one token. Tokens refill at a fixed rate.

```
Capacity: 100 tokens
Refill rate: 10 tokens/second
Burst: up to 100 tokens (bucket capacity)

Steady state: can sustain 10 req/s continuously
Burst: can do 100 requests instantly if bucket full
```

**Pros**: Allows bursting up to bucket capacity; smooth long-term rate  
**Cons**: Bucket state must be stored and updated atomically

**Redis implementation**:
```lua
-- Lua script executed atomically
local tokens = redis.call('GET', key)
tokens = tonumber(tokens) or capacity
local now = tonumber(ARGV[1])
local last = tonumber(redis.call('GET', key..':ts') or now)
local delta = math.max(0, now - last)
tokens = math.min(capacity, tokens + delta * rate)
if tokens >= 1 then
  tokens = tokens - 1
  redis.call('SET', key, tokens)
  redis.call('SET', key..':ts', now)
  return 1  -- allow
else
  return 0  -- reject
end
```

### Leaky Bucket
Requests enter a queue (the bucket). They're processed at a fixed rate, "leaking" out. Excess requests overflow (rejected or queued).

```
Requests → [Queue] → Process at fixed rate (10 req/s)
Overflow → reject
```

**Pros**: Smooth output rate; good for protecting downstream  
**Cons**: Can introduce latency from queuing; no bursting

| Algorithm | Allows Burst | Memory | Precision | Use When |
|-----------|-------------|--------|-----------|---------|
| Fixed Window | Yes (at boundary) | Low | Low | Simple, low-stakes |
| Sliding Window Log | No | High | High | Strict accuracy needed |
| Sliding Window Counter | Slightly | Low | Medium | Good general purpose |
| Token Bucket | Yes | Low | High | API rate limiting (most common) |
| Leaky Bucket | No | Low | High | Protecting downstream at fixed rate |

## Distributed Rate Limiting

A single-process counter doesn't work when many app servers handle requests. Options:

### Centralized Store (Redis)
All app servers check/update a shared Redis counter. Atomic operations (INCR, Lua scripts) ensure correctness.

```
App Server 1 ─┐
App Server 2 ─┤──> Redis (shared counter) ──> allow/deny
App Server 3 ─┘
```

**Pros**: Correct across all nodes  
**Cons**: Redis is a dependency; network RTT added to every request

### Local + Sync (Approximate)
Each node tracks locally and periodically syncs to central store. Less precise but lower latency.

### Gossip Protocol
Nodes share their local counts with each other. Eventually consistent.

## Rate Limit Headers

Clients need to know their current status:

```
HTTP/1.1 200 OK
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 73
X-RateLimit-Reset: 1700000060   (Unix timestamp of next window reset)
Retry-After: 30                 (seconds until retry, on 429)
```

## Rate Limiting Strategies by Use Case

| Use Case | Strategy |
|---------|---------|
| Public API (free tier) | Per API key, token bucket, 1000 req/hour |
| Login endpoint (brute force) | Per IP + per username, fixed window, 10 attempts/15min |
| SMS/Email sending | Per user, token bucket, 5/hour |
| Expensive compute endpoint | Per user, leaky bucket (smooth output) |
| Internal service-to-service | Circuit breaker instead of rate limit |

## Soft vs Hard Limits

- **Hard limit**: Reject requests beyond the limit immediately (429)
- **Soft limit**: Allow occasional bursts above limit; alert but don't block
- **Queueing**: Buffer excess requests; process when capacity allows (adds latency)

## Interview Tips

- Token bucket is the most common in practice — know it in detail.
- Distributed rate limiting via Redis is the standard approach — mention Lua scripts for atomicity.
- Always mention the `Retry-After` header and 429 status — shows you think about the client experience.
- For authentication endpoints, rate limit by both IP and username/email to prevent distributed credential stuffing.
- Rate limiting and circuit breakers are complementary, not alternatives — mention both in resilience discussions.

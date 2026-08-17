# Circuit Breaker & Resilience Patterns

## The Cascading Failure Problem

In a distributed system, a slow or failing downstream service can cause callers to queue requests, exhaust thread pools, and cascade the failure upward.

```
Service A → Service B → Service C (slow, 5s timeout)
Service B threads exhausted waiting for C
Service A threads exhausted waiting for B
→ Entire system slow/unresponsive from one slow service
```

Resilience patterns prevent cascading failures and help systems degrade gracefully.

## Circuit Breaker

Inspired by electrical circuit breakers. Monitors calls to a downstream service; "opens" the circuit when failures exceed a threshold — stopping calls and failing fast.

### States

```
          ┌────── SUCCESS ─────┐
          ↓                    │
        CLOSED ──FAILURES──> OPEN
        (normal)               │
          ↑                    │
          └─ SUCCESS ─ HALF-OPEN ←─ TIMEOUT ─┘
                       (probe)
```

**CLOSED**: Normal operation. Calls pass through. Tracks failures in a rolling window.

**OPEN**: Failure threshold exceeded. Calls fail immediately without reaching downstream. No real calls made — fast failure.

**HALF-OPEN**: After a recovery timeout, allow a limited number of probe calls. If probes succeed → back to CLOSED. If probes fail → back to OPEN.

### Configuration Parameters

| Parameter | Meaning | Example |
|-----------|---------|---------|
| Failure threshold | % failures to open circuit | 50% |
| Minimum requests | Min calls before threshold applies | 20 |
| Rolling window | Time window for failure counting | 10 seconds |
| Recovery timeout | Wait before trying HALF-OPEN | 30 seconds |
| Probe count | Calls to allow in HALF-OPEN | 3 |

### Implementation Sketch

```python
class CircuitBreaker:
    def __init__(self, failure_threshold=0.5, window=10, timeout=30, min_requests=20):
        self.state = "CLOSED"
        self.failures = 0
        self.successes = 0
        self.last_failure_time = None
        self.failure_threshold = failure_threshold
        self.recovery_timeout = timeout
        self.min_requests = min_requests

    def call(self, func, *args):
        if self.state == "OPEN":
            if time.now() - self.last_failure_time > self.recovery_timeout:
                self.state = "HALF_OPEN"
            else:
                raise CircuitOpenError("Circuit is OPEN")

        try:
            result = func(*args)
            self.on_success()
            return result
        except Exception as e:
            self.on_failure()
            raise

    def on_success(self):
        if self.state == "HALF_OPEN":
            self.state = "CLOSED"
            self.reset()

    def on_failure(self):
        self.failures += 1
        self.last_failure_time = time.now()
        total = self.failures + self.successes
        if total >= self.min_requests and self.failures / total >= self.failure_threshold:
            self.state = "OPEN"
```

### Fallback Strategies

When circuit is open, instead of propagating an error:

- **Cached response**: Return last known good value from cache
- **Default value**: Return a safe default (empty list, 0, false)
- **Alternative service**: Call a backup/degraded version
- **Error with helpful message**: Tell the user what's happening

```python
def get_recommendations(user_id):
    try:
        return circuit_breaker.call(recommendation_service.get, user_id)
    except CircuitOpenError:
        return cache.get(f"recommendations:{user_id}") or get_popular_items()
```

## Retry Pattern

Automatically retry failed operations. Essential but must be designed carefully.

### Retry Strategies

**Fixed delay**: Wait the same time between each retry.
```
Try 1 → fail → wait 1s → Try 2 → fail → wait 1s → Try 3 → fail → give up
```

**Exponential Backoff**: Double the wait each retry.
```
Try 1 → fail → wait 1s → Try 2 → fail → wait 2s → Try 3 → fail → wait 4s → Try 4
```

**Exponential Backoff + Jitter**: Add randomness to avoid synchronized retries (thundering herd).
```python
def delay(attempt, base=1.0, max_delay=60.0):
    return min(max_delay, base * (2 ** attempt) + random.uniform(0, 1))
```

### What to Retry

| Error | Retry? | Why |
|-------|--------|-----|
| 429 Too Many Requests | Yes | Rate limited; wait Retry-After |
| 500 Server Error | Yes | Transient; may recover |
| 502/503 | Yes | Gateway/service temporarily down |
| 408 Request Timeout | Yes | Network issue |
| 400 Bad Request | No | Client error; retrying won't help |
| 401 Unauthorized | No | Credentials issue |
| 404 Not Found | No | Resource doesn't exist |

**Idempotency requirement**: Only retry idempotent operations, or use idempotency keys to safely retry non-idempotent operations.

## Bulkhead Pattern

Isolate failures between system components by giving each its own resource pool (like watertight compartments on a ship).

```
Without bulkhead:
  Shared thread pool (20 threads)
  Service A slow → eats all 20 threads
  Service B requests queue indefinitely

With bulkhead:
  Service A thread pool: 10 threads
  Service B thread pool: 10 threads
  Service A slow → only A's pool affected; B still has 10 threads
```

**Implementation approaches**:
- Thread pool per dependency
- Semaphore per dependency (limit concurrent calls)
- Process/container isolation

## Timeout Pattern

Never wait indefinitely. Set timeouts at every service boundary.

```
Client timeout: 5s
Service A timeout on B: 2s
Service B timeout on C: 1s

If C takes 3s:
  B times out after 1s → B returns error
  A times out after 2s (redundant but catches other cases)
  Client times out after 5s (final backstop)
```

**Cascading timeout budget**: Leave time for retries and processing at each level:
```
Client budget: 5s
  → Service A processing: 1s
  → Service B call budget: 3s (with 1 retry)
    → Service B processing: 0.5s
    → Service C call budget: 1.5s
      → Service C processing: 1s
```

**Timeouts must be context-propagated**: If client cancelled its request, cancel all downstream calls too (Go's context.Context, Java's Thread interruption, gRPC deadlines).

## Rate Limiting on the Client Side

The caller can also limit how fast it calls downstream — protective throttling.

```
If I've been rate-limited (429), back off before retry
If response times are high, reduce call rate proactively
```

## Combining Patterns (Defense in Depth)

Real resilience uses multiple patterns together:

```
ClientCall:
  1. Check rate limit (don't overwhelm downstream)
  2. Check circuit breaker state (don't call open circuit)
  3. Set timeout on call
  4. Make call to bulkhead'd thread pool
  5. On timeout/error: retry with exponential backoff + jitter
  6. On circuit open or max retries: use fallback
  7. Record metrics for all of the above
```

**Libraries that do this for you**:
- **Resilience4j** (Java): Circuit breaker, retry, rate limiter, bulkhead, timeout, cache
- **Hystrix** (Java, Netflix, deprecated): Same; Resilience4j is the successor
- **Polly** (.NET): All patterns
- **Istio / Envoy** (service mesh): Circuit breaking, retries, timeouts at infrastructure level — no code changes

## Health Checks

Every service exposes:
- `/health/live`: Is the process alive? (Kubernetes liveness probe — restart if fails)
- `/health/ready`: Is the service ready to serve traffic? (Kubernetes readiness probe — remove from LB if fails)

```json
GET /health/ready
{
  "status": "ready",
  "checks": {
    "database": "ok",
    "cache": "ok",
    "downstream_service": "degraded"   ← circuit breaker is open
  }
}
```

## Interview Tips

- Circuit breaker is the first pattern to mention for handling downstream failures — interviewers expect it.
- Always describe all three states and the transitions. Missing HALF-OPEN is a red flag.
- Pair circuit breaker with: retry (retry before opening) + fallback (what to return when open) + bulkhead (isolate pools) + timeout (don't wait forever).
- Mention that service meshes (Istio/Envoy) can implement circuit breaking at the infrastructure level — zero code changes, works across languages.
- Jitter on backoff is subtle but important — shows awareness of thundering herd.

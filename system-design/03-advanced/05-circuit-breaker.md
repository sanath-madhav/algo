# Circuit Breaker & Resilience Patterns

---

## 1. Problem

In distributed systems, failures cascade. A slow or failing downstream service kills the caller — and every service above it:

- **Thread pool exhaustion:** Service A calls Service B (5s timeout). 100 concurrent requests → 100 threads blocked waiting for B → A's thread pool is full → A starts rejecting all requests → A's callers fail → cascading outage.
- **No fast failure:** Without a circuit breaker, every request to a broken service waits the full timeout before failing. 5s timeout × 1000 RPS = 5000 pending connections consuming memory and threads.
- **Retry storms:** On B's failure, A retries. So does every other caller. B was just starting to recover — it gets hit with 10× normal traffic and collapses again.
- **Dependent services can't self-heal:** If A keeps hammering B with requests even while B is recovering, B never gets breathing room to restart.
- **No partial degradation:** Without graceful degradation, any dependency failure = full service failure, even when the dependency is non-critical.
- **Hidden failures:** Without health monitoring, services fail silently. Operators discover problems from user complaints, not from alerts.

---

## 2. Solutions

### Solution A — Circuit Breaker

Monitors calls to downstream services. When failures exceed a threshold, "opens" the circuit — all subsequent calls fail immediately without reaching the downstream service.

**Three states:**

```
CLOSED (normal):
  All calls pass through → track success/failure rate
  If failure rate > threshold over rolling window → OPEN

OPEN (failing):
  All calls fail immediately (no network call made)
  Return fallback response / throw CircuitOpenException
  After recovery timeout → HALF-OPEN

HALF-OPEN (testing):
  Allow N probe requests through
  If probes succeed → CLOSED (recovered)
  If probes fail   → OPEN (still broken)
```

**Configuration:**
```
failure_threshold:    50%      (open if >50% of calls fail)
min_requests:         20       (don't open on first few requests)
rolling_window:       10s      (count failures over last 10 seconds)
recovery_timeout:     30s      (wait 30s before trying HALF-OPEN)
probe_count:          3        (allow 3 probe requests in HALF-OPEN)
```

**Fallback strategy when circuit is open:**
- Return cached last-known-good response
- Return a default/empty response ("no recommendations" instead of crash)
- Call a degraded backup service
- Queue the request for later processing

### Solution B — Retry with Exponential Backoff + Jitter

Automatically retry failed requests with increasing delays. Jitter prevents synchronized retries from all clients (thundering herd).

```python
def retry_with_backoff(func, max_attempts=4, base_delay=1.0, max_delay=60.0):
    for attempt in range(max_attempts):
        try:
            return func()
        except RetriableError:
            if attempt == max_attempts - 1:
                raise
            delay = min(max_delay, base_delay * (2 ** attempt))
            jitter = random.uniform(0, delay * 0.1)
            time.sleep(delay + jitter)
```

**Only retry retriable errors:**

| Retry ✓ | Don't Retry ✗ |
|---------|---------------|
| 429 Too Many Requests (after Retry-After) | 400 Bad Request |
| 500, 502, 503, 504 | 401 Unauthorized |
| Connection timeout | 403 Forbidden |
| DNS failure | 404 Not Found |

### Solution C — Bulkhead

Isolate resources between downstream dependencies. Failure in one bulkhead doesn't starve others.

```
Without bulkhead:
  Shared pool: 20 threads
  ServiceB slow → consumes all 20 threads
  ServiceC calls → all rejected (no threads left)

With bulkhead:
  ServiceB pool: 10 threads (max)
  ServiceC pool: 10 threads (max)
  ServiceB slow → only its 10 threads affected
  ServiceC → still has 10 threads available
```

**Bulkhead implementations:**
- Thread pool per downstream (hard isolation)
- Semaphore per downstream (soft limit on concurrent calls)
- Container/process isolation (strongest, most overhead)

### Solution D — Timeout

Never wait indefinitely. Set timeout at every service boundary. Propagate the deadline context downstream.

```
User request (5s budget)
  → Service A processing: 0.5s
  → Service B call (budget remaining: 4.5s, set timeout: 3s)
    → Service B processing: 0.3s
    → Service C call (budget: 2.7s, set timeout: 2s)
      → DB query (1s)
```

**Timeout budget propagation:** Pass `deadline` or remaining timeout via headers so downstream services know not to waste time if the upstream already timed out. gRPC handles this natively via `context.Deadline`.

### Solution E — Health Checks

Services expose readiness and liveness endpoints. Orchestration layer (Kubernetes) uses them to route traffic and restart unhealthy instances.

```
/health/live  → Is the process alive? 200 = yes, restart if returns non-2xx
/health/ready → Is the service ready to serve? 200 = yes, remove from LB if non-2xx

Response:
{
  "status": "ready",
  "dependencies": {
    "database": "ok",
    "redis": "ok",
    "payment_gateway": "degraded"  ← circuit breaker is open; service degraded but serving
  }
}
```

---

## 3. Trade-offs

| Pattern | Protects Against | Cost / Risk |
|---------|-----------------|------------|
| Circuit Breaker | Thread exhaustion, cascading failures | Fallback complexity; false positives (opens on transient spike) |
| Retry | Transient failures | Can amplify load on recovering service; retry storms without jitter |
| Bulkhead | One dependency starving others | More complex resource management; idle capacity wasted |
| Timeout | Infinite hangs | Too short = false failures; too long = cascading slowdown |
| Health checks | Serving traffic to unhealthy instances | Health check must not be too expensive (creates its own load) |

**Circuit breaker false positives:** A brief spike in latency (GC pause, DNS hiccup) can open the circuit unnecessarily. Mitigation: use a sliding window (count failures in last 10s, not all time) and require a minimum number of requests before opening.

**Retry amplification:** If 1000 callers each retry 3 times, a service that was at 1000 RPS now receives 3000 RPS — 3× its normal load — right when it's already struggling. Use circuit breakers (fail fast after threshold) and jitter to prevent this.

---

## 4. Best Industrial Approach

**Resilience4j (Java)** — the successor to Netflix Hystrix. Provides circuit breaker, retry, rate limiter, bulkhead, time limiter as composable decorators. The standard for JVM services.

```java
CircuitBreakerConfig config = CircuitBreakerConfig.custom()
    .failureRateThreshold(50)
    .waitDurationInOpenState(Duration.ofSeconds(30))
    .slidingWindowSize(10)
    .build();

CircuitBreaker cb = CircuitBreakerRegistry.of(config).circuitBreaker("paymentService");
Supplier<Response> decorated = CircuitBreaker.decorateSupplier(cb, paymentService::charge);
Try.ofSupplier(decorated).recover(ex -> fallbackResponse);
```

**Polly (.NET)** — equivalent for C#. Policy-based resilience with fluent API.

**Istio / Envoy (Service Mesh)** — circuit breaking, retries, and timeouts at the infrastructure level. Zero application code changes. Configured via `DestinationRule` YAML. All services in the mesh get resilience automatically.

```yaml
apiVersion: networking.istio.io/v1alpha3
kind: DestinationRule
spec:
  trafficPolicy:
    connectionPool:
      tcp:
        maxConnections: 100
    outlierDetection:
      consecutiveErrors: 5
      interval: 30s
      baseEjectionTime: 30s   # circuit break for 30s on 5 consecutive errors
```

**Production defense-in-depth stack:**
1. **CDN/WAF layer** — rate limiting, IP blocking, DDoS absorption
2. **API Gateway** — per-client rate limits, timeout enforcement
3. **Service mesh (Istio)** — service-level circuit breakers, retries, mTLS
4. **Application layer (Resilience4j)** — business-logic-aware fallbacks
5. **Health checks** — Kubernetes liveness + readiness probes on every pod
6. **Alerting** — circuit breaker state changes → PagerDuty; consumer lag → alert

**Netflix's production learnings:** Hystrix (their circuit breaker) was critical for their microservices architecture at scale. Key insight: a service should actively degrade — serve a partial response or default — rather than propagating failures. "Fail fast, degrade gracefully" is the production mantra.

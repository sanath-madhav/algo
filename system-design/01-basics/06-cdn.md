# Content Delivery Network (CDN)

## What It Does

A CDN is a geographically distributed network of servers (called **Points of Presence** or **PoPs**) that cache content close to end users. The goal: reduce latency by serving content from a server near the user, rather than from a distant origin server.

```
Without CDN:
  User (London) ─────────────────────────> Origin (Virginia) [~100ms]

With CDN:
  User (London) ──> CDN PoP (London) [~5ms]
                    CDN PoP ──> Origin (if miss) [100ms, but cached]
```

## How It Works

1. User requests `https://example.com/logo.png`
2. DNS resolves the CDN's hostname (via Anycast or GeoDNS) to the nearest PoP
3. PoP checks its cache:
   - **Cache hit**: Return cached asset immediately
   - **Cache miss**: Fetch from origin, cache it, return to user
4. Subsequent requests for the same asset from nearby users hit the PoP cache

## Push vs Pull CDN

### Pull CDN (Most Common)
CDN fetches content from origin on first request (cache miss), caches it for subsequent requests.

```
First request:  User → CDN miss → Origin → CDN caches → User
Later requests: User → CDN hit → User (fast)
```

**Pros**: Simple setup; CDN manages what gets cached based on actual demand  
**Cons**: First user after expiry gets a slow response (cache miss penalty)

**Examples**: CloudFront, Cloudflare, Fastly

### Push CDN
You proactively upload content to CDN nodes before users request it.

```
You → Upload to CDN nodes → (cached everywhere preemptively)
User → CDN hit (always)
```

**Pros**: No cache miss on first request; good for large, predictable content  
**Cons**: Requires managing uploads; wastes storage for rarely accessed content  
**Use when**: Known large files (game downloads, video files, software releases)

## Cache Control Headers

The origin server controls CDN caching behavior via HTTP headers.

```
Cache-Control: max-age=86400, public        → Cache for 24 hours, anyone can cache
Cache-Control: no-store                      → Never cache (sensitive data)
Cache-Control: no-cache                      → Cache but revalidate before serving
Cache-Control: private                       → Browser only, not CDN
Cache-Control: stale-while-revalidate=3600  → Serve stale while refreshing in background
ETag: "abc123"                               → Version identifier for conditional requests
Last-Modified: Mon, 01 Jan 2024 00:00:00 GMT
```

**Conditional requests** (reduce bandwidth):
```
Client: GET /logo.png, If-None-Match: "abc123"
Server: 304 Not Modified (no body — client uses cached copy)
```

## What to Cache on a CDN

| Content Type | Cache? | TTL |
|-------------|--------|-----|
| Images, fonts, icons | Yes | Days to weeks |
| JS/CSS bundles (with hash in filename) | Yes | Years (immutable) |
| HTML pages | Sometimes (careful) | Minutes to hours |
| API responses | Sometimes (public, read-heavy) | Seconds to minutes |
| Auth-gated content | No | — |
| User-specific data | No | — |

**Cache-busting**: Append content hash to filenames (`app.a3f9b2.js`) so CDN caches indefinitely; new deploys produce new filenames, bypassing old cache automatically.

## CDN Features Beyond Caching

### DDoS Protection
CDN absorbs volumetric attacks at the edge. Cloudflare, for example, processes enormous traffic at PoPs and filters malicious traffic before it reaches origin.

### SSL/TLS Termination
CDN handles TLS at the edge — faster handshakes for users, reduced load on origin.

### WAF (Web Application Firewall)
Block malicious requests at the CDN edge (SQLi, XSS, bot traffic, IP reputation).

### Image Optimization
On-the-fly resizing, format conversion (WebP, AVIF), compression. Serve the right size for each device.

### Edge Functions / Edge Computing
Run code at CDN PoPs (Cloudflare Workers, Lambda@Edge). For A/B testing, authentication, request transformation without hitting origin.

### Video Streaming
Chunked video delivery (HLS, MPEG-DASH). CDN handles segment delivery; origin handles transcoding.

## CDN Invalidation

When you update content, you need to purge the old cached version.

- **Purge by URL**: Invalidate specific assets immediately
- **Purge by tag**: Tag related assets; purge all tagged items at once (Fastly, Cloudflare)
- **Wait for TTL**: Simplest; acceptable if TTL is short or staleness is OK

**Soft purge / Stale-while-revalidate**: Mark as stale but serve stale content while fetching fresh. Zero downtime, no cache miss penalty.

## Interview Tips

- CDN is one of the first optimizations to mention for any global or high-traffic system.
- Distinguish between cacheable (static) and non-cacheable (dynamic, auth-gated) content.
- Cache-busting with filename hashes is essential for zero-downtime deploys — always mention it.
- For API responses, mention surrogate keys/cache tags as a way to surgically invalidate related responses.
- Edge functions are a newer pattern for moving logic closer to the user — relevant for personalization, auth, geo-routing.
- Major CDNs to know: **Cloudflare**, **AWS CloudFront**, **Fastly**, **Akamai**.

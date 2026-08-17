# CDN — Content Delivery Network

---

## 1. Problem

When all content is served from a single origin server:

- **Geographic latency:** A user in Tokyo fetching content from a Virginia server experiences 150–200ms of network latency — before any processing.
- **Origin overload:** Every user worldwide hammers the same servers. A viral video or global product launch takes down the origin.
- **Bandwidth cost:** Transferring large assets (images, video, JS bundles) from origin to every user globally is expensive.
- **No DDoS protection:** Volumetric attacks hit the origin directly.
- **Slow initial load:** Cold caches after a deploy mean every user gets origin latency until caches warm.

---

## 2. Solutions

### Solution A — Pull CDN (Most Common)

CDN fetches content from origin on first request (cache miss), caches it at the edge PoP, serves all subsequent requests from cache.

```
First request (Tokyo):
  User → Tokyo PoP → cache miss → Virginia origin → cache → User
  Latency: 180ms (origin RTT)

Subsequent requests (Tokyo):
  User → Tokyo PoP → cache hit → User
  Latency: 5ms (edge RTT)
```

Origin only handles cache misses — a tiny fraction of total traffic.

### Solution B — Push CDN

You proactively upload content to CDN PoPs before users request it. Used for large, known files (software installers, game patches, pre-recorded video).

```
You → CDN upload API → propagates to all PoPs
User → nearest PoP → always a cache hit
```

### Solution C — Cache-Control via HTTP Headers

```
Cache-Control: max-age=86400, public       → CDN caches for 24 hours
Cache-Control: no-store                     → Never cache (auth pages)
Cache-Control: s-maxage=3600               → CDN cache 1h; browser cache separate
Cache-Control: stale-while-revalidate=600  → Serve stale while fetching fresh
ETag: "a3f9b2c1"                            → Version hash for conditional requests
```

### Solution D — Cache Busting

Append a content hash to filenames so CDN caches assets forever. A new deploy produces new filenames, bypassing the old cache automatically.

```
app.js        → app.a3f9b2.js   (cache forever: max-age=31536000, immutable)
style.css     → style.7d21e3.css
```

HTML files remain un-versioned with a short TTL so they always fetch fresh asset manifests.

### Solution E — Edge Functions

Run application code at CDN PoPs. Zero-latency decisions for routing, auth, A/B testing, personalization — without a round-trip to origin.

```
Request → CDN edge function (runs in ~2ms at PoP):
  → Auth check (JWT validation at edge)
  → A/B assignment (route to experiment variant)
  → Geo-based redirect
  → Bot detection and blocking
```

---

## 3. Trade-offs

| Decision | Benefit | Cost/Risk |
|----------|---------|----------|
| Pull CDN | Zero maintenance; warms naturally | First-user-after-expiry gets origin latency |
| Push CDN | No cold-start; guaranteed cache hit | Must manage uploads; wastes storage for rarely-accessed content |
| Long TTL | Maximum cache efficiency | Stale content until TTL expires; need cache busting |
| Short TTL | Fresh content | Higher origin load; partial CDN benefit |
| Edge functions | Latency-free logic at edge | Limited compute environment; can't access origin DB directly |
| Cache everything | Maximum speed | Accidentally caching auth-gated or user-specific content is a security incident |

**The staleness risk:** Caching HTML pages aggressively means users see an outdated page after a deploy. Solution: keep HTML TTL short (5 minutes) or use Surrogate-Control headers that CDNs respect but browsers ignore.

---

## 4. Best Industrial Approach

**Cloudflare** is the most widely adopted CDN globally — free tier, DDoS protection included, edge functions (Workers), and image optimization.

**AWS CloudFront** — tight AWS integration; signed URLs for private content; Lambda@Edge for complex routing; used by Amazon.com, Twitch.

**Fastly** — used by GitHub, Spotify, The New York Times. Instant purge (< 150ms globally), surrogate keys for surgical invalidation.

**Production static asset pattern (universal):**
1. Build pipeline generates content-hashed filenames
2. Upload to S3 (or GCS)
3. CloudFront (or Cloudflare) in front of S3
4. `Cache-Control: public, max-age=31536000, immutable` on all hashed assets
5. HTML: `Cache-Control: no-cache` with `ETag` for conditional requests
6. Purge HTML/manifest on deploy; hashed assets never need purging

**Video delivery pattern (Netflix/YouTube):**
- Segment video into 2–10 second chunks
- CDN caches chunks at edge; serves HLS/DASH segments
- Pre-warm CDN for anticipated viral content (batch push before publish)
- Multi-CDN strategy: route between providers based on real-time performance to prevent single-CDN outage

**Security:** CDN is your first line of DDoS defense. Enable Cloudflare or AWS Shield at the CDN layer. Never expose origin IP publicly — all traffic must flow through CDN.

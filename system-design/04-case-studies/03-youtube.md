# Video Streaming Platform (like YouTube)

---

## 1. Problem

Designing a video platform at YouTube's scale forces solutions to problems that don't exist in typical web applications:

- **Upload size and reliability:** Videos are gigabytes. Routing a 10 GB upload through an API server wastes bandwidth, occupies server threads for hours, and fails on any network hiccup. Resumable upload to object storage is required.
- **Format diversity:** Uploaded videos arrive in MOV, AVI, MKV, HEVC, and hundreds of other formats. Different clients (iOS, Android, old browsers, smart TVs) support different codecs. A single uploaded file cannot be served directly.
- **Adaptive bitrate requirement:** A user on a slow 3G connection and a user on gigabit fiber cannot be served the same file. The player must dynamically switch quality based on available bandwidth, or buffering makes the service unusable.
- **Transcoding throughput:** 500 hours of video uploaded per minute. Transcoding 1 hour of 4K video to 6 renditions serially takes hours per video. Sequential processing cannot keep up.
- **CDN cost and latency:** 1 billion hours watched per day. Serving all video from a single origin (S3 bucket) would both saturate the network and produce intolerable latency for users in distant regions.
- **View count accuracy at scale:** Billions of views per day across millions of videos. `UPDATE view_count = view_count + 1` at this rate causes hot-row contention and DB write storms.
- **Search relevance:** A simple text match on titles doesn't capture intent. Search must incorporate engagement signals (views, watch time, CTR) and auto-generated transcripts to surface relevant content.

---

## 2. Solutions

### Solution A — Upload Pipeline

**Step 1: Signed URL upload (bypass API server)**

```
Client
  │── POST /api/videos/init ──────────────> API Server
  │<── { upload_url (signed S3 URL), video_id }
  │── PUT video chunks ────────────────────> S3 directly (multipart/resumable)
  │── POST /api/videos/{id}/complete ─────> API Server
                                            └── enqueue "VideoUploaded" → Kafka
```

The API server never touches video bytes — it only creates a DB record and returns a signed S3 URL. The client uploads directly to S3 using multipart upload (resumable from the last chunk on failure).

**Step 2: Transcoding pipeline**

```
Kafka: "VideoUploaded" { video_id, raw_s3_path }
    ↓
Transcoding Coordinator
    ├── Split raw video into 10-second segments
    ├── Enqueue parallel transcode jobs:
    │     TranscodeJob(240p) → Worker Pool
    │     TranscodeJob(480p) → Worker Pool
    │     TranscodeJob(720p) → Worker Pool
    │     TranscodeJob(1080p) → Worker Pool
    │     TranscodeJob(2160p) → Worker Pool (4K / premium)
    ├── Workers use FFmpeg; auto-scale based on queue depth
    └── All complete → reassemble segments → write output to S3
                    → publish "VideoReady" event
                    → update DB status: "ready"
```

**Output files per video:**
```
video_240p.mp4, video_360p.mp4, video_480p.mp4,
video_720p.mp4, video_1080p.mp4, video_2160p.mp4,
video.webm (for Chrome/Firefox without H.264),
thumbnail.jpg (auto-generated at 10s mark),
master.m3u8  (HLS manifest listing all renditions)
```

### Solution B — Adaptive Bitrate Streaming (HLS)

Never serve a single quality. Split video into 2–10 second segments; let the player switch renditions on each segment boundary.

**HLS manifest structure:**
```m3u8
# master.m3u8 (returned by API)
#EXTM3U
#EXT-X-STREAM-INF:BANDWIDTH=400000,RESOLUTION=640x360
360p/segment.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=1500000,RESOLUTION=1280x720
720p/segment.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=5000000,RESOLUTION=1920x1080
1080p/segment.m3u8

# 720p/segment.m3u8 (rendition playlist)
#EXTM3U
#EXT-X-TARGETDURATION:10
#EXTINF:10.0,
segment_001.ts
#EXTINF:10.0,
segment_002.ts
```

Player algorithm:
1. Fetch master manifest → choose starting rendition
2. Download segments; monitor download speed
3. Switch up or down rendition based on bandwidth estimate
4. Prefetch next 2–3 segments while playing current one

### Solution C — CDN Strategy

```
User in Tokyo
     ↓
CDN PoP in Tokyo
     ├── CACHE HIT: serve video segments directly  (<10ms)
     └── CACHE MISS: fetch from S3 origin, cache locally
```

CDN caches:
- Video segments: hot videos at edge; long-tail videos fetched on-demand
- Manifests: short TTL (update when quality variants change)
- Thumbnails: indefinitely (content-addressed by content hash)

**Cache warming:** Pre-position segments for trending/viral content to edges before traffic spike hits.

### Solution D — View Count at Scale

Direct DB write (`UPDATE view_count = view_count + 1`) fails at billions of views/day.

```python
# On each view:
INCR view_count:video_123           # Redis atomic counter (in-memory)

# Every 60 seconds, background flusher:
count = GETDEL view_count:video_123
UPDATE videos SET view_count = view_count + count WHERE id = 123
```

Redis atomic INCR handles millions of increments/second per key. Flusher batches writes to the DB once per minute.

### Solution E — Search (Elasticsearch)

Index title, description, channel name, tags, and auto-generated transcripts. Rank by relevance score combined with engagement signals.

```json
{
  "video_id": "abc123",
  "title": "How to make pasta carbonara",
  "tags": ["cooking", "italian", "pasta"],
  "transcript": "Today we're making pasta carbonara...",
  "view_count": 1250000,
  "watch_time_ratio": 0.72,
  "ctr": 0.08
}
```

Ranking = TF-IDF relevance × (views × watch_time_ratio × ctr) + freshness boost.

### Solution F — Storage Architecture

| Layer | Storage | Content |
|-------|---------|---------|
| Raw uploads | S3 (private) | Original uploaded files |
| Processed video | S3 (private) | All transcoded renditions |
| CDN cached | CloudFront / Akamai | Hot segments served globally |
| Thumbnails | S3 + CDN | Content-addressed |
| Video metadata | PostgreSQL | Title, status, view_count, channel |
| Search index | Elasticsearch | Searchable fields + engagement signals |
| View counters | Redis → flush to DB | High-frequency, batched write |

---

## 3. Trade-offs

| Decision | Benefit | Risk |
|----------|---------|------|
| Direct S3 upload (signed URL) | API server not bottlenecked by video bytes | Complexity: client must handle multipart upload; signed URL expiry |
| Segment-level parallel transcoding | Minutes per video, not hours | Coordinator complexity; segment reassembly logic |
| HLS adaptive bitrate | Smooth playback across all bandwidth conditions | Player complexity; more segments to store and cache |
| CDN-first delivery | Global low latency; offloads origin | Cost (CDN egress); eventual consistency on manifest updates |
| Redis view count batching | DB not hammered by hot-row updates | Slight count inaccuracy (data loss on Redis crash without AOF/RDB) |
| Elasticsearch for search | Rich ranking; full-text; transcript search | Eventual consistency; sync latency from DB to index |
| Transcoding workers (auto-scale) | Handles upload bursts | Cold start latency; spot instance interruption |

**Transcoding capacity math:**
- 500 hours uploaded/minute
- Each video → 5 renditions × average 1 CPU-hour per rendition = 2500 CPU-hours/minute
- At 10 minutes to transcode (10× realtime) = 250 CPU-cores sustained, with bursts to 500+

**CDN cost vs latency trade-off:**
- Cache all videos at all PoPs: maximum hit rate, prohibitive storage cost
- Cache only hot videos at edges (top 10%): covers 90%+ of traffic, 10% cache misses route to origin

---

## 4. Best Industrial Approach

**YouTube's actual architecture:**
- Videos stored in Google's distributed storage (Colossus); served via Google's global CDN (Google Cloud CDN)
- Transcoding runs on Google's internal Borg cluster — massively parallel, segment-level
- HLS and MPEG-DASH both supported; player chooses based on device
- View count uses a distributed counting system; reconciled periodically with authoritative DB
- Search powered by a Google-internal system combining standard IR with engagement signals and ML ranking
- Recommendations: two-stage pipeline — candidate generation (collaborative filtering via matrix factorization), followed by ML ranking model

**AWS production stack:**

| Component | Tool | Why |
|-----------|------|-----|
| Upload | S3 Multipart + presigned URLs | Resumable; direct client-to-S3; no API bottleneck |
| Transcoding | AWS MediaConvert / FFmpeg workers on EC2 spot | Cost-efficient; auto-scaling; segment parallelism |
| Segment storage | S3 | Durable, cheap, 11 nines durability |
| CDN delivery | CloudFront | 400+ global PoPs; S3 as origin |
| Metadata DB | PostgreSQL (RDS) | ACID for video status, ownership |
| View counters | ElastiCache (Redis) → RDS batch flush | High-frequency counter without hot-row |
| Search | OpenSearch (Elasticsearch) | Full-text + ranking |
| Streaming format | HLS (primary) + MPEG-DASH | Device compatibility |
| Recommendations | SageMaker (ML pipeline) → DynamoDB | Offline training, low-latency serving |

**Scalability playbook:**
1. Upload never touches the API tier — signed S3 URLs only; API handles metadata only
2. Transcoding is the bottleneck — shard by video_id and parallelize at segment level
3. CDN handles 95%+ of video bytes — origin S3 serves only cache misses and long-tail content
4. View count is eventually consistent — batch flush every 60s is acceptable; users don't need exact real-time counts
5. Recommend by popularity + ML signals — pure collaborative filtering cold-starts badly; combine with content metadata
6. Monitor CDN offload ratio — below 85% indicates cache miss problem; increase cache TTLs or pre-warm trending content

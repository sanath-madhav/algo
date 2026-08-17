# Case Study: Design a Video Streaming Platform (like YouTube)

## Requirements

### Functional
- Upload videos (any size, up to several hours)
- Process videos: transcode to multiple resolutions/formats
- Stream videos with adaptive bitrate to any device
- Search for videos
- Recommendations
- Likes, comments, subscriptions

### Non-Functional
- 500 hours of video uploaded every minute
- 1 billion hours watched per day
- Low latency video start (< 1s), smooth playback, adaptive quality
- High durability for uploaded content (never lose a video)
- Global availability

## The Upload Pipeline

### Step 1: Upload

Large video uploads (potentially GBs) should not go through the API server.

**Resumable upload with direct-to-storage**:
1. Client requests an upload URL from the API
2. API creates a placeholder record in DB, returns a signed upload URL pointing to object storage (S3)
3. Client uploads video directly to S3 (resumable, chunked: multipart upload)
4. S3 triggers a completion event (or client notifies API)

```
Client
  │── POST /api/videos/init ──────────────> API Server
  │<── { upload_url, video_id } ───────────
  │── PUT {chunks} ──────────────────────> S3 (raw storage)
  │<── 200 OK ──────────────────────────────
  │── POST /api/videos/{id}/complete ────> API Server
                                            │── enqueue transcoding job ──> Message Queue
```

### Step 2: Transcoding Pipeline

Raw uploaded video → multiple formats and resolutions for adaptive streaming.

**Why transcode?**
- Uploaded video may be in any format (MOV, AVI, MKV, HEVC...)
- Users have different devices and bandwidths
- Streaming requires specific container formats (HLS, MPEG-DASH)

**Output formats**:
```
Input: "video.mov" (raw, 4K, 10GB)

Outputs:
  video_240p.mp4      (low bandwidth, small screens)
  video_360p.mp4
  video_480p.mp4
  video_720p.mp4      (HD)
  video_1080p.mp4     (Full HD)
  video_2160p.mp4     (4K, only for premium)
  video.webm          (for Chrome/Firefox without H.264)
  thumbnail.jpg       (auto-generated at 10s mark)
  manifest.m3u8       (HLS playlist pointing to all renditions)
```

**Parallel transcoding**:

```
Raw video → Split into segments (e.g., 10-second chunks)
Each segment transcoded in parallel across many workers
Segments reassembled → output files written to S3

Transcoding workers: stateless, auto-scaling based on queue depth
```

**Message queue flow**:
```
Upload complete → Kafka: "VideoUploaded" { video_id, raw_s3_path }
                      ↓
             Transcoding Coordinator
                      │
         ├── Enqueue: TranscodeJob(240p)  → Worker Pool
         ├── Enqueue: TranscodeJob(480p)  → Worker Pool
         ├── Enqueue: TranscodeJob(720p)  → Worker Pool
         └── Enqueue: TranscodeJob(1080p) → Worker Pool
                      │ (all complete)
             Update video status: "ready"
             Publish: "VideoReady" event
```

**Tools**: FFmpeg (open source video processing), AWS Elastic Transcoder, AWS MediaConvert, Google Transcoder API

### Step 3: Storage

```
Layer                    Storage           Content
─────────────────────────────────────────────────────
Raw uploads              S3 (private)      Original uploaded files
Processed video          S3 (private)      All transcoded renditions
CDN cached               CloudFront/Akamai Hot video segments served globally
Thumbnails               S3 + CDN          Auto-generated + custom thumbnails
Metadata                 PostgreSQL        Video info, tags, user, view count
Search index             Elasticsearch     Searchable title, description, tags
```

## Video Streaming: Adaptive Bitrate (ABR)

Never stream a single quality. Adapt to the user's bandwidth in real time.

### HLS (HTTP Live Streaming)

Apple's protocol. Video split into short segments (2–10 seconds). Manifest file lists all available renditions.

```m3u8
# master.m3u8 (served to client)
#EXTM3U
#EXT-X-STREAM-INF:BANDWIDTH=400000,RESOLUTION=640x360
360p/segment.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=1500000,RESOLUTION=1280x720
720p/segment.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=5000000,RESOLUTION=1920x1080
1080p/segment.m3u8
```

```m3u8
# 720p/segment.m3u8 (rendition playlist)
#EXTM3U
#EXT-X-TARGETDURATION:10
#EXTINF:10.0,
segment_001.ts
#EXTINF:10.0,
segment_002.ts
...
```

Client player:
1. Fetches master manifest
2. Monitors download speed for each segment
3. Switches to higher/lower rendition based on bandwidth estimate
4. Prefetches next segments while playing current one

### MPEG-DASH

Open standard, similar to HLS. Preferred for non-Apple devices. Works the same way: manifest (MPD file) + segments.

## CDN Strategy

```
User in Tokyo
     ↓
CDN PoP in Tokyo
     ├── Cache HIT: serve video segments directly
     └── Cache MISS: fetch from origin (S3 in US), cache locally
          ↓
        Origin S3 (US East)
```

**What the CDN caches**:
- Video segments: hot videos cached at edge; long-tail videos fetched from origin
- Manifests: cached but with shorter TTL (they update on quality changes)
- Thumbnails: indefinitely cached (content-addressed)

**Cache warming**: Pre-position segments for anticipated viral content (trending videos) to CDN edges before they go viral.

## Metadata and Search

### Video Metadata (PostgreSQL)

```sql
CREATE TABLE videos (
    id           BIGINT PRIMARY KEY,       -- Snowflake ID
    channel_id   BIGINT NOT NULL,
    title        VARCHAR(100),
    description  TEXT,
    status       ENUM('processing', 'ready', 'deleted'),
    visibility   ENUM('public', 'unlisted', 'private'),
    duration_s   INT,
    view_count   BIGINT DEFAULT 0,
    like_count   BIGINT DEFAULT 0,
    thumbnail_url TEXT,
    created_at   TIMESTAMP
);
```

**View count at scale**: Billions of views/day → can't do `UPDATE videos SET view_count = view_count + 1` synchronously.

Solution: Batch counting with Redis.
```
On view: INCR view_count:video_123 (Redis, in-memory)
Periodic flush (every 60s): 
    count = GET view_count:video_123
    UPDATE videos SET view_count = view_count + count WHERE id = 123
    DEL view_count:video_123
```

### Search (Elasticsearch)

Index video title, description, channel name, tags, auto-generated transcripts.

```json
{
  "video_id": "abc123",
  "title": "How to make pasta carbonara",
  "description": "A classic Italian recipe...",
  "tags": ["cooking", "italian", "pasta"],
  "transcript": "Today we're making pasta carbonara...",
  "channel": "CookingWithMario",
  "view_count": 1250000,
  "created_at": "2024-01-01"
}
```

Ranking factors: relevance score × engagement metrics (views, likes, watch time, CTR).

## Recommendations

Recommendation is a separate ML system:
1. **Candidate generation**: Given user history, find candidate videos (collaborative filtering, content-based)
2. **Ranking**: Score candidates by predicted watch probability, freshness, diversity
3. **Filtering**: Remove already-watched, inappropriate content
4. **Serving**: Cache top-N recommendations per user; refresh periodically

**Data inputs**: Watch history, search history, likes, comments, time-of-day, device, geographic trends.

## Architecture Summary

```
Upload:
  Client → API → S3 (raw)
         → Kafka → Transcoding Workers (parallel) → S3 (processed)
         → DB update (status: ready)

Stream:
  Client → CDN (edge) → [hit] → video segments
                     → [miss] → S3 → CDN cache
  Client → API → DB → video metadata + manifest URL

Search:
  Client → Search API → Elasticsearch

Recommendations:
  Offline: ML pipeline → recommendation store (Redis/DynamoDB)
  Online: Client → Rec API → Redis → return ranked list
```

## Interview Tips

- The upload pipeline is often overlooked — describe resumable multipart upload and why the video goes directly to S3 (not through the API server).
- Parallel transcoding is key: segment-level parallelism means a 2-hour video transcodes in minutes, not hours.
- HLS/DASH adaptive bitrate is the standard — explain why: different users have different bandwidth.
- View count at scale is a classic follow-up — the Redis batching approach is the standard answer.
- Separate the concerns: storage (S3), delivery (CDN), metadata (SQL), search (Elasticsearch), recommendations (ML pipeline).

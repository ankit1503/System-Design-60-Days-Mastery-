# Day 49 — Classic Design: Video Streaming Platform

**Learning outcome:** Translate product requirements into APIs, data models, architecture, capacity estimates, failure handling and trade-offs.

## 1. Requirements

Upload, ingest, transcode to multiple resolutions/bitrates, store, publish, search/discover and stream globally. Playback should adapt to bandwidth and device capabilities.

## 2. Upload and processing pipeline

Client uploads to object storage using multipart/resumable upload. An event triggers validation, metadata extraction, transcoding, thumbnail generation and moderation. Job state is durable and retryable; workers are idempotent.

## 3. Adaptive bitrate streaming

Transcode video into multiple renditions. HLS or MPEG-DASH manifests describe segments at different bitrates. Player estimates bandwidth/buffer health and switches quality to avoid stalls. Segment duration, codec/device compatibility and startup latency matter.

## 4. Architecture

```mermaid
flowchart LR
 U[Uploader] --> O[(Object storage)]
 O --> E[Ingest event]
 E --> T[Transcoding workers]
 T --> V[(Rendition storage)]
 V --> CDN[Global CDN]
 C[Player] --> CDN
 API[Metadata API] --> DB[(Metadata DB)]
 C --> API
```

The CDN serves segments; origin storage is shielded. Metadata DB stores title, owner, status, duration and rendition manifest locations.

## 5. Capacity and trade-offs

Video egress dominates cost. Estimate concurrent viewers × average bitrate. 100,000 viewers at 3 Mbps each is 300 Gbps aggregate egress before protocol overhead. CDN hit ratio and regional distribution determine origin load.

## 6. Interview follow-ups

- Why transcode multiple bitrates? Adapt to network/device.
- Why segment? Resume, adaptive switching and CDN caching.
- What if transcoding fails? Retry idempotently, DLQ poison inputs, expose processing state.
- Why CDN? Reduce latency and origin egress.
- How prevent unauthorized playback? Short-lived signed URLs/tokens and entitlement checks.

## Exercise and answer

Design 4K upload from mobile network. **Answer:** resumable multipart upload, checksum, upload session, async transcoding, object lifecycle, CDN delivery and adaptive streaming. Do not transcode synchronously in upload request.

## Further reading
- [Apple HTTP Live Streaming](https://developer.apple.com/streaming/)
- [MPEG-DASH overview](https://dashif.org/)
- [Amazon S3 multipart upload](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpuoverview.html)

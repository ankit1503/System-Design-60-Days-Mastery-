# Day 44 — Pagination, Compression and File Chunking

**Learning outcome:** Understand the specialized technique, its accuracy/consistency/cost trade-offs and where it belongs in a production design.

## Pagination

Offset pagination (`LIMIT 20 OFFSET 100000`) is simple but can become expensive and unstable when rows change. Cursor/keyset pagination uses the last seen stable sort key:
`WHERE (created_at,id) < (?,?) ORDER BY created_at DESC,id DESC LIMIT 20`
A composite index should support the filter/order. Cursor tokens should be opaque, validated and bound to filter/sort parameters. Define snapshot behavior if consistent pagination is required.

## Compression

Compression reduces bytes stored/transferred but costs CPU and can add latency. Choose algorithm and level based on payload, network, CPU and access pattern. Avoid recompressing already-compressed formats such as JPEG or many video codecs. Measure end-to-end time, not only compression ratio.

## File chunking and multipart upload

Large files are split into chunks so uploads can resume after network interruption. Each chunk can have checksum/part number; finalization assembles or commits the object. Define:
- upload session ID and expiry;
- chunk size and maximum count;
- checksum validation;
- duplicate chunk handling;
- cleanup of abandoned uploads;
- final object visibility only after successful completion.

## Range requests and downloads

HTTP Range supports partial downloads and resume. Object storage/CDNs can serve byte ranges for large media. Verify authorization for every upload/download and do not expose predictable public object keys as access control.

## Interview questions
1. Why cursor pagination? Stable and efficient for large changing datasets.
2. Why composite cursor key? Timestamps can tie; add unique ID for deterministic order.
3. Compression trade-off? Less network/storage vs CPU and latency.
4. Why checksums? Detect corruption or incomplete chunks.
5. What if upload completion request repeats? Make finalization idempotent and track state.

## Exercise and answer
A 4 GB mobile upload fails at 80%. **Answer:** use multipart/chunked upload with durable upload ID, per-part checksum and resumable part tracking; expire abandoned sessions and verify complete checksum before publishing the object.

## Further reading
- [RFC 9110 — Range requests](https://www.rfc-editor.org/rfc/rfc9110)
- [Amazon S3 multipart upload](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpuoverview.html)
- [MDN HTTP range requests](https://developer.mozilla.org/en-US/docs/Web/HTTP/Range_requests)

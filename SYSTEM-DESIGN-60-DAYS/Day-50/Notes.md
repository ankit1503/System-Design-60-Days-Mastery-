# Day 50 — Classic Design: File Storage and Synchronization (Dropbox/Drive)

**Learning outcome:** Translate product requirements into APIs, data models, architecture, capacity estimates, failure handling and trade-offs.

## 1. Requirements

Upload/download, folder metadata, sharing, versions, sync across devices, offline edits, conflict handling, large files, deletion and access control.

## 2. Separate metadata from bytes

Metadata DB stores owner, path/name, version, permissions, checksums and object key. Object storage stores file bytes and chunks. This separation supports large payloads and independent scaling.

## 3. Upload protocol

1. Create upload session.
2. Split file into chunks.
3. Upload chunks in parallel/resumably with checksums.
4. Finalize after verifying all parts.
5. Commit metadata version.
6. Emit sync event.

Content-addressed chunk storage can deduplicate identical content, but privacy, reference counting and garbage collection become complex.

## 4. Sync and conflicts

Each device tracks version/cursor. Server sends changes since cursor. Concurrent offline edits create conflicts. Strategies include conflict copies, last-writer-wins (lossy), application merge or CRDTs for supported document types. File binary merge is generally not trivial.

## 5. Architecture

```mermaid
flowchart LR
 C[Desktop/mobile clients] --> API[Sync API]
 API --> M[(Metadata DB)]
 C --> OBJ[(Object storage)]
 API --> Q[(Change event stream)]
 Q --> N[Notification / sync workers]
```

Use signed URLs for direct transfer; enforce permissions at metadata/API boundary. Deletion requires tombstones and eventual garbage collection.

## 6. Interview follow-ups

- How sync large files? Chunking, checksums, resumable upload and delta sync if format supports.
- How handle offline conflict? Version vectors/ETags and conflict copy or merge policy.
- How dedupe? Content hashes and reference counting, with privacy safeguards.
- How share securely? ACL/permission checks and revocable signed access.
- What if client reconnects after long time? Cursor expiry triggers full resync or snapshot.

## Exercise and answer

Two devices edit same file offline. **Answer:** detect concurrent versions using base version/ETag; preserve both as conflict copies or use a merge strategy. Do not silently overwrite one version.

## Further reading
- [Amazon S3 multipart upload](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpuoverview.html)
- [Dropbox engineering blog](https://dropbox.tech/)
- [CRDT overview paper](https://hal.inria.fr/inria-00601707/document)

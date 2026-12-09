# Day 45 — Classic Design: URL Shortener and Pastebin

**Learning outcome:** Translate product requirements into APIs, data models, architecture, capacity estimates, failure handling and trade-offs.

## 1. Requirements

Functional: create short link, redirect, optional custom alias, expiry, analytics and abuse reporting. Non-functional: low redirect latency, high availability, durable mapping, unique keys, abuse protection and predictable retention.

Clarify whether links are public/private, whether edits are allowed, whether analytics must be real-time and what redirect availability target matters.

## 2. APIs

- `POST /v1/links` with long URL, optional alias and expiry.
- `GET /{code}` redirects to destination.
- `GET /v1/links/{id}/analytics` returns aggregated metrics.

Validate URL scheme and destination, prevent unsafe redirects, authenticate creation and rate-limit abuse.

## 3. Data model

`Link(code PRIMARY KEY, owner_id, long_url, created_at, expires_at, status)`
Index owner_id + created_at for user listing. Analytics events can be asynchronous and stored separately.

## 4. Key generation

Random Base62 code avoids exposing sequential volume and can be generated independently, but collisions must be handled with a unique constraint and retry. Counter + Base62 is simple but needs distributed allocation and may reveal creation order. Estimate key space: alphabet size 62 and length 7 gives 62^7 possible codes (about 3.5 trillion).

## 5. Architecture

```mermaid
flowchart LR
 C[Client] --> API[Create API]
 API --> DB[(Link DB)]
 C2[Browser] --> REDIR[Redirect service]
 REDIR --> CACHE[(Cache)]
 CACHE -->|miss| DB
 REDIR -->|async click| Q[(Event queue)]
 Q --> A[Analytics worker]
```

Redirect path is read-heavy: cache hot mappings, keep DB as source of truth, use 301 vs 302 intentionally (301 may be cached by clients). Analytics must not slow redirects.

## 6. Pastebin variation

Pastebin stores text/blob content, not only a URL mapping. Store metadata in DB and content in object storage for large pastes. Add size limits, syntax rendering safety, expiry, access controls, malware/content scanning where appropriate and abuse reporting.

## 7. Capacity example

If 10M redirects/day, average QPS = 10,000,000 / 86,400 ≈ 116 RPS. Peak may be 10× average, around 1,160 RPS. Use measured peak distribution rather than assuming uniform traffic.

## 8. Interview follow-ups

- How avoid collisions? Random key + unique constraint/retry or coordinated sequence allocation.
- What if a link is viral? Cache hot mapping and protect DB with request coalescing.
- 301 vs 302? Permanent vs temporary semantics and caching implications.
- How handle expiry? Check expiry on redirect; async cleanup is storage optimization, not correctness.
- How prevent phishing? Validate schemes, abuse detection, reporting and safe preview policy.

## Exercise and solution

Design for 1B links and 10B redirects/month. **Answer outline:** estimate key space, read/write ratio, shard by code hash, cache hot links, async analytics, expiry index/TTL cleanup, idempotent creation if needed, rate limit and monitor redirect p99/cache hit ratio.

## Further reading
- [System Design Primer](https://github.com/donnemartin/system-design-primer)
- [RFC 9110 — HTTP redirection semantics](https://www.rfc-editor.org/rfc/rfc9110)

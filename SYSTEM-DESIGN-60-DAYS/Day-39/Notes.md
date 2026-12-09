# Day 39 — Encryption, TLS, DDoS Protection and Input Validation

**Learning outcome:** Explain security boundaries and select controls based on threat model and data sensitivity.

## Encryption at rest and in transit
TLS protects data in transit with confidentiality, integrity and server authentication. Encryption at rest protects stored data using storage or application-managed keys. Hashing is one-way and suitable for password verification when using a password-hashing function; encryption is reversible with a key.

## TLS and key management
Validate certificate chains and hostnames; use modern TLS; never disable certificate verification to bypass errors. Store keys in a key-management system, restrict key permissions, audit access and rotate keys. Plan how old data remains decryptable during rotation.

## DDoS and abuse
Attacks may exhaust bandwidth, connection state, CPU, database capacity or expensive endpoints. Defenses include upstream scrubbing, CDN/edge protection, WAF, connection/request limits, rate limiting, caching, quotas and graceful degradation. Autoscaling alone can increase cost without stopping abuse.

## Input validation
Validate type, size, range, format and allowed values at trust boundaries. Use parameterized SQL, safe output encoding, canonicalization and strict file upload validation. Validate on the server even if the client validates too. Store uploaded files privately and generate server-side names.

## Threat modeling
List assets, trust boundaries, entry points, actors and abuse cases. Consider confidentiality, integrity and availability. Never log passwords, access tokens or payment secrets.

## Interview follow-ups
1. TLS vs authorization? Secure transport vs permission to access a resource.
2. Why server-side validation? Clients are untrusted and can bypass UI checks.
3. How protect expensive search? Authentication, per-tenant quotas, query complexity limits, cache and admission control.
4. What is key rotation? Replacing keys with controlled overlap and migration.
5. Does encryption stop data exfiltration by a compromised app? Not if the app is authorized to decrypt the data.

## Exercise
An upload API accepts arbitrary files and stores them in a public web directory. **Answer:** enforce size/content checks, scan as needed, generate safe names, store privately, use authorized downloads/signed URLs, apply quotas and audit access.

## Further reading
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
- [OWASP API Security Top 10](https://owasp.org/www-project-api-security/)
- [RFC 8446 — TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446)

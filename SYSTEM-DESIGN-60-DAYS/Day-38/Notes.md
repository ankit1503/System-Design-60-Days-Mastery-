# Day 38 — Authentication, Authorization, OAuth2, JWT and Sessions

**Learning outcome:** Explain security boundaries and select controls based on threat model and data sensitivity.

## Authentication vs authorization
Authentication proves identity; authorization decides what that identity may do. Enforce object-level authorization at every sensitive endpoint. An opaque session cookie maps to server-side session state; a signed JWT carries claims that can be verified by services but is readable unless encrypted.

## Sessions
Use unpredictable session IDs in Secure, HttpOnly cookies with appropriate SameSite policy. Rotate IDs after login and privilege changes, expire idle/absolute sessions, revoke on logout and protect cookie-based state-changing actions against CSRF. Shared session storage supports multiple stateless API instances.

## OAuth 2.0 and OpenID Connect
OAuth 2.0 is delegated authorization; OpenID Connect adds identity. For modern browser/mobile sign-in use Authorization Code with PKCE via a trusted identity provider. Roles include resource owner, client, authorization server and resource server. Access tokens are short-lived; refresh tokens require secure storage, rotation and reuse detection.

## JWT validation
Validate signature, allowed algorithm, issuer, audience, expiry and relevant claims. Do not trust decoded payloads without signature validation. Do not store secrets in a signed JWT. Revocation requires short lifetimes, token version/denylist or introspection. Rotate signing keys with overlapping verification keys.

## Authorization models
RBAC assigns permissions through roles; ABAC evaluates attributes; relationship-based access checks ownership/team/share relationships. Apply least privilege and deny by default.

## Interview follow-ups
1. JWT vs session? Stateless verification vs centralized revocation/state control; neither is universally better.
2. Is JWT encrypted? Usually no; signed JWT payload is readable.
3. OAuth vs OIDC? Authorization delegation vs identity authentication layer.
4. What is PKCE? Proof Key for Code Exchange protects authorization code flow for public clients.
5. How prevent IDOR? Check ownership/permission on the server for every object access; random IDs are not authorization.

## Exercise
A user edits an order ID in the URL and accesses another person's order. **Answer:** broken object-level authorization. Verify the authenticated principal's permission against the order on every request.

## Further reading
- [OAuth 2.0 RFC 6749](https://www.rfc-editor.org/rfc/rfc6749)
- [OpenID Connect Core](https://openid.net/specs/openid-connect-core-1_0.html)
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)

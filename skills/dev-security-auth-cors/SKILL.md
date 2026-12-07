---
name: dev-security-auth-cors
description: Authentication, authorisation and CORS for web apps - same-origin policy, CORS configuration and preflight, sessions vs tokens, OAuth 2.0/OpenID Connect Authorization Code with PKCE, token storage trade-offs, BFF token handler pattern, refresh token rotation, silent renew, logout and SSO. Use when implementing login, adding an auth library or interceptor, storing tokens, configuring CORS, or debugging CORS/auth errors.
---

# Auth and CORS

## Principles
- [ ] Don't build your own auth. Use an identity provider (Auth0, Entra ID, Keycloak, Cognito…) and a certified OIDC library.
- [ ] Authentication (who) ≠ authorisation (what). The server enforces authorisation on every request; frontend checks (guards, hidden buttons) are UX only.

## Flow
- [ ] SPAs use **Authorization Code + PKCE**. Never the implicit flow; never the password grant.
- [ ] Validate `state` (CSRF) and `nonce` (replay); use exact redirect URIs.
- [ ] Request minimal scopes; short-lived access tokens (5-15 min).

## Token storage (choose and record in ADR)
| Option | Verdict |
|---|---|
| **BFF / token handler**: backend does the OAuth flow, keeps tokens, gives the browser an `HttpOnly; Secure; SameSite` session cookie | **Preferred** for anything sensitive |
| Tokens in memory only, refresh via rotating refresh token | Acceptable for SPAs without a backend; lost on reload unless refresh works |
| `localStorage`/`sessionStorage` | Avoid — readable by any XSS |
- [ ] Refresh tokens rotate on use with reuse detection; bound lifetime.
- [ ] Silent renew via refresh token, not hidden iframes (third-party cookie blocking breaks them).
- [ ] Attach tokens in one place (HTTP interceptor/fetch wrapper), only to your own API origins.
- [ ] On 401: try one refresh (single-flight: queue concurrent requests), then redirect to login. Never loop.

## Logout
- [ ] Clear local state, caches, storage; revoke refresh token; call the IdP end-session endpoint for SSO logout; broadcast logout to other tabs.

## CORS
- [ ] CORS is enforced by browsers to protect users; it is **not** an API security mechanism. Servers still authenticate.
- [ ] Allow-list specific origins; never reflect arbitrary `Origin` with `Access-Control-Allow-Credentials: true`. `*` cannot be used with credentials.
- [ ] Preflight (`OPTIONS`) happens for non-simple requests (custom headers, JSON content type, PUT/DELETE); cache with `Access-Control-Max-Age`.
- [ ] Prefer same-origin (reverse proxy `/api` or a BFF) to avoid CORS entirely.
- [ ] Set `Vary: Origin` when the allowed origin varies.
- [ ] Debug: read the browser console message and the preflight response headers; fix on the server, not with a browser extension or `no-cors`.

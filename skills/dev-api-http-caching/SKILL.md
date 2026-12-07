---
name: dev-api-http-caching
description: HTTP practices for frontend engineers - methods, safety and idempotency, status codes, important headers, cookies and flags, Cache-Control directives, ETag/conditional requests, hashed assets vs index.html caching, CDNs, HTTP/2 and HTTP/3, URL encoding. Use when configuring caching headers, CDN or hosting, deciding status codes, debugging stale content after deploys, or building request URLs.
---

# HTTP and caching

## Semantics
- [ ] GET/HEAD are safe (no side effects); GET, PUT, DELETE are idempotent; POST is not (add an `Idempotency-Key` for retried writes like payments).
- [ ] Status codes mean something: 200/201/204, 304, 400 (malformed) vs 422 (validation), 401 (not authenticated) vs 403 (not allowed), 404, 409 (conflict), 429 (+`Retry-After`), 5xx only for server faults.
- [ ] Error bodies use a consistent shape (e.g. RFC 9457 Problem Details).
- [ ] Query parameters are encoded by an API (`URLSearchParams`, framework params), never string-concatenated.

## Caching strategy for SPAs
| Resource | Header |
|---|---|
| Hashed assets (`main.3f2a1c.js`, fonts, images with hash) | `Cache-Control: public, max-age=31536000, immutable` |
| `index.html` and other un-hashed entry points | `Cache-Control: no-cache` (revalidate every time with ETag) |
| Service worker file | `no-cache` |
| API: user-specific | `private, no-store` for sensitive data, or `private, max-age=0` + ETag |
| API: shared, tolerates staleness | `public, max-age=60, stale-while-revalidate=300` |
- [ ] Deploys never break: new `index.html` points to new hashed files; keep previous assets available for a while for open tabs.
- [ ] `no-cache` ≠ "don't store" (that's `no-store`). `no-cache` = store but revalidate.
- [ ] Use `ETag`/`If-None-Match` so revalidation returns `304` cheaply.
- [ ] `Vary` set correctly (`Accept-Encoding`, `Accept-Language`, `Origin` for CORS); never `Vary: Cookie` on a CDN without thinking.
- [ ] CDN: separate `s-maxage` for shared caches; a purge/invalidation path for urgent fixes.

## Cookies
- [ ] Auth cookies: `HttpOnly; Secure; SameSite=Lax` (or `Strict`); `__Host-` prefix when possible; scoped `Path`, no broad `Domain`.

## Transport
- [ ] HTTPS everywhere with HSTS. HTTP/2+ enabled (multiplexing makes domain sharding and heavy concatenation unnecessary); HTTP/3 where the CDN supports it.
- [ ] Compression: Brotli for text assets; images already compressed.

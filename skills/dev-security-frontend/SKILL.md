---
name: dev-security-frontend
description: Frontend security checklist - XSS prevention and sanitisation, Content Security Policy and secure headers, CSRF and SameSite, clickjacking, regex/ReDoS and URL injection, secrets in bundles, file uploads, payment fields, third-party scripts, SRI and supply chain. Use when rendering user content or HTML, touching innerHTML or sanitiser bypasses, configuring headers or CSP, handling uploads or payments, adding third-party scripts, or doing a security review.
---

# Frontend security

## XSS
- [ ] Render user data as text through the framework's escaping. No `innerHTML`, `outerHTML`, `insertAdjacentHTML`, `document.write`, `dangerouslySetInnerHTML`, Angular `bypassSecurityTrust*` with user-controlled input.
- [ ] If HTML must be rendered (rich text), sanitise with DOMPurify (or the framework sanitiser) with an allow-list, server-side too.
- [ ] Highlighting/formatting is done by splitting text into segments and rendering elements in the template, not by building HTML strings.
- [ ] URLs from users are validated (`https:` / `mailto:` only) before going into `href`/`src` — blocks `javascript:`.
- [ ] No `eval`, `new Function`, string `setTimeout`.
- [ ] Use Trusted Types where supported to make DOM sinks enforceable.

## Headers (set at the server/CDN)
- [ ] `Content-Security-Policy`: nonce- or hash-based `script-src` with `'strict-dynamic'`, `object-src 'none'`, `base-uri 'none'`, `frame-ancestors 'none'|'self'`. Roll out with `Report-Only` first, collect reports, then enforce.
- [ ] `Strict-Transport-Security: max-age=31536000; includeSubDomains`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, `Permissions-Policy` to disable unused features.
- [ ] Clickjacking: `frame-ancestors` in CSP (X-Frame-Options for old browsers).

## CSRF
- [ ] Cookie-authenticated APIs: `SameSite=Lax` or `Strict` cookies **plus** a CSRF token (synchronizer or double-submit) or custom header check for state-changing requests.
- [ ] Never change state on GET.

## Injection beyond XSS
- [ ] Never build `RegExp` from user input without escaping (crash on `(`, ReDoS). Prefer `includes`/`indexOf`.
- [ ] URL query values encoded via `URLSearchParams`/framework params (prevents parameter injection).
- [ ] `postMessage`: check `event.origin`, specify `targetOrigin` (never `*` with sensitive data).

## Secrets and data
- [ ] No secrets in the bundle, env files shipped to the client, or source maps. Anything in the frontend is public. API keys that must be public are restricted by origin/quota.
- [ ] No PII or tokens in URLs, logs, analytics or error tracking payloads (scrub before send).
- [ ] File uploads go directly to storage via short-lived pre-signed URLs; validate type/size server-side; serve from a separate domain with `Content-Disposition`.
- [ ] Payments via hosted fields/iframes from the provider (keeps you out of PCI scope).

## Third parties and supply chain
- [ ] Inventory every third-party script; each one has an owner and a reason. Load with SRI (`integrity` + `crossorigin`) or self-host.
- [ ] Dependency audit in CI, lockfile committed, automated updates, review new packages (see `dev-lang-modules-dependencies`).

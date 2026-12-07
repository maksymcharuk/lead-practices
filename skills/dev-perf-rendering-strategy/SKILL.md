---
name: dev-perf-rendering-strategy
description: Choosing a rendering strategy per page - CSR, SSR, SSG, ISR, streaming SSR, edge rendering, hydration (full, partial, incremental, islands) and their trade-offs for SEO, performance, personalisation and cost. Use when designing a new app or page type, adding SSR or prerendering, debugging hydration, or deciding where content should be rendered.
---

# Rendering strategy

Decide **per route**, not per app. Record the table in an ADR.

## Decision dimensions
| Question | Leans to |
|---|---|
| Needs SEO / link previews? | SSR or SSG |
| Content same for all users and changes rarely? | SSG (+ revalidate/ISR) |
| Personalised, behind login, highly interactive? | CSR (app shell) or SSR with streaming |
| Data changes per request but page must be fast on first load? | SSR (streaming) at origin or edge |
| Huge mostly-static page with small interactive parts? | SSR/SSG + islands / partial or incremental hydration |
| Low ops budget / static hosting only? | CSR + SSG |

## Typical mapping
Marketing, docs, product listings → SSG/ISR. Product detail with stock/price → SSR + CDN cache with short TTL or stale-while-revalidate. Dashboards behind auth → CSR (with prerendered shell). Checkout → SSR or CSR, never cached per user at the CDN.

## Checklist
- [ ] Server-rendered HTML contains the LCP content and meaningful text (not just a spinner).
- [ ] Hydration doesn't re-fetch data already rendered: transfer state/serialised cache is used.
- [ ] No hydration mismatches: no `Date.now()`, random IDs, `window` access or locale-dependent formatting during server render without guards.
- [ ] Defer hydration of below-the-fold or rarely used widgets (incremental hydration / islands / `@defer`).
- [ ] Personalised SSR responses are `Cache-Control: private` or vary correctly; never cache one user's HTML for another.
- [ ] Measure TTFB after adding SSR; streaming helps when some data is slow.
- [ ] SSR server has timeouts and a fallback to CSR shell if upstream APIs are slow.
- [ ] Edge rendering only when data is also near the edge; otherwise you just move latency.
- [ ] Cost and ops: SSR needs a running server (scaling, monitoring, cold starts) — include in the decision.

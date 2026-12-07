---
name: dev-arch-system-design
description: Method for frontend system design - clarify functional and non-functional requirements with numbers, estimate, sketch high-level architecture, define boundaries, API and data flow, then rendering, state, security, accessibility, performance, testing, deployment and observability, closing with trade-offs. Use when designing a new frontend system or major feature, writing a design doc, or preparing for or running a system-design interview.
---

# Frontend system design method

Use this skeleton for design docs and interviews (45 min: ~8 clarify, ~12 high level, ~18 deep dives, ~7 trade-offs/close).

## 1. Clarify (write answers down)
- [ ] Users and roles; top 3-5 user journeys; what is explicitly out of scope.
- [ ] Non-functionals **with numbers**: users/DAU, peak RPS, data size, latency targets, CWV targets, availability/SLO, devices and network, regions/languages, a11y level, regulatory (PII, PCI, GDPR).
- [ ] Quick estimate: peak concurrent users, requests/s, payload sizes, update frequency.

## 2. High level
- [ ] Diagram: browser → CDN → app shell/SSR → BFF/API gateway → services; plus auth provider, storage, analytics, error tracking.
- [ ] Team and code boundaries (domains, ownership), repo and deployment model (see `dev-arch-frontend-patterns`).
- [ ] API style and the data flow for the main journey end to end.

## 3. Deep dives (pick what matters for this product)
- [ ] **Rendering** per page type (see `dev-perf-rendering-strategy`).
- [ ] **State**: server vs client vs URL state; caching and invalidation (see `dev-state-data-flow`).
- [ ] **Security**: auth flow and token storage, CSP, XSS surfaces, uploads, payments.
- [ ] **Accessibility**: target level, hard widgets, focus management, testing.
- [ ] **Performance**: budgets, splitting, images, caching, real-time backpressure if relevant.
- [ ] **Resilience**: timeouts, retries, degraded modes, offline, peak-load behaviour.

## 4. Operate
- [ ] Testing strategy and quality gates; deployment (CI/CD, flags, canary, rollback).
- [ ] Observability: RUM, error tracking, logs/traces correlation, SLOs and alerts.

## 5. Close
- [ ] Top 3 trade-offs in the form: "We chose X over Y because <requirement>; we accept <cost>; we'd revisit if <trigger>."
- [ ] Risks and what you'd prototype first. One-minute summary.

Habits: state assumptions out loud; numbers over adjectives; decide rather than list options; invite the interviewer/reviewer to redirect.

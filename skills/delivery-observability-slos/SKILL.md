---
name: delivery-observability-slos
description: Observability for web apps - structured logs, metrics, traces with correlation IDs, frontend error tracking with source maps, real user monitoring and Core Web Vitals, SLIs/SLOs and error budgets, and symptom-based alerting. Use when adding logging, error tracking (Sentry etc.), RUM or analytics, defining SLOs, setting up dashboards or alerts, or instrumenting a new feature.
---

# Observability and SLOs

## Signals
- [ ] **Logs**: structured JSON, levels used consistently, request/trace ID on every line, no PII/tokens.
- [ ] **Metrics**: RED for services (Rate, Errors, Duration p50/p95/p99); business metrics (sign-ups, checkouts).
- [ ] **Traces**: OpenTelemetry; propagate `traceparent` from browser → BFF → services so a user error links to backend spans.

## Frontend specifics
- [ ] Error tracking (Sentry or equivalent): global error + unhandled rejection handlers, framework error handler, **source maps uploaded privately** (not served publicly), release + environment tags, user ID hashed, PII scrubbed, breadcrumbs.
- [ ] Group and triage: new error types in a release alert the team; noisy third-party errors filtered.
- [ ] RUM: Core Web Vitals via `web-vitals` with attribution, segmented by route, device, country, release.
- [ ] Track key journey funnels and failure points (API error shown, validation blocked, abandoned).
- [ ] Session replay only with consent and masking of inputs.

## SLIs and SLOs
- [ ] Pick SLIs users feel: availability of key journeys (successful requests / total), latency (p95 of API or LCP p75), correctness (checkout success rate).
- [ ] SLO = target over a window (e.g. 99.9% of checkout API requests succeed over 28 days).
- [ ] Error budget = 1 − SLO. Budget burning fast → freeze risky releases and spend time on reliability; budget healthy → ship faster. Agree this policy with product.

## Alerting
- [ ] Alert on **symptoms** (SLO burn rate, error-rate spike, journey failure), not causes (CPU 80%).
- [ ] Multi-window burn-rate alerts (fast + slow) to page; everything else is a ticket or dashboard.
- [ ] Every alert is actionable, has a runbook link and an owner; noisy alerts are fixed or deleted.

## Definition of Done for a new feature
Errors reported with context · key metric/event emitted · dashboard panel exists · alert or SLO covers it if it's a critical journey.

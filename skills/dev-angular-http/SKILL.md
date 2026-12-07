---
name: dev-angular-http
description: Angular HTTP layer - data-access services, provideHttpClient with functional interceptors (auth, error mapping, retry with backoff, loading), HttpParams encoding, typed responses with runtime validation, global ErrorHandler, loading/empty/error states, and resilience. Use when calling APIs from Angular, writing interceptors, handling HTTP errors, or adding auth headers.
---

# Angular HTTP layer

## Layers
Component → data-access service (typed methods, mapping, validation) → `HttpClient` → interceptors → network. Components never build URLs or headers.

## Setup
- [ ] `provideHttpClient(withFetch(), withInterceptors([authInterceptor, errorInterceptor, retryInterceptor]))`. Order matters: request goes through them in order, response in reverse.
- [ ] Base URL from an `InjectionToken`/runtime config, not hard-coded.

## Interceptors (functional, `HttpInterceptorFn`)
- [ ] **Auth**: attach credentials only for your API origin; on 401 do a single-flight refresh then retry once; otherwise route to login. Prefer cookie/BFF so no token handling is needed (see `dev-security-auth-cors`).
- [ ] **Error mapping**: convert `HttpErrorResponse` into a typed app error (`network | unauthorised | forbidden | notFound | validation | server`) with a user message key; don't toast inside the interceptor for errors a component will handle.
- [ ] **Retry**: idempotent methods only; `retry({ count: 2, delay: backoffWithJitter })` for 0/502/503/504/429.
- [ ] **Loading**: count in-flight requests in a signal; allow opt-out via `HttpContextToken`.
- [ ] Per-request options via `HttpContext` tokens (skip auth, skip retry, silent errors).

## Requests
- [ ] Query params via `{ params: { q, page } }` or `HttpParams` — never string concatenation.
- [ ] Response typed **and** validated at the service (zod/valibot or guard); `http.get<T>` alone is an unchecked cast.
- [ ] Cancellation: unsubscribing cancels; use `switchMap` for latest-wins reads.
- [ ] Timeouts: `timeout(10_000)` operator for calls that must not hang.

## Errors and UI
- [ ] Custom global `ErrorHandler` reports unexpected errors to error tracking (with route, release, user id hash).
- [ ] Every data view renders loading, empty, error (with retry action) and success.
- [ ] Partial failure: one failed widget doesn't blank the page (local error state per component — Angular's substitute for error boundaries).

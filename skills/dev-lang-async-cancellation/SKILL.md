---
name: dev-lang-async-cancellation
description: Checklist for async JavaScript/TypeScript code - promises, async/await, error handling, AbortController cancellation, timeouts, retries with backoff, and event-loop/main-thread concerns. Use when writing or reviewing fetch calls, async functions, polling, retries, timeouts, Promise.all/allSettled, or long-running work on the main thread.
---

# Async, cancellation, timeouts, retries

## Promises and errors
- [ ] No floating promises: every promise is awaited, returned, or explicitly `void`-ed with a `.catch`. Enable `@typescript-eslint/no-floating-promises` and `no-misused-promises`.
- [ ] `try/catch` only catches **awaited** rejections. `return await` inside `try` if you want the catch to run.
- [ ] Independent awaits run in parallel (`Promise.all`), not in a sequential loop. Use `for…of` + `await` only when order or rate matters.
- [ ] Pick the combinator on purpose: `all` (fail fast), `allSettled` (partial results OK), `race` (first to settle), `any` (first success).
- [ ] Throw `Error` subclasses with a `cause`, never strings. Expected failures (validation, 404) may be returned as a `Result`/discriminated union; unexpected ones are thrown.
- [ ] A global `unhandledrejection` handler reports to error tracking.

## Cancellation
- [ ] Every user-triggered or component-scoped request accepts an `AbortSignal` and is aborted on unmount/navigation/new input.
- [ ] Own async functions take `{ signal }` and check `signal.throwIfAborted()` between steps; pass the signal down to `fetch`.
- [ ] Timeouts via `AbortSignal.timeout(ms)`; combine with the user signal via `AbortSignal.any([user, timeout])`.
- [ ] Distinguish **timeout** (`TimeoutError`, maybe retry) from **user cancel** (`AbortError`, never retry, never show an error toast).
- [ ] "Latest wins" for search/typeahead: abort the previous request (or `switchMap` in RxJS) so stale responses can't overwrite newer ones.

## Retries
- [ ] Retry only idempotent operations (GET, PUT, DELETE, or POST with an idempotency key).
- [ ] Retry only transient failures: network errors, 408, 429, 502, 503, 504. Never 400/401/403/404/422.
- [ ] Exponential backoff with jitter, a max attempt count (typically 3) and an overall deadline. Honour `Retry-After`.
- [ ] Abort stops the retry loop immediately, including during the backoff sleep.
- [ ] Don't stack retries in several layers (client + gateway + SDK) — that multiplies load during an outage.

## Main thread
- [ ] No task over 50 ms on interaction paths (hurts INP). Split work and yield (`scheduler.yield()` where supported, else `setTimeout(0)`), or move it to a Web Worker.
- [ ] Visual updates go in `requestAnimationFrame`; no layout reads after writes in a loop.
- [ ] Polling uses backoff when hidden (`document.visibilityState`) and stops on teardown.

## Review red flags
`new Promise` wrapping something already promise-based · `async` callback passed to `forEach` · `catch {}` with nothing inside · retry on any error · `setInterval` without clear · `await` in a loop over independent items.

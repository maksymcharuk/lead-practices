---
name: dev-angular-rxjs
description: RxJS practices in Angular - cold vs hot, subjects, subscription management (async pipe, toSignal, takeUntilDestroyed), avoiding nested subscribes, choosing switchMap/concatMap/mergeMap/exhaustMap, typeahead pipelines, catchError placement, retry, shareReplay pitfalls and signal interop. Use when writing or reviewing Observables, pipes, subscriptions, polling, search-as-you-type, or any .subscribe() call.
---

# RxJS in Angular

## Subscriptions
- [ ] Prefer no manual `subscribe`: `async` pipe or `toSignal()` in templates.
- [ ] Manual subscriptions end with `takeUntilDestroyed()` (in injection context, or pass `DestroyRef`).
- [ ] Never nest `subscribe` inside `subscribe` — use a flattening operator.
- [ ] Polling: `timer(0, 5000).pipe(switchMap(() => api.get()), takeUntilDestroyed())`; stop when hidden if possible.

## Pick the flattening operator
| Operator | Behaviour | Use for |
|---|---|---|
| `switchMap` | cancel previous | **reads** where only the latest matters: search, route-param loads |
| `concatMap` | queue in order | writes that must keep order: saves, autosave |
| `mergeMap` | parallel | independent writes/reads: upload many files (limit concurrency) |
| `exhaustMap` | ignore while busy | submit/login button, refresh |
Never `switchMap` on writes — it can cancel a POST mid-flight after the server applied it.

## Typeahead pipeline
`valueChanges.pipe(map(trim), debounceTime(300), distinctUntilChanged(), filter(q => q.length >= 2), switchMap(q => api.search(q).pipe(catchError(() => of(errorState)))))`

## Errors
- [ ] `catchError` goes **inside** the inner observable (inside `switchMap`); outside, the first error completes the outer stream and the feature dies.
- [ ] Map errors to a UI state, don't just `console.error`.
- [ ] `retry({ count: 3, delay: (err, i) => timer(backoff(i)) })` for transient errors only.

## Sharing
- [ ] `shareReplay({ bufferSize: 1, refCount: true })` to share a cached HTTP result; without `refCount: true` the source stays subscribed forever.
- [ ] Don't cache errors forever with `shareReplay`; reset on error.
- [ ] Subjects are private; expose `asObservable()`. `BehaviorSubject` for state needing a current value — or just use a signal.

## Signals interop
- [ ] Signals for synchronous state and template binding; RxJS for events over time (debounce, cancellation, websockets, combining streams). Bridge with `toSignal` / `toObservable`.

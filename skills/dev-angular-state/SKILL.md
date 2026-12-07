---
name: dev-angular-state
description: Angular state management choices - signal-based services as the default, NgRx SignalStore, classic NgRx Store, ComponentStore, caching server state, optimistic updates and URL state with the router. Use when deciding how to hold or share state in an Angular app, adding NgRx, or refactoring services that hold data.
---

# Angular state management

Apply the general rules in `dev-state-data-flow`; this skill covers the Angular choices.

## Choose
| Situation | Use |
|---|---|
| Feature state, few writers, small/medium team | **Service with private `signal`s + `computed` + methods** (default) |
| Want structure (state, computed, methods, hooks) and reusable features without boilerplate | **NgRx SignalStore** (`signalStore`, `withState`, `withComputed`, `withMethods`, `rxMethod`) |
| Large app, many teams, complex cross-feature event flows, need devtools/time travel, strict patterns | **NgRx Store** (actions, reducers, effects, selectors) |
| Legacy component-scoped RxJS state | ComponentStore (consider SignalStore for new code) |
Record the choice and the "upgrade trigger" in an ADR.

## Signal service pattern
- [ ] `private readonly _state = signal<State>(initial)`; public `readonly` computed slices; mutations via intent-named methods (`addItem`, not `setState`).
- [ ] Async loading represented as a status union in state; errors stored, not thrown into the void.
- [ ] Provide feature stores at the route level when state should reset on leaving the feature.

## Server state
- [ ] Cache with explicit staleness: keep `lastLoaded` time or use `httpResource`/a query library; invalidate after mutations.
- [ ] Deduplicate concurrent loads (share in-flight request).

## URL state
- [ ] Filters, sort, page, tab and selected IDs live in query/path params. Read with `withComponentInputBinding()` route inputs or `ActivatedRoute` → `toSignal`; write with `router.navigate([], { queryParams, queryParamsHandling: 'merge' })`.

## NgRx hygiene (if used)
- [ ] Actions are events (`[Cart Page] Checkout Clicked`), not commands; one feature per slice; selectors memoised; no derived data stored; effects handle errors inside the inner stream; entity adapter for collections.

---
name: dev-angular-signals-change-detection
description: Angular change detection and signals - OnPush rules, zone.js vs zoneless, signal, computed, effect (and when not to use it), linkedSignal, resource/httpResource, template function calls vs pure pipes vs computed, @for track, and @defer. Use when writing reactive Angular state, debugging views not updating or updating too often, migrating to signals or zoneless, or using effects.
---

# Signals and change detection

## OnPush rules (a component re-checks when…)
1. An input reference changes. 2. An event handler in its template fires. 3. A signal read in its template changes. 4. The `async` pipe emits. 5. `markForCheck()` is called. Mutating an object in place triggers none of these.

## Signals
- [ ] Writable state in `signal()`; update immutably with `set`/`update` (new array/object).
- [ ] Derived values in `computed()` — never store derived state in a second signal.
- [ ] `effect()` only for side effects that leave Angular's reactive graph (logging, localStorage, imperative 3rd-party APIs, manual DOM). **Don't** use effects to copy one signal into another — use `computed` or `linkedSignal`.
- [ ] `linkedSignal()` for state that resets when a source changes but stays user-editable (e.g. selected item when the list changes).
- [ ] `resource()` / `httpResource()` for async data tied to signal params; handle `isLoading()`, `error()`, `value()`.
- [ ] Expose read-only signals from services (`asReadonly()`); mutate via methods.
- [ ] `untracked()` when a read inside computed/effect must not create a dependency.

## Zoneless
- [ ] New apps: `provideZonelessChangeDetection()` (default in recent versions); remove `zone.js` from polyfills.
- [ ] Prerequisites: OnPush-compatible components, state in signals or `async` pipe, no reliance on `setTimeout`/`NgZone.onStable` to refresh the view.
- [ ] Migrate: enable OnPush everywhere first, fix stale views, then switch to zoneless and run E2E.

## Template cost
- [ ] No method calls in templates that do work (they run every check). Use `computed` or a pure pipe.
- [ ] `@for` always with `track item.id` (not `$index` for reorderable/mutable lists).
- [ ] `@defer (on viewport | idle | interaction)` with `@placeholder`/`@loading` for heavy below-the-fold components.

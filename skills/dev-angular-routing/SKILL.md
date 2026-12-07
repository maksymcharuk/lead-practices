---
name: dev-angular-routing
description: Angular router practices - lazy loading with loadComponent/loadChildren, preloading strategies, functional guards and resolvers, route-level providers, binding route params to inputs, deep linking, typed navigation, and focus/scroll/title management after navigation. Use when adding routes, guards, lazy features, or debugging navigation in Angular.
---

# Angular routing

- [ ] Every feature is lazy: `loadComponent` for single pages, `loadChildren` pointing at a `routes.ts` file for sections.
- [ ] Preloading chosen on purpose: `withPreloading(PreloadAllModules)` for small apps, a custom/quicklink-style strategy (preload likely next routes or on hover/viewport) for large ones.
- [ ] Functional guards (`CanActivateFn`, `CanMatchFn`) using `inject()`. Use `canMatch` to keep unauthorised users from even downloading a lazy chunk.
- [ ] Guards return `UrlTree` (`router.createUrlTree(['/login'], { queryParams: { returnUrl } })`) instead of navigating imperatively.
- [ ] Guards are UX only; the API enforces authorisation.
- [ ] `canDeactivate` for unsaved form changes.
- [ ] Resolvers only for small, required data; otherwise load in the component with a loading state so navigation isn't blocked by slow APIs.
- [ ] Route params as component inputs with `withComponentInputBinding()`; react to param changes (same component, new id) via signals/`switchMap`.
- [ ] Route-level `providers` for feature-scoped services/stores.
- [ ] Every meaningful view state is deep-linkable (IDs, tabs, filters in the URL); refresh and Back work.
- [ ] `title` on routes (or a `TitleStrategy`) for document titles; move focus to the main heading after navigation; `withInMemoryScrolling({ scrollPositionRestoration: 'enabled', anchorScrolling: 'enabled' })`.
- [ ] Wildcard `**` route with a real not-found page; handle chunk-load errors after deploys (reload prompt).
- [ ] Route paths in constants or a typed helper, not string literals scattered across the app.

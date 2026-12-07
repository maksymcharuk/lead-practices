---
name: dev-web-browser-apis-storage
description: Browser platform practices - event propagation and delegation, listener options, observers (Intersection/Resize/Mutation), client storage choices (cookies, localStorage, IndexedDB, Cache API), Web Workers, Service Workers, BroadcastChannel and the History API. Use when adding event listeners, storing data in the browser, building offline support, moving work off the main thread, or syncing tabs.
---

# Browser APIs and storage

## Events
- [ ] Use event delegation for large or dynamic lists (one listener on the container, check `event.target.closest(...)`).
- [ ] `currentTarget` is where the listener is; `target` is where the event started.
- [ ] Remove listeners on teardown; prefer `addEventListener(type, fn, { signal })` with an `AbortController`.
- [ ] `{ passive: true }` for `touchstart`/`wheel`/`scroll` listeners that don't `preventDefault`.
- [ ] Throttle/debounce high-frequency events, or use `requestAnimationFrame`.
- [ ] Prefer `IntersectionObserver` over scroll handlers (lazy load, infinite scroll, analytics); `ResizeObserver` over window resize for element sizes.

## Storage — choose by data
| Data | Store |
|---|---|
| Session/auth | `HttpOnly; Secure; SameSite` cookie set by the server. **Never tokens in localStorage/sessionStorage** (any XSS can read them). |
| Small non-sensitive prefs (theme, dismissed banners) | `localStorage` (sync, ~5 MB, strings only) |
| Per-tab ephemeral state | `sessionStorage` or memory |
| Structured/large/offline data | IndexedDB (via `idb` or Dexie), async |
| HTTP responses/app shell offline | Cache API in a Service Worker |
- [ ] Wrap storage access in try/catch (private mode, quota, disabled storage).
- [ ] Version stored data and migrate or discard on schema change.
- [ ] Clear user data on logout (storage, IndexedDB, caches).
- [ ] Request `navigator.storage.persist()` only when offline data truly matters.

## Workers
- [ ] CPU-heavy work (parsing, diffing, crypto, image processing, large sorts) goes to a Web Worker; use transferable objects or a wrapper like Comlink.
- [ ] Service Worker: version caches, delete old ones on `activate`, never cache `index.html` forever, provide an update prompt. Have a kill-switch plan (a no-op SW that unregisters).
- [ ] Cross-tab sync (logout, cart) via `BroadcastChannel` or the `storage` event.

## Navigation
- [ ] SPA routes use History API (`pushState`) via the router; every view has a shareable URL; Back/Forward restore state and scroll.

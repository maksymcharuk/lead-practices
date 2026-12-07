---
name: dev-state-data-flow
description: Stack-agnostic state management - separating server, client/UI and URL state, unidirectional data flow, modelling status honestly with discriminated unions, server-state caching and invalidation, optimistic updates with rollback, and choosing between local state, services/stores and a global store. Use when adding state, choosing a state library, sharing data between components, caching API data, or fixing stale or inconsistent UI.
---

# State and data flow

## Classify every piece of state
| Kind | Examples | Lives in |
|---|---|---|
| **Server state** (cache of remote data) | users, orders | A query cache (TanStack Query, SWR, Apollo, Angular resource/store) with staleness rules |
| **Client/UI state** | open panel, wizard step, draft form | Closest component; lift only when shared |
| **URL state** | filters, sort, page, selected tab, IDs | Query/path params — shareable, survives reload, Back works |
| **Session/global** | current user, feature flags, theme | One small app-level store/service |

## Rules
- [ ] Single source of truth per datum; derive everything else (computed/selectors), don't copy into a second store.
- [ ] Data flows down, events flow up. Children don't mutate inputs/props.
- [ ] Immutable updates for shared state.
- [ ] Model async status as a union (`idle | loading | success | error`) and render all four states plus "empty".
- [ ] Start with local state + services; add a global store library only when you can name the pain (many writers, complex cross-feature flows, time-travel debugging, large team needing strict patterns). Record in ADR.

## Server-state caching
- [ ] Define per query: cache key, stale time, refetch triggers (focus, reconnect, interval), invalidation after mutations.
- [ ] Deduplicate in-flight identical requests.
- [ ] Mutations invalidate or update the affected cache entries explicitly.

## Optimistic updates
- [ ] Only for likely-to-succeed, easily reversible actions (like, rename, reorder) — not payments.
- [ ] Snapshot previous state, apply change, send request, **roll back and tell the user** on failure; reconcile with server response on success.
- [ ] Handle races: ignore responses for superseded mutations (version or request ID).

## Smells
Booleans `isLoading`, `isError`, `hasData` side by side · same entity stored in three places · filters in component state that vanish on reload · effects that sync state A into state B · global store holding form drafts.

---
name: dev-testing-writing-tests
description: How to write good automated tests - behaviour over implementation, Testing Library queries by role, arrange-act-assert, test doubles at the boundary (MSW, fakes), fake timers for async, deterministic data, and what not to test. Use when writing or reviewing unit, component or integration tests, adding a regression test for a bug, or when tests are brittle or flaky.
---

# Writing tests

## What to test
- [ ] Behaviour visible to the caller or user: outputs, rendered text, emitted events, network calls made.
- [ ] Every UI state: loading, empty, error, success, and edge inputs (empty string, max length, unicode, zero, negative).
- [ ] Every bug fix gets a regression test that fails before the fix.
- [ ] Don't test: framework internals, private methods, trivial getters, third-party libraries, exact CSS.

## Shape
- [ ] One behaviour per test; name reads as a sentence: `shows an error when the save request fails`.
- [ ] Arrange-Act-Assert with blank lines between; no logic (loops/ifs) in tests.
- [ ] Build test data with small factories (`makeUser({ role: 'admin' })`); no shared mutable fixtures.

## Component tests
- [ ] Query like a user: `getByRole(name)`, `getByLabelText`, `getByText`; `data-testid` only as a last resort.
- [ ] Interact with `user-event` (or framework harnesses), not by calling component methods.
- [ ] Assert on what the user sees, and that network/output happened — not on internal state.
- [ ] Use `findBy…`/`waitFor` for async UI; never fixed `sleep`s.

## Test doubles
- [ ] Mock at the edge (HTTP via MSW or the framework's HTTP testing controller; clock; random; storage), not your own modules.
- [ ] Prefer fakes (in-memory implementation) over deep mock chains.
- [ ] Fake timers for debounce/retry/timeouts; advance time explicitly.

## Determinism
- [ ] Freeze time and timezone (`TZ=UTC`), seed randomness, isolate storage between tests.
- [ ] Tests can run in any order and in parallel.
- [ ] A flaky test is a bug: fix or quarantine with a ticket and owner within a day.

## Review red flags
Snapshot tests of whole components · asserting on mock call counts for everything · `expect(true).toBe(true)` style coverage padding · tests that pass when the feature is deleted.

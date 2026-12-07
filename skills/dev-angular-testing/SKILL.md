---
name: dev-angular-testing
description: Testing Angular applications - Vitest or Jest runner, TestBed setup, Angular Testing Library, component harnesses, testing signals and observables with fake timers, HttpTestingController, Playwright E2E, and CI gates. Use when writing or reviewing Angular unit, component or E2E tests, or setting up the Angular test stack.
---

# Testing Angular

Follow the general rules in `dev-testing-writing-tests`; Angular specifics below.

## Stack
- [ ] Runner: Vitest for new projects (Angular's current default); Jest acceptable; migrate off Karma/Jasmine.
- [ ] Component tests with `@testing-library/angular` (`render`, `screen.getByRole`, `userEvent`) or Angular CDK/Material **component harnesses** for library components.
- [ ] E2E with Playwright on Chromium, Firefox and WebKit for critical journeys.

## Patterns
- [ ] Standalone components: `render(MyComponent, { inputs: {...}, providers: [...] })`; no giant shared `TestBed` modules.
- [ ] HTTP: `provideHttpClient(), provideHttpClientTesting()` and `HttpTestingController.expectOne(...)`, then `httpMock.verify()` in `afterEach`. Or MSW for integration-style tests.
- [ ] Services and pure functions: plain unit tests; use `TestBed.inject` only when DI is needed; `TestBed.runInInjectionContext` for `inject()`-based functions/guards.
- [ ] Signals: set inputs via `fixture.componentRef.setInput()`, then `await fixture.whenStable()`; read computed values directly.
- [ ] Observables/time: fake timers (`vi.useFakeTimers()` / `fakeAsync` + `tick`) for debounce/retry/polling; marble tests only for complex operator logic.
- [ ] Router: `provideRouter(routes)` + `RouterTestingHarness` for guards/resolvers/navigation.
- [ ] Test OnPush/zoneless behaviour realistically: don't call `detectChanges` to paper over a component that wouldn't update in the app.
- [ ] a11y: run axe in component tests for complex widgets.

## CI gates
- [ ] Unit + component tests on every PR; E2E smoke on PR, full E2E on main/nightly; coverage reported (thresholds on critical libs, not a global vanity number); flaky tests quarantined with an owner.

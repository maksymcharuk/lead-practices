---
name: dev-angular-components-di
description: Angular component and dependency-injection practices - standalone components, smart vs presentational split, signal inputs/outputs/model, read-only inputs, content projection, inject(), providers, injection tokens, injector hierarchy, provide* functions, and domain folder structure. Use when creating or reviewing Angular components, services, providers or app structure.
---

# Angular components and DI

## Components
- [ ] Standalone components (default); import only what the template uses.
- [ ] `changeDetection: ChangeDetectionStrategy.OnPush` on every component (or zoneless app-wide).
- [ ] Split **container** (injects services, owns state, talks to router) from **presentational** (inputs in, outputs out, no services except pure helpers).
- [ ] Signal APIs: `input()`, `input.required()`, `output()`, `model()` for two-way; `transform` for coercion (`booleanAttribute`, `numberAttribute`).
- [ ] Inputs are read-only: never mutate an input array/object (`push`, property assignment). Emit an event or copy into local state.
- [ ] Built-in control flow (`@if`, `@for (…; track item.id)`, `@switch`); always a meaningful `track`.
- [ ] No DOM access via `ElementRef.nativeElement` for content; use bindings, `viewChild()` and Renderer only when unavoidable.
- [ ] Content projection (`<ng-content select>`) or `ngTemplateOutlet` for flexible layout components, instead of many config inputs.
- [ ] Composition (directives, host directives, services) over base-class inheritance for shared behaviour.

## DI
- [ ] `inject()` in field initialisers instead of constructor parameters.
- [ ] App-wide singletons: `@Injectable({ providedIn: 'root' })` (tree-shakable).
- [ ] Feature-scoped state: provide in the route's `providers` (environment injector) or the component's `providers` (one instance per component subtree) — choose on purpose.
- [ ] Non-class values (config, API base URL, feature flags) via `InjectionToken<T>` with a factory default.
- [ ] Group setup in `provideX()` functions returning `makeEnvironmentProviders([...])`.
- [ ] Components don't use `HttpClient` directly; a data-access service does.

## Structure
- [ ] Folders by domain: `src/app/<domain>/{feature,ui,data-access,util}`; shared design-system components in `shared/ui`.
- [ ] Lint boundaries (Nx tags or eslint import rules) so features don't import other features' internals.
- [ ] Use Angular ESLint and the official style guide; run `ng update` regularly and apply migrations (`ng generate @angular/core:…`).

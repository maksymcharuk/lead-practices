---
name: dev-angular-performance
description: Angular performance techniques - OnPush and zoneless, signals and computed, pure pipes, @for track, @defer, lazy routes and preloading, NgOptimizedImage, SSR with hydration and incremental hydration, event replay, bundle budgets, and profiling with Angular DevTools. Use when an Angular app is slow, bundles are large, or when reviewing Angular code for performance.
---

# Angular performance

Method: measure (RUM/Lighthouse + Angular DevTools profiler) → find whether it's **load** (bundle, network, rendering strategy) or **runtime** (change detection, DOM churn) → fix → lock with budgets.

## Runtime
- [ ] OnPush everywhere; zoneless where possible (see `dev-angular-signals-change-detection`).
- [ ] No work in template method calls; `computed` or pure pipes (`DatePipe`, custom `pure: true`).
- [ ] `@for … track item.id`; virtual scrolling (`cdk-virtual-scroll-viewport`) for long lists.
- [ ] Heavy third-party/DOM work `runOutsideAngular` (zone apps) or in a worker.
- [ ] Angular DevTools profiler: look for components checked too often and slow change-detection cycles.

## Load
- [ ] Lazy routes for every feature; `@defer` for heavy widgets below the fold or behind interaction.
- [ ] `NgOptimizedImage` (`ngSrc`, `priority` on LCP image, width/height, `fill` with sized parent, image loader for CDN).
- [ ] SSR/prerender for public/SEO pages with `provideClientHydration(withIncrementalHydration(), withEventReplay())`; `@defer (hydrate on viewport)` for below-the-fold islands.
- [ ] Avoid duplicate HTTP calls after hydration (HTTP transfer cache is on by default with hydration; check custom fetches).
- [ ] Bundle budgets in `angular.json` (`initial` warn/error, `anyComponentStyle`) fail CI.
- [ ] Inspect with `ng build --stats-json` + esbuild analyser / source-map-explorer; remove whole-library imports and CommonJS deps (they block optimisation warnings).
- [ ] Fonts and icons: subset, preload main font, avoid huge icon fonts (use SVG sprites/inline SVGs).

## Framework choice (if asked)
Write a decision doc on 7 criteria: team expertise, long-term maintenance, performance, testing, ecosystem, hiring/onboarding, migration/exit strategy — then a decisive recommendation with trade-offs (see `lead-decision-records`).

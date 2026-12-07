---
name: dev-perf-web-vitals
description: Web performance practices - Core Web Vitals (LCP, INP, CLS), lab vs field data, profiling method, bundle analysis and code splitting, images, fonts, rendering pipeline costs, layout thrashing, and performance budgets in CI. Use when a page is slow, when adding heavy dependencies, images or fonts, when reviewing bundle size, or when setting performance targets.
---

# Web performance and Core Web Vitals

## Targets (p75 of real users, mobile)
LCP ≤ 2.5 s · INP ≤ 200 ms · CLS ≤ 0.1. Supporting: TTFB ≤ 0.8 s, initial JS budget agreed per app (e.g. ≤ 170 kB gzip).

## Method (say it in this order)
1. **Measure field data** (RUM via `web-vitals`, CrUX) to find which metric and which pages are bad.
2. **Reproduce in the lab** (DevTools Performance panel with CPU 4× throttle, Lighthouse) for that page.
3. **Find the cause** (waterfall, long tasks, layout shifts panel, bundle analyser).
4. **Fix one thing, re-measure**, then lock it with a budget in CI.

## LCP
- [ ] LCP element is in the initial HTML (not injected by JS after data fetch) — SSR/SSG or at least inline the hero.
- [ ] Hero image: `fetchpriority="high"`, no `loading="lazy"`, responsive `srcset`/`sizes`, AVIF/WebP, preloaded if discovered late.
- [ ] Render-blocking CSS minimal; critical CSS inlined for landing pages; non-critical JS `defer`/`type=module`.
- [ ] Static assets on a CDN with long-cache hashed filenames; `preconnect` to critical third-party origins.

## INP
- [ ] No long tasks (> 50 ms) in input handlers; yield, debounce, or move to a worker.
- [ ] Give immediate visual feedback, then do the heavy work.
- [ ] Virtualise long lists (> a few hundred rows); avoid re-rendering whole trees on each keystroke.
- [ ] Audit third-party scripts (tag managers, chat widgets); load them after interaction or idle.

## CLS
- [ ] Width/height or `aspect-ratio` on images, video, iframes, ads and skeletons.
- [ ] Don't insert content above existing content (banners) without reserving space.
- [ ] Fonts: `font-display: swap` or `optional`, preload the main font, metric-compatible fallback (`size-adjust`).
- [ ] Animations use `transform`, not `top/left/height`.

## Bundle
- [ ] Route-level code splitting; lazy-load heavy widgets (charts, editors, maps).
- [ ] Analyse with source-map-explorer / bundle visualiser; look for duplicates, whole-library imports (`lodash`, `moment`), polyfills shipped to modern browsers.
- [ ] Budgets enforced in CI (bundler budgets, `size-limit`, Lighthouse CI) and failures block merge.

## Rendering pipeline
- [ ] Don't interleave DOM reads (`offsetHeight`, `getBoundingClientRect`) and writes in loops (forced synchronous layout). Batch reads then writes, or use rAF.
- [ ] Prefer `transform/opacity` (composite only) over properties that trigger layout or paint.

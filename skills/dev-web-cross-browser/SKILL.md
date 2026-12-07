---
name: dev-web-cross-browser
description: Cross-browser compatibility policy - supported browser matrix, Baseline, browserslist, feature detection, polyfills vs transpilation, progressive enhancement, Safari/iOS quirks and device testing. Use when deciding whether a web feature is safe to use, configuring browserslist or polyfills, or debugging a bug that appears in only one browser.
---

# Cross-browser compatibility

## Policy (write it down once)
- [ ] Supported browsers defined by data (analytics) and recorded: e.g. "Baseline Widely available + last 2 Safari majors + Samsung Internet". Put it in `browserslist` and CLAUDE.md.
- [ ] Tiers: **A** fully supported and tested; **B** works, not visually perfect; **C** unsupported (show a notice, don't block content).
- [ ] Device matrix for manual/E2E checks: Chromium, Firefox, WebKit (Playwright covers all three), plus real iOS Safari and an Android device for touch/keyboard/viewport issues.

## Using new features
- [ ] Check Baseline status (MDN / web.dev / caniuse) before adopting. "Newly available" needs a fallback; "Widely available" is safe.
- [ ] Feature-detect, don't browser-sniff: `if ('IntersectionObserver' in window)`, `CSS.supports(...)`, `@supports (...)`.
- [ ] Syntax is transpiled (target from browserslist); APIs need polyfills. Load polyfills conditionally, not for everyone.
- [ ] Progressive enhancement: core content and forms work with basic HTML/CSS; enhancements layer on top. Graceful degradation is acceptable for non-core visuals.

## Known trouble spots
- [ ] iOS Safari: `100vh` vs dynamic toolbar (use `dvh`/`svh`), input zoom when font-size < 16 px, `position: fixed` with the keyboard, date input formats, autoplay rules.
- [ ] Safari lags on some APIs and has strict storage eviction (ITP: script-writable storage may be wiped after 7 days without interaction).
- [ ] Test RTL, zoom, high-contrast/forced-colors (`@media (forced-colors: active)`).
- [ ] Fonts: provide fallbacks with `size-adjust` to limit layout shift.

## When a bug is browser-specific
1. Reproduce with minimal HTML/CSS. 2. Check caniuse/bug trackers. 3. Fix with feature detection or standard-compliant alternative, not a UA check. 4. Add a Playwright test on the affected engine.

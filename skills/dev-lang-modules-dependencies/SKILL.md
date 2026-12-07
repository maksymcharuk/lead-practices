---
name: dev-lang-modules-dependencies
description: Module and dependency hygiene - ESM vs CommonJS, package.json exports, tree-shaking and sideEffects, dynamic import, semver ranges, lockfiles, npm ci, update policy, and supply-chain safety. Use when adding, upgrading or removing a dependency, editing package.json, configuring a library build, or investigating bundle size or circular imports.
---

# Modules and dependencies

## Before adding a dependency
- [ ] Is it needed? Could the platform or 20 lines of our own code do it?
- [ ] Check: weekly downloads, last release, open issues, maintainers count, license (MIT/Apache/BSD ok; GPL/AGPL needs approval), install scripts, bundle cost (bundlephobia/pkg-size), ESM support and types.
- [ ] Record significant additions (framework, state, UI kit, date lib) in the decision log.

## Versions and lockfile
- [ ] Lockfile is committed; CI installs with `npm ci` / `pnpm install --frozen-lockfile`.
- [ ] Runtime deps use `^` ranges in apps by convention; the lockfile pins exact versions. Libraries keep peer deps wide.
- [ ] One version of each framework package (`npm ls <pkg>`); dedupe.
- [ ] Automated updates (Renovate/Dependabot) grouped and scheduled; majors get a ticket with release notes read.
- [ ] `npm audit --omit=dev` (or equivalent) runs in CI; high/critical fails the build or needs a documented exception with expiry.

## Supply chain
- [ ] Disable or review lifecycle install scripts for new packages (`ignore-scripts` where possible).
- [ ] Watch for typosquats and newly-transferred packages; pin + review in sensitive repos.
- [ ] Third-party scripts loaded from CDNs use Subresource Integrity or are self-hosted.

## Module design
- [ ] ESM everywhere for new code (`"type": "module"`); static imports so bundlers can tree-shake.
- [ ] Libraries publish an `exports` map with `types`, `import` (and `require` only if needed) conditions; set `"sideEffects": false` (or list CSS files).
- [ ] Avoid catch-all barrel files in apps (`index.ts` re-exporting everything) — they slow builds and hide circular imports.
- [ ] Use `import()` for code that isn't needed on first load (routes, heavy widgets, editors, charts).
- [ ] Detect circular imports in CI (`madge --circular` or ESLint `import/no-cycle`).
- [ ] Enforce module boundaries (ESLint `no-restricted-imports`, Nx `enforce-module-boundaries`).

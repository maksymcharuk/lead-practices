---
name: delivery-ci-pipeline-quality-gates
description: CI pipeline design and quality gates - pipeline stages, build once deploy many, fast feedback ordering, caching, required checks (lint, types, tests, a11y, bundle budgets, security scans), branch protection, trunk-based development, preview environments and code review flow. Use when creating or editing CI workflows (GitHub Actions, GitLab CI, etc.), adding checks, choosing a branching model, or speeding up a slow pipeline.
---

# CI pipeline and quality gates

## Pipeline shape (PR)
1. Install with lockfile (`npm ci`), cached by lockfile hash.
2. **Fast checks in parallel**: format check, lint, typecheck, unit/component tests (affected-only in monorepos: `nx affected`, turbo filters).
3. Build production artefact **once**; run bundle budget + size diff comment.
4. Deploy to a **preview environment**; run E2E smoke, axe, Lighthouse CI against it.
5. Security: dependency audit, secret scanning, SAST (CodeQL/Semgrep), licence check.
Target: PR feedback < 10 minutes. Fail fast: cheapest checks first.

## Main branch
- [ ] Same artefact promoted through environments (dev → staging → prod) with env-specific runtime config — **build once, deploy many**. Never rebuild per environment.
- [ ] Artefacts are versioned (git SHA + semver) and immutable.
- [ ] Deploy to prod is automated after gates, with a manual approval only where the business requires it.

## Gates (required status checks)
- [ ] Lint + typecheck + tests green; no skipped tests added without a ticket.
- [ ] Bundle budget not exceeded; Lighthouse/CWV thresholds on key pages.
- [ ] 0 serious/critical axe violations on key pages.
- [ ] No high/critical vulnerabilities (or documented, expiring exception); no secrets detected.
- [ ] Diff coverage threshold on new code (optional).
- [ ] Branch protection: required checks, ≥ 1 review (CODEOWNERS for sensitive paths), up-to-date with main or merge queue, no force push to main.
- [ ] Gates are code (in repo), visible, and owned; a gate nobody fixes when red gets removed or fixed, never ignored.

## Branching
- [ ] Trunk-based development with short-lived branches (< 1-2 days), small PRs, feature flags for unfinished work. Git-flow only for products with versioned releases to many customers.
- [ ] Conventional Commits enable automated changelogs and semver.

## Code review flow
- [ ] PR template: what/why, screenshots, test evidence, risk/rollback notes.
- [ ] Review SLA (e.g. first response < 4 working hours); automation catches style so humans review design and correctness (see `lead-code-review`).

## Speed
- [ ] Cache dependencies and build outputs (remote cache for Nx/Turbo); shard tests; run only affected projects; keep Docker images slim.

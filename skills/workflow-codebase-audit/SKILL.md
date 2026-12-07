---
name: workflow-codebase-audit
description: Audit an existing repository against engineering best practices (security, performance, accessibility, testing, CI/CD, observability, architecture, code quality, docs) and write a prioritised report with evidence and fixes. Use when the user asks to audit, review, assess or health-check a codebase, or invokes /workflow-codebase-audit.
argument-hint: "[area to focus on, e.g. security | perf | a11y | all]"
---

# Codebase audit

Output: `docs/audit/<YYYY-MM-DD>-audit.md` with a ranked findings list. Every finding has **evidence** (file:line, command output, or config excerpt), **impact**, **fix**, and **effort**. No finding without evidence.

## Step 1. Map the repo (10 minutes, read-only)
- Read README, CLAUDE.md, `package.json`/lockfile, tsconfig, lint config, CI workflows, Dockerfile/hosting config, `docs/`.
- Identify: stack and versions, architecture style, size (files/LOC per area), test runner, deploy target.
- Ask the user only for what the repo can't tell you: users and scale, data sensitivity, known pain points. If `$ARGUMENTS` names a focus, audit that area deeply and the rest at a skim.

## Step 2. Run cheap automated signals (when available; never install globally without asking)
- `npm ci` then lint, typecheck, tests with coverage, production build (note bundle sizes).
- `npm audit --omit=dev` / `npm outdated`; check for multiple versions of the same framework.
- Grep for red flags: `innerHTML`, `bypassSecurityTrust`, `eval(`, `new Function`, `localStorage.setItem(.*token`, `any`, `@ts-ignore`, `eslint-disable`, `console.log`, hard-coded URLs/keys, `TODO|FIXME|HACK` counts, `.subscribe(` without teardown, `setInterval`.
- Check git history for hotspots: `git log --format= --name-only | sort | uniq -c | sort -rn | head -20` (high churn + low tests = risk).

## Step 3. Walk the checklist
For each area, load the matching practice skill and apply its checklist. Mark each item ✅ / ⚠️ / ❌ / n/a.

| Area | Skills to apply |
|---|---|
| Security | `dev-security-frontend`, `dev-security-auth-cors`, `dev-lang-modules-dependencies` |
| Performance | `dev-perf-web-vitals`, `dev-perf-rendering-strategy`, `dev-api-http-caching` |
| Accessibility | `dev-a11y-wcag-keyboard-aria`, `dev-web-semantic-html-forms` |
| Correctness and types | `dev-lang-typescript-types`, `dev-lang-async-cancellation`, `dev-state-data-flow` |
| Architecture | `dev-arch-frontend-patterns`, `dev-api-design-contracts` |
| Testing | `delivery-testing-strategy`, `dev-testing-writing-tests` |
| CI/CD and releases | `delivery-ci-pipeline-quality-gates`, `delivery-release-deployment` |
| Ops | `delivery-observability-slos`, `delivery-cloud-hosting-config` |
| Maintainability | `delivery-tech-debt`, `lead-team-standards` |
| Angular repos | all `dev-angular-*` skills |

## Step 4. Prioritise
Score each finding: **Severity** (Critical = exploitable or data loss or outage; High = user-facing breakage or blocks scale; Medium = slows team or degrades UX; Low = hygiene) × **Effort** (S < 1 day, M < 1 week, L > 1 week).

Order the report: Critical first regardless of effort, then High/S quick wins, then the rest by severity/effort. Group into **Now** (this sprint), **Next** (this quarter), **Later** (backlog/debt register).

Calibration: a lead is judged on ranking as much as finding. A memory leak, a race condition or an XSS is a blocker; a function call in a template or a naming nit is not.

## Step 5. Write the report

```markdown
# Codebase audit — <repo> — <date>
## Summary
<3-5 sentences: overall health, top 3 risks, recommended first move.>
## Scorecard
| Area | Rating (1-5) | Headline |
## Findings
### [C1] <title> — Critical · Effort S
- Evidence: `src/x.ts:42` …
- Impact: <concrete user/business consequence>
- Fix: <specific change; link to the practice skill>
## Roadmap
- Now: … · Next: … · Later: …
## What is good (keep doing)
## Not checked / assumptions
```

Then offer to: open issues for the Now items, add missing CI gates, or fix the top quick wins in a branch. Don't change code during the audit itself.

# <Project name>

<Problem statement, primary users, success metric with a number.>

## Stack and architecture
- <framework + version>, <state approach>, <API style/BFF>, <hosting/CDN>
- Architecture: <modular monolith | monorepo (Nx/Turborepo) | micro-frontends> — see ADR-0002
- Folder structure: by domain (`src/<domain>/{feature,ui,data-access,util}`), shared code in `src/shared`. Features may depend on shared, never on another feature's internals.

## Commands
| Task | Command |
|---|---|
| Install (CI-exact) | `<npm ci>` |
| Dev server | `<cmd>` |
| Unit/component tests | `<cmd>` |
| E2E | `<cmd>` |
| Lint + typecheck | `<cmd>` |
| Build (prod) | `<cmd>` |

## Code conventions
- TypeScript strict, `noUncheckedIndexedAccess`; `unknown` over `any`; runtime-validate API responses (zod/valibot) at the data-access layer.
- Model async state as a discriminated union (`idle | loading | success | error`).
- Components: presentational vs container split; inputs are read-only.
- No secrets in the frontend bundle. Tokens never in `localStorage`.
- Styling: <tokens + CSS Modules | BEM | Tailwind>; no `!important`, no magic numbers outside tokens.
- Lint rules are team agreements: change them by PR with a reason.

## Quality bar (gates in CI)
- Accessibility: WCAG 2.2 AA; axe has 0 serious/critical violations on key flows.
- Performance: LCP < 2.5 s, INP < 200 ms, CLS < 0.1 at p75; bundle budget <N> kB gzip initial JS.
- Tests: unit + component for logic and UI states; E2E smoke for <3-5> critical journeys; no flaky test stays unquarantined > 48 h.
- Security: dependency audit with no high/critical; CSP enforced.

## Git and review
- Trunk-based; branches live < 2 days; PRs < 400 changed lines where possible.
- 1 approval required (2 for security-sensitive paths per CODEOWNERS).
- Review comments: label `blocker:` / `suggestion:` / `nit:`; explain impact.
- Feature flags for incomplete work merged to main.

## Definition of Done
- Acceptance criteria met and demoed; all CI gates green.
- Tests at the right level; a11y checked with keyboard + screen reader spot-check.
- Telemetry/error tracking in place for new flows.
- Docs/ADR updated; feature flag plan noted (owner, removal date).

## Decisions
ADRs in `docs/adr/`. Write one when a choice is hard to reverse, affects more than one team, or adds a major dependency.

## Current milestone
<link to docs/delivery-plan.md>

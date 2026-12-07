---
name: lead-team-standards
description: Setting and aligning team engineering standards - coding conventions, lint and formatting as team agreements, CLAUDE.md/CONTRIBUTING docs, PR templates, CODEOWNERS, ownership, and balancing delivery speed with quality. Use when establishing or changing conventions, resolving style debates, onboarding a codebase to consistent rules, or writing contributor guidelines.
---

# Team standards

## Principles
- [ ] Automate what can be automated (Prettier, ESLint, typecheck, commit hooks via lint-staged) so reviews focus on design.
- [ ] Standards are **team agreements**, written and versioned: changed by PR with a reason, not by whoever reviews last.
- [ ] Few rules, each with a "why". If nobody can say why, drop it.
- [ ] Adopt community defaults (framework style guide, recommended lint configs) and override only with reason.

## Introduce or change a standard
1. Name the problem (bugs, inconsistency, review churn) with examples.
2. Propose the rule + automated enforcement; short RFC if it's big.
3. Discuss with the team, decide (see `lead-decision-records`), set an adoption plan: apply to new code first, autofix the rest in a dedicated PR (separate from features), add to CI.
4. Revisit at a retro after a few weeks.

## Artefacts
- [ ] `CLAUDE.md` / `CONTRIBUTING.md`: setup, commands, architecture overview, conventions, DoD, how to propose changes.
- [ ] PR template, issue templates, commit convention (Conventional Commits).
- [ ] `CODEOWNERS` so each area has an owner and required reviewer.
- [ ] `.editorconfig`, `.nvmrc`, shared lint/TS configs (a package in monorepos).
- [ ] Architecture docs: context diagram + ADR index.

## Style debates
- [ ] Time-box; if it's preference with no quality impact, pick the formatter/community default and move on.
- [ ] Consistency beats the "better" style.

## Delivery vs quality
- [ ] Non-negotiables (security, accessibility baseline, tests for logic, no known data-loss bugs) never get traded silently.
- [ ] Deliberate shortcuts are allowed when recorded as debt with an owner and date (see `delivery-tech-debt`).
- [ ] Make quality visible with a few metrics (escaped bugs, change failure rate, CI time) and review them monthly.

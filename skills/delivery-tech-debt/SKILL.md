---
name: delivery-tech-debt
description: Code quality and technical debt management - what quality means, useful metrics and their limits, static analysis, the debt quadrant, a visible debt register, prioritising by cost of delay, negotiating debt work with product, refactoring strategies (strangler fig, branch by abstraction) and measuring outcomes. Use when the user mentions tech debt, legacy code, refactoring, code smells, quality metrics, or needs to justify cleanup work.
---

# Code quality and technical debt

## Make debt visible
- [ ] Keep a **debt register** (issues with a `tech-debt` label or `docs/tech-debt.md`): item, where, impact (on users, delivery speed, risk), cost to fix, cost of delay, owner.
- [ ] Classify with the quadrant: deliberate/inadvertent × prudent/reckless. Deliberate-prudent debt ("ship now, fix after launch") is fine if it has a ticket and a date.
- [ ] Find hotspots: high churn × high complexity × low test coverage (git log + complexity tool). Fix debt where people actually work.

## Metrics (signals, not targets)
- Useful: change failure rate, lead time, bug escape rate per area, build/CI time, onboarding time, hotspot churn, lint/type error counts trending down.
- Limited: coverage %, cyclomatic complexity, duplication % — good for finding places to look, harmful as goals (Goodhart's law).

## Prioritise and negotiate
- [ ] Express debt in business terms: "Each change to pricing takes 3 days instead of 1 and caused 4 incidents last quarter" — not "the code is ugly".
- [ ] Options for product: (a) fixed capacity (e.g. 15-20% per sprint), (b) attach cleanup to features touching that area, (c) dedicated time-boxed initiative with a measurable goal.
- [ ] Prioritise by cost of delay / effort (WSJF-style); security and reliability debt jumps the queue.

## Refactoring strategies
- [ ] Boy-scout rule: leave touched code a bit better, in a separate commit.
- [ ] Characterisation tests before changing legacy behaviour.
- [ ] Strangler fig: route new functionality to new code, migrate piece by piece, delete old.
- [ ] Branch by abstraction: introduce an interface, switch implementations behind it (with a flag).
- [ ] Small, reversible steps; never mix refactoring and behaviour change in one PR.

## Prevent
- [ ] Static analysis and lint rules agreed as team conventions, enforced in CI (see `lead-team-standards`).
- [ ] ADRs for significant decisions so future readers know why (see `lead-decision-records`).
- [ ] Ratchets for legacy counts (TS errors, `any`, deprecated API usage) that may only go down.
- [ ] Measure the outcome after a debt initiative and report it.

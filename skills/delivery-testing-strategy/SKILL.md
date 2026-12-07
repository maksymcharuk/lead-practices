---
name: delivery-testing-strategy
description: Team-level testing strategy - pyramid vs trophy, what each level covers (unit, component/integration, contract, E2E, visual, performance, accessibility, security), flaky test policy, test data, coverage and what a lead sets as policy. Use when defining or reviewing a project's test strategy, deciding which tests to add, setting coverage rules, or when the suite is slow or flaky.
---

# Testing strategy

## Levels and their job
| Level | Proves | Typical tools | Volume |
|---|---|---|---|
| Static | types, lint rules, formatting | tsc, ESLint, Prettier | everything |
| Unit | pure logic, edge cases | Vitest/Jest | many |
| Component / integration | a feature works through its UI with mocked network | Testing Library + MSW | **most value** (trophy) |
| Contract | client and API agree on shapes | Pact, schema diff | per API boundary |
| E2E | critical journeys work in a real browser against a real-ish backend | Playwright | 5-20 journeys |
| Visual regression | no unintended UI changes in design-system components | Playwright screenshots, Chromatic | DS + key pages |
| Accessibility | no automatable violations | axe in component + E2E | key pages/widgets |
| Performance | budgets hold; load doesn't break | Lighthouse CI, size-limit, k6 | per release |
| Security | known vulns, secrets, obvious flaws | dependency audit, secret scan, SAST, ZAP baseline | every PR / nightly |

## Policy a lead writes down
- [ ] Which level each kind of change needs (bug fix → regression test at the lowest level that reproduces it).
- [ ] Critical journeys list (login, checkout, submit claim…) — each has an E2E test that blocks deploy.
- [ ] PR gate time budget (e.g. < 10 min); slow suites move to post-merge/nightly.
- [ ] Coverage: report it, set thresholds only on critical modules and on **new code** (diff coverage), never chase a global %. Coverage shows what is not tested, not what is well tested; mutation testing (Stryker) on core logic if quality is in doubt.
- [ ] Flaky tests: detected by retries/analytics; quarantined within 24 h with ticket + owner; fixed or deleted within a sprint. Never "just re-run".
- [ ] Test data: factories for unit/component; seeded, isolated, resettable data for E2E; no shared mutable staging accounts.
- [ ] Environments: preview env per PR for E2E and manual QA where feasible.

## Smells
Ice-cream cone (mostly E2E/manual) · tests coupled to implementation, breaking on refactor · mocks of everything so nothing real is tested · 90% coverage with no assertions on behaviour · E2E for every edge case.

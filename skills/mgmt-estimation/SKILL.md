---
name: mgmt-estimation
description: Estimating software work honestly - decomposition, ranges with confidence levels, three-point estimates, spikes for unknowns, forecasting from throughput, and responding when a stakeholder wants a shorter deadline (the "two weeks vs five weeks" conversation). Use when asked how long something will take, when producing a project estimate or quote, or when a deadline looks unrealistic.
---

# Estimation

## Produce an estimate
1. **Clarify scope**: what's in, what's out, what "done" means (incl. tests, a11y, deploy, docs).
2. **Decompose** into pieces of ≤ 2-3 days. Anything bigger or unclear is a risk.
3. **Estimate each piece as a range** (best / likely / worst). Three-point: `E = (b + 4m + w) / 6`.
4. **Add the invisible work**: integration, review, QA, environments, meetings, holidays, bug-fixing (often +20-40%).
5. **List unknowns**; for big ones propose a time-boxed **spike** (1-3 days) before committing.
6. **State as a range with confidence**: "4-6 weeks, 80% confident, assuming the API is ready by week 2." Never a single date without assumptions.
7. If there's history, cross-check with throughput: "we finish ~6 items/week; this is ~30 items → ~5 weeks."

## When asked to do it faster ("can it be two weeks, not five?")
- [ ] Don't argue or cave. Ask what drives the date (event, contract, demo?) — the real need often fits a smaller scope.
- [ ] Show the levers explicitly: **scope** (phase 1 = must-haves), **quality** (never trade security/a11y/tests silently), **people** (adding people late slows things), **risk** (accept more risk, with named consequences).
- [ ] Offer 2-3 options in writing, e.g.: A) 2 weeks: core journey only, manual fallback for X; B) 3.5 weeks: + Y; C) 5 weeks: full scope.
- [ ] Get the choice confirmed in writing (see `mgmt-stakeholder-communication`).

## Keep it honest
- [ ] Re-forecast at every milestone from actuals; tell stakeholders early when the range moves.
- [ ] Track estimate vs actual to calibrate (not to blame).
- [ ] Story points are for the team's planning, not for comparing teams or people.

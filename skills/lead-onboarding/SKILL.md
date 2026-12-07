---
name: lead-onboarding
description: Onboarding engineers to a team or codebase - pre-day-one setup, a 30/60/90 plan, first-week tasks, buddy system, documentation needed, first PR within days, and measuring onboarding time. Use when someone new joins a project, when writing an onboarding guide or README for contributors, or when onboarding is slow.
---

# Onboarding

## Before day one
- [ ] Accounts and access (repo, CI, cloud read-only, tracker, chat, docs) requested in advance.
- [ ] Laptop setup script / dev container; `README` gets a new person from clone to running app and tests in < 1 hour.
- [ ] Buddy assigned (not the lead); first tasks labelled `good-first-issue`.

## Week 1
- [ ] Welcome 1:1: role expectations, how the team works, who's who.
- [ ] Architecture walkthrough (context diagram, main domains, ADR index, where things live).
- [ ] First PR merged by day 2-3 (docs fix, small bug) — exercises the whole pipeline.
- [ ] Pair on a real task with the buddy; shadow a release and a code review.

## 30 / 60 / 90
- **30 days**: delivers small features independently; knows the codebase layout, dev workflow, DoD.
- **60 days**: owns a medium feature end-to-end; participates in reviews and estimation.
- **90 days**: contributes to design discussions; could support on-call; has growth goals set (see `lead-mentoring-feedback`).

## Docs that make this work
- [ ] README (setup, commands), CLAUDE.md/CONTRIBUTING (conventions, DoD), architecture overview, ADRs, runbooks, glossary of domain terms.
- [ ] New joiners fix what was wrong or missing in the docs as they go — that's part of their onboarding.

## Measure
- [ ] Time to first PR, time to first independent feature, onboarding survey at 30 days; improve the top friction point each time.

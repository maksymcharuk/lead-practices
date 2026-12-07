---
name: workflow-project-kickoff
description: Start a new project or bootstrap an existing repo with engineering conventions. Interviews the user (team, deadline, stack, users, scale, quality bar), then scaffolds CLAUDE.md, a delivery plan and a decision log scaled to the answers. Use when the user says "new project", "kick off", "bootstrap", "set up conventions" or invokes /workflow-project-kickoff.
argument-hint: "[short project description]"
---

# Project kickoff

Goal: in one sitting, turn a vague idea into a repo with written conventions, a first delivery plan and a place to record decisions. Scale the paperwork to the project: a solo weekend project gets one page, a multi-team product gets the full set.

## Step 1. Interview (ask, don't assume)

Ask these in **one message**, grouped, with a suggested default for each so the user can answer "defaults" for anything. Skip a question if the repo or `$ARGUMENTS` already answers it (read `package.json`, existing README, CI config first).

1. **What and who**: one-sentence problem statement; primary users; what "success" looks like in numbers (users, conversion, time saved).
2. **Team**: solo, small team (2-6), or multiple teams? Who reviews code? Is there a product owner?
3. **Deadline and shape**: hard date or rolling? First milestone? Is this a prototype, an MVP, or a long-lived product?
4. **Stack**: language, framework, backend/API style, hosting. Any constraints already fixed (company standard, existing services)?
5. **Scale and non-functionals**: expected users and traffic, data sensitivity (PII, payments, health), regions/languages, offline or real-time needs, browser/device support.
6. **Quality bar**: accessibility target (default WCAG 2.2 AA), performance target (default Core Web Vitals "good" at p75), test expectations, uptime/SLO if any.
7. **Ways of working**: branching (default trunk-based with short-lived branches), release cadence, issue tracker, where docs live.

## Step 2. Pick the tier

| Signal | Tier |
|---|---|
| Solo, prototype or pet project, no sensitive data | **Lean** |
| 2-6 people, or a real product with users, or sensitive data | **Team** |
| Several teams, regulated domain, or > ~50k users | **Scaled** |

When signals disagree, pick the higher tier for anything touching security or data, and the lower tier for process.

## Step 3. Scaffold (show the file list first, then write)

| File | Lean | Team | Scaled |
|---|---|---|---|
| `CLAUDE.md` (from [templates/CLAUDE.lean.md](templates/CLAUDE.lean.md) or [templates/CLAUDE.team.md](templates/CLAUDE.team.md)) | lean | team | team + per-package CLAUDE.md |
| Delivery plan ([templates/delivery-plan.md](templates/delivery-plan.md)) | milestones + risks only | full | full + dependencies per team |
| Decision log | `docs/decisions.md` single file ([templates/decisions-lean.md](templates/decisions-lean.md)) | `docs/adr/NNNN-*.md` ([templates/adr.md](templates/adr.md)), seeded with ADR-0001 and the stack choice | same + RFC folder `docs/rfc/` |
| Definition of Done in CLAUDE.md | 4 bullets | full | full + per-team additions |
| CI quality gates | lint + typecheck + unit tests | + build, a11y, bundle budget, dependency audit | + contract/E2E smoke, preview envs |
| PR template `.github/pull_request_template.md` | no | yes | yes |

Rules:
- Never overwrite an existing file. If `CLAUDE.md` exists, propose a diff and merge sections.
- Fill templates with the user's real answers. Delete sections that don't apply instead of leaving placeholders.
- Seed the decision log with the decisions made during the interview (stack, hosting, state approach, test runner), each with the alternatives considered.
- Put numbers in the quality bar (e.g. "LCP < 2.5 s p75", "0 axe violations on key flows"), never adjectives.

## Step 4. Close

Summarise in five lines or fewer: tier chosen and why, files created, the first three tasks of milestone 1, open questions. Suggest running `/workflow-codebase-audit` once there is code, and name the practice skills most relevant to this stack.

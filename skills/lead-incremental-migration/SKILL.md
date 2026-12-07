---
name: lead-incremental-migration
description: Plan and lead an incremental migration of a large codebase - TypeScript adoption, framework upgrade, state library swap, monolith split - with goals, stages, rules of the road, buy-in, risks, success metrics, timeline and stop criteria. Use when the user proposes migrating, upgrading, rewriting or introducing a new technology across an existing codebase.
---

# Leading an incremental migration

Default: **incremental, never big-bang**. Ship value every week; the old and new must coexist.

## Write the plan (1-2 pages, RFC style)
1. **Problem and goal** — the pain in numbers (bugs of type X per month, onboarding time, upgrade blocked) and the target outcome.
2. **Approach** — stages, each independently shippable:
   - Enable the tooling with zero behaviour change (e.g. `allowJs`, `checkJs` off; new framework mounted next to old).
   - New code must use the new way ("boy scout rule" for touched files).
   - Migrate leaf modules/shared utilities first, then high-churn areas, then the long tail.
   - Tighten gradually (e.g. TS `strict` per folder via project references or a ratchet).
3. **Rules of the road** — lint rules, CI ratchet (count of `any`/legacy files may only go down), codemods, review checklist, escape hatches with tickets (`@ts-expect-error TODO(JIRA-123)`).
4. **People** — champions per team, pairing sessions, short guide and examples, office hours; involve sceptics early and give them a real role.
5. **Risks and mitigations** — velocity dip (time-box %, e.g. 15-20% capacity), half-migrated state lasting forever (deadline + ratchet), runtime regressions (types/ upgrade with tests first), build-time growth.
6. **Success metrics** — % files/modules migrated, escaped defects in migrated areas, build/CI time, developer survey, lead time.
7. **Timeline and cost** — ranges per stage with confidence; review checkpoints.
8. **Stop / change course if** — velocity drop > X% for > N sprints, no defect improvement after stage 2, business priorities change. Pre-agree this with stakeholders.

## Checklist while executing
- [ ] Baseline metrics captured before starting.
- [ ] Progress dashboard visible to team and stakeholders.
- [ ] Ratchet in CI prevents regressions.
- [ ] Each stage closed with a short retro; plan updated.
- [ ] Decision recorded as an ADR; old approach removed at the end (no permanent dual stack).

---
name: mgmt-delivery-process
description: Choosing and running a delivery process - SDLC stages, iterative/incremental delivery, Scrum vs Kanban, WIP limits and flow metrics (cycle time, throughput, Little's Law), DORA metrics, Definition of Ready and Definition of Done. Use when setting up team process, writing a Definition of Done, choosing Scrum or Kanban, improving flow, or reporting delivery metrics.
---

# Delivery process

## Choose
| Situation | Use |
|---|---|
| Product work with a roadmap, stakeholders want a regular cadence, team benefits from planning rhythm | **Scrum** (1-2 week sprints, goal per sprint, review, retro) |
| Interrupt-driven work, ops/support, platform teams, highly variable item size | **Kanban** (visual flow, WIP limits, pull) |
| Solo / pet project | Lightweight Kanban: Now / Next / Later + WIP limit 1-2 |
Hybrid is fine; name what you keep and why.

## Flow
- [ ] Limit WIP (e.g. ≤ team size) — finish before starting.
- [ ] Track **cycle time** (start → done) and **throughput** (items/week). Little's Law: avg cycle time = WIP / throughput, so cutting WIP cuts lead time.
- [ ] Slice work thinly (vertical slices deliverable in ≤ 2-3 days); split stories by workflow step, rule, data variation, or happy/unhappy path.
- [ ] Forecast from throughput history (Monte Carlo) rather than summing estimates.

## DORA metrics (team health, not individual performance)
Deployment frequency · Lead time for changes · Change failure rate · Time to restore service (+ reliability). Track trends; use them to pick improvement experiments.

## Definition of Ready (light)
Problem and value clear · acceptance criteria · design/UX available if needed · dependencies known · small enough for one iteration.

## Definition of Done (team agreement, visible)
- [ ] Code reviewed and merged to main; CI gates green.
- [ ] Tests at the right levels; a11y checked; no new high vulnerabilities.
- [ ] Deployed to production (or behind a flag) and monitored; docs/ADR/changelog updated.
- [ ] Acceptance criteria verified by PO or demo.

## Ceremonies that earn their time
- [ ] Planning: commit to a goal, not a list. Daily: flow and blockers, ≤ 15 min. Review: demo working software to stakeholders. Retro: 1-2 concrete actions with owners, checked next retro.

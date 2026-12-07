---
name: mgmt-prioritisation-scope
description: Prioritising work and shaping scope - MoSCoW, RICE, WSJF/cost of delay, value vs effort, MVP and phased delivery, vertical slicing, handling competing requests from several stakeholders, and saying no constructively. Use when choosing what to build next, cutting scope to hit a date, ordering a backlog, or handling conflicting priorities.
---

# Prioritisation and scope

## Pick a method that fits
| Method | Use when |
|---|---|
| **MoSCoW** (Must / Should / Could / Won't-this-time) | cutting scope for a release or date |
| **RICE** (Reach × Impact × Confidence / Effort) | comparing product ideas with some data |
| **WSJF / cost of delay ÷ duration** | ordering a backlog where delay costs differ (deadlines, risk, revenue) |
| Value vs effort 2×2 | quick workshop with stakeholders |
State the criteria before scoring; the debate should be about inputs, not results.

## Shaping scope
- [ ] Start from the outcome and the metric, then the smallest thing that moves it (MVP = minimum to learn or deliver value, still production-quality).
- [ ] Slice vertically (thin end-to-end features), not by layer (all backend, then all frontend).
- [ ] Phase the rest: Phase 1 / 2 / 3 with what each unlocks; keep "Won't (this time)" visible so it's a decision, not an omission.
- [ ] Non-negotiables stay in every phase: security, accessibility baseline, data integrity, observability.

## Competing demands
- [ ] Put all requests in one visible list; one owner (PO/lead) orders it.
- [ ] When two stakeholders conflict, make the trade-off explicit and escalate to whoever owns the shared goal — don't silently pick.
- [ ] Protect capacity for unplanned work and debt (e.g. 15-20%).

## Saying no constructively
- [ ] "Yes, and": "We can do X; to fit it, Y moves to next sprint. Which matters more?"
- [ ] "Not now": explain the current priority and when you'll revisit.
- [ ] Offer an alternative (smaller version, workaround, another team).
- [ ] Record the decision and reason (see `mgmt-stakeholder-communication`).

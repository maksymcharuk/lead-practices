---
name: lead-decision-records
description: Making and recording technical decisions - when to write an RFC vs an ADR, RFC and ADR templates, decision criteria and options analysis, building buy-in, decision-making modes, communicating unpopular decisions, and disagree-and-commit. Use when choosing between technologies or approaches, proposing a significant change, writing an ADR or RFC, or documenting why something was done.
---

# Decision records (RFC and ADR)

## When
- **RFC** (before): a proposal that needs input — cross-team impact, expensive or hard to reverse, new standard. Circulate, collect comments, time-box (e.g. 1 week).
- **ADR** (the record): any decision hard to reverse — framework, state approach, repo/deploy model, auth/token storage, API style, major dependency, styling approach. Short, immutable; superseded rather than edited.
- Neither: easily reversible choices — decide and move on (two-way doors).

## Good decision content
- [ ] Context with numbers and constraints; the criteria **before** the options.
- [ ] At least 2 real options + "do nothing"; honest pros/cons for each.
- [ ] A decision that references the criteria; consequences including the costs you accept.
- [ ] A **revisit trigger** ("if we exceed 3 teams", "if p75 LCP > 3 s").
- [ ] Location: `docs/adr/NNNN-title.md` (or `docs/decisions.md` for solo projects). Template: see `workflow-project-kickoff/templates/adr.md`.

## RFC template
Title · Author · Status · Reviewers · Deadline for comments
1. Summary (3 sentences) 2. Problem and why now 3. Goals / non-goals 4. Proposal 5. Alternatives considered 6. Risks, migration and rollout 7. Cost and timeline 8. Open questions

## Building buy-in
- [ ] Talk to the most affected and most sceptical people **before** the RFC goes wide; incorporate their concerns.
- [ ] Prototype or spike to replace opinion with evidence.
- [ ] Make it easy to say yes: incremental rollout, reversible first step, clear success metric.

## Deciding
- [ ] Name the decision mode up front: lead decides after consultation / consensus / owner team decides. Default for technical choices within a team: consult, then the lead decides.
- [ ] Time-box the debate; when evidence is balanced, pick and note the uncertainty.
- [ ] Communicate unpopular decisions in person first, with the reasoning and what was heard; acknowledge the cost to those who disagreed.
- [ ] Disagree and commit: once decided, everyone (including the lead, when overruled) executes in good faith; revisit only via the trigger or new evidence.

---
name: dev-arch-frontend-patterns
description: Frontend architecture choices - monolith vs modular monolith vs monorepo vs micro-frontends, module boundaries and folder structure by domain, backend-for-frontend, design systems as platforms, governance of shared libraries, and Conway's law. Use when structuring a new app, splitting a growing codebase, considering micro-frontends or Nx/Turborepo, creating shared libraries, or deciding team ownership boundaries.
---

# Frontend architecture patterns

## Separate three decisions
1. **Code organisation**: how modules are bounded (folders, libraries).
2. **Repository**: one repo or many.
3. **Deployment**: one deployable or many.
They are independent: a monorepo can deploy several apps; micro-frontends can live in a monorepo.

## Default path
Modular monolith in a monorepo → split deployment only when a named pain demands it.
- [ ] Organise by **domain** (`orders/`, `claims/`, `account/`), not by technical type (`components/`, `services/`) at the top level.
- [ ] Inside a domain: `feature` (smart/routes), `ui` (presentational), `data-access` (API + state), `util` (pure).
- [ ] Enforce boundaries with lint rules (Nx tags, `eslint-plugin-boundaries`, `no-restricted-imports`): features can't import other features' internals; shared code can't import features.
- [ ] Each domain exposes a small public API (`index.ts`); everything else is private.

## Micro-frontends — only if most of these are true
- [ ] Several teams (≥ 3-4) need to **release independently** and coordination is the bottleneck.
- [ ] Domains are clearly separable in the UI (by route/page, not interleaved widgets).
- [ ] You can afford platform work: shared shell, design system, versioning policy, observability across apps.
If chosen: split by route; one framework version policy; shared deps as singletons (Module Federation) with strict version ranges; communicate via URL, custom events or a tiny contract — not a shared global store; each MFE owns its data fetching; performance budget per MFE; independent rollback.

## BFF
- [ ] Use a backend-for-frontend when the UI aggregates many services, needs server-side token handling, or different clients need different shapes. One BFF per experience, owned by the frontend team.

## Shared libraries and design system
- [ ] Design system is a product: owner, roadmap, semver, changelog, contribution guide, docs/Storybook, a11y tested.
- [ ] Inner-source contributions with clear review SLA; avoid a "shared" dumping ground — code moves to shared only after a second real consumer.
- [ ] Breaking changes need codemods or migration notes and a deprecation period.

## Conway's law
- [ ] Draw team boundaries and code boundaries together; one team owns each module (CODEOWNERS). If two teams constantly edit the same module, either the boundary or the team split is wrong.

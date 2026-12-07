---
name: delivery-release-deployment
description: Release and deployment practices - feature flags, deployment strategies (rolling, blue-green, canary) and their SPA specifics, atomic static deploys, rollback and roll-forward, chunk-load errors after deploy, versioning, changelogs and release notes. Use when planning a release, setting up deploys, adding feature flags, preparing a rollback plan, or writing release notes.
---

# Release and deployment

## Feature flags
- [ ] Separate **deploy** from **release**: merge dark behind a flag, release by flipping it.
- [ ] Flag types: release (short-lived), experiment, ops/kill switch (long-lived), permission. Name and type every flag.
- [ ] Each release flag has an owner and a removal date; a debt ticket is created with the flag. Lint for stale flags.
- [ ] Flags evaluated server-side or via SDK with safe defaults if the flag service is down.
- [ ] Test both flag states for critical paths.

## Strategies
| Strategy | How | When |
|---|---|---|
| Rolling | replace instances gradually | stateless backends, default |
| Blue-green | two environments, switch traffic | fast rollback, needs 2× capacity |
| Canary | small % of users first, watch metrics, ramp | risky changes, high traffic |
| Flag rollout | % of users via flags | UI features |

## SPA specifics
- [ ] Atomic deploy: upload all hashed assets first, switch `index.html` last; keep old assets for N days so open tabs don't 404.
- [ ] Handle chunk-load errors (old tab requests removed chunk): catch, show "new version available — reload".
- [ ] Version check (poll `version.json` or SW update) to prompt long-lived tabs to refresh.
- [ ] Canary for SPAs via CDN/edge routing by cookie or header, sticky per user.
- [ ] Runtime config (API URLs, flags) loaded at startup, not baked per environment (see `delivery-cloud-hosting-config`).

## Rollback
- [ ] Rollback = redeploy previous immutable artefact, one click/command, rehearsed. Target < 5 min.
- [ ] DB/API changes are backward-compatible (expand → migrate → contract) so app rollback is safe.
- [ ] Decide in advance: metrics that trigger rollback (error rate, SLO burn, conversion drop) and who decides.
- [ ] Prefer rollback (or flag off) over roll-forward during an incident; fix forward only when rollback is impossible.

## Versioning and notes
- [ ] Semver for libraries/design system; date or build number is fine for apps.
- [ ] Changelog generated from Conventional Commits; human-written release notes for users/stakeholders: what changed, why it matters, known issues.
- [ ] Release checklist: gates green, monitoring dashboards open, on-call aware, rollback plan noted, comms ready.

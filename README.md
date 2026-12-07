# lead-practices

A Claude Code plugin with 50 skills distilled from a Lead Software Engineer (frontend) study programme. Two **workflow** skills you run on purpose (kick off a project, audit a codebase) and 48 **practice** skills that Claude loads by itself when the work matches, so the checklists show up while you code, review, plan or lead.

Most skills are stack-agnostic. Angular-specific advice lives only in the `dev-angular-*` skills, which build on the general ones.

## Install

**Option A: as a plugin (one step, recommended).** The folder is both a plugin and a one-plugin marketplace.

```text
# inside Claude Code, from a local copy of this folder
/plugin marketplace add /path/to/lead-practices
/plugin install lead-practices@lead-practices
```

Or push this folder to a GitHub repo and run `/plugin marketplace add <owner>/<repo>` followed by the same install command. Restart Claude Code if the skills don't show up straight away. Skills then appear namespaced, e.g. `/lead-practices:workflow-project-kickoff`.

**Option B: plain skills, no plugin.** Copy the folders inside `skills/` to `~/.claude/skills/` (all your projects) or `<repo>/.claude/skills/` (one project, shared with the team via git). Names are then un-prefixed, e.g. `/workflow-project-kickoff`.

**Pick a subset.** With option B, copy only the categories you want, e.g. `cp -r skills/dev-* skills/workflow-* ~/.claude/skills/`. For a non-Angular project, leave out `dev-angular-*`.

## How to use

- **New project:** run `/workflow-project-kickoff` (optionally with a one-line description). Claude asks about team size, deadline, stack, users, scale and quality bar, then scaffolds `CLAUDE.md`, `docs/delivery-plan.md` and a decision log. A solo pet project gets a lean one-pager; a team or multi-team product gets the full set with ADRs, a Definition of Done and CI gates.
- **Existing repo:** run `/workflow-codebase-audit` (optionally `security`, `perf`, `a11y`…). You get `docs/audit/<date>-audit.md` with evidence-backed findings ranked by severity and effort, and a Now / Next / Later roadmap. It doesn't change code.
- **Day to day:** just work. Asking Claude to "add a login flow", "review this PR", "why is this page slow", "estimate this feature" or "write a status update" pulls in the matching skill automatically. You can also call any skill directly by name.

## Naming

`<category>-<subcategory>-<topic>`, so skills sort into groups in menus:

| Prefix | Category |
|---|---|
| `workflow-` | Entry points you run on purpose |
| `dev-lang-`, `dev-web-`, `dev-a11y-`, `dev-perf-`, `dev-api-`, `dev-security-`, `dev-state-`, `dev-testing-`, `dev-arch-` | Development, by subcategory |
| `dev-angular-` | Development, Angular-specific |
| `delivery-` | Testing strategy, CI/CD, releases, cloud, observability, incidents, tech debt |
| `mgmt-` | Process, estimation, prioritisation, stakeholders |
| `lead-` | Decisions, code review, standards, people, hiring, onboarding, career |

## Index

### Workflows (run these on purpose)

| Skill | Covers |
|---|---|
| [`workflow-codebase-audit`](skills/workflow-codebase-audit/SKILL.md) | Audit an existing repository against engineering best practices (security, performance, accessibility, testing, CI/CD, observability, architecture, code quality, docs) and write a prioritised report with evidence and fixes |
| [`workflow-project-kickoff`](skills/workflow-project-kickoff/SKILL.md) | Start a new project or bootstrap an existing repo with engineering conventions. Interviews the user (team, deadline, stack, users, scale, quality bar), then scaffolds CLAUDE.md, a delivery plan and a decision log scaled to the answers |

### Development · Language and tooling

| Skill | Covers |
|---|---|
| [`dev-lang-async-cancellation`](skills/dev-lang-async-cancellation/SKILL.md) | Checklist for async JavaScript/TypeScript code - promises, async/await, error handling, AbortController cancellation, timeouts, retries with backoff, and event-loop/main-thread concerns |
| [`dev-lang-modules-dependencies`](skills/dev-lang-modules-dependencies/SKILL.md) | Module and dependency hygiene - ESM vs CommonJS, package.json exports, tree-shaking and sideEffects, dynamic import, semver ranges, lockfiles, npm ci, update policy, and supply-chain safety |
| [`dev-lang-typescript-types`](skills/dev-lang-typescript-types/SKILL.md) | TypeScript typing practices - strict tsconfig, unknown vs any, narrowing, discriminated unions with exhaustiveness, runtime validation at API boundaries, generics, utility types, satisfies and as const |

### Development · Web platform

| Skill | Covers |
|---|---|
| [`dev-web-browser-apis-storage`](skills/dev-web-browser-apis-storage/SKILL.md) | Browser platform practices - event propagation and delegation, listener options, observers (Intersection/Resize/Mutation), client storage choices (cookies, localStorage, IndexedDB, Cache API), Web Workers, Service Workers, BroadcastChannel and the History API |
| [`dev-web-cross-browser`](skills/dev-web-cross-browser/SKILL.md) | Cross-browser compatibility policy - supported browser matrix, Baseline, browserslist, feature detection, polyfills vs transpilation, progressive enhancement, Safari/iOS quirks and device testing |
| [`dev-web-css-architecture`](skills/dev-web-css-architecture/SKILL.md) | CSS practices - cascade layers, specificity control, layout with Flexbox and Grid, responsive and container queries, fluid units, logical properties, design tokens, theming and dark mode, and choosing a styling approach (BEM, CSS Modules, utility-first, CSS-in-JS) |
| [`dev-web-semantic-html-forms`](skills/dev-web-semantic-html-forms/SKILL.md) | Semantic HTML and form practices - headings, landmarks, native elements before ARIA, button vs link, images and alt text, labels, fieldset/legend, input types, autocomplete, validation and accessible error messages |

### Development · Accessibility

| Skill | Covers |
|---|---|
| [`dev-a11y-wcag-keyboard-aria`](skills/dev-a11y-wcag-keyboard-aria/SKILL.md) | Accessibility practices to WCAG 2.2 AA - keyboard operability, focus management for dialogs and route changes, the rules of ARIA, APG widget patterns (menu button, listbox, combobox, tabs, dialog), live regions, contrast, reduced motion, and automated plus manual testing |

### Development · Performance and rendering

| Skill | Covers |
|---|---|
| [`dev-perf-rendering-strategy`](skills/dev-perf-rendering-strategy/SKILL.md) | Choosing a rendering strategy per page - CSR, SSR, SSG, ISR, streaming SSR, edge rendering, hydration (full, partial, incremental, islands) and their trade-offs for SEO, performance, personalisation and cost |
| [`dev-perf-web-vitals`](skills/dev-perf-web-vitals/SKILL.md) | Web performance practices - Core Web Vitals (LCP, INP, CLS), lab vs field data, profiling method, bundle analysis and code splitting, images, fonts, rendering pipeline costs, layout thrashing, and performance budgets in CI |

### Development · APIs and networking

| Skill | Covers |
|---|---|
| [`dev-api-design-contracts`](skills/dev-api-design-contracts/SKILL.md) | API design and contracts from the client's point of view - REST resource design, GraphQL trade-offs, backend-for-frontend (BFF), pagination, versioning and evolution, error shapes, and typed contracts (OpenAPI, codegen, consumer-driven contract tests) |
| [`dev-api-http-caching`](skills/dev-api-http-caching/SKILL.md) | HTTP practices for frontend engineers - methods, safety and idempotency, status codes, important headers, cookies and flags, Cache-Control directives, ETag/conditional requests, hashed assets vs index.html caching, CDNs, HTTP/2 and HTTP/3, URL encoding |
| [`dev-api-realtime-clients`](skills/dev-api-realtime-clients/SKILL.md) | Real-time client design - choosing polling, long polling, Server-Sent Events or WebSockets, reconnection with backoff, resync after gaps, backpressure and throttled rendering, normalised state for fine-grained updates, virtualised lists, workers, and staleness indicators |

### Development · Security

| Skill | Covers |
|---|---|
| [`dev-security-auth-cors`](skills/dev-security-auth-cors/SKILL.md) | Authentication, authorisation and CORS for web apps - same-origin policy, CORS configuration and preflight, sessions vs tokens, OAuth 2.0/OpenID Connect Authorization Code with PKCE, token storage trade-offs, BFF token handler pattern, refresh token rotation, silent renew, logout and SSO |
| [`dev-security-frontend`](skills/dev-security-frontend/SKILL.md) | Frontend security checklist - XSS prevention and sanitisation, Content Security Policy and secure headers, CSRF and SameSite, clickjacking, regex/ReDoS and URL injection, secrets in bundles, file uploads, payment fields, third-party scripts, SRI and supply chain |

### Development · State, testing and architecture

| Skill | Covers |
|---|---|
| [`dev-arch-frontend-patterns`](skills/dev-arch-frontend-patterns/SKILL.md) | Frontend architecture choices - monolith vs modular monolith vs monorepo vs micro-frontends, module boundaries and folder structure by domain, backend-for-frontend, design systems as platforms, governance of shared libraries, and Conway's law |
| [`dev-arch-system-design`](skills/dev-arch-system-design/SKILL.md) | Method for frontend system design - clarify functional and non-functional requirements with numbers, estimate, sketch high-level architecture, define boundaries, API and data flow, then rendering, state, security, accessibility, performance, testing, deployment and observability, closing with trade-offs |
| [`dev-state-data-flow`](skills/dev-state-data-flow/SKILL.md) | Stack-agnostic state management - separating server, client/UI and URL state, unidirectional data flow, modelling status honestly with discriminated unions, server-state caching and invalidation, optimistic updates with rollback, and choosing between local state, services/stores and a global store |
| [`dev-testing-writing-tests`](skills/dev-testing-writing-tests/SKILL.md) | How to write good automated tests - behaviour over implementation, Testing Library queries by role, arrange-act-assert, test doubles at the boundary (MSW, fakes), fake timers for async, deterministic data, and what not to test |

### Development · Angular (stack-specific)

| Skill | Covers |
|---|---|
| [`dev-angular-components-di`](skills/dev-angular-components-di/SKILL.md) | Angular component and dependency-injection practices - standalone components, smart vs presentational split, signal inputs/outputs/model, read-only inputs, content projection, inject(), providers, injection tokens, injector hierarchy, provide* functions, and domain folder structure |
| [`dev-angular-forms`](skills/dev-angular-forms/SKILL.md) | Angular forms practices - reactive vs template-driven, strictly typed forms with NonNullableFormBuilder, when to show errors, sync/cross-field/async validators, FormArray for dynamic forms, ControlValueAccessor for custom controls, accessible errors, signal forms direction, and testing forms |
| [`dev-angular-http`](skills/dev-angular-http/SKILL.md) | Angular HTTP layer - data-access services, provideHttpClient with functional interceptors (auth, error mapping, retry with backoff, loading), HttpParams encoding, typed responses with runtime validation, global ErrorHandler, loading/empty/error states, and resilience |
| [`dev-angular-performance`](skills/dev-angular-performance/SKILL.md) | Angular performance techniques - OnPush and zoneless, signals and computed, pure pipes, @for track, @defer, lazy routes and preloading, NgOptimizedImage, SSR with hydration and incremental hydration, event replay, bundle budgets, and profiling with Angular DevTools |
| [`dev-angular-routing`](skills/dev-angular-routing/SKILL.md) | Angular router practices - lazy loading with loadComponent/loadChildren, preloading strategies, functional guards and resolvers, route-level providers, binding route params to inputs, deep linking, typed navigation, and focus/scroll/title management after navigation |
| [`dev-angular-rxjs`](skills/dev-angular-rxjs/SKILL.md) | RxJS practices in Angular - cold vs hot, subjects, subscription management (async pipe, toSignal, takeUntilDestroyed), avoiding nested subscribes, choosing switchMap/concatMap/mergeMap/exhaustMap, typeahead pipelines, catchError placement, retry, shareReplay pitfalls and signal interop |
| [`dev-angular-signals-change-detection`](skills/dev-angular-signals-change-detection/SKILL.md) | Angular change detection and signals - OnPush rules, zone.js vs zoneless, signal, computed, effect (and when not to use it), linkedSignal, resource/httpResource, template function calls vs pure pipes vs computed, @for track, and @defer |
| [`dev-angular-state`](skills/dev-angular-state/SKILL.md) | Angular state management choices - signal-based services as the default, NgRx SignalStore, classic NgRx Store, ComponentStore, caching server state, optimistic updates and URL state with the router |
| [`dev-angular-testing`](skills/dev-angular-testing/SKILL.md) | Testing Angular applications - Vitest or Jest runner, TestBed setup, Angular Testing Library, component harnesses, testing signals and observables with fake timers, HttpTestingController, Playwright E2E, and CI gates |

### Delivery

| Skill | Covers |
|---|---|
| [`delivery-ci-pipeline-quality-gates`](skills/delivery-ci-pipeline-quality-gates/SKILL.md) | CI pipeline design and quality gates - pipeline stages, build once deploy many, fast feedback ordering, caching, required checks (lint, types, tests, a11y, bundle budgets, security scans), branch protection, trunk-based development, preview environments and code review flow |
| [`delivery-cloud-hosting-config`](skills/delivery-cloud-hosting-config/SKILL.md) | Cloud fundamentals for frontend apps - static hosting on object storage plus CDN, SPA fallback routing, DNS and TLS, containers for SSR, runtime vs build-time environment config, secrets handling, IAM least privilege, infrastructure as code, regions and cost awareness |
| [`delivery-incident-postmortem`](skills/delivery-incident-postmortem/SKILL.md) | Incident management and blameless postmortems - severity levels, roles (incident commander, comms, ops), first response (mitigate before root cause), communication cadence, rollback decision, timeline, contributing factors, and action items |
| [`delivery-observability-slos`](skills/delivery-observability-slos/SKILL.md) | Observability for web apps - structured logs, metrics, traces with correlation IDs, frontend error tracking with source maps, real user monitoring and Core Web Vitals, SLIs/SLOs and error budgets, and symptom-based alerting |
| [`delivery-release-deployment`](skills/delivery-release-deployment/SKILL.md) | Release and deployment practices - feature flags, deployment strategies (rolling, blue-green, canary) and their SPA specifics, atomic static deploys, rollback and roll-forward, chunk-load errors after deploy, versioning, changelogs and release notes |
| [`delivery-tech-debt`](skills/delivery-tech-debt/SKILL.md) | Code quality and technical debt management - what quality means, useful metrics and their limits, static analysis, the debt quadrant, a visible debt register, prioritising by cost of delay, negotiating debt work with product, refactoring strategies (strangler fig, branch by abstraction) and measuring outcomes |
| [`delivery-testing-strategy`](skills/delivery-testing-strategy/SKILL.md) | Team-level testing strategy - pyramid vs trophy, what each level covers (unit, component/integration, contract, E2E, visual, performance, accessibility, security), flaky test policy, test data, coverage and what a lead sets as policy |

### Management

| Skill | Covers |
|---|---|
| [`mgmt-delivery-process`](skills/mgmt-delivery-process/SKILL.md) | Choosing and running a delivery process - SDLC stages, iterative/incremental delivery, Scrum vs Kanban, WIP limits and flow metrics (cycle time, throughput, Little's Law), DORA metrics, Definition of Ready and Definition of Done |
| [`mgmt-estimation`](skills/mgmt-estimation/SKILL.md) | Estimating software work honestly - decomposition, ranges with confidence levels, three-point estimates, spikes for unknowns, forecasting from throughput, and responding when a stakeholder wants a shorter deadline (the "two weeks vs five weeks" conversation) |
| [`mgmt-prioritisation-scope`](skills/mgmt-prioritisation-scope/SKILL.md) | Prioritising work and shaping scope - MoSCoW, RICE, WSJF/cost of delay, value vs effort, MVP and phased delivery, vertical slicing, handling competing requests from several stakeholders, and saying no constructively |
| [`mgmt-stakeholder-communication`](skills/mgmt-stakeholder-communication/SKILL.md) | Working with stakeholders and clients - principles of client-facing communication, writing agreements down, status reports with RAG, risk and bad-news escalation, managing expectations, and tailoring technical detail to the audience |

### Leadership

| Skill | Covers |
|---|---|
| [`lead-code-review`](skills/lead-code-review/SKILL.md) | Reviewing code as a lead - what to look for in priority order (correctness, security, data loss, leaks and races, accessibility, design, tests, readability), ranking findings as blocker/should-fix/nit, and writing respectful, actionable comments |
| [`lead-conflict-resolution`](skills/lead-conflict-resolution/SKILL.md) | Resolving conflict in engineering teams - technical disagreements, interpersonal friction, cross-team disputes over priorities or ownership, facilitation steps, interest-based negotiation, and when to escalate |
| [`lead-decision-records`](skills/lead-decision-records/SKILL.md) | Making and recording technical decisions - when to write an RFC vs an ADR, RFC and ADR templates, decision criteria and options analysis, building buy-in, decision-making modes, communicating unpopular decisions, and disagree-and-commit |
| [`lead-hiring-interviews`](skills/lead-hiring-interviews/SKILL.md) | Running technical hiring - defining the role scorecard, structured interview loop design, realistic technical exercises, behavioural questions, calibrated rubrics, reducing bias, debriefs and candidate experience |
| [`lead-incremental-migration`](skills/lead-incremental-migration/SKILL.md) | Plan and lead an incremental migration of a large codebase - TypeScript adoption, framework upgrade, state library swap, monolith split - with goals, stages, rules of the road, buy-in, risks, success metrics, timeline and stop criteria |
| [`lead-mentoring-feedback`](skills/lead-mentoring-feedback/SKILL.md) | Growing engineers - mentoring vs coaching vs sponsoring, growth plans, delegation by level, feedback models (SBI, positive and corrective), 1:1 structure, psychological safety, and handling a defensive senior developer |
| [`lead-onboarding`](skills/lead-onboarding/SKILL.md) | Onboarding engineers to a team or codebase - pre-day-one setup, a 30/60/90 plan, first-week tasks, buddy system, documentation needed, first PR within days, and measuring onboarding time |
| [`lead-star-stories`](skills/lead-star-stories/SKILL.md) | Building and telling STAR stories for behavioural interviews, promotion cases and performance reviews - story bank across leadership themes, adding metrics, structuring Situation-Task-Action-Result, short pitches, and practising |
| [`lead-team-standards`](skills/lead-team-standards/SKILL.md) | Setting and aligning team engineering standards - coding conventions, lint and formatting as team agreements, CLAUDE.md/CONTRIBUTING docs, PR templates, CODEOWNERS, ownership, and balancing delivery speed with quality |

## Extending

Add a folder under `skills/` with a `SKILL.md` that has `name` (same as the folder) and a `description` that says what it covers and **when to use it**: that sentence decides when Claude loads it. Keep the body a checklist under about 100 lines. Bump `version` in `.claude-plugin/plugin.json` and run `/plugin update` (or reinstall) to pick up changes.

Check the package with `claude plugin validate .` from this folder.

## Layout

```text
lead-practices/
├── .claude-plugin/
│   ├── plugin.json        # plugin manifest
│   └── marketplace.json   # lets /plugin marketplace add point at this folder
├── README.md
├── LICENSE
└── skills/<skill-name>/SKILL.md   (kickoff also ships templates/)
```

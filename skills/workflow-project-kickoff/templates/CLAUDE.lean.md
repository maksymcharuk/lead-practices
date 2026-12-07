# <Project name>

<One sentence: what it does and for whom.>

## Stack
- <language/framework/versions>, <hosting>, <API style>
- Package manager: <npm|pnpm>; Node <version> (see `.nvmrc`)

## Commands
- Install: `<cmd>` · Dev: `<cmd>` · Test: `<cmd>` · Lint/typecheck: `<cmd>` · Build: `<cmd>`

## Conventions
- TypeScript `strict: true`; no `any` (use `unknown` + narrowing); validate external data at the boundary.
- Small modules, named exports, no barrel re-exports of everything.
- Errors: never swallow; show the user a loading, empty and error state for every async view.
- Commit style: Conventional Commits (`feat:`, `fix:`, `chore:`).

## Definition of Done
- Lint, typecheck and tests pass locally.
- New logic has a test; bug fixes have a regression test.
- Keyboard-usable and labelled (a11y basics).
- Decision recorded in `docs/decisions.md` if it changes structure or adds a dependency.

## Current focus
- Milestone: <name, date>
- Next tasks: <1-3 bullets>

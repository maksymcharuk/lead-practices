---
name: dev-lang-typescript-types
description: TypeScript typing practices - strict tsconfig, unknown vs any, narrowing, discriminated unions with exhaustiveness, runtime validation at API boundaries, generics, utility types, satisfies and as const. Use when writing or reviewing TypeScript types, interfaces, API models, tsconfig, type guards, or when you see any, as-casts or ts-ignore.
---

# TypeScript types

## tsconfig baseline (defend each one)
- [ ] `strict: true` (includes `strictNullChecks`, `noImplicitAny`, `strictFunctionTypes`, `useUnknownInCatchVariables`).
- [ ] `noUncheckedIndexedAccess: true`, `exactOptionalPropertyTypes` where the team can absorb it, `noImplicitOverride`, `noFallthroughCasesInSwitch`.
- [ ] `verbatimModuleSyntax: true` (explicit `import type`), `isolatedModules: true` for bundler compatibility.
- [ ] `skipLibCheck: true` is fine for speed; it does not weaken your own code.
- [ ] Typecheck runs in CI (`tsc --noEmit`), not just in the editor.

## Boundaries
- [ ] External data (HTTP, storage, `postMessage`, URL params, env) is typed `unknown` and **validated** (zod/valibot/hand-written guard) before use. `as Foo` is not validation.
- [ ] Validate once, at the data-access layer; inner code trusts the parsed type.
- [ ] DTO types are separate from domain/view types when they differ; map explicitly.

## Modelling
- [ ] Use discriminated unions for states: `{ status: 'loading' } | { status: 'success'; data: T } | { status: 'error'; error: E }` instead of several optional booleans.
- [ ] Exhaustive `switch` with a `never` check (`const _x: never = value`) so new variants fail to compile.
- [ ] Prefer `unknown` + narrowing (`typeof`, `in`, `instanceof`, user-defined `x is T` guards, `asserts x is T`) over `any`.
- [ ] Use `satisfies` to check a literal against a type while keeping its narrow inferred type; `as const` for literal tuples/config.
- [ ] Branded types for IDs or units that must not mix (`type UserId = string & { __brand: 'UserId' }`).

## Generics and utility types
- [ ] A generic parameter appears at least twice (input and output) — otherwise use the concrete type.
- [ ] Constrain generics (`<T extends Record<string, unknown>>`); avoid defaulting to `any`.
- [ ] Reach for `Pick`, `Omit`, `Partial`, `Readonly`, `Record`, `ReturnType`, `Awaited`, `NonNullable` before writing mapped/conditional types.
- [ ] Complex conditional types get a comment and a type test (`expectTypeOf` in Vitest or `tsd`).

## Review red flags
`any` (ask: could it be `unknown`?) · `as` on API responses · `!` non-null assertions without a comment · `@ts-ignore` (use `@ts-expect-error` with a reason) · `Function` / `Object` / `{}` types · enums where a union of string literals would do · optional booleans that encode state.

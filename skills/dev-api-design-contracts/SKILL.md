---
name: dev-api-design-contracts
description: API design and contracts from the client's point of view - REST resource design, GraphQL trade-offs, backend-for-frontend (BFF), pagination, versioning and evolution, error shapes, and typed contracts (OpenAPI, codegen, consumer-driven contract tests). Use when designing or consuming an API, choosing REST vs GraphQL vs BFF, adding pagination, changing a response shape, or generating client types.
---

# API design and contracts

## Choosing a style (record in ADR)
- **REST**: default for CRUD and cacheable resources; simple, HTTP caching works.
- **GraphQL**: many clients with different data needs, deep object graphs, over/under-fetching pain. Costs: caching complexity, query cost limits, N+1 on the server, schema governance.
- **BFF**: one backend per frontend experience that aggregates downstream services, shapes data for the UI and keeps tokens server-side. Good default for complex portals.
- **gRPC-web**: internal tools with strong contracts; rarely for public web.

## Resource design
- [ ] Nouns, plural, nested max one level (`/orders/{id}/items`); actions that aren't CRUD become sub-resources or explicit commands (`POST /orders/{id}/cancel`).
- [ ] Consistent naming (camelCase JSON), ISO 8601 UTC dates, money as integer minor units + currency.
- [ ] Filtering/sorting via query params with documented allow-lists.
- [ ] Consistent error shape (Problem Details) with machine-readable `code` and field-level errors for forms.

## Pagination
- [ ] Cursor-based for feeds and large/changing datasets (`?after=<cursor>&limit=50`, response has `nextCursor`).
- [ ] Offset only for small, stable lists or when "jump to page N" is a real requirement.
- [ ] Server caps `limit`.

## Evolution
- [ ] Additive changes only within a version: add optional fields, never rename/remove/change types.
- [ ] Clients ignore unknown fields (tolerant reader); don't fail on extra enum values — map to "unknown".
- [ ] Breaking change → new version (URL `/v2` or header) with a deprecation window and `Deprecation`/`Sunset` headers.

## Contracts
- [ ] Single source of truth: OpenAPI or GraphQL schema in the repo; generate client types (openapi-typescript, graphql-codegen) in CI.
- [ ] Still validate responses at runtime at the boundary (generated types don't protect against a misbehaving server).
- [ ] Consumer-driven contract tests (Pact) or schema diff checks in CI when several teams own client and server.
- [ ] Mock server from the contract (MSW, Prism) so frontend work isn't blocked.

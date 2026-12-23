# Design

## Specs
- Block and ask until product decisions, edge cases (auth, failure, empty/loading states), and acceptance criteria are defined.
- Flag high-risk scope for human sign-off: auth/permissions, billing, PII, destructive migrations, security/secrets, infra/CI config, major dependency changes.
- Reference existing code to reuse by path.

## Contracts
- Define shared boundaries in the parent ticket before splitting: API payloads, types/schemas, DB tables, events, error shapes.
- Define mock/stub agreements so layers build in parallel.
- Child tickets reference the parent contract; never redefine it.

## Tickets
- Split by ownership boundary (schema, API, UI, E2E, infra). One ticket = one PR.
- Parallel tickets must not edit the same files; otherwise add a dependency.
- Each ticket includes: Goal & Context, Target files, Acceptance Criteria, Out-of-Scope, Dependencies, Risk/Sign-off.

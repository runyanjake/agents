---
name: audit-dao-layer
description: Inventory all database interactions in a project or service, evaluate whether a two-layer UserRepository/UserDao split is justified, and implement only the structure the codebase actually needs.
version: 1.1.0
scope: language-agnostic
inputs:
  - name: target_path
    description: Repository or service root to audit and refactor.
    required: true
  - name: mode
    description: "audit-only" to produce the inventory and architecture recommendation without editing code, or "refactor" to implement the approved layers.
    required: false
  - name: dao_dir
    description: Optional target directory/module path for Dao files (follows repo conventions if omitted).
    required: false
  - name: repo_dir
    description: Optional target directory/module path for Repository files (follows repo conventions if omitted).
    required: false
---

# Audit Database Interactions & Establish UserRepository / UserDao Boundaries

## Goal
Take stock of every database interaction in `<target_path>`, decide whether a two-layer split is genuinely warranted, and apply the minimal data-access boundary needed:
1. **Dao layer (`<Entity>Dao`):** Table-level persistence operations (single, bulk, and justified special-use queries) aligned to the database schema.
2. **Repository layer (`<Entity>Repository`):** Business-logic queries (e.g., `getActiveUsers`) aligned to application/domain data types. Application code calls only this layer when the split is used.

## Rules
### Preserve
- Existing business behavior, query semantics, error handling, transaction boundaries, and latency profile. Reorganize and encapsulate; do not alter runtime behavior or add unnecessary database round-trips.
- The target language's native idioms (interfaces/protocols, traits, modules, or structs + functions). Do not force classes or ORM inheritance.

### Do
#### Architecture Gate (Evaluate Before Splitting)
- Explicitly check whether the service has a real driver for a separate `<Entity>Repository` + `<Entity>Dao` split, such as:
  - Client/table sharding or tenant isolation / routing
  - Caching, read-replica routing, or multiple data sources
  - Significant divergence between database schema types and application/domain types
  - Cross-table composition inside business-level queries
- If none of those drivers exist for a given entity or service, keep a **single layer** instead of introducing empty pass-through wrappers, and document the decision in the output.

#### Dao Layer (Table / Schema Level)
- Name Daos and their row types after the underlying table/collection and schema columns using singular entity names (e.g., `UserDao`, `UserRow`).
- Group operations into three categories per table:
  - **Single queries:** Lookup or mutate one record by primary or unique key (e.g., `getUserById`, `insertUser`, `updateUserById`, `deleteUserById`).
  - **Bulk queries:** Lookup or mutate bounded sets (e.g., `getUsersBulk`, `insertUsersBulk`). Respect database parameter limits / batch sizes where applicable.
  - **Special-use queries:** Permitted only when single or bulk primitives cannot express the operation safely or efficiently (e.g., `FOR UPDATE` locking, atomic conditional updates, CTEs/aggregations, cursor pagination). Include a one-line comment explaining why.
- Accept transaction/connection/context handles explicitly when the language/runtime supports it.

#### Repository Layer (Application / Domain Level)
- Name Repositories after the domain concept using singular entity names (e.g., `UserRepository`).
- Compose Dao calls to fulfill business intent (e.g., `getActiveUsers`) and map schema/row types to application/domain types.
- Push filtering, pagination, and projections down to the database whenever in-memory filtering over `getBulk` would add latency, extra round-trips, or over-fetching.
- Route all application code (handlers, controllers, services, jobs) through this layer.

#### Reference shape (when two-layer split is justified)
```text
application code (handlers / services / jobs)
  └── calls ──> <Entity>Repository   (domain types, business-intent queries, e.g., getActiveUsers)
                  └── calls ──> <Entity>Dao   (schema/row types: single, bulk, special-use queries)
                                  └── calls ──> database / ORM / query driver
```

### Do Not
- Introduce the two-layer split purely by default when a single layer suffices.
- Add extra database round-trips or naive `getBulk` + in-memory filtering that increases latency or over-fetching.
- Leak schema/row types, SQL strings, or ORM query builders into application code.
- Put business policy rules inside the Dao layer.
- Leave extraneous comments. One-line comments are allowed only to justify special-use queries, single-layer decisions, or non-obvious batching/transaction constraints.
- Refactor code when `mode` is `audit-only`.

## Workflow
1. **Inspect:** Scan `<target_path>` for all database interactions (raw SQL, query builders, ORM calls, stored procedures, migrations, triggers, and background jobs). Record each interaction's file/symbol, target table(s), operation kind (`single`, `bulk`, `write`, `special`), current caller, and proposed layer.
2. **Evaluate:** Run the **Architecture Gate** per entity/service. State clearly whether a two-layer `<Entity>Repository` / `<Entity>Dao` split or a single layer is justified, calling out sharding/tenant/caching/mapping drivers and any latency risks.
3. **Plan:** Map each discovered interaction to its target method (`single`, `bulk`, or justified `special-use` in `<Entity>Dao`, composed in `<Entity>Repository` when split). Flag any ambiguous table ownership or missing transaction boundaries.
4. **Execute:** *(Skip if `mode` is `audit-only`.)* Create or update the Dao and/or Repository modules using the repo's conventions, move direct DB calls out of application code, and add/update tests for schema-to-domain mapping, empty/not-found results, and bulk edge cases.
5. **Verify:** Confirm no unapproved raw SQL or ORM queries remain outside the data-access layer. Run the project's existing build, lint, and test suites.

## Output
- **Architecture Gate decision:** Two-layer (`<Entity>Repository` / `<Entity>Dao`) vs. single-layer per entity/service, with concrete reasons (sharding, tenancy, caching, schema divergence, or lack thereof).
- **Inventory table:** All discovered database interactions with file/location, table(s), operation kind, caller, and proposed disposition.
- **New or updated files:** Paths for created/modified Dao, Repository, mapper, and test files (or a note that no files were edited in `audit-only` mode).
- **Special-use exceptions:** Every non-single/non-bulk Dao query and its one-line justification.
- **Verification:** Pass/fail result of build, lint, and test commands (and query-boundary check).
- **Stop** and ask if `<target_path>` is missing, multiple conflicting DB patterns exist with no clear convention, or a refactor requires changing schema/query semantics to avoid latency regressions.

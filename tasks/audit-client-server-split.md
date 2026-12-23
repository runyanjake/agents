---
name: audit-client-server-split
description: Audit an application's client/server boundary for direct database access from frontend code, missing or inconsistent auth and permission filters across tasks, leaky API fingerprints, and client-side trust violations. Use when reviewing or hardening full-stack architecture before deployment.
version: 1.0.0
scope: language-agnostic
inputs:
  - name: target_path
    description: Repository root to audit.
    required: true
  - name: CLIENT_ROOT
    description: Path(s) to frontend/client code, if non-obvious (e.g., apps/web, src/client).
    required: false
  - name: SERVER_ROOT
    description: Path(s) to backend/API code, if non-obvious (e.g., apps/api, server).
    required: false
  - name: AUTH_MODEL
    description: Brief note on expected auth/tenancy model (e.g., RBAC, multi-tenant orgs, public + admin).
    required: false
---

# Audit the Client / Server Split

## Goal
Produce a concise, evidence-backed audit of the client/server boundary in `<target_path>`. Flag boundary violations, missing or inconsistent auth/permission filters, leaky API contracts, and client-side trust flaws—without modifying application code unless asked.

## Rules
### Preserve
- Existing application code and behavior. Audit and report only; do not apply edits unless explicitly requested.

### Do
#### Data & Persistence Boundaries
- Verify database drivers, ORM clients, query builders, connection pools, and raw SQL are never imported into client bundles or browser-executed modules.
- Verify server-only SDKs (admin/service-role clients, billing secrets, internal RPC stubs) stay strictly on the server.
- Verify API and SSR/loader responses project explicit DTOs/fields rather than returning raw ORM models, internal flags, password hashes, or soft-deleted rows.

#### Auth, Session & Permission Filters
- Verify every mutation and sensitive read enforces authentication and authorization on the server, not only by hiding UI controls or client routes.
- Verify permission filters are applied consistently across distinct tasks (read, create, update, delete, export, bulk, webhook, admin/impersonate).
- Verify object-level and tenant-level scoping on every resource ID (preventing IDOR/BOLA and cross-tenant access).
- Verify transport and session hygiene where configured in-repo: cookie flags (`HttpOnly`, `Secure`, `SameSite`), CSRF protection for cookie auth, explicit CORS origins/credentials, and token/audience checks.

#### API Fingerprints & Contract Shape
- Flag overly broad endpoints, leaky internal table/column names, or inconsistent naming that exposes backend implementation details.
- Flag chatty client fetch waterfalls (N+1 client requests, duplicate component fetches) that belong behind a server aggregation or BFF endpoint.
- Verify request bodies, query params, path params, and headers are validated server-side and reject unexpected/mass-assigned fields (e.g., `role`, `ownerId`, `tenantId`, `verified`).
- Verify consistent status codes, idempotency on critical writes where needed, and sanitized error responses (no stack traces or SQL errors).

#### Trust, Secrets & Build Hygiene
- Verify authoritative calculations (pricing, discounts, quotas, permissions, timestamps, audit actors, state transitions) run server-side.
- Verify public env prefixes (`NEXT_PUBLIC_*`, `VITE_*`, `EXPO_PUBLIC_*`, or equivalents) never expose private keys or service credentials.
- Verify SSR/RSC props, loader payloads, and initial client state do not leak PII, tokens, or unauthorized draft records.
- Verify build/bundler config fails loudly on accidental server-only imports in client code where the framework supports it.

### Do Not
- Fabricate file paths, line numbers, routes, or middleware behavior.
- Recommend weakening auth, CORS, CSP, or validation to work around findings.
- Assume unverified infra/gateway behavior (API gateway, WAF, DB RLS); mark those as verification gaps.
- Include extraneous commentary or generic security filler not tied to what you inspected.

## Workflow
1. **Inspect:** Identify the framework(s), client/server entrypoints, bundler/env config, route/resolver definitions, auth middleware/guards, and data-access layer.
2. **Plan:** Select 3–5 representative flows to trace end-to-end (public read, authenticated read, user-owned write, privileged/admin or bulk action).
3. **Execute:** Run targeted searches for boundary smells (DB/admin SDK imports in client paths, public env vars, unguarded routes, raw model returns) and trace each selected flow across the client/server boundary.
4. **Verify:** Confirm every finding against exact file/symbol evidence. Separate confirmed defects from unverified runtime/infra assumptions.

## Output
- **Summary:** Detected stack, overall boundary health, finding counts by severity (`Critical` / `High` / `Medium` / `Low`), and top systemic risks.
- **Findings table:** `ID | Severity | Category | Location | Issue | Fix`.
- **API & Auth Filter Gaps:** Short notes on API fingerprint issues, client fetch waterfalls, and task-level permission inconsistencies.
- **Verification Gaps:** Infra, gateway, DB policy (e.g., RLS), or runtime checks not observable in source.
- **Remediation Order:** Prioritized list of highest-leverage fixes (no edits applied).
- **Stop** and ask if `<target_path>` is ambiguous or the client/server boundary cannot be identified from the repo structure.

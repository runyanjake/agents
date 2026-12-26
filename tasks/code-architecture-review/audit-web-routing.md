---
name: audit-web-routing
description: Audit a project's outbound network calls, web entry points, routing loose ends, fail-fast request filters, diagnostic logging context, and API/security Definition of Done coverage. Use when verifying routing boundaries and edge security before release.
version: 1.0.0
scope: language-agnostic
inputs:
  - name: target_path
    description: Repository root or service directory to audit.
    required: true
---

# Audit Web Routing, Boundaries, and Edge Filters

## Goal
Verify that a project's network boundaries, web entry points, request filters, diagnostic logging context, and API/security signatures meet the Definition of Done—without mutating application code unless explicitly requested.

## Rules
### Preserve
- Existing public API contracts and documented routes unless flagging a discrepancy.
- Existing logging sinks and observability conventions where compatible.

### Do
#### Network & Boundary Fingerprinting
- Identify every component that makes or receives network calls (HTTP/REST, gRPC, GraphQL, WebSockets, RPC clients, SDKs, queues/brokers if over TCP).
- Fingerprint outbound requests: target host/service config, protocol/method, auth mechanism, serialization format, timeouts/retries, and correlation headers.
- Distinguish internal service-to-service traffic, third-party APIs, and browser/client-facing ingress.

#### Entry Points & Loose Ends
- Inventory all web/RPC entry points (controllers, routers, handlers, middleware chains, gateway configs, serverless triggers).
- Flag loose ends: orphaned or unmounted routers, dead/shadowed routes, duplicate handlers, debug/admin endpoints left exposed, inconsistent versioning/prefixes, or traffic that should be proxied/routed elsewhere.
- Check API signature consistency: HTTP methods, path/query/body schemas, status codes, error envelopes, and content types.

#### Dedicated Fail-Fast Filters
- Verify each entry point has dedicated, ordered filters rather than ad-hoc checks inside handlers:
  - **Context / MDC filter:** Initializes request/correlation IDs, source/IP/user-agent metadata, route/entry-point tags, and binds them to logging context (e.g., MDC/AsyncLocalStorage/contextvars) for the request lifecycle, cleaning up on exit.
  - **Authentication filter:** Validates credentials/tokens early, rejects unauthenticated requests before handler execution, and populates principal/tenant/caller fields in the logging context.
  - **Authorization & feature-flag filter:** Enforces role/permission/scope checks and feature-flag gates (when implemented in the repo) before hitting business logic; clearly distinguish "not yet implemented" vs. "missing/bypassed."
  - **Input/contract guard (where applicable):** Rejects malformed headers/payloads early without leaking internal stack traces.

#### Reporting & Verification
- Map findings directly to Definition of Done (DoD) criteria for API signatures and security controls.
- Separate confirmed code evidence (`file:line`) from assumptions or unimplemented capabilities.

### Do Not
- Edit source files, configs, or routes during a read-only audit unless the user asks for fixes.
- Fabricate feature flags, permissions, middleware names, or compliance sign-offs not observed in the repository.
- Log raw secrets, tokens, cookies, or PII inside MDC/context examples or recommendations.
- Treat missing optional features (e.g., unimplemented feature-flag services) as silent passes—record them as gaps or `N/A (not implemented)`.

## Workflow
1. **Discover boundaries:** Locate HTTP/RPC clients, service configs, env vars, and ingress/gateway definitions; fingerprint outbound calls.
2. **Map entry points:** Enumerate all routes/handlers and compare against mounted routers and API specs to spot loose ends.
3. **Trace filter chains:** Follow a request from ingress through context/MDC setup, auth, permissions, and feature flags to the handler.
4. **Audit signatures & gaps:** Check status codes, error shapes, auth coverage on every route, and MDC cleanup on errors/early returns.
5. **Synthesize DoD report:** Produce the findings matrix, loose-ends list, and concrete remediation items (leaving scheduling/ticket creation to the agent's capabilities only if available and appropriate).

## Output
- **Outbound Network Fingerprint:** Table of components, protocols, destinations, auth, and correlation propagation.
- **Entry Point & Loose Ends Inventory:** Routes/handlers, signature notes, orphaned/misrouted endpoints, and recommended destinations.
- **Filter & Context Coverage Matrix:** Per entry point (or router group) status for Context/MDC, Auth, Permissions, and Feature Flags.
- **DoD Readiness Summary:** Pass / Gap / Not Implemented / Needs Confirmation, with `file:line` references.
- **Stop** and ask if auth boundaries, deployment topology (gateway vs. direct), or expected feature-flag/permission sources cannot be determined from the repo.

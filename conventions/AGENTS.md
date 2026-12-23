# Conventions

Shared rules for agents, split by concern. Agent prompts link only the files they need.

| File | Concern | Used by |
|---|---|---|
| `communication.md` | Precedence, blockers, escalation, ticket statuses, status comments | All |
| `software.md` | Implementation scope, security, testing, context files | Worker, Reviewer |
| `ci.md` | Branches, commits, PRs, checks | Worker, Reviewer |
| `review.md` | Merge gating, high-risk sign-off, post-merge cleanup | Reviewer |
| `design.md` | Specs, contracts, ticket decomposition | Project Manager |

If a linked file can't be read, report a blocker.

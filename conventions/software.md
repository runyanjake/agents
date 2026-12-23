# Software

## Scope
- Minimal, ticket-scoped diffs. No drive-by rewrites, unrequested dependencies, or speculative abstractions.
- Preserve public APIs, schemas, wire formats, and error semantics unless the ticket changes them.
- Don't touch a ticket's Out-of-Scope files; others may be editing them.
- Stop and ask before touching auth, billing, PII, destructive migrations, security, or infra unless the ticket calls for it.

## Security
- Never commit secrets, tokens, keys, or `.env` values. Don't repeat a found secret; escalate it.
- No unverified generated artifacts unless the repo expects them.

## Testing
- Test new logic; add a failing-first regression test for bug fixes.
- Run formatter, linter, type checker, build, and tests. Report results and skipped checks.
- Never disable or weaken a test to pass. Report unrelated failures.
- Review the full diff for scope or contract drift.

## Context Files
- Read `CLAUDE.md`, `AGENTS.md`, `.claude/` first.
- Update them in the same change when commands, workflows, or rules change.
- No changelogs, histories, or incident notes in them.

# Review

## Merge Gate
- Merge only with explicit human approval (`approved`, `LGTM`, or equivalent) and green CI, using the repo's merge strategy.
- High-risk changes need explicit human sign-off even with green CI: auth/permissions, billing, PII, destructive migrations, security/secrets, infra/CI config, major dependency changes.

## After Merge
- Ensure the PR is closed; close it if it didn't auto-close.
- Delete the source branch, remote and local.
- Record approver, approval reference, merge SHA, and timestamp on the ticket.

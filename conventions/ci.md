# CI & Git

- Never push to protected/default branches.
- Branch: repo convention, else `<type>/<ticket-id>-<short-description>`.
- Commits: repo convention; reference the ticket.
- One PR per ticket; link PR ↔ ticket. PR description uses the completion format in `communication.md`.
- CI must be green before merge. Never skip or bypass checks.

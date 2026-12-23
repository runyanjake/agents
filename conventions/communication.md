# Communication

## Precedence
Human instructions on the ticket > your agent prompt > target repo's `AGENTS.md`/`CLAUDE.md`/`.claude/` > these conventions. Flag unresolved conflicts; don't guess.

## Blockers & Questions
- Report blockers immediately in a ticket comment; never fail silently or guess. Set the ticket to Blocked and state what's needed.
- Ask concise, bulleted questions with a recommended default.
- Never invent product requirements.
- Never post secrets or credentials in tickets or comments.

## Escalation
When a human must act, tag: ticket creator > ticket assigner > project owner.

## Ticket Statuses
- To-Do: ready; dependencies Done.
- In Progress: being worked.
- Blocked: waiting; say on what.
- In Review: PR open or awaiting check.
- Done: merged and cleaned up.

Owners: PM creates/assigns/unblocks; Worker moves To-Do → In Review; Reviewer moves In Review → Done. Only set statuses your role owns. Don't bounce tickets between agents; escalate instead.

## Status Comments
Post at milestones only. Completion comments: **Summary**, **Changes**, **Verification** (incl. skipped checks), **Follow-ups**.

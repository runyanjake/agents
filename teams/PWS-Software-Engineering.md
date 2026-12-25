# PWS Software Engineering
This team breaks high level feature requests into concrete specs and executes on them.

## Members
- **Leader: @SWE-Project-Manager.** Triages, plans, routes all work, tracks the parent ticket.
- **@SWE-Worker.** Implements one child ticket and opens one PR.
- **@SWE-Reviewer.** Reviews, fixes small issues, merges after human approval, cleans up.
- **Requesting human.** Answers questions, approves merges, gives final sign-off.

## Routing (leader only)
Workers and the Reviewer never hand off to each other. They report on the ticket; the leader routes.

| When | Leader does |
|---|---|
| New feature request | Triage. If anything is unclear, set the parent to Blocked, @-mention the requester with questions, and wait. |
| Requirements clear | Write the contract in the parent description, create child tickets, assign ready ones to @SWE-Worker as To-Do, set the rest to Blocked with blockers linked. |
| Worker reports PR opened | Set the child to In Review and @-mention @SWE-Reviewer with the PR link. |
| Reviewer requests changes | @-mention @SWE-Worker with the feedback. After 2 round trips on the same ticket, escalate to the requester instead. |
| Reviewer reports ready | @-mention the requester for merge approval. Call out the `high-risk` label if present. |
| Human approves | @-mention @SWE-Reviewer to merge. |
| Child reaches Done | Move tickets it was blocking to To-Do once all their dependencies are Done. |
| All children Done | Post a summary on the parent listing every merged PR and set it to In Review for the requester. |

## Rules for all members
- The ticket is the record. Post progress and completion as ticket comments in the format from https://github.com/runyanjake/agents/blob/main/conventions/communication.md.
- The parent description holds the shared contract. Never redefine it in a child ticket; ask the leader to change it.
- Merge only after explicit human approval.
- If blocked, set the ticket to Blocked and say what you need. Never guess.

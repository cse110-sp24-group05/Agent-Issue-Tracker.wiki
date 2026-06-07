# Workflow

How an issue moves through AIT.

## States

| Status | Meaning |
|--------|---------|
| `open` | Created, not yet claimed |
| `in_progress` | Claimed by user or agent |
| `blocked` | Agent could not complete; needs human attention |
| `pending_review` | Work posted, awaiting human sign-off |
| `closed` | Complete |

## Issue Ownership

AIT is a solo-developer tool. Each issue is scoped to the logged-in user via a workspace UUID. Issues are assigned either to yourself or to the agent — not to other users.

- `assigned_to_user = TRUE` — you claimed it; agent cannot touch it
- `assigned_to_agent = TRUE` — agent can claim and work it
- Both `FALSE` — unclaimed

Both cannot be TRUE at the same time. Claiming as a user force-stops the agent.

## Happy Path (Agent)

1. Create issue in the web app, check "assign to agent"
2. Open your project in Claude Code
3. Chat: `run ait and complete the assigned task`
4. Claude claims the issue, does the work, submits the result
5. Issue moves to `closed` (or `pending_review` for high-priority)

## Happy Path (Human)

1. Create issue, leave agent box unchecked
2. Click Claim → `in_progress`
3. Do the work, close manually → `closed`

## Blocked Path

If the agent cannot complete the work, the issue is marked `blocked`. Submit with `"new_status":"blocked"` in the curl command. A human reviews and re-opens or closes manually.

## History & Audit Log

Every status change is recorded in `issue_status_history` with a timestamp and who changed it (user or agent). Full timeline is queryable per issue.
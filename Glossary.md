# Glossary

## Web App

| Term | Meaning |
|------|---------|
| **AIT** | Agent Issue Tracker, this project |
| **Issue** | A task or problem logged in AIT with a title, description, status, priority, and assignee |
| **Workspace** | A user's isolated set of issues, scoped by their User ID |
| **User ID** | A unique identifier for your workspace, copied from the settings icon in the web app and pasted into your .env file |
| **Assign to agent** | A checkbox on an issue that lets the agent claim and work it |
| **display_no** | The issue number shown in the UI, increments per user separately from the internal database ID |
| **open** | Issue has been created but not yet claimed |
| **in_progress** | Issue has been claimed by the user or agent and is being worked on |
| **pending_review** | Agent has posted a result but a human must review before closing |
| **blocked** | Agent could not complete the work, human intervention needed |
| **closed** | Issue is complete |

## CLI and Agent

| Term | Meaning |
|------|---------|
| **ait CLI** | The `ait` command installed globally via npm, used inside Claude Code to trigger the agent |
| **Runner** | The Node.js process behind the ait CLI that drives agent behavior |
| **Claim** | Locking an issue to one claimant, prevents two agents or users from taking the same task |

## Infrastructure

| Term | Meaning |
|------|---------|
| **Worker** | The Cloudflare Worker that serves all API endpoints at agent-issue-tracker.stc021.workers.dev |
| **D1** | Cloudflare's hosted SQLite database where all issues and history are stored |
| **issue_status_history** | A database table that records every status change on an issue with a timestamp and who made the change |
| **Wrangler** | Cloudflare's CLI tool used to deploy the Worker and manage the D1 database |

## Development

| Term | Meaning |
|------|---------|
| **ADR** | Architectural Decision Record, a document capturing a major technical decision and the reasoning behind it |
| **MADR** | Markdown Architectural Decision Records, the format used for all ADRs in this project |
| **SemVer** | Semantic versioning (MAJOR.MINOR.PATCH), used to version AIT releases automatically |
| **Conventional Commits** | The commit message format used across the repo: `type(scope): description` |
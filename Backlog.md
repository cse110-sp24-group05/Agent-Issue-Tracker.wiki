# Backlog

Agreed upon by full team — Sprint 2 Week 6.

## MVP Features

| ID | Feature | Priority | Status |
|----|---------|----------|--------|
| M1 | Issue CRUD (title, description, status, priority, assignee, timestamps) | P0 | Shipped |
| M2 | List view with filter by status, assignee, priority | P0 | Shipped |
| M3 | Kanban board with drag-and-drop, synced with list view | P0 | Shipped |
| M4 | Agent JSON endpoint, clean JSON at fixed URL, read-only | P0 | Shipped |
| M5 | Issue claiming, atomic lock, prevent double-claim, log timestamp + claimant | P1 | Shipped |
| M6 | UI/UX dashboard, email login, display name, light/dark mode, agent communication style, User ID copy | P0 | Shipped |
| M7 | Token + time tracking, budget per issue, log on close | P1 | Cut |
| M8 | Audit log, every state change recorded: who, what, when | P1 | Shipped |

## Stretch Features

| ID | Feature | Status |
|----|---------|--------|
| S1 | LLM issue creation, paste rough text to structured issue | Not shipped |
| S2 | GitHub Issues sync | Not shipped |
| S3 | Slack activity feed | Not shipped |
| S4 | Multi-agent support, run multiple agents concurrently | Not shipped |
| S5 | Multi-user team workspaces, shared issues across users | Not shipped |

## Out of Scope

- Any backend server (beyond Cloudflare Workers)
- OAuth flows of any kind
- Real-time multi-user sync
- Agents executing code autonomously
# Future Plans

Given more time, here is what we would build next.

## Token and Time Tracking
The schema includes a `tokens_used` field per issue. We would build out full token and time tracking, logging actual tokens consumed and time spent per agent run, with a dashboard showing budget vs. actual across issues. This was originally scoped as MVP P1 (M7) but was cut due to time constraints.

## Priority Ordering for In-Progress Issues
Currently the agent runner claims the next available open issue in order. We would add priority-based ordering so the runner always picks up the highest priority open issue first, ensuring critical work is never blocked behind lower priority tasks.

## Multi-Agent Support
The current architecture supports one agent per workspace. We would extend this to run multiple specialized agents concurrently, for example one agent for bug fixes and another for documentation, with conflict-safe claiming already handled by the atomic lock.

## Multi-User Team Workspaces
AIT is currently a solo-dev tool by design (ADR 10). With more time we would add shared workspaces so teams can collaborate, assign issues to specific teammates, and see each other's progress.

## GitHub Issues Sync
Bidirectional sync between AIT and GitHub Issues. Create an AIT issue from a GitHub issue and update status on close. Would use the GitHub REST API.

## Slack Activity Feed
Post to a team channel via Slack Incoming Webhooks whenever an issue is created, claimed, completed, or blocked. The Worker already handles all status changes as a single fetch call on each transition.

## LLM-Assisted Issue Creation
Describe a problem in plain text and have an LLM generate the structured issue fields (title, description, priority, type). Requires API access.
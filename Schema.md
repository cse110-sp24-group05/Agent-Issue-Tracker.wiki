# SQL Database Schema

Defines the relational SQL schema used by the AIT issue tracking system, backed by Cloudflare D1 (SQLite). 

This schema includes table definitions for:
- users
- agents
- issues
- issue_status_history

---

# Tables & Their Structure:

## `users`

```
CREATE TABLE IF NOT EXISTS users (
    id TEXT PRIMARY KEY,
    username TEXT NOT NULL,
    email TEXT NOT NULL UNIQUE
);
```

### Fields & Example Entries

| id | username | email |
|---|---|---|
| user-80601 | jaylen | jaylen@example.com|
| user-73660 | steven | steven@example.com|
| user-17556 | pranav | pranav@example.com|

Note: user id's are unique and are formatted as: user-XXXXX where the X's denote a 5 digit number sequence that is randomly generated upon account creation. Additionally emails are inherently unique.

---

## `agents`

```
CREATE TABLE IF NOT EXISTS agents (
    id TEXT PRIMARY KEY,              
    agent_name TEXT NOT NULL,
    agent_status TEXT NOT NULL CHECK (
        agent_status IN ('idle', 'running', 'offline')
    )
);
```

### Fields & Example Entries

| id        | agent_name   | agent_status  |
| --------- | ------ | ------- |
| agent-claude | Claude Runner | idle    |
| agent-simulator | AIT Simulator | offline |
| ait-agent-cc | ait-agent-cc | running

Note: For our project, we will be sticking with Claude as our only supported AI agent for the agent-runner workflow. The agents table no longer has any foreign key references pointing to it from issues or issue_status_history (columns became boolean flags in migration 0007).

---

## `issues`

```
CREATE TABLE IF NOT EXISTS issues (
    id TEXT NOT NULL PRIMARY KEY,
    title TEXT NOT NULL,
    issue_description TEXT,
    issue_status TEXT NOT NULL CHECK (
        issue_status IN ('open', 'in_progress', 'blocked', 'review', 'closed')
    ),
    issue_priority TEXT NOT NULL CHECK (
        issue_priority IN ('low', 'medium', 'high', 'critical')
    ),

    assigned_to_user  INTEGER NOT NULL DEFAULT 0 CHECK (assigned_to_user IN (0, 1)),
    assigned_to_agent INTEGER NOT NULL DEFAULT 0 CHECK (assigned_to_agent IN (0, 1)),

    claim_expires_at INTEGER,           -- Unix timestamp
    retry_count INTEGER NOT NULL DEFAULT 0,
    tokens_used INTEGER DEFAULT 0,      -- tokens consumed by agent
    claim_timeout_minutes INTEGER NOT NULL DEFAULT 30,
    agent_response TEXT,                -- Claude's response or block reason
    result_text TEXT,                   -- agent's work summary

    created_by_user TEXT,               -- user who created the issue
    display_no INTEGER,                 -- cosmetic per-user issue number

    created_at TEXT NOT NULL,           -- ISO timestamp
    updated_at TEXT NOT NULL,           -- ISO timestamp
    closed_at TEXT,

    -- Mutex: an issue cannot be assigned to both a user and an agent simultaneously.
    CHECK (assigned_to_user + assigned_to_agent <= 1),

    FOREIGN KEY (created_by_user) REFERENCES users(id)
);

```

### Fields & Example Entries


| id | title | issue_description | issue_status | issue_priority | assigned_to_user | assigned_to_agent | claim_expires_at | retry_count | claim_timeout_minutes | tokens_used | agent_response | result_text | created_by_user | display_no | created_at | updated_at | closed_at |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 675fc381-2862-4bfb-a8b8-23738e5fd391 | Fix login bug | OAuth redirect fails on Safari | open | high | 1 | 0 | NULL | 0 | 30 | NULL | NULL | NULL | user-50101 | 1 | 2026-06-02T15:25:43Z | 2026-06-02T15:25:43Z | NULL |
| 174fd3ad-2d4e-4c0b-a12f-83f1ed2e4dc0 | API timeout | Requests fail under heavy load | in_progress | critical | 0 | 1 | 1747218600 | 1 | 30 | 845 | NULL | NULL | user-75110 | 1 | 2026-06-01T09:00:00Z | 2026-06-01T09:10:00Z | NULL |
| 215f167f-e2ad-41c8-9bfb-8d13b1449733 | UI misalignment | Buttons overflow on mobile | review | medium | 1 | 0 | NULL | 0 | 30 | NULL | NULL | NULL | user-15713 | 1 | 2026-05-31T08:00:00Z | 2026-06-02T18:00:00Z | NULL |
| c5621ecd-de73-4748-a632-c786e16fe812 | Fix typo | Settings page has spelling error | closed | low | 0 | 1 | NULL | 0 | 30 | 52 | NULL | NULL | user-60579 | 1 | 2026-05-30T10:00:00Z | 2026-05-31T10:00:00Z | 2026-05-31T10:00:00Z |
| ae48792f-6657-4b48-a01e-de0e3be13b21 | Workflow integration | Frontend, backend, and agent-flow integration | blocked | high | 0 | 0 | NULL | 0 | 30 | NULL | NULL | NULL | user-30475 | 1 | 2026-06-01T16:00:00Z | 2026-06-01T16:00:10Z | NULL |


Notes:
* Each issue id is a UUID, unique and randomly generated. 
* `assigned_to_user` and `assigned_to_agent` are boolean integer flags (0 or 1). They no longer store the actual user/agent ID; only whether the issue is currently assigned to a user or an agent. The mutex CHECK ensures both cannot be 1 at the same time.
* `display_no` is a cosmetic issue number that is <strong>unique per user</strong> (scoped to `created_by_user`), not globally unique. Two different users can each have a `display_no = 1`.
* `created_by_user` is the only foreign key remaining on `issues` that references `users`.

---

## Migration History for `issues`

| Migration | Description | Applied At |
|---|---|---|
| 0001_schema.sql | Initial schema: `issues`, `users`, `agents`, `issue_status_history`, and status triggers | 2026-05-17 21:47:31 |
| 0002_add_result_fields.sql | Added `result_text` to `issues` | 2026-05-31 19:15:31 |
| 0003_add_created_by_user.sql | Added `created_by_user` to `issues` | 2026-06-01 01:30:38 |
| 0004_add_display_no.sql | Added `display_no` to `issues` with a unique index | 2026-06-02 18:27:10 |
| 0005_add_agent_name.sql | Rebuilt `agents` table to guarantee `agent_name` column exists; backfilled from `id` | 2026-06-04 02:09:50 | 
| 0006_per_user_display_no.sql | Changed `display_no` uniqueness from global to per-user (`created_by_user, display_no`) | 2026-06-05 00:10:52 |
| 0007_assignment_booleans.sql | Converted `assigned_to_user`/`assigned_to_agent` on `issues` from TEXT FKs to INTEGER boolean flags with mutex CHECK; same conversion applied to `changed_by_user` / `changed_by_agent` on `issue_status_history`; triggers recreated | 2026-06-05 02:32:09 |
| 0008_add_agent_status.sql | Backfilled any agents rows with NULL/empty `agent_status` to `'idle'`| 2026-06-05 02:29:33 |
| 0009_fix_agents_legacy_columns.sql | Rebuilt `agents` table to remove legacy `name`/`status` columns and establish canonical `agent_name`/`agent_status` column names | 2026-06-05 06:44:43 |

Note: Serves as a changelog for the `issues` table. 

---


## `issue_status_history`

```
CREATE TABLE IF NOT EXISTS issue_status_history (
    id           TEXT NOT NULL PRIMARY KEY,
    issue_id     TEXT NOT NULL,
    issue_status TEXT NOT NULL CHECK (
        issue_status IN ('open', 'in_progress', 'blocked', 'review', 'closed')
    ),
    changed_at      TEXT NOT NULL,                          -- ISO timestamp
    changed_by_user  INTEGER NOT NULL DEFAULT 0 CHECK (changed_by_user  IN (0, 1)),
    changed_by_agent INTEGER NOT NULL DEFAULT 0 CHECK (changed_by_agent IN (0, 1)),

    FOREIGN KEY (issue_id) REFERENCES issues(id)
);

```

### Fields and Example Entries

| id | issue_id | issue_status | changed_at | changed_by_user | changed_by_agent |
|---|---|---|---|---|---|
| 3a7f91bc-0e24-4d18-b5c6-1e2f9a3c7d80 | 675fc381-2862-4bfb-a8b8-23738e5fd391 | open | 2026-06-02T15:25:43Z | 1 | 0 |
| 8c14d2e5-3f77-4a91-b20d-6e5c1b8f0a44 | 174fd3ad-2d4e-4c0b-a12f-83f1ed2e4dc0 | open | 2026-06-01T09:00:00Z | 1 | 0 |
| f2a03c76-91be-4d57-a8e1-7d3b2c5f6e09 | 174fd3ad-2d4e-4c0b-a12f-83f1ed2e4dc0 | in_progress | 2026-06-01T09:10:00Z | 0 | 1 |
| 0d5e8b1f-c34a-47f2-9610-2a7f3d9e5c82 | 215f167f-e2ad-41c8-9bfb-8d13b1449733 | open | 2026-05-31T08:00:00Z | 1 | 0 |
| 7b9f2a4e-68c1-4e30-b75d-0f1a3c8d2e56 | 215f167f-e2ad-41c8-9bfb-8d13b1449733 | review | 2026-06-02T18:00:00Z | 1 | 0 |
| 1e6c3d8a-b027-4f59-a143-9e2b5f7c0d31 | c5621ecd-de73-4748-a632-c786e16fe812 | open | 2026-05-30T10:00:00Z | 1 | 0 |
| 4d0f7e2b-a581-4c36-8b9e-3f6a1d5c0e74 | c5621ecd-de73-4748-a632-c786e16fe812 | in_progress | 2026-05-30T12:00:00Z | 0 | 1 |
| 9a3b5c1d-e760-4f82-b024-6d1e8a2f3c97 | c5621ecd-de73-4748-a632-c786e16fe812 | closed | 2026-05-31T10:00:00Z | 0 | 1 |


Notes: 
* Each row records a single status transition for an issue, along with timestamp tracking. 
* `changed_by_user` and `changed_by_agent` are <strong>boolean integer flags</strong> (0 or 1), mirroring the values of `assigned_to_user`/`assigned_to_agent` at the time of the transition. They no longer store user/agent ID's, and they no longer carry foreign key constraints.  
* The `id` field is a UUID generated during insertion into history.
* The only foreign key is `issue_id -> issues(id)`.

---
# Indexes 
| Index | Table | Columns | Type |
|---|---|---|---|
| `idx_issues_display_no_per_user` | `issues` | `(created_by_user, display_no)` | UNIQUE |

```
CREATE UNIQUE INDEX IF NOT EXISTS idx_issues_display_no_per_user
    ON issues(created_by_user, display_no);
```
Note: see migrations 0006 and 0007 for more details (Under <strong>Migration History for `issues` </strong>). This is a standalone schema object.

---

# Triggers


## trg_issue_status_history
```
CREATE TRIGGER IF NOT EXISTS trg_issue_status_history
AFTER UPDATE OF issue_status ON issues
WHEN OLD.issue_status != NEW.issue_status
BEGIN
    INSERT INTO issue_status_history (id, issue_id, issue_status, changed_at, changed_by_user, changed_by_agent)
    VALUES (
        lower(hex(randomblob(16))),
        NEW.id,
        NEW.issue_status,
        NEW.updated_at,
        NEW.assigned_to_user,
        NEW.assigned_to_agent
    );
END;
```
This trigger activates after `issue_status` is updated on an existing issue. The new status is logged to `issue_status_history` only when the status actually changes. `changed_by_user`/`changed_by_agent` are populated from the current boolean assignment flags on the issue.

## trg_issue_status_history_insert
```
CREATE TRIGGER IF NOT EXISTS trg_issue_status_history_insert
AFTER INSERT ON issues
BEGIN
    INSERT INTO issue_status_history (id, issue_id, issue_status, changed_at, changed_by_user, changed_by_agent)
    VALUES (
        lower(hex(randomblob(16))),
        NEW.id,
        NEW.issue_status,
        NEW.created_at,
        NEW.assigned_to_user,
        NEW.assigned_to_agent
    );
END;
```
This trigger activates after a new issue is inserted. It automatically creates the first `issue_status_history` entry for this issue and records its initial status and information.

## trg_delete_issue_status_history
```
CREATE TRIGGER IF NOT EXISTS trg_delete_issue_status_history
BEFORE DELETE ON issues
BEGIN
    DELETE FROM issue_status_history WHERE issue_id = OLD.id;
END;
```
Activates before an issue is deleted. Removes all associated `issue_status_history` rows of the issue that was deleted to maintain referential integrity.

---
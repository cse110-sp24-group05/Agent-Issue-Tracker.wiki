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

Note: For our project, we will be sticking with Claude as our only supported AI agent for the agent-runner workflow.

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

    assigned_to_user TEXT,
    assigned_to_agent TEXT,          --Only one of these two can be filled, the other should be null

    claim_expires_at INTEGER,        -- Unix timestamp
    retry_count INTEGER NOT NULL DEFAULT 0,
    tokens_used INTEGER DEFAULT 0,   -- token consumed by agent
    claim_timeout_minutes INTEGER NOT NULL DEFAULT 30,
    agent_response TEXT,             -- Claude's response or block reason

    created_at TEXT NOT NULL,        -- ISO timestamp
    updated_at TEXT NOT NULL,        -- ISO timestamp
    closed_at TEXT,

    FOREIGN KEY (assigned_to_user) REFERENCES users(id),
    FOREIGN KEY (assigned_to_agent) REFERENCES agents(id) 
);
```

### Fields & Example Entries

| id        | title           | issue_description                      | issue_status | issue_priority | assigned_to_user | assigned_to_agent | claim_expires_at  | retry_count | claim_timeout_minutes | created_at           | updated_at           | closed_at            | tokens_used | agent_response | result_text | created_by_user | display_no |
|-----------|----------------|-----------------------------------------|--------------|----------------|------------------|-------------------|-------------------|-------------|-----------------------|----------------------|----------------------|----------------------|-------------|----------------|-------------|-----------------|------------|
| 675fc381-2862-4bfb-a8b8-23738e5fd391 | Fix login bug  | OAuth redirect fails on Safari          | open         | high           | user-50101          | NULL              | NULL              | 0           | 30                    | 2026-06-02T15:25:43Z | 2026-06-02T15:25:43Z | NULL                 | NULL        | NULL           | NULL        | user-50101         | 1          |
| 174fd3ad-2d4e-4c0b-a12f-83f1ed2e4dc0 | API timeout    | Requests fail under heavy load          | in_progress  | critical       | NULL             | agent-claude         | 2026-05-14T10:30Z | 1           | 30                    | 2026-06-01T09:00:00Z | 2026-06-01T09:10:00Z | NULL                 | 845         | NULL  | NULL        | user-75110         | 2          |
| 215f167f-e2ad-41c8-9bfb-8d13b1449733 | UI misalignment| Buttons overflow on mobile              | review       | medium         | user-75110          | NULL              | NULL              | 0           | 30                    | 2026-05-31T08:00:00Z | 2026-06-02T18:00:00Z | NULL                 | NULL        | NULL           | NULL        | user-15713         | 3          |
| c5621ecd-de73-4748-a632-c786e16fe812 | Fix typo       | Settings page has spelling error        | closed       | low            | NULL             | agent-claude         | NULL              | 0           | 30                    | 2026-05-30T10:00:00Z | 2026-05-31T10:00:00Z | 2026-05-31T10:00:00Z | 52          | NULL     | NULL  | user-60579         | 4          |
| ae48792f-6657-4b48-a01e-de0e3be13b21 | workflow integration | frontend, backend, and agent-flow integration | blocked | high | NULL | NULL | NULL | 0 | 30 | 2026-06-01T16:00:00Z | 2026-06-01T16:00:10Z | 2026-06-02T09:15:20 | NULL | NULL | NULL | user-30475 | 5 |

Note: Each issue id is unique and randomly generated. 

---

## Migration History for `issues`

| Migration | Description | Applied At |
|---|---|---|
| 0001_schema.sql | Initial schema: `issues`, `users`, `agents`, `issue_status_history`, and status triggers | 2026-05-17 21:47:31 |
| 0002_add_result_fields.sql | Added `result_text` to `issues` | 2026-05-31 19:15:31 |
| 0003_add_created_by_user.sql | Added `created_by_user` to `issues` | 2026-06-01 01:30:38 |
| 0004_add_display_no.sql | Added `display_no` to `issues` with a unique index | 2026-06-02 18:27:10 |

Note: Serves as a changelog for the `issues` table

---


## `issue_status_history`

```
CREATE TABLE IF NOT EXISTS issue_status_history (
    id                TEXT NOT NULL PRIMARY KEY,
    issue_id          TEXT NOT NULL,
    issue_status      TEXT NOT NULL CHECK (
        issue_status IN ('open', 'in_progress', 'blocked', 'review', 'closed')
    ),
    changed_at        TEXT NOT NULL,         -- ISO timestamp
    changed_by_user   TEXT,
    changed_by_agent  TEXT,                  -- Only one of these two should be filled

    FOREIGN KEY (issue_id)         REFERENCES issues(id),
    FOREIGN KEY (changed_by_user)  REFERENCES users(id),
    FOREIGN KEY (changed_by_agent) REFERENCES agents(id)
);
```

### Fields and Example Entries

| id | issue_id | issue_status | changed_at | changed_by_user | changed_by_agent |
|---|---|---|---|---|---|
| 3a7f91bc-0e24-4d18-b5c6-1e2f9a3c7d80 | 675fc381-2862-4bfb-a8b8-23738e5fd391 | open         | 2026-06-02T15:25:43Z | user-50101 | NULL         |
| 8c14d2e5-3f77-4a91-b20d-6e5c1b8f0a44 | 174fd3ad-2d4e-4c0b-a12f-83f1ed2e4dc0 | open         | 2026-06-01T09:00:00Z | user-75110 | NULL         |
| f2a03c76-91be-4d57-a8e1-7d3b2c5f6e09 | 174fd3ad-2d4e-4c0b-a12f-83f1ed2e4dc0 | in_progress  | 2026-06-01T09:10:00Z | NULL       | agent-claude |
| 0d5e8b1f-c34a-47f2-9610-2a7f3d9e5c82 | 215f167f-e2ad-41c8-9bfb-8d13b1449733 | open         | 2026-05-31T08:00:00Z | user-15713 | NULL         |
| 7b9f2a4e-68c1-4e30-b75d-0f1a3c8d2e56 | 215f167f-e2ad-41c8-9bfb-8d13b1449733 | review       | 2026-06-02T18:00:00Z | user-15713 | NULL         |
| 1e6c3d8a-b027-4f59-a143-9e2b5f7c0d31 | c5621ecd-de73-4748-a632-c786e16fe812 | open         | 2026-05-30T10:00:00Z | user-60579 | NULL         |
| 4d0f7e2b-a581-4c36-8b9e-3f6a1d5c0e74 | c5621ecd-de73-4748-a632-c786e16fe812 | in_progress  | 2026-05-30T12:00:00Z | NULL       | agent-claude |
| 9a3b5c1d-e760-4f82-b024-6d1e8a2f3c97 | c5621ecd-de73-4748-a632-c786e16fe812 | closed       | 2026-05-31T10:00:00Z | NULL       | agent-claude |

Note: Each row records a single status transition for an issue, along with timestamp tracking. Only one of `changed_by_user` or `changed_by_agent` should be filled, and the other should be NULL. The `id` field is a UUID generated during insertion into history.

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
This trigger activates after `issue_status` is updated on an existing issue. The new status is logged to `issue_status_history` only when the status actually changes.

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
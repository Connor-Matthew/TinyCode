# TinyCode Database Schema

## Overview

TinyCode uses SQLite for structured local application data.

Goals of the schema:
- keep `Chat` and `Agent` data independent;
- support multi-project management;
- support built-in and custom chat providers;
- persist agent event history for replay and debugging;
- keep sensitive secrets out of SQLite whenever possible.

Recommended rule:
- SQLite stores metadata and history;
- macOS Keychain stores provider API keys and other sensitive credentials.

## Schema Principles

- prefer explicit tables over one giant generic table;
- use JSON payload columns only for flexible event details;
- keep timestamps on all durable entities;
- design for local-first reads and simple filtering;
- make it easy to rebuild UI state from persisted records.

## Table List

- `settings`
- `projects`
- `chat_providers`
- `chat_models`
- `chat_sessions`
- `chat_messages`
- `agent_sessions`
- `agent_runs`
- `agent_events`

## 1. `settings`

Stores app-level preferences and default references.

### Suggested Columns

| Column | Type | Notes |
|---|---|---|
| `key` | `TEXT PRIMARY KEY` | stable settings key |
| `value_json` | `TEXT NOT NULL` | JSON-encoded setting value |
| `updated_at` | `TEXT NOT NULL` | ISO timestamp |

### Example Keys

- `default_chat_provider_id`
- `default_chat_model_id`
- `opencode_host`
- `opencode_mode`
- `theme`
- `last_active_project_id`

### Notes

- Keep this table simple as a key-value store.
- Avoid storing secrets here.

## 2. `projects`

Stores local projects available to the Agent module.

### Suggested Columns

| Column | Type | Notes |
|---|---|---|
| `id` | `TEXT PRIMARY KEY` | UUID or cuid |
| `name` | `TEXT NOT NULL` | display name |
| `root_path` | `TEXT NOT NULL UNIQUE` | absolute local path |
| `description` | `TEXT` | optional user note |
| `created_at` | `TEXT NOT NULL` | ISO timestamp |
| `updated_at` | `TEXT NOT NULL` | ISO timestamp |
| `last_opened_at` | `TEXT` | nullable |
| `is_archived` | `INTEGER NOT NULL DEFAULT 0` | 0/1 flag |

### Indexes

- index on `last_opened_at`
- index on `is_archived`

### Notes

- A project is the root boundary for file and command operations.
- One agent session binds to one project.

## 3. `chat_providers`

Stores provider configuration metadata for the Chat module.

### Suggested Columns

| Column | Type | Notes |
|---|---|---|
| `id` | `TEXT PRIMARY KEY` | UUID or cuid |
| `name` | `TEXT NOT NULL` | user-facing name |
| `kind` | `TEXT NOT NULL` | `builtin` or `custom` |
| `protocol` | `TEXT NOT NULL` | `openai` or `anthropic` |
| `base_url` | `TEXT NOT NULL` | API base URL |
| `credential_key` | `TEXT` | Keychain lookup key |
| `is_enabled` | `INTEGER NOT NULL DEFAULT 1` | 0/1 flag |
| `is_builtin_locked` | `INTEGER NOT NULL DEFAULT 0` | preset edit control |
| `created_at` | `TEXT NOT NULL` | ISO timestamp |
| `updated_at` | `TEXT NOT NULL` | ISO timestamp |

### Indexes

- index on `kind`
- index on `protocol`
- index on `is_enabled`

### Notes

- Do not store raw API keys here if Keychain is available.
- For built-in presets, `base_url` can be prefilled and locked or partially editable.

## 4. `chat_models`

Stores known or user-defined model entries attached to a provider.

### Suggested Columns

| Column | Type | Notes |
|---|---|---|
| `id` | `TEXT PRIMARY KEY` | UUID or cuid |
| `provider_id` | `TEXT NOT NULL` | FK to `chat_providers.id` |
| `model_id` | `TEXT NOT NULL` | provider model identifier |
| `display_name` | `TEXT NOT NULL` | user-facing label |
| `is_default` | `INTEGER NOT NULL DEFAULT 0` | 0/1 flag |
| `is_enabled` | `INTEGER NOT NULL DEFAULT 1` | 0/1 flag |
| `sort_order` | `INTEGER NOT NULL DEFAULT 0` | UI ordering |
| `created_at` | `TEXT NOT NULL` | ISO timestamp |
| `updated_at` | `TEXT NOT NULL` | ISO timestamp |

### Constraints

- unique index on (`provider_id`, `model_id`)

### Notes

- This table allows users to customize model lists even when the upstream provider has many models.

## 5. `chat_sessions`

Stores top-level Chat session metadata.

### Suggested Columns

| Column | Type | Notes |
|---|---|---|
| `id` | `TEXT PRIMARY KEY` | UUID or cuid |
| `title` | `TEXT` | generated or user-edited |
| `provider_id` | `TEXT NOT NULL` | FK to `chat_providers.id` |
| `model_id` | `TEXT NOT NULL` | references configured model |
| `system_prompt` | `TEXT` | optional session prompt |
| `status` | `TEXT NOT NULL DEFAULT 'idle'` | `idle`, `streaming`, `error` |
| `created_at` | `TEXT NOT NULL` | ISO timestamp |
| `updated_at` | `TEXT NOT NULL` | ISO timestamp |
| `last_message_at` | `TEXT` | nullable |
| `archived_at` | `TEXT` | nullable |

### Indexes

- index on `updated_at`
- index on `last_message_at`

### Notes

- Keep provider and model references at the session level for historical traceability.

## 6. `chat_messages`

Stores messages for Chat sessions.

### Suggested Columns

| Column | Type | Notes |
|---|---|---|
| `id` | `TEXT PRIMARY KEY` | UUID or cuid |
| `session_id` | `TEXT NOT NULL` | FK to `chat_sessions.id` |
| `role` | `TEXT NOT NULL` | `system`, `user`, `assistant`, `tool` |
| `content` | `TEXT NOT NULL` | final rendered message text |
| `content_json` | `TEXT` | optional structured content |
| `status` | `TEXT NOT NULL DEFAULT 'complete'` | `streaming`, `complete`, `error` |
| `provider_message_id` | `TEXT` | optional upstream ID |
| `created_at` | `TEXT NOT NULL` | ISO timestamp |
| `updated_at` | `TEXT NOT NULL` | ISO timestamp |

### Indexes

- index on `session_id`, `created_at`

### Notes

- `content_json` can support richer content later without redesigning the table.

## 7. `agent_sessions`

Stores top-level Agent session metadata.

### Suggested Columns

| Column | Type | Notes |
|---|---|---|
| `id` | `TEXT PRIMARY KEY` | UUID or cuid |
| `title` | `TEXT` | generated or user-edited |
| `project_id` | `TEXT NOT NULL` | FK to `projects.id` |
| `status` | `TEXT NOT NULL DEFAULT 'idle'` | `idle`, `running`, `waiting_confirmation`, `completed`, `failed` |
| `last_run_id` | `TEXT` | latest run reference |
| `created_at` | `TEXT NOT NULL` | ISO timestamp |
| `updated_at` | `TEXT NOT NULL` | ISO timestamp |
| `last_run_at` | `TEXT` | nullable |
| `archived_at` | `TEXT` | nullable |

### Indexes

- index on `project_id`
- index on `updated_at`
- index on `last_run_at`

### Notes

- Session is the long-lived container.
- A session may have multiple runs over time.

## 8. `agent_runs`

Stores one execution attempt inside an agent session.

### Suggested Columns

| Column | Type | Notes |
|---|---|---|
| `id` | `TEXT PRIMARY KEY` | UUID or cuid |
| `session_id` | `TEXT NOT NULL` | FK to `agent_sessions.id` |
| `input_text` | `TEXT NOT NULL` | user task prompt |
| `status` | `TEXT NOT NULL` | `running`, `waiting_confirmation`, `completed`, `failed`, `cancelled` |
| `started_at` | `TEXT NOT NULL` | ISO timestamp |
| `completed_at` | `TEXT` | nullable |
| `error_message` | `TEXT` | nullable |
| `summary` | `TEXT` | optional final summary |

### Indexes

- index on `session_id`, `started_at`
- index on `status`

### Notes

- Separating runs from sessions makes replay and auditing easier.

## 9. `agent_events`

Stores normalized structured events emitted during each agent run.

### Suggested Columns

| Column | Type | Notes |
|---|---|---|
| `id` | `TEXT PRIMARY KEY` | UUID or cuid |
| `session_id` | `TEXT NOT NULL` | FK to `agent_sessions.id` |
| `run_id` | `TEXT NOT NULL` | FK to `agent_runs.id` |
| `event_type` | `TEXT NOT NULL` | normalized event type |
| `phase` | `TEXT` | optional high-level phase |
| `summary` | `TEXT NOT NULL` | short display text |
| `payload_json` | `TEXT` | event detail payload |
| `sequence_no` | `INTEGER NOT NULL` | stable order within a run |
| `created_at` | `TEXT NOT NULL` | ISO timestamp |

### Indexes

- index on `run_id`, `sequence_no`
- index on `session_id`, `created_at`
- index on `event_type`

### Notes

- This is the main replay table for the Agent UI.
- `summary` supports efficient list rendering without parsing payloads.

## Relationship Summary

```text
chat_providers -> chat_models
chat_providers -> chat_sessions -> chat_messages

projects -> agent_sessions -> agent_runs -> agent_events
```

## Recommended Enumerations

### `chat_providers.kind`
- `builtin`
- `custom`

### `chat_providers.protocol`
- `openai`
- `anthropic`

### `chat_sessions.status`
- `idle`
- `streaming`
- `error`

### `agent_sessions.status`
- `idle`
- `running`
- `waiting_confirmation`
- `completed`
- `failed`

### `agent_runs.status`
- `running`
- `waiting_confirmation`
- `completed`
- `failed`
- `cancelled`

## Suggested DDL Example

```sql
CREATE TABLE projects (
  id TEXT PRIMARY KEY,
  name TEXT NOT NULL,
  root_path TEXT NOT NULL UNIQUE,
  description TEXT,
  created_at TEXT NOT NULL,
  updated_at TEXT NOT NULL,
  last_opened_at TEXT,
  is_archived INTEGER NOT NULL DEFAULT 0
);

CREATE TABLE agent_sessions (
  id TEXT PRIMARY KEY,
  title TEXT,
  project_id TEXT NOT NULL,
  status TEXT NOT NULL DEFAULT 'idle',
  last_run_id TEXT,
  created_at TEXT NOT NULL,
  updated_at TEXT NOT NULL,
  last_run_at TEXT,
  archived_at TEXT,
  FOREIGN KEY (project_id) REFERENCES projects(id)
);

CREATE TABLE agent_runs (
  id TEXT PRIMARY KEY,
  session_id TEXT NOT NULL,
  input_text TEXT NOT NULL,
  status TEXT NOT NULL,
  started_at TEXT NOT NULL,
  completed_at TEXT,
  error_message TEXT,
  summary TEXT,
  FOREIGN KEY (session_id) REFERENCES agent_sessions(id)
);

CREATE TABLE agent_events (
  id TEXT PRIMARY KEY,
  session_id TEXT NOT NULL,
  run_id TEXT NOT NULL,
  event_type TEXT NOT NULL,
  phase TEXT,
  summary TEXT NOT NULL,
  payload_json TEXT,
  sequence_no INTEGER NOT NULL,
  created_at TEXT NOT NULL,
  FOREIGN KEY (session_id) REFERENCES agent_sessions(id),
  FOREIGN KEY (run_id) REFERENCES agent_runs(id)
);
```

## Migration Guidance

- Start with a small set of tables and add columns with forward-compatible defaults.
- Avoid deleting fields early; prefer deprecation.
- Keep event payloads additive to avoid breaking replay.

## What Not To Store in SQLite

- raw provider secrets when Keychain is available;
- oversized temporary command output that should live in log files;
- duplicate derived UI state that can be rebuilt from events.

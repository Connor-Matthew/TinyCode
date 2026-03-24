# TinyCode Technical Blueprint

## High-Level Architecture

TinyCode is a macOS desktop application composed of four main layers:

```text
Tauri Desktop Shell
  -> React Web UI
  -> Local Server (Node/Bun)
  -> OpenCode / Chat Providers
```

### Layer Responsibilities

#### `apps/desktop`
- wraps the app as a native macOS desktop client;
- manages window lifecycle, menus, and native dialogs;
- starts or connects to the local server;
- later can manage local OpenCode startup.

#### `apps/web`
- implements `Chat`, `Agent`, and `Settings` UI;
- renders streaming responses and agent events;
- manages view state and local interaction state;
- communicates only with the local server.

#### `apps/server`
- acts as the local control plane;
- proxies chat provider requests;
- proxies OpenCode agent requests;
- manages SQLite persistence;
- enforces project path and command execution safety rules;
- provides normalized event streams to the frontend.

#### `packages/shared`
- contains shared TypeScript types and protocol contracts;
- defines chat events, agent events, DTOs, and database-facing shapes.

## Suggested Monorepo Layout

```text
tinycode/
├── apps/
│   ├── desktop/
│   ├── server/
│   └── web/
├── packages/
│   └── shared/
└── docs/
```

## Main Product Modules

### 1. Chat Module

The Chat module is independent from OpenCode.

Responsibilities:
- manage chat sessions and messages;
- select provider and model;
- stream assistant output to UI;
- persist session history locally.

Recommended backend flow:

```text
UI -> Local Server -> Provider Adapter -> External LLM API
```

### 2. Agent Module

The Agent module is powered by OpenCode.

Responsibilities:
- select active project;
- create agent sessions;
- submit task prompts to OpenCode;
- receive raw runtime events;
- normalize events into TinyCode protocol;
- persist session and event history.

Recommended backend flow:

```text
UI -> Local Server -> OpenCode -> Tool Execution / File Changes / Commands
```

### 3. Settings Module

Responsibilities:
- manage chat provider presets and custom providers;
- manage OpenCode host configuration;
- manage saved projects;
- manage default preferences.

## Provider Architecture

### Provider Types

TinyCode should support:
- built-in providers;
- custom providers.

### Protocol Families

Initial protocol support:
- `openai`
- `anthropic`

### Built-In Provider Presets

Recommended first presets:
- `OpenAI`
- `Anthropic`
- `DeepSeek`
- `Kimi`

### Provider Abstraction

The local server should expose a unified interface to the UI regardless of provider type.

Example conceptual interface:

```ts
type ChatProviderAdapter = {
  sendMessage(input: ChatRequest): AsyncIterable<ChatStreamEvent>
}
```

Each adapter handles provider-specific request and response formats, while the UI only consumes normalized stream events.

## Agent Event Protocol

The frontend should not depend directly on raw OpenCode payloads. The local server should normalize them into a stable TinyCode event model.

### Core Agent Event Types

- `run_started`
- `phase_changed`
- `tool_called`
- `command_started`
- `command_output`
- `command_finished`
- `file_changed`
- `confirmation_required`
- `run_completed`
- `run_failed`

### Common Event Shape

```ts
type AgentEvent = {
  id: string
  sessionId: string
  runId: string
  type: string
  timestamp: string
  summary: string
  payload: Record<string, unknown>
}
```

### UI Mapping

- top timeline uses `run_started`, `phase_changed`, `run_completed`, `run_failed`;
- structured panel uses `tool_called`, command events, and `file_changed`;
- confirmation UI listens for `confirmation_required`.

## Multi-Project Model

The app supports multiple saved local projects.

Rules:
- users can register multiple project roots;
- each agent session binds to exactly one project;
- a running session cannot switch project midway;
- all file and command activity must stay within that project root.

## Data Persistence

### Storage Strategy

- SQLite stores structured application data.
- macOS Keychain stores sensitive credentials.

### Recommended Tables

#### `settings`
- application preferences
- default provider/model references
- OpenCode host configuration

#### `projects`
- `id`
- `name`
- `root_path`
- `created_at`
- `last_opened_at`

#### `chat_providers`
- `id`
- `name`
- `kind`
- `protocol`
- `base_url`
- `credential_key`
- `enabled`

#### `chat_models`
- `id`
- `provider_id`
- `model_id`
- `display_name`
- `is_default`

#### `chat_sessions`
- session metadata for chat mode

#### `chat_messages`
- persisted message history for chat mode

#### `agent_sessions`
- session metadata for agent mode
- associated `project_id`
- current status

#### `agent_events`
- normalized event stream history
- event type, summary, payload JSON, timestamp

## Safety Architecture

### Project Boundary Enforcement

- all file paths are resolved against the selected project root;
- path traversal outside root is denied;
- commands execute only within the project root.

### Command Safety Gateway

Commands should be classified before execution:
- safe default commands execute directly;
- dangerous commands emit `confirmation_required` and wait for user approval.

Examples of dangerous categories:
- destructive deletes;
- git history rewrites;
- force pushes;
- commands targeting paths outside the project;
- deployment or system-level modifications.

### Credential Handling

- API keys should not be stored as plain text in SQLite;
- store provider secrets in Keychain and reference them with `credential_key`.

## Suggested API Surface

### Chat Routes
- `POST /api/chat/sessions`
- `GET /api/chat/sessions`
- `GET /api/chat/sessions/:id/messages`
- `POST /api/chat/sessions/:id/messages`
- `GET /api/chat/sessions/:id/stream`

### Provider Routes
- `GET /api/providers`
- `POST /api/providers`
- `PATCH /api/providers/:id`
- `DELETE /api/providers/:id`

### Project Routes
- `GET /api/projects`
- `POST /api/projects`
- `PATCH /api/projects/:id`
- `DELETE /api/projects/:id`

### Agent Routes
- `POST /api/agent/sessions`
- `GET /api/agent/sessions`
- `POST /api/agent/sessions/:id/runs`
- `GET /api/agent/sessions/:id/events`
- `GET /api/agent/sessions/:id/stream`
- `POST /api/agent/runs/:id/confirm`

## Recommended Delivery Phases

### Phase 1
- monorepo scaffold;
- Tauri shell;
- local server boot;
- shared type package;
- sidebar and page shell.

### Phase 2
- provider management;
- chat streaming;
- chat persistence.

### Phase 3
- project management;
- OpenCode integration;
- agent session creation;
- timeline and structured event panel.

### Phase 4
- dangerous command confirmation;
- better error handling;
- local OpenCode startup preparation.

## Engineering Principles

- Keep Chat and Agent decoupled.
- Normalize external protocols at the server boundary.
- Use SQLite for structure, Keychain for secrets.
- Keep agent execution constrained to one project per session.
- Prefer a stable internal event protocol over exposing raw runtime payloads.

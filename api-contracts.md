# TinyCode API Contracts

## Overview

TinyCode uses a local server as the single backend entry point for the desktop UI.

Goals of the API layer:
- keep the frontend isolated from provider-specific details;
- unify `Chat`, `Agent`, `Projects`, and `Settings` flows;
- normalize streaming behavior for both chat and agent execution;
- support local persistence and future expansion without breaking the UI.

Base assumption:
- all routes are local desktop routes served by `apps/server`.

Example base URL:

```text
http://127.0.0.1:<local-port>/api
```

## Conventions

### Response Envelope

Recommended non-streaming JSON envelope:

```json
{
  "success": true,
  "data": {},
  "error": null
}
```

Failure shape:

```json
{
  "success": false,
  "data": null,
  "error": {
    "code": "PROJECT_NOT_FOUND",
    "message": "The selected project does not exist"
  }
}
```

### Timestamp Format

- use ISO 8601 strings.

### IDs

- use stable string IDs such as UUID or cuid.

### Streaming

- use SSE for `Chat` and `Agent` live output.

## Health and App Routes

### `GET /api/health`

Purpose:
- confirm local server is alive;
- optionally surface startup dependencies.

Response:

```json
{
  "success": true,
  "data": {
    "status": "ok",
    "appVersion": "0.1.0",
    "db": "ok"
  },
  "error": null
}
```

## Provider Routes

### `GET /api/providers`

Purpose:
- list all built-in and custom chat providers.

Response data:

```json
[
  {
    "id": "prov_1",
    "name": "OpenAI",
    "kind": "builtin",
    "protocol": "openai",
    "baseUrl": "https://api.openai.com/v1",
    "isEnabled": true,
    "hasCredential": true
  }
]
```

### `POST /api/providers`

Purpose:
- create a custom provider.

Request:

```json
{
  "name": "My Gateway",
  "kind": "custom",
  "protocol": "openai",
  "baseUrl": "https://my-gateway.example.com/v1",
  "apiKey": "sk-xxx",
  "defaultModel": "gpt-4.1"
}
```

Behavior:
- metadata saved to SQLite;
- `apiKey` saved to Keychain;
- optional default model created in `chat_models`.

### `PATCH /api/providers/:id`

Purpose:
- update provider metadata or credential.

Request example:

```json
{
  "name": "DeepSeek CN",
  "baseUrl": "https://api.deepseek.com",
  "apiKey": "new-secret"
}
```

### `DELETE /api/providers/:id`

Purpose:
- delete a custom provider.

Notes:
- built-in providers should usually be disabled rather than deleted.

### `GET /api/providers/:id/models`

Purpose:
- list configured models for a provider.

### `POST /api/providers/:id/models`

Purpose:
- add a model entry to a provider.

Request example:

```json
{
  "modelId": "claude-3-7-sonnet",
  "displayName": "Claude 3.7 Sonnet",
  "isDefault": true
}
```

## Project Routes

### `GET /api/projects`

Purpose:
- list all saved projects.

Response data:

```json
[
  {
    "id": "proj_1",
    "name": "tinycode",
    "rootPath": "/Users/mac/Desktop/TinyCode",
    "lastOpenedAt": "2026-03-24T10:00:00.000Z"
  }
]
```

### `POST /api/projects`

Purpose:
- add a new local project.

Request:

```json
{
  "name": "my-app",
  "rootPath": "/Users/mac/Code/my-app"
}
```

Behavior:
- validate that the path exists;
- normalize absolute path;
- reject duplicates by `rootPath`.

### `PATCH /api/projects/:id`

Purpose:
- rename project or update metadata.

### `DELETE /api/projects/:id`

Purpose:
- remove project from TinyCode project list.

Notes:
- deleting a project should not delete files on disk.

## Settings Routes

### `GET /api/settings`

Purpose:
- fetch current settings snapshot.

Response example:

```json
{
  "defaultChatProviderId": "prov_1",
  "defaultChatModelId": "model_1",
  "opencodeHost": "http://127.0.0.1:4096",
  "opencodeMode": "external",
  "lastActiveProjectId": "proj_1"
}
```

### `PATCH /api/settings`

Purpose:
- update one or more application settings.

Request example:

```json
{
  "defaultChatProviderId": "prov_2",
  "opencodeHost": "http://127.0.0.1:4096"
}
```

## Chat Session Routes

### `GET /api/chat/sessions`

Purpose:
- list chat sessions.

Response data:

```json
[
  {
    "id": "chat_1",
    "title": "Frontend architecture ideas",
    "providerId": "prov_1",
    "modelId": "gpt-4.1",
    "updatedAt": "2026-03-24T10:00:00.000Z",
    "lastMessageAt": "2026-03-24T10:05:00.000Z"
  }
]
```

### `POST /api/chat/sessions`

Purpose:
- create a new chat session.

Request:

```json
{
  "title": "New chat",
  "providerId": "prov_1",
  "modelId": "gpt-4.1",
  "systemPrompt": "You are a helpful coding assistant"
}
```

### `GET /api/chat/sessions/:id/messages`

Purpose:
- fetch session messages in chronological order.

### `POST /api/chat/sessions/:id/messages`

Purpose:
- append a user message and initiate a streaming assistant response.

Request:

```json
{
  "content": "Design a local-first AI coding client",
  "attachments": []
}
```

Response:

```json
{
  "success": true,
  "data": {
    "messageId": "msg_user_1",
    "streamUrl": "/api/chat/sessions/chat_1/stream?messageId=msg_user_1"
  },
  "error": null
}
```

### `GET /api/chat/sessions/:id/stream`

Purpose:
- stream assistant output for the latest request.

Suggested SSE event types:
- `message_start`
- `message_delta`
- `message_end`
- `error`

Example SSE payload:

```json
{
  "type": "message_delta",
  "messageId": "msg_assistant_1",
  "delta": "Here is a clean architecture..."
}
```

### `PATCH /api/chat/sessions/:id`

Purpose:
- rename a session or update session model.

### `DELETE /api/chat/sessions/:id`

Purpose:
- archive or delete a session from UI.

## Agent Session Routes

### `GET /api/agent/sessions`

Purpose:
- list agent sessions.

Optional query params:
- `projectId`

Response data:

```json
[
  {
    "id": "agent_1",
    "title": "Fix auth build issues",
    "projectId": "proj_1",
    "status": "completed",
    "lastRunAt": "2026-03-24T10:10:00.000Z"
  }
]
```

### `POST /api/agent/sessions`

Purpose:
- create a new agent session.

Request:

```json
{
  "title": "Refactor login flow",
  "projectId": "proj_1"
}
```

### `GET /api/agent/sessions/:id`

Purpose:
- fetch session metadata.

### `PATCH /api/agent/sessions/:id`

Purpose:
- rename session or archive it.

## Agent Run Routes

### `POST /api/agent/sessions/:id/runs`

Purpose:
- start a new run in an agent session.

Request:

```json
{
  "input": "Find TypeScript errors and fix them",
  "context": {
    "projectId": "proj_1"
  }
}
```

Response:

```json
{
  "success": true,
  "data": {
    "runId": "run_1",
    "streamUrl": "/api/agent/sessions/agent_1/stream?runId=run_1"
  },
  "error": null
}
```

### `GET /api/agent/sessions/:id/events`

Purpose:
- fetch historical events for replay.

Optional query params:
- `runId`
- `limit`
- `cursor`

### `GET /api/agent/sessions/:id/stream`

Purpose:
- stream normalized agent events for a run.

Suggested SSE event format:

```json
{
  "id": "evt_1",
  "sessionId": "agent_1",
  "runId": "run_1",
  "type": "phase_changed",
  "timestamp": "2026-03-24T10:11:00.000Z",
  "sequenceNo": 2,
  "summary": "Inspecting project files",
  "phase": "reading",
  "payload": {
    "from": "planning",
    "to": "reading"
  }
}
```

### `POST /api/agent/runs/:id/confirm`

Purpose:
- approve or reject a pending dangerous action.

Request:

```json
{
  "confirmationId": "confirm_1",
  "action": "approve"
}
```

Response:

```json
{
  "success": true,
  "data": {
    "runId": "run_1",
    "status": "running"
  },
  "error": null
}
```

## OpenCode Connection Routes

### `GET /api/opencode/status`

Purpose:
- report current OpenCode connectivity.

Response example:

```json
{
  "success": true,
  "data": {
    "mode": "external",
    "host": "http://127.0.0.1:4096",
    "connected": true
  },
  "error": null
}
```

### `POST /api/opencode/test`

Purpose:
- test connection settings before saving.

Request:

```json
{
  "host": "http://127.0.0.1:4096"
}
```

## Error Codes

Recommended standardized error codes:

- `VALIDATION_ERROR`
- `NOT_FOUND`
- `PROJECT_NOT_FOUND`
- `PROJECT_PATH_INVALID`
- `PROJECT_PATH_DUPLICATE`
- `PROVIDER_NOT_FOUND`
- `PROVIDER_CREDENTIAL_MISSING`
- `MODEL_NOT_FOUND`
- `CHAT_STREAM_FAILED`
- `OPENCODE_UNAVAILABLE`
- `AGENT_RUN_FAILED`
- `COMMAND_CONFIRMATION_REQUIRED`
- `INTERNAL_ERROR`

## Suggested Frontend Service Split

For clarity in `apps/web`, split client code into:
- `services/chatApi.ts`
- `services/providerApi.ts`
- `services/projectApi.ts`
- `services/agentApi.ts`
- `services/settingsApi.ts`
- `services/opencodeApi.ts`

## Versioning Guidance

- keep local API paths stable early;
- add optional fields rather than breaking response shapes;
- treat SSE event schemas as shared contracts owned by `packages/shared`.

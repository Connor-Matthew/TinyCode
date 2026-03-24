# TinyCode Agent Protocol

## Overview

TinyCode Agent mode uses OpenCode as the execution runtime, but the frontend should not consume raw OpenCode events directly.

The local server acts as a protocol boundary:
- it receives raw runtime output from OpenCode;
- normalizes that output into TinyCode event types;
- persists events in SQLite;
- streams normalized events to the UI.

This keeps the frontend stable even if OpenCode event details evolve.

## Protocol Goals

- make agent execution understandable to users;
- support timeline rendering and structured event inspection;
- enable replay from persisted history;
- support confirmation gates for dangerous commands;
- keep the UI decoupled from OpenCode internals.

## Core Concepts

### Agent Session

A long-lived container bound to one project.

Properties:
- can have many runs;
- owns historical context within Agent mode;
- never changes project after creation.

### Agent Run

A single execution attempt within a session.

Properties:
- starts when the user submits a task;
- produces an ordered stream of events;
- ends in `completed`, `failed`, `cancelled`, or `waiting_confirmation`.

### Agent Event

A normalized unit of execution state emitted during a run.

Properties:
- persisted in sequence order;
- used for live UI updates and replay;
- can carry structured payloads.

## Event Delivery Model

Recommended live transport:
- Server-Sent Events for one-way UI streaming.

Recommended persistence model:
- write each normalized event to SQLite as it arrives;
- send the same event to the connected UI stream;
- allow UI to reconstruct state from stored events when reopening a session.

## Common Event Shape

```ts
type AgentEventBase = {
  id: string
  sessionId: string
  runId: string
  type: AgentEventType
  timestamp: string
  sequenceNo: number
  summary: string
  phase?: AgentPhase
  payload?: Record<string, unknown>
}
```

## Event Types

### 1. `run_started`

Emitted when a new run begins.

Purpose:
- marks the start of a task;
- initializes timeline state.

Example payload:

```json
{
  "input": "Refactor the auth flow and fix TypeScript errors",
  "projectId": "proj_123"
}
```

### 2. `phase_changed`

Emitted when the run moves to a new high-level phase.

Purpose:
- powers the top timeline;
- gives users a concise understanding of progress.

Suggested phases:
- `planning`
- `reading`
- `editing`
- `executing`
- `verifying`
- `finalizing`

Example payload:

```json
{
  "from": "reading",
  "to": "editing"
}
```

### 3. `tool_called`

Emitted when the agent invokes a tool.

Purpose:
- shows non-command actions such as file reads, searches, or structured operations.

Example payload:

```json
{
  "toolName": "read_file",
  "args": {
    "path": "src/app.ts"
  },
  "status": "success"
}
```

### 4. `command_started`

Emitted when a shell command begins.

Purpose:
- allows the UI to render an in-progress command block.

Example payload:

```json
{
  "commandId": "cmd_1",
  "command": "bun run type-check",
  "cwd": "/Users/mac/project"
}
```

### 5. `command_output`

Emitted for command output chunks.

Purpose:
- streams logs into the structured command panel.

Example payload:

```json
{
  "commandId": "cmd_1",
  "stream": "stdout",
  "chunk": "Checked 58 files\n"
}
```

### 6. `command_finished`

Emitted when a command completes.

Purpose:
- marks command completion;
- stores exit code and summary.

Example payload:

```json
{
  "commandId": "cmd_1",
  "exitCode": 0,
  "durationMs": 1420
}
```

### 7. `file_changed`

Emitted when the agent writes or modifies a file.

Purpose:
- powers the file changes panel;
- helps users inspect what changed after the run.

Suggested statuses:
- `created`
- `updated`
- `deleted`

Example payload:

```json
{
  "path": "src/auth/login.ts",
  "changeType": "updated",
  "diffAvailable": true
}
```

### 8. `confirmation_required`

Emitted when the server blocks a dangerous command and needs user approval.

Purpose:
- pauses the run;
- lets the UI surface a confirmation card.

Example payload:

```json
{
  "confirmationId": "confirm_1",
  "kind": "dangerous_command",
  "command": "git push --force",
  "reason": "Force push rewrites remote history"
}
```

### 9. `run_completed`

Emitted when the run finishes successfully.

Purpose:
- ends the timeline;
- gives the UI a completion summary.

Example payload:

```json
{
  "summary": "Updated auth service, fixed build errors, and verified type-check passes"
}
```

### 10. `run_failed`

Emitted when the run ends in failure.

Purpose:
- communicates terminal failure clearly;
- captures error summary.

Example payload:

```json
{
  "errorCode": "command_failed",
  "message": "Build failed after changes"
}
```

## Event Ordering Rules

- events must be assigned a strictly increasing `sequenceNo` within a run;
- UI should render by `sequenceNo`, not by local arrival timing;
- `run_started` must always be first;
- `run_completed` or `run_failed` must always be terminal events;
- `confirmation_required` pauses run progression until resolved.

## Run State Machine

Suggested run states:

```text
idle -> running -> waiting_confirmation -> running -> completed
idle -> running -> failed
idle -> running -> cancelled
```

Rules:
- a run enters `running` after `run_started`;
- a dangerous command moves the run to `waiting_confirmation`;
- user approval resumes `running`;
- rejection may move to `cancelled` or `failed`, depending on policy.

## UI Consumption Model

### Top Timeline

The top area should primarily consume:
- `run_started`
- `phase_changed`
- `run_completed`
- `run_failed`

This keeps the timeline human-readable.

### Bottom Structured Panels

The bottom area should consume:
- `tool_called`
- `command_started`
- `command_output`
- `command_finished`
- `file_changed`
- `confirmation_required`

This keeps details visible without polluting the main narrative.

## Normalization Guidance

The local server should map raw OpenCode output into TinyCode categories.

Recommended mapping strategy:
- convert raw lifecycle notifications into `phase_changed`;
- convert raw shell execution into command events;
- convert file write operations into `file_changed`;
- compress noisy low-value low-level traces into one summarized event when possible.

Important rule:
- prefer stable semantic events over exposing raw provider-specific or runtime-specific fields.

## Confirmation Flow

When a dangerous command is detected:
1. local server emits `confirmation_required`;
2. run status becomes `waiting_confirmation`;
3. UI displays command, reason, and available actions;
4. user sends confirmation response;
5. server either resumes the command or aborts the run.

Suggested confirmation response shape:

```ts
type AgentConfirmationRequest = {
  runId: string
  confirmationId: string
  action: 'approve' | 'reject'
}
```

## Suggested Type Definitions

```ts
type AgentEventType =
  | 'run_started'
  | 'phase_changed'
  | 'tool_called'
  | 'command_started'
  | 'command_output'
  | 'command_finished'
  | 'file_changed'
  | 'confirmation_required'
  | 'run_completed'
  | 'run_failed'

type AgentPhase =
  | 'planning'
  | 'reading'
  | 'editing'
  | 'executing'
  | 'verifying'
  | 'finalizing'
```

## Example Event Stream

```json
[
  {
    "type": "run_started",
    "summary": "Started task: Fix login flow",
    "sequenceNo": 1
  },
  {
    "type": "phase_changed",
    "phase": "reading",
    "summary": "Inspecting authentication files",
    "sequenceNo": 2
  },
  {
    "type": "tool_called",
    "summary": "Read src/auth/service.ts",
    "sequenceNo": 3
  },
  {
    "type": "phase_changed",
    "phase": "editing",
    "summary": "Updating login validation",
    "sequenceNo": 4
  },
  {
    "type": "file_changed",
    "summary": "Updated src/auth/service.ts",
    "sequenceNo": 5
  },
  {
    "type": "command_started",
    "summary": "Running bun run type-check",
    "sequenceNo": 6
  },
  {
    "type": "command_finished",
    "summary": "Type-check passed",
    "sequenceNo": 7
  },
  {
    "type": "run_completed",
    "summary": "Login flow updated successfully",
    "sequenceNo": 8
  }
]
```

## Failure Handling

- if OpenCode disconnects, emit `run_failed` with a transport-level reason;
- if normalization fails for a raw event, log it internally and emit a best-effort summarized failure or diagnostic event;
- if event persistence fails, the run should stop and surface a storage error clearly.

## Versioning Guidance

- define a protocol version inside the server and shared package;
- keep new event fields additive;
- avoid renaming event types once the UI depends on them;
- if a breaking change is unavoidable, version the protocol explicitly.

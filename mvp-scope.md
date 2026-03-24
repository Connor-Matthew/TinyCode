# TinyCode MVP Scope

## Product Goal

TinyCode is a macOS desktop AI client with two core modes:
- `Chat`: general-purpose AI conversation with configurable model providers.
- `Agent`: project-oriented coding tasks powered by OpenCode.

The first version focuses on a smooth desktop experience, clear product boundaries, and a reliable agent workflow instead of building a full IDE.

## Target Users

- Individual developers using macOS
- Users who want one desktop app for both AI chat and coding-agent tasks
- Advanced users who want custom model channels and provider configuration

## MVP Success Criteria

The MVP is successful if a user can:
- launch the macOS desktop app successfully;
- create and use a `Chat` session with streaming responses;
- configure built-in or custom model providers;
- add and switch between multiple local projects;
- create an `Agent` session bound to a selected project;
- send a coding task to OpenCode and watch the execution timeline in real time;
- see structured results for commands, tool calls, and changed files.

## Core Product Structure

### Navigation

Left sidebar navigation contains:
- `Chat`
- `Agent`
- `Settings`

### Chat

The `Chat` module is independent from OpenCode and uses standard LLM providers.

Included in MVP:
- chat session list;
- create / switch sessions;
- streaming message output;
- Markdown message rendering;
- provider and model selection per session;
- message history persisted locally.

### Agent

The `Agent` module connects to OpenCode.

Included in MVP:
- project selector;
- multiple saved local projects;
- one project bound to each agent session;
- task input;
- timeline-style run flow in the top panel;
- structured event panel in the bottom area;
- direct file modifications allowed within project scope;
- command execution with confirmation for dangerous commands;
- persisted session and event history.

### Settings

Included in MVP:
- built-in chat provider presets;
- custom provider management;
- OpenCode connection settings;
- project management;
- default model / provider preferences.

## Chat Provider Strategy

TinyCode supports both:
- built-in provider presets, such as `OpenAI`, `Anthropic`, `DeepSeek`, and `Kimi`;
- user-defined custom providers.

Supported protocol families in MVP:
- `OpenAI-compatible`
- `Anthropic-compatible`

Users can configure:
- provider name;
- protocol type;
- base URL;
- API key;
- default model.

## OpenCode Strategy

Architecture supports two future modes:
- connect to an external OpenCode instance;
- auto-start a local OpenCode instance.

MVP implementation scope:
- support external OpenCode connection first.

## Safety Boundaries

### File Access

- Agent can only read and write within the selected project root.
- Project-external file access is blocked.

### Command Execution

- Standard development commands are allowed by default.
- Dangerous or destructive commands require explicit confirmation.
- All commands are recorded in agent event history.

### Credentials

- Provider configuration metadata may be stored locally.
- Sensitive API credentials should be stored using macOS Keychain, not plain SQLite storage.

## Explicitly Out of Scope for MVP

Do not build these in the first version:
- full IDE-style code editor;
- GitHub integration;
- plugin marketplace;
- multi-project agent execution in a single run;
- team collaboration;
- full diff approval workflow before every file write;
- VS Code extension;
- non-mac desktop targets.

## Milestones

### Milestone 1: Desktop Shell and App Skeleton
- Tauri app bootstrapped
- React UI shell working
- local server connected
- sidebar navigation complete

### Milestone 2: Chat MVP
- provider settings complete
- streaming chat complete
- local history persistence complete

### Milestone 3: Agent MVP
- OpenCode connection complete
- project selection complete
- agent run timeline complete
- structured event panel complete

### Milestone 4: Reliability and Safety
- dangerous command confirmation complete
- better error states complete
- project and session persistence complete

## Product Principles

- Keep `Chat` and `Agent` separate in both UX and data model.
- Prefer clarity over feature breadth.
- Make agent actions visible through structured events.
- Keep local execution constrained to the selected project.
- Build the desktop experience first; delay heavy IDE features.

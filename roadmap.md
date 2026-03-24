# TinyCode Roadmap

## Overview

This roadmap breaks TinyCode into practical delivery phases for a first macOS desktop release.

Product direction:
- desktop-first;
- separate `Chat` and `Agent` experiences;
- `Chat` uses configurable model providers;
- `Agent` uses OpenCode;
- architecture is future-proofed for local OpenCode startup.

## Phase 0: Planning and Setup

### Goal

Create a clear implementation baseline before writing product code.

### Deliverables

- confirm MVP scope;
- confirm architecture boundaries;
- confirm SQLite schema;
- confirm agent protocol;
- confirm API contracts;
- choose package manager, ORM or query layer, and state management.

### Done Criteria

- core docs exist in `docs/`;
- implementation choices are frozen for MVP;
- local development workflow is defined.

## Phase 1: Monorepo and Desktop Skeleton

### Goal

Bootstrap the app shell and local runtime.

### Scope

- create monorepo structure;
- create `apps/desktop`, `apps/web`, `apps/server`, `packages/shared`;
- configure Tauri for macOS;
- configure React + Vite app shell;
- start local server from desktop runtime or dev workflow;
- add sidebar navigation for `Chat`, `Agent`, `Settings`;
- add health check route and startup diagnostics.

### Done Criteria

- desktop app launches locally;
- UI loads through the local runtime;
- frontend can call local server successfully;
- placeholder pages exist for all three main sections.

## Phase 2: Storage and Settings Foundation

### Goal

Create the persistence layer and app configuration foundation.

### Scope

- add SQLite integration;
- create migrations for core tables;
- implement settings repository;
- implement project repository;
- implement provider repository;
- define Keychain integration strategy for secrets;
- build Settings UI skeleton.

### Done Criteria

- app can read and write settings;
- app can save and list projects;
- app can save and list provider metadata;
- secrets are not stored in plain text SQLite fields.

## Phase 3: Chat MVP

### Goal

Ship a complete usable chat experience.

### Scope

- built-in provider presets;
- custom provider creation and editing;
- model management per provider;
- chat session list;
- create / rename / switch chat sessions;
- send message flow;
- streaming responses over SSE;
- local message persistence;
- Markdown rendering.

### Done Criteria

- user can configure a provider;
- user can create a chat session;
- user can send a message and see streaming output;
- history persists after app restart.

## Phase 4: Project Management for Agent

### Goal

Prepare the project context required by Agent mode.

### Scope

- add project picker via native folder dialog;
- validate and normalize project paths;
- persist multiple projects;
- build project switcher in Agent UI;
- store last active project;
- enforce project-root path policies in the local server.

### Done Criteria

- user can add multiple projects;
- user can switch active project in Agent page;
- server rejects paths outside project root.

## Phase 5: Agent MVP with OpenCode

### Goal

Make one complete agent run work end to end.

### Scope

- implement OpenCode connection settings;
- test external OpenCode connectivity;
- create agent sessions;
- start agent runs;
- receive raw OpenCode output;
- normalize events into TinyCode protocol;
- persist agent runs and events;
- stream normalized events to UI;
- build top timeline view;
- build bottom structured event panel.

### Done Criteria

- user can choose a project;
- user can submit a coding task;
- run events stream live into the UI;
- run history can be reopened from storage.

## Phase 6: Safety and Reliability

### Goal

Add the minimum safeguards needed for a trustworthy first release.

### Scope

- dangerous command detection;
- confirmation flow for blocked commands;
- command logging;
- file change list rendering;
- better error states for provider and OpenCode failures;
- reconnect and reload behavior for active sessions;
- better status indicators in Settings.

### Done Criteria

- dangerous commands pause for confirmation;
- users can identify changed files after a run;
- common failures show actionable messages.

## Phase 7: Release Readiness

### Goal

Prepare the app for real personal use and small beta testing.

### Scope

- improve onboarding copy;
- polish empty states and loading states;
- add basic logging and diagnostics;
- define local data directory behavior;
- create build pipeline for macOS packaging;
- smoke-test install and upgrade flow.

### Done Criteria

- app can be packaged and installed on macOS;
- core flows are stable enough for day-to-day testing;
- basic support information is visible in-app or in docs.

## Future Roadmap After MVP

These are explicitly post-MVP:
- local auto-started OpenCode mode;
- file tree and file preview panels;
- diff viewer;
- richer command inspector;
- inline file navigation from file changes;
- session search;
- git awareness;
- mini IDE layout;
- multi-window support.

## Priority Order Summary

If time is limited, prioritize in this order:
1. desktop shell and local server foundation
2. SQLite and settings foundation
3. Chat MVP
4. project management
5. Agent MVP with OpenCode
6. safety and reliability

## Execution Advice

- keep phases small and demoable;
- do not start heavy editor or IDE work before Agent MVP is stable;
- keep Chat and Agent data models separate;
- normalize external protocols at the server boundary;
- favor a robust internal event protocol over chasing upstream payload details.

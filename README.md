# TinyCode

TinyCode is a macOS desktop AI client with separate `Chat` and `Agent` experiences.

## Phase 1 bootstrap

This repository is currently being bootstrapped around four workspaces:

- `apps/web` - React desktop UI
- `apps/server` - local Fastify control plane
- `apps/desktop` - Tauri macOS shell
- `packages/shared` - shared contracts and types

## Development

Once the workspace packages are scaffolded, use:

```bash
pnpm install
pnpm dev:server
pnpm dev:web
pnpm dev:desktop
pnpm test
pnpm typecheck
pnpm build
```

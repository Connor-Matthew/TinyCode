# Phase 1 Foundation Implementation Plan

> **For agentic workers:** REQUIRED: Use superpowers:subagent-driven-development (if subagents available) or superpowers:executing-plans to implement this plan. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Bootstrap the TinyCode monorepo, desktop shell, local server, and web app so the macOS app launches with `Chat`, `Agent`, and `Settings` placeholder pages backed by a live local health check.

**Architecture:** Use a pnpm monorepo with four workspaces: `apps/desktop`, `apps/server`, `apps/web`, and `packages/shared`. Keep runtime responsibilities separated: the web app renders the UI shell, the local server owns desktop-facing APIs, the desktop app wraps the product with Tauri, and shared types define the health contract used across app boundaries.

**Tech Stack:** pnpm workspaces, TypeScript, React, Vite, React Router, Tailwind CSS, Zustand, Fastify, Zod, Vitest, Tauri

---

## File Structure

### Root workspace

- Create: `package.json` - root scripts for workspace development, build, lint, and typecheck
- Create: `pnpm-workspace.yaml` - workspace package discovery
- Create: `tsconfig.base.json` - shared TypeScript compiler settings
- Create: `.gitignore` - ignore node modules, build outputs, Tauri artifacts, env files
- Create: `README.md` - quick-start instructions for Phase 1 development

### Shared package

- Create: `packages/shared/package.json` - shared package metadata and scripts
- Create: `packages/shared/tsconfig.json` - shared package compiler config
- Create: `packages/shared/src/index.ts` - public exports for shared DTOs
- Create: `packages/shared/src/health.ts` - health response schema and TypeScript types
- Create: `packages/shared/src/health.test.ts` - contract tests for health DTO parsing

### Server app

- Create: `apps/server/package.json` - Fastify app scripts and dependencies
- Create: `apps/server/tsconfig.json` - server TypeScript config
- Create: `apps/server/src/index.ts` - server bootstrap and listen logic
- Create: `apps/server/src/app.ts` - Fastify app factory for testability
- Create: `apps/server/src/routes/health.ts` - `GET /api/health` route
- Create: `apps/server/src/lib/config.ts` - local server config parsing
- Create: `apps/server/test/health.test.ts` - integration test for health route

### Web app

- Create: `apps/web/package.json` - web app scripts and dependencies
- Create: `apps/web/tsconfig.json` - web app TypeScript config
- Create: `apps/web/vite.config.ts` - Vite config and local dev proxy if needed
- Create: `apps/web/index.html` - Vite HTML entry
- Create: `apps/web/postcss.config.js` - Tailwind PostCSS config
- Create: `apps/web/tailwind.config.ts` - Tailwind scanning and theme tokens
- Create: `apps/web/src/main.tsx` - React entry point
- Create: `apps/web/src/App.tsx` - route container and app shell
- Create: `apps/web/src/router.tsx` - route definitions for `Chat`, `Agent`, `Settings`
- Create: `apps/web/src/styles.css` - global styles and layout tokens
- Create: `apps/web/src/components/layout/AppSidebar.tsx` - left sidebar navigation
- Create: `apps/web/src/components/layout/AppFrame.tsx` - shared desktop shell layout
- Create: `apps/web/src/features/health/api.ts` - fetch local server health
- Create: `apps/web/src/features/health/useHealthQuery.ts` - simple stateful hook for health fetch
- Create: `apps/web/src/pages/ChatPage.tsx` - placeholder chat page
- Create: `apps/web/src/pages/AgentPage.tsx` - placeholder agent page
- Create: `apps/web/src/pages/SettingsPage.tsx` - placeholder settings page
- Create: `apps/web/src/pages/__tests__/app-shell.test.tsx` - UI test for sidebar and placeholder routing

### Desktop app

- Create: `apps/desktop/package.json` - Tauri desktop scripts and dependencies
- Create: `apps/desktop/index.html` - desktop dev entry if scaffold requires it
- Create: `apps/desktop/src-tauri/Cargo.toml` - Rust package metadata from Tauri scaffold
- Create: `apps/desktop/src-tauri/tauri.conf.json` - app window and bundle config
- Create: `apps/desktop/src-tauri/src/main.rs` - Tauri bootstrap
- Create: `apps/desktop/src/env.d.ts` - desktop TypeScript env declarations if scaffolded

### Cross-app verification support

- Create: `apps/web/vitest.config.ts` - web test config
- Create: `apps/server/vitest.config.ts` - server test config
- Create: `docs/superpowers/plans/2026-03-24-phase-1-foundation.md` - this implementation plan

## Task 1: Create the root workspace skeleton

**Files:**
- Create: `package.json`
- Create: `pnpm-workspace.yaml`
- Create: `tsconfig.base.json`
- Create: `.gitignore`
- Create: `README.md`

- [ ] **Step 1: Write the failing workspace script test**

Create `package.json` with scripts that reference packages not yet created:

```json
{
  "name": "tinycode",
  "private": true,
  "packageManager": "pnpm@10",
  "scripts": {
    "dev:web": "pnpm --filter @tinycode/web dev",
    "dev:server": "pnpm --filter @tinycode/server dev",
    "dev:desktop": "pnpm --filter @tinycode/desktop dev",
    "build": "pnpm -r build",
    "typecheck": "pnpm -r typecheck",
    "test": "pnpm -r test"
  }
}
```

- [ ] **Step 2: Run the root script to verify it fails for the expected reason**

Run: `pnpm typecheck`
Expected: FAIL because workspace packages and tsconfig files do not exist yet.

- [ ] **Step 3: Add the minimal root workspace files**

Add `pnpm-workspace.yaml`:

```yaml
packages:
  - apps/*
  - packages/*
```

Add `tsconfig.base.json`:

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "Bundler",
    "strict": true,
    "jsx": "react-jsx",
    "resolveJsonModule": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "baseUrl": "."
  }
}
```

Add `.gitignore` entries for `node_modules`, `dist`, `.turbo`, `target`, `.env*`, and Tauri build outputs.

Add `README.md` with Phase 1 boot instructions using `pnpm install`, `pnpm dev:server`, `pnpm dev:web`, and `pnpm dev:desktop`.

- [ ] **Step 4: Run the root script again to verify the failure moved forward**

Run: `pnpm typecheck`
Expected: FAIL because app and package workspaces are still missing, proving the root workspace is wired.

- [ ] **Step 5: Commit**

```bash
git add package.json pnpm-workspace.yaml tsconfig.base.json .gitignore README.md
git commit -m "chore: scaffold workspace root"
```

## Task 2: Add the shared health contract package

**Files:**
- Create: `packages/shared/package.json`
- Create: `packages/shared/tsconfig.json`
- Create: `packages/shared/src/index.ts`
- Create: `packages/shared/src/health.ts`
- Create: `packages/shared/src/health.test.ts`

- [ ] **Step 1: Write the failing contract test**

Create `packages/shared/src/health.test.ts`:

```ts
import { describe, expect, it } from 'vitest';
import { healthResponseSchema } from './health';

describe('healthResponseSchema', () => {
  it('parses a valid health response', () => {
    const parsed = healthResponseSchema.parse({
      success: true,
      data: {
        status: 'ok',
        appVersion: '0.1.0',
        db: 'ok',
      },
      error: null,
    });

    expect(parsed.data.status).toBe('ok');
  });
});
```

- [ ] **Step 2: Run the test to verify it fails correctly**

Run: `pnpm --filter @tinycode/shared test`
Expected: FAIL because the package and `health.ts` do not exist yet.

- [ ] **Step 3: Write the minimal shared package implementation**

Create `packages/shared/src/health.ts`:

```ts
import { z } from 'zod';

export const healthDataSchema = z.object({
  status: z.literal('ok'),
  appVersion: z.string(),
  db: z.string(),
});

export const healthResponseSchema = z.object({
  success: z.literal(true),
  data: healthDataSchema,
  error: z.null(),
});

export type HealthResponse = z.infer<typeof healthResponseSchema>;
```

Create `packages/shared/src/index.ts`:

```ts
export * from './health';
```

Create `packages/shared/package.json` with `typecheck` and `test` scripts, and `packages/shared/tsconfig.json` extending `../../tsconfig.base.json`.

- [ ] **Step 4: Run the shared package test to verify it passes**

Run: `pnpm --filter @tinycode/shared test`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add packages/shared
git commit -m "feat: add shared health contract"
```

## Task 3: Build the server health endpoint

**Files:**
- Create: `apps/server/package.json`
- Create: `apps/server/tsconfig.json`
- Create: `apps/server/src/app.ts`
- Create: `apps/server/src/index.ts`
- Create: `apps/server/src/routes/health.ts`
- Create: `apps/server/src/lib/config.ts`
- Create: `apps/server/test/health.test.ts`
- Modify: `packages/shared/src/index.ts`

- [ ] **Step 1: Write the failing integration test for the health route**

Create `apps/server/test/health.test.ts`:

```ts
import { describe, expect, it } from 'vitest';
import { buildServer } from '../src/app';

describe('GET /api/health', () => {
  it('returns the normalized health payload', async () => {
    const app = buildServer();

    const response = await app.inject({
      method: 'GET',
      url: '/api/health',
    });

    expect(response.statusCode).toBe(200);
    expect(response.json()).toEqual({
      success: true,
      data: {
        status: 'ok',
        appVersion: '0.1.0',
        db: 'ok',
      },
      error: null,
    });
  });
});
```

- [ ] **Step 2: Run the server test to verify it fails correctly**

Run: `pnpm --filter @tinycode/server test`
Expected: FAIL because the server app and route do not exist yet.

- [ ] **Step 3: Write the minimal server implementation**

Create `apps/server/src/app.ts`:

```ts
import Fastify from 'fastify';
import { registerHealthRoute } from './routes/health';

export function buildServer() {
  const app = Fastify();
  registerHealthRoute(app);
  return app;
}
```

Create `apps/server/src/routes/health.ts`:

```ts
import type { FastifyInstance } from 'fastify';

export function registerHealthRoute(app: FastifyInstance) {
  app.get('/api/health', async () => ({
    success: true,
    data: {
      status: 'ok',
      appVersion: '0.1.0',
      db: 'ok',
    },
    error: null,
  }));
}
```

Create `apps/server/src/index.ts` to listen on `127.0.0.1:${PORT}` with a default local port, and `apps/server/src/lib/config.ts` to parse `PORT` with Zod.

Create `apps/server/package.json`, `apps/server/tsconfig.json`, and `apps/server/vitest.config.ts` with Fastify + Vitest scripts.

- [ ] **Step 4: Run the server test to verify it passes**

Run: `pnpm --filter @tinycode/server test`
Expected: PASS.

- [ ] **Step 5: Verify the dev server starts manually**

Run: `pnpm --filter @tinycode/server dev`
Expected: server starts and logs a local listening URL.

- [ ] **Step 6: Commit**

```bash
git add apps/server packages/shared
git commit -m "feat: add local server health endpoint"
```

## Task 4: Build the web app shell and placeholder routes

**Files:**
- Create: `apps/web/package.json`
- Create: `apps/web/tsconfig.json`
- Create: `apps/web/vite.config.ts`
- Create: `apps/web/vitest.config.ts`
- Create: `apps/web/index.html`
- Create: `apps/web/postcss.config.js`
- Create: `apps/web/tailwind.config.ts`
- Create: `apps/web/src/main.tsx`
- Create: `apps/web/src/App.tsx`
- Create: `apps/web/src/router.tsx`
- Create: `apps/web/src/styles.css`
- Create: `apps/web/src/components/layout/AppSidebar.tsx`
- Create: `apps/web/src/components/layout/AppFrame.tsx`
- Create: `apps/web/src/features/health/api.ts`
- Create: `apps/web/src/features/health/useHealthQuery.ts`
- Create: `apps/web/src/pages/ChatPage.tsx`
- Create: `apps/web/src/pages/AgentPage.tsx`
- Create: `apps/web/src/pages/SettingsPage.tsx`
- Create: `apps/web/src/pages/__tests__/app-shell.test.tsx`

- [ ] **Step 1: Write the failing UI shell test**

Create `apps/web/src/pages/__tests__/app-shell.test.tsx`:

```tsx
import { render, screen } from '@testing-library/react';
import { MemoryRouter } from 'react-router-dom';
import App from '../../App';

test('renders sidebar navigation and chat placeholder', () => {
  render(
    <MemoryRouter initialEntries={['/chat']}>
      <App />
    </MemoryRouter>,
  );

  expect(screen.getByRole('navigation')).toBeInTheDocument();
  expect(screen.getByText('Chat')).toBeInTheDocument();
  expect(screen.getByText('Agent')).toBeInTheDocument();
  expect(screen.getByText('Settings')).toBeInTheDocument();
  expect(screen.getByRole('heading', { name: 'Chat' })).toBeInTheDocument();
});
```

- [ ] **Step 2: Run the web test to verify it fails correctly**

Run: `pnpm --filter @tinycode/web test`
Expected: FAIL because the web app files do not exist yet.

- [ ] **Step 3: Write the minimal web implementation**

Create `apps/web/src/router.tsx` with routes for `/chat`, `/agent`, and `/settings`.

Create `apps/web/src/components/layout/AppSidebar.tsx`:

```tsx
import { NavLink } from 'react-router-dom';

const items = [
  { to: '/chat', label: 'Chat' },
  { to: '/agent', label: 'Agent' },
  { to: '/settings', label: 'Settings' },
];

export function AppSidebar() {
  return (
    <nav aria-label="Primary">
      {items.map((item) => (
        <NavLink key={item.to} to={item.to}>
          {item.label}
        </NavLink>
      ))}
    </nav>
  );
}
```

Create placeholder pages with `h1` titles matching route names.

Create `apps/web/src/features/health/api.ts` and `apps/web/src/features/health/useHealthQuery.ts` to fetch `/api/health` on load and surface the result in the shell header or footer.

Add Tailwind setup and a desktop-first shell layout in `apps/web/src/styles.css` and `apps/web/src/components/layout/AppFrame.tsx`.

- [ ] **Step 4: Run the web test to verify it passes**

Run: `pnpm --filter @tinycode/web test`
Expected: PASS.

- [ ] **Step 5: Run the web app locally and verify the shell manually**

Run: `pnpm --filter @tinycode/web dev`
Expected: the Vite app loads with sidebar navigation and placeholder pages.

- [ ] **Step 6: Commit**

```bash
git add apps/web
git commit -m "feat: add desktop web shell placeholders"
```

## Task 5: Scaffold the Tauri desktop wrapper

**Files:**
- Create: `apps/desktop/package.json`
- Create: `apps/desktop/src-tauri/Cargo.toml`
- Create: `apps/desktop/src-tauri/tauri.conf.json`
- Create: `apps/desktop/src-tauri/src/main.rs`
- Create: any scaffolded desktop entry files required by Tauri CLI

- [ ] **Step 1: Write the failing desktop bootstrap check**

Attempt to run the desktop app before scaffolding:

Run: `pnpm --filter @tinycode/desktop dev`
Expected: FAIL because the desktop workspace does not exist yet.

- [ ] **Step 2: Scaffold the Tauri app with the minimal desktop package structure**

Create `apps/desktop/package.json` with scripts:

```json
{
  "name": "@tinycode/desktop",
  "private": true,
  "scripts": {
    "dev": "tauri dev",
    "build": "tauri build",
    "typecheck": "tsc --noEmit"
  }
}
```

Create or accept scaffolded Tauri files under `apps/desktop/src-tauri`, set the product name to `TinyCode`, and configure the dev URL to the web app local URL.

Keep Rust minimal: default Tauri bootstrap only.

- [ ] **Step 3: Run the desktop app to verify it opens the web shell**

Run: `pnpm --filter @tinycode/desktop dev`
Expected: Tauri launches a native macOS window pointed at the web app.

- [ ] **Step 4: Verify the app name and window title**

Expected: the native app displays `TinyCode` as the window title and product name.

- [ ] **Step 5: Commit**

```bash
git add apps/desktop
git commit -m "feat: scaffold tauri desktop shell"
```

## Task 6: Wire end-to-end development flow and verification

**Files:**
- Modify: `README.md`
- Modify: `package.json`
- Modify: app package scripts if needed for consistency

- [ ] **Step 1: Write the failing full-workspace verification**

Run: `pnpm test && pnpm typecheck && pnpm build`
Expected: FAIL initially because one or more workspace build or test scripts are still incomplete.

- [ ] **Step 2: Add the minimal missing scripts or config to make workspace verification consistent**

Ensure every workspace has `test`, `typecheck`, and `build` scripts, even if a temporary workspace test script is a no-op for the desktop wrapper during Phase 1.

Update `README.md` with the verified command order:

```bash
pnpm install
pnpm dev:server
pnpm dev:web
pnpm dev:desktop
pnpm test
pnpm typecheck
pnpm build
```

- [ ] **Step 3: Run the full verification suite**

Run: `pnpm test && pnpm typecheck && pnpm build`
Expected: PASS.

- [ ] **Step 4: Run the three-process dev stack manually**

Run in separate terminals:
- `pnpm dev:server`
- `pnpm dev:web`
- `pnpm dev:desktop`

Expected: the desktop window opens, the web shell loads, and the health status confirms the local server is reachable.

- [ ] **Step 5: Commit**

```bash
git add README.md package.json apps packages
git commit -m "chore: verify phase one development flow"
```

## Verification Checklist

- [ ] `pnpm install` succeeds from the repo root
- [ ] `pnpm --filter @tinycode/shared test` passes
- [ ] `pnpm --filter @tinycode/server test` passes
- [ ] `pnpm --filter @tinycode/web test` passes
- [ ] `pnpm test` passes across the workspace
- [ ] `pnpm typecheck` passes across the workspace
- [ ] `pnpm build` passes across the workspace
- [ ] `pnpm dev:server` starts a local Fastify server
- [ ] `pnpm dev:web` serves the React app locally
- [ ] `pnpm dev:desktop` opens a Tauri macOS window that renders the web shell
- [ ] The desktop UI shows sidebar entries for `Chat`, `Agent`, and `Settings`
- [ ] The web shell successfully reads `GET /api/health`

## Notes for Execution

- Prefer exact dependency versions once the first install command resolves successfully; do not over-design package setup before the first green verification.
- Treat the shared package as the source of truth for the health response contract instead of duplicating DTOs in app code.
- Keep Phase 1 intentionally narrow: no SQLite, no provider management, no Agent runtime wiring, and no OpenCode integration yet.
- If Tauri scaffolding generates extra files, keep only the minimum required to launch the native shell and remove demo boilerplate.

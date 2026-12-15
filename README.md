# parent-communication-frontend

Web client for the school parent-teacher communication platform, built to consume [parent-communication-backend](https://github.com/challacharitho-wq/parent-communication-backend).

## Problem it solves

Parents and teachers need separate, clear views for attendance, marks, remarks, and meeting scheduling without digging through raw tables. This frontend connects to the backend API and includes a thin Node server entry so it can run in development and single-container deployments.

## How it works

A React 19 + Vite application (`src/`) uses TanStack Router for file-based routing and TanStack Query for server-state caching and invalidation. Forms are built with React Hook Form and Zod resolvers. During development and production (`pnpm dev` / `pnpm start`), `server.ts` runs an Express 5 server that hosts the app and proxies or serves built assets from `dist/`.

## Stack

- React 19 + TypeScript + Vite: fast iteration and typed route/query hooks.
- TanStack Router + TanStack Query: type-safe routes and predictable API cache invalidation.
- Tailwind CSS + Radix Slot + `class-variance-authority`: small styling footprint without pulling a large runtime UI kit.
- React Hook Form + `@hookform/resolvers`: lightweight form state and validation.
- Express 5 (`server.ts`) + `esbuild`: bundles into `dist/server.cjs` for straightforward hosting.
- `@google/genai`: wired for client/server AI studio integration when `GEMINI_API_KEY` is provided.

## Run it locally

Prerequisites: Node.js 20+, `pnpm` or `npm`. The companion backend (`parent-communication-backend`) must be running for live API data.

```bash
npm install
npm run dev
```

Build and run production bundle:

```bash
npm run build
npm start
```

Lint:

```bash
npm run lint
```

Environment variables (see `.env.example`):
- `GEMINI_API_KEY`
- `APP_URL`

## Screenshot

Capture the parent dashboard view and save it as `docs/dashboard.png`.

## Status and known limitations

- Frontend views, routing, and build scripts are present.
- No automated tests yet.
- Repo contains leftover helper/artifact files (`parent-communication-frontend-main.zip`, `print-all-env.ts`, `test-env.ts`, `clone_helper.ts`) that should be cleaned up once verified unused.
- Live demo URL: TODO.

## What I would build next

- Consolidate on a single lockfile (`pnpm-lock.yaml` or `package-lock.json`) instead of tracking both.
- Remove unused debug scripts (`print-all-env.ts`, `test-env.ts`) and the committed zip archive.
- Add Playwright smoke tests for login, attendance, and marks views.

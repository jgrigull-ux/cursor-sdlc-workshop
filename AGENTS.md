# AGENTS.md

## Cursor Cloud specific instructions

### Overview

This is a **multi-project workshop repo** (not a monorepo with shared workspaces). There is no root `package.json`. Each app is independent with its own `package.json` and `node_modules`. All apps are **frontend-only** React+Vite — no backend, no database, no environment variables needed.

### Core apps

| App | Path | Dev command | Default port |
|-----|------|-------------|-------------|
| Startup Stress Tester | `startup-stress-test/` | `npm run dev` | 5173 |
| Hat Try-On | `hat-photo/` | `npm run dev` | 5173 |
| LinkedOut (team 1) | `linkedout/team_1/` | `npm run dev` | 3001 |
| Slides React | `slides-react/` | `npm run dev` | 5175 |

### Running services

- `startup-stress-test` and `hat-photo` both default to port 5173 — run only one at a time, or override with `--port`.
- LinkedOut teams 2–5 are identical copies; only `team_1` is needed for development.
- `teams/` directory contains participant-generated scaffolds that may be incomplete.

### Lint / Build / Test

- **Lint**: `npm run lint` in `startup-stress-test/`, `hat-photo/`, `slides-react/` (ESLint 9). `linkedout/team_1` has no lint script.
- **Build**: `npm run build` in any app directory.
- **Tests**: No automated test suites exist in this repo. Manual browser testing is the primary verification method.
- `startup-stress-test` has 6 pre-existing lint warnings (unused variables) — these are not regressions.

# AGENTS.md

## Cursor Cloud specific instructions

This is a workshop monorepo ("Cursor SDLC Workshop") containing multiple **independent** React + Vite frontend apps. There is no root `package.json`, no monorepo tooling, no backend, no database, and no Docker.

### Key projects

| Project | Path | Dev command | Port |
|---------|------|-------------|------|
| Hat Try-On | `hat-photo/` | `npm run dev` | 5173 |
| Slides React | `slides-react/` | `npm run dev` | 5175 |
| Startup Stress Tester | `startup-stress-test/` | `npm run dev` | 5173 |
| LinkedOut (teams 1-5) | `linkedout/team_{1..5}/` | `npm run dev` | 3001-3005 |

### Running apps

Each sub-project is fully independent. To run any app: `cd <project> && npm install && npm run dev`. There is no shared dependency install step.

### Lint / Build

- `npm run lint` — available in `hat-photo/`, `startup-stress-test/`, `slides-react/` (ESLint 9).
- `npm run build` — available in all projects (Vite build).
- `linkedout/` projects use older Vite 5 and do **not** have a lint script.
- `startup-stress-test` has pre-existing lint errors (`no-unused-vars`) that are part of the codebase.

### Port conflicts

`hat-photo` and `startup-stress-test` both default to port 5173. Run them on different ports using `--port` flag if needed simultaneously.

### Node.js

Node v22+ and npm 10+ are required. The environment already has these pre-installed.

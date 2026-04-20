# @org/source — Nx monorepo

Monorepo scaffolded with Nx. It contains an Angular front-end with SSR, a Node/NestJS backend, and shared libraries.

## Overview

- **apps/front-app** — Angular (v21) application with SSR support.
- **apps/server-app** — Node / NestJS application (webpack build + node runner).
- **libs/shared-lib** — Shared code and utilities.

See the full project specification: [SPECIFICATION.md](SPECIFICATION.md)

## Quick start

Prerequisites: Node (18+) and npm.

Install dependencies:

```sh
npm install
```

Start the front (dev server):

```sh
npx nx serve front-app
```

Start the server (dev):

```sh
npx nx serve server-app
```

Build for production:

```sh
npx nx build front-app
npx nx build server-app
```

Inspect project targets and graph:

```sh
npx nx show project front-app
npx nx graph
```

## Tests & Lint

Run unit tests:

```sh
npx nx test front-app
npx nx test server-app
```

Run linters:

```sh
npx nx lint front-app
npx nx lint libs/shared-lib
```

E2E tests (if configured):

```sh
npx nx run <e2e-project>:e2e
```

## ADRs (Architecture Decision Records)

This repository requires ADRs for structural decisions. Store ADRs in the `.adr` directory using the recommended filename pattern `ADR-XXXX-short-title.md` and the structure:

- Context
- Decision
- Alternatives considered
- Consequences

See [SPECIFICATION.md](SPECIFICATION.md) for ADR policy and required items.

## Project conventions

- Follow the rules in `.agents/.prompts/AGENT.md` and the workspace skills under `.agents/skills/`.
- Keep feature code inside `apps/*` and shared code inside `libs/*`.

## Useful Nx commands

- Run affected tasks: `npx nx affected:build`
- Generate new app: `npx nx g @nx/angular:app <name>`
- Generate library: `npx nx g @nx/angular:lib <name>`

## Contribution

1. Create an issue or a draft ADR for non-trivial architecture changes.
2. Open a topic branch and push a small, focused change.
3. Ensure tests and linters pass before a PR.

## Where to look next

- Project configuration: [apps/front-app/project.json](apps/front-app/project.json)
- Server configuration: [apps/server-app/project.json](apps/server-app/project.json)
- Specification: [SPECIFICATION.md](SPECIFICATION.md)
- Agent prompts: [.agents/.prompts/AGENT.md](.agents/.prompts/AGENT.md)

---

License: MIT

# AGENTS.md

## Project

- Template repo for Quasar apps. Root holds Task orchestration + Docker
  Swarm deploy; the real app lives in `apps/` (Quasar v2, Vue 3, Vite).
- `taskfiles/` is a git submodule; clone with `--recursive`.

## Setup

- Node 24 (`.nvmrc`); `apps` supports Node 20-28.
- `cp .env.example .env` (or `task env:init`).
- Root deps: `npm install` (lint tooling + Cypress; configures `.githooks`
  via `prepare`).
- App deps: `cd apps && npm install` (postinstall runs `quasar
  prepare`, generating `.quasar/tsconfig.json` used by `jsconfig.json`).
- Infra: Docker Swarm + external network `proxylampy` + host
  `quasar.traefik.me`; CI also deploys lampy 6.1.1.

## Commands

Root:

- `task --list`
- `task lint:all` (YAML, Markdown, GitHub Actions, docker compose)
- `task env:init` / `task env:validate`
- `task create:apps` (interactive scaffold)
- `task update:config` (patches `apps/quasar.config.js`
  `devServer.allowedHosts`)
- `task exec` (pull images, deploy stack, wait, list)
- `task shell` (shell in `www` container)

App (`cd apps`):

- `npm run lint` (ESLint flat config)
- `npm run format` (Prettier)
- `npm run dev` / `npm run build`
- `npm test` (placeholder, exits 0)

E2E (root):

- `npx cypress run`
- single spec: `npx cypress run --spec cypress/e2e/spec.cy.js`
- Cypress config loads `.env` into `config.env`.

## Structure

- `apps/src` Quasar app; `apps/quasar.config.js` dev server on port 9000.
- `cypress/` E2E tests.
- `.github/workflows/ci.yml`: lint job, then infra + Cypress job.

## Conventions

- Prettier: no semicolons, single quotes, 100-char width.
- Editor: format on save + ESLint `source.fixAll`.
- 2-space indentation.
- release-it requires `main` branch; `before:init` runs `task lint:all`.

## Gotchas

- `.quasar/` is generated and gitignored; run `npm install` in `apps`
  before IDE/typecheck.
- Root lint ignores `taskfiles` and `apps`; app lint is separate.
- `apps/node_modules` and `.env` are gitignored.
- Docker deploy uses Swarm labels; `docker compose config` warns labels
  apply only to Swarm.
- No unit tests; `npm test` is a no-op.

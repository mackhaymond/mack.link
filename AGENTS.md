# Agents Guide

The canonical dev / agent workflow guide for this repo (Claude Code, Codex,
Warp and Copilot all read this file). Humans: see also
[docs/DEVELOPMENT.md](./docs/DEVELOPMENT.md).

## Quick reference

```bash
npm install
cp apps/worker/.dev.vars.example apps/worker/.dev.vars   # once
npm run db:apply:local  # once, and after adding a migration
npm run dev             # worker :8787 + admin :5173, auth bypassed
npm run validate:local  # with dev running; must end with 0 failed
npm run lint && npm run build && npm test
```

- Worker: http://localhost:8787 (redirects, `/api/*`, SPA at `/admin`)
- Admin (Vite HMR): http://localhost:5173/admin/

Node 22 (`.nvmrc`). npm workspaces: `apps/*`, `packages/*`.

## Layout

```
apps/worker/     @mack-link/worker  Cloudflare Worker "mack-link" (wrangler.jsonc)
  src/routes.js          top-level dispatch: /, /api/*, /admin*, /{shortcode}
  src/routes/            routerApi.js, routesLinks.js, redirect.js, password.js, admin.js
  src/access.js          Cloudflare Access JWT verification
  src/auth.js            authenticateRequest / requireAuth + dev bypass
  src/migrations/        NNN_*.sql, applied by scripts/migrate.mjs
  test/                  vitest + @cloudflare/vitest-pool-workers
apps/admin/      @mack-link/admin   React 19 + Vite SPA, built to apps/admin/dist
packages/shared/ @mack-link/shared  TS types, endpoint constants, HTTP helpers (used by admin)
scripts/validate-deployment.js      endpoint checks for validate:local|prod
```

The admin SPA is **not** bundled into the Worker. `apps/worker/wrangler.jsonc`
binds `../admin/dist` as Static Assets (`ASSETS`) with
`run_worker_first: true`; `src/routes/admin.js` strips the `/admin` prefix
and forwards to `env.ASSETS.fetch()`.

## Scripts (root)

| Script | What it does |
|---|---|
| `dev` / `dev:ai` | Build, then run worker (8787) + admin Vite (5173) with auth bypass |
| `dev:worker`, `dev:admin` | Either half on its own |
| `build` | Build `@mack-link/shared` and the admin SPA |
| `deploy` | `build`, then `wrangler deploy` the worker |
| `test` | Worker vitest suite (needs `apps/admin/dist`, so build first) |
| `lint` | ESLint admin + worker |
| `validate:local` / `validate:prod` | `scripts/validate-deployment.js` against localhost / prod |
| `db:apply:local` / `db:apply:prod` | Run D1 migrations |
| `db:q:local` / `db:q:prod` | One-off SQL: `npm run db:q:local --sql="SELECT COUNT(*) FROM links"` |
| `db:reconcile:analytics:local` / `:prod` | Run `apps/worker/scripts/reconcile-analytics.sql` |
| `logs:tail` | `wrangler tail` on the deployed worker |
| `security:audit` | `npm audit --audit-level=moderate` |
| `clean` | Remove node_modules and build output |

Workspace-only scripts: `npm -w @mack-link/worker run test:watch`,
`npm -w @mack-link/admin run preview`.

## Auth

Production auth is handled by **Cloudflare Access** at the edge.
`/admin*` and `/api/*` are gated by a single Access app (Allow policy on
the owner's email, GitHub as the identity provider); the Worker just
verifies the `Cf-Access-Jwt-Assertion` header (`TEAM_DOMAIN` /
`POLICY_AUD` in `wrangler.jsonc`). There is no in-Worker OAuth, no
session cookie and no JWT secret. Links are scoped per user via
`owner_id` (the Access email). See [SECURITY.md](./SECURITY.md) for the
full boundary model.

## Dev auth (defense in depth)

Access can't run on localhost, so local dev always uses the bypass. It
requires **all three** of:
1. `AUTH_DISABLED=true` (`apps/worker/.dev.vars`)
2. `ENVIRONMENT=development` (`apps/worker/.dev.vars`)
3. request URL host is `localhost` / `127.0.0.1`

Production deployments never set `ENVIRONMENT`, so the bypass is
structurally impossible to enable in prod. Template:
`apps/worker/.dev.vars.example`. `npm run dev:admin` sets
`VITE_AUTH_DISABLED=true` so the SPA uses a mock identity instead of
`/cdn-cgi/access/get-identity`.

Sanity checks with `npm run dev` running:
- `curl -s http://localhost:8787/api/user` returns the mock user
  (`"login":"ai-dev"` unless overridden in `.dev.vars`).
- http://localhost:5173/admin/ lands on the dashboard with no redirect.
- If `/api/user` returns 401, `.dev.vars` is missing one of the two vars.

## Schema migrations

Use `npm run db:apply:local` (or `db:apply:prod`). It invokes the JS
migration runner (`apps/worker/scripts/migrate.mjs`) which tracks applied
migrations in a `migrations` table. New migrations live under
`apps/worker/src/migrations/NNN_*.sql`. The runner is idempotent. It is not
compatible with `wrangler d1 migrations`, and CI does not run it: apply
prod migrations by hand before merging code that needs them.

`apps/worker/src/schema.sql` is for **fresh installs only** and stays in
sync with the latest migration state.

## Before committing

- `npm run lint && npm run build && npm test` must pass. The husky
  pre-commit hook runs `npm run lint && npm test`.
- UI or routing changes: run `npm run dev`, check http://localhost:8787
  (homepage), http://localhost:8787/admin (SPA via the `ASSETS` binding)
  and http://localhost:5173/admin/, then `npm run validate:local`.
- Never commit `.dev.vars` or `.env*` files (all git-ignored).

## Deploy

Every push to `main` that passes CI deploys to production
(`.github/workflows/ci.yml` → `npm run deploy`). No staging, no PR
previews. Details: [docs/DEPLOYMENT.md](./docs/DEPLOYMENT.md).

## Safe operation in coding agents

- Long-running commands (e.g. `npm run dev`): describe the intent
  and what you will test first, wait for approval, then run.
- Use `npm run logs:tail` only when asked; it tails **production**.
- Commit in logical chunks; rebase over merge. Pushing to `main`
  deploys, so push only when a feature is complete and reviewed.
- Don't run `db:apply:prod`, `db:q:prod` or `deploy` without explicit
  approval.
- For headless / Playwright tests, run against `npm run dev` and open
  http://localhost:5173/admin/ — the dev bypass returns a mock user on the
  first localhost request; there is no login endpoint to call.
- Troubleshooting: free ports 8787 / 5173 if dev won't start; run
  `npm run build` if tests fail with a missing `apps/admin/dist`.

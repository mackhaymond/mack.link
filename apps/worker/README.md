# @mack-link/worker

The Cloudflare Worker (`mack-link`) behind link.mackhaymond.co: short-link
redirects, the `/api/*` REST API, the daily cleanup cron, and `/admin`
(served from `../admin/dist` via the Static Assets binding). Run tasks from
the repo root.

## Common tasks (from repo root)

- Dev server on :8787 (needs `apps/worker/.dev.vars`, see
  `.dev.vars.example`): `npm run dev:worker`, or `npm run dev` for
  worker + admin
- Tests: `npm run build && npm test` (or
  `npm -w @mack-link/worker run test:watch`)
- Lint: `npm run lint`
- D1 migrations: `npm run db:apply:local` / `npm run db:apply:prod`
- Deploy: `npm run deploy` (CI does this on `main`)
- Production logs: `npm run logs:tail`

## Notes

- Config lives in `wrangler.jsonc` (route, D1, rate limits, cron, Access
  vars). Its `assets.directory` (`../admin/dist`) is resolved relative to
  this directory, so the admin must be built before `wrangler dev`,
  `deploy` or the tests.
- `src/routes/admin.js` strips the `/admin` prefix and forwards to
  `env.ASSETS.fetch()`.
- Migrations: `src/migrations/NNN_*.sql`, applied by `scripts/migrate.mjs`;
  `src/schema.sql` is for fresh installs.

See [AGENTS.md](../../AGENTS.md) and [docs/DEPLOYMENT.md](../../docs/DEPLOYMENT.md).

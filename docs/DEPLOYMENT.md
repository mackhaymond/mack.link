# Deployment Guide 🚀

How link.mackhaymond.co is hosted, deployed and operated. For local
development see [DEVELOPMENT.md](./DEVELOPMENT.md).

## Hosting topology

Everything is one Cloudflare Worker, configured in
[`apps/worker/wrangler.jsonc`](../apps/worker/wrangler.jsonc). A deploy is
the source of truth for all of it except the Access app.

| Piece | Value |
|---|---|
| Worker | `mack-link` (`apps/worker/src/index.js`) |
| Route | `link.mackhaymond.co/*` on zone `mackhaymond.co` |
| `workers_dev` / `preview_urls` | `false` — no `*.workers.dev` or preview URLs that would sidestep Access |
| Admin SPA | Static Assets binding `ASSETS` → `apps/admin/dist` (`run_worker_first: true`, SPA fallback) |
| Database | D1 `mack-link`, binding `DB` |
| Rate limits | Native Rate-Limit bindings `RL_LINKS_CREATE` (10/min), `RL_LINKS_MUTATE` (30/min), `RL_LINKS_BULK` (10/min), `RL_PASSWORD_VERIFY` (10/min) |
| Cron | `0 3 * * *` — purge analytics older than `ANALYTICS_RETENTION_DAYS`, expired password sessions, expired links |
| Vars | `ALLOWED_ORIGINS`, `ANALYTICS_RETENTION_DAYS`, `TEAM_DOMAIN`, `POLICY_AUD` |
| Auth | Cloudflare Access app in front of `/admin*` and `/api/*` (dashboard, not in repo) |
| Observability | Workers Logs enabled, 10% head sampling |

The Worker has **no secrets**. Request routing:

- `/` → marketing homepage (rendered by the Worker)
- `/admin/*` → SPA from the `ASSETS` binding
- `/api/*` → REST API ([API.md](./API.md))
- `/{shortcode}` → redirect (password prompt / 403 / 410 as needed)

## Cloudflare Access

Access authenticates admins at the edge; the Worker only verifies the
`Cf-Access-Jwt-Assertion` header. In Zero Trust → Access → Applications:

- One self-hosted app covering `link.mackhaymond.co/admin` and
  `link.mackhaymond.co/api`, with an Allow policy for the owner's email
  (GitHub as the identity provider).
- `/api/password/verify` must stay public (Bypass) so anonymous visitors
  can unlock password-protected links.
- Copy the team domain and the app's Application Audience (AUD) tag into
  `TEAM_DOMAIN` and `POLICY_AUD` in `wrangler.jsonc`.

See [SECURITY.md](../SECURITY.md) for the full path-coverage table.

## CI/CD

GitHub Actions, Node version from `.nvmrc` (22):

- **`.github/workflows/ci.yml`** — on every push: `npm ci`, `npm run lint`,
  `npm run build`, `npm test`. On `main` only, a `deploy` job (GitHub
  Environment `production`) runs `npm run deploy` — builds the SPA and
  deploys the Worker script, assets, route and cron with the
  lockfile-pinned wrangler — then smoke-tests `/` and `/admin` (200 or 302
  to Access).
- **`.github/workflows/health.yml`** — daily at 02:00 UTC (and on manual
  dispatch): `npm run validate:prod`.

There is no staging environment and no PR preview. Pushing to `main` is
deploying to production.

### GitHub secrets

Repo → Settings → Secrets and variables → Actions:

| Secret | Value |
|---|---|
| `CLOUDFLARE_API_TOKEN` | API token with **Account › Workers Scripts: Edit**, **Zone › Workers Routes: Edit** (zones `mackhaymond.co` and `mackhaymond.com`) and **Account › D1: Edit** |
| `CLOUDFLARE_ACCOUNT_ID` | Cloudflare account ID |

That is the whole secret surface. Older secrets (`OAUTH_CLIENT_ID`,
`OAUTH_CLIENT_SECRET`, `JWT_SECRET`, `CF_WORKERS_SUBDOMAIN`) are unused and
can be deleted.

## Database migrations

CI does **not** migrate D1. Apply schema changes by hand before merging
code that depends on them:

```bash
npm run db:apply:prod     # runs apps/worker/scripts/migrate.mjs --remote
```

The runner applies `apps/worker/src/migrations/NNN_*.sql` in order and
records each in a `migrations` table, so re-running is safe. It is not
compatible with `wrangler d1 migrations`.

Other D1 helpers:

```bash
npm run db:q:prod --sql="SELECT COUNT(*) FROM links"
npm run db:reconcile:analytics:prod   # fix analytics counter drift
npm -w @mack-link/worker exec -- wrangler d1 export mack-link --remote --output=backup.sql
```

D1 read replication is an optional dashboard toggle (D1 → Settings); the
`/api/*` code path uses the Sessions API and works either way.

## Manual deploy

```bash
npx wrangler login        # or export CLOUDFLARE_API_TOKEN / CLOUDFLARE_ACCOUNT_ID
npm run deploy
npm run validate:prod
```

Rollback: `npm -w @mack-link/worker exec -- wrangler rollback`.

## First-time setup (new account or fork)

1. `npm install`, then `npx wrangler login`.
2. Create the database and put its ID in `d1_databases[0].database_id`:
   ```bash
   npm -w @mack-link/worker exec -- wrangler d1 create mack-link
   ```
3. Apply the schema: `npm run db:apply:prod`.
4. Edit `apps/worker/wrangler.jsonc` for your hostname: `routes`
   (pattern + `zone_name`), `ALLOWED_ORIGINS`. The zone must be on the
   same Cloudflare account; the Worker route needs a proxied DNS record
   for the hostname (e.g. `AAAA link → 100::`, proxied).
5. Create the Access app (above) and set `TEAM_DOMAIN` / `POLICY_AUD`.
6. `npm run deploy`, then `npm run validate:prod`.
7. For CI, add the two GitHub secrets.

Hard-coded production URLs also live in `apps/worker/src/cors.js`
(always-allowed origin) and the `validate:prod` script in `package.json`.

## Troubleshooting

- **Deploy fails with an auth error** — check the token has all three
  permissions above and `CLOUDFLARE_ACCOUNT_ID` is set.
- **Deploy fails on the route** — the token is missing Workers Routes: Edit
  on the zone, or the zone isn't on this account.
- **`/admin` or `/api/*` returns 401 from the Worker** — no valid Access
  JWT: check the Access app covers the path and `POLICY_AUD` matches.
- **Database errors** — confirm the D1 ID in `wrangler.jsonc` and run
  `npm run db:apply:prod`.
- **Live logs** — `npm run logs:tail`.

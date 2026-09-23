# 💻 Development Guide

Local development and contributing to Mack.link. Agents (and anyone who
wants the short version) should read [AGENTS.md](../AGENTS.md).

## 🛠️ Prerequisites

- **Node.js 22** (`.nvmrc`; `nvm use`)
- **Git**
- A Cloudflare account is only needed to deploy — local dev runs on
  Wrangler's local D1 and needs no login.

## 🚀 Quick Start

```bash
git clone https://github.com/mackhaymond/mack.link.git
cd mack.link
npm install                                             # all workspaces

cp apps/worker/.dev.vars.example apps/worker/.dev.vars  # dev auth bypass
npm run db:apply:local                                  # local D1 schema
npm run dev
```

`npm run dev` (alias `dev:ai`) builds `@mack-link/shared` and the admin
SPA, then starts:

- **Worker** at http://localhost:8787 — homepage, redirects, `/api/*`, and
  the built SPA at `/admin`
- **Admin** (Vite, HMR) at http://localhost:5173/admin/, calling the worker
  at `localhost:8787`

Cloudflare Access can't run on localhost, so dev always uses the auth
bypass: the worker returns a mock user when `AUTH_DISABLED=true`,
`ENVIRONMENT=development` (both from `.dev.vars`) and the request host is
localhost. The mock user can be customised with the optional
`AUTH_DISABLED_USER_*` vars in `.dev.vars`. See [SECURITY.md](../SECURITY.md).

### Check your setup

1. Open http://localhost:5173/admin/ — it should land on the dashboard.
2. Create a link, then visit `http://localhost:8787/<shortcode>`.
3. `npm run validate:local` should finish with 0 failed.

## 📁 Project Structure

```
mack.link/
├── apps/
│   ├── worker/                 # @mack-link/worker — Cloudflare Worker "mack-link"
│   │   ├── src/
│   │   │   ├── index.js        # fetch + scheduled (cron) entry point
│   │   │   ├── routes.js       # dispatch: /, /api/*, /admin*, /{shortcode}
│   │   │   ├── routes/         # routerApi, routesLinks, redirect, password, admin
│   │   │   ├── access.js       # Cloudflare Access JWT verification
│   │   │   ├── auth.js         # requireAuth + dev bypass
│   │   │   ├── db.js           # D1 helpers
│   │   │   ├── analytics.js    # click tracking & reporting
│   │   │   ├── migrations/     # NNN_*.sql
│   │   │   └── schema.sql      # fresh-install schema
│   │   ├── scripts/            # migrate.mjs, reconcile-analytics.sql
│   │   ├── test/               # vitest (workers pool)
│   │   ├── .dev.vars.example
│   │   └── wrangler.jsonc
│   └── admin/                  # @mack-link/admin — React 19 + Vite SPA
│       ├── src/
│       │   ├── components/
│       │   ├── hooks/          # React Query hooks
│       │   ├── services/       # API client, identity
│       │   └── App.jsx
│       ├── .env.example        # dev-only VITE_* vars
│       └── vite.config.js      # base: /admin/
├── packages/shared/            # @mack-link/shared — TS types & API contracts
├── scripts/validate-deployment.js
└── docs/
```

The worker serves `apps/admin/dist` through the Static Assets binding; it
does not bundle the SPA. `npm test` therefore needs a prior `npm run build`.

## 🔄 Commands

```bash
npm run dev              # worker + admin (auth bypass)
npm run dev:worker       # worker only (wrangler dev, :8787)
npm run dev:admin        # admin Vite only (:5173), pointed at :8787
npm run build            # shared + admin SPA
npm test                 # worker vitest suite
npm run lint             # ESLint admin + worker
npm run validate:local   # endpoint checks against localhost:8787
npm run db:apply:local   # apply D1 migrations locally
npm run db:q:local --sql="SELECT * FROM links LIMIT 5"
npm run security:audit
npm run clean
```

Per-workspace: `npm -w @mack-link/worker run test:watch`,
`npm -w @mack-link/admin run preview`.

### Environment

- `apps/worker/.dev.vars` — worker vars for `wrangler dev` (git-ignored;
  template `.dev.vars.example`).
- `apps/admin/.env.local` — only needed when running Vite by itself
  outside `npm run dev:admin`; see `apps/admin/.env.example`. Production
  builds need no `VITE_*` vars (API and short links are same-origin).

## 🎨 Workflow

- **Worker changes**: edit `apps/worker/src/`; `wrangler dev` reloads.
- **Admin changes**: edit `apps/admin/src/`; Vite HMR on :5173. The copy at
  :8787/admin only updates after `npm run build`.
- **Schema changes**: add `apps/worker/src/migrations/NNN_description.sql`,
  keep `apps/worker/src/schema.sql` in sync, run `npm run db:apply:local`.
  Production migrations are applied by hand (`npm run db:apply:prod`) —
  see [DEPLOYMENT.md](./DEPLOYMENT.md).

### Adding an API endpoint

1. Write the handler in `apps/worker/src/routes/`.
2. Dispatch it from `apps/worker/src/routes/routerApi.js` (after
   `requireAuth` unless it must be public) and add a test in
   `apps/worker/test/`.
3. Add a client method in `apps/admin/src/services/` and, if needed, a
   React Query hook in `apps/admin/src/hooks/`.

### Code style

- Worker: ES modules, async/await, structured logging via
  `src/logger.js`, correct HTTP status codes, never log secrets.
- Admin: functional components and hooks, React Query for server state,
  Tailwind CSS v4, icons from `lucide-react`, explicit loading/error states.
- Formatting and lint rules live in each workspace's `eslint.config.js`
  (and `apps/worker/.prettierrc`).

## 🧪 Testing

The husky pre-commit hook runs `npm run lint && npm test`. Before pushing:

```bash
npm run lint && npm run build && npm test
```

Manual checklist for UI / routing changes:

- [ ] Create, edit, archive and delete links
- [ ] Short links redirect; scheduled/expired links return 403/410
- [ ] Password-protected links prompt (try an incognito window) and
      accept only the right password
- [ ] Analytics charts and breakdowns update after a few clicks
- [ ] Mobile layout works
- [ ] http://localhost:8787/admin (built SPA via `ASSETS`) still loads

## 🐛 Debugging

- `/api/user` returns 401 locally → `.dev.vars` is missing
  `AUTH_DISABLED=true` or `ENVIRONMENT=development`.
- Ports busy → stop whatever holds 8787 / 5173.
- Tests fail to start → run `npm run build` so `apps/admin/dist` exists.
- CORS errors → the origin must be in `ALLOWED_ORIGINS` (localhost origins
  are allowed automatically in dev bypass).
- Production logs: `npm run logs:tail`.

## 🤝 Contributing

Issues and pull requests are welcome.

- **Bugs**: [open an issue](https://github.com/mackhaymond/mack.link/issues)
  with reproduction steps and screenshots or error messages.
- **Features**: check [FEATURE_IDEAS.md](./FEATURE_IDEAS.md) first, then
  open an issue with the `enhancement` label describing the use case.
  Discuss the approach before writing a lot of code.
- **Code**: fork, create a branch (`git checkout -b feat/my-change`), keep
  commits focused, make sure lint/build/test pass, and open a PR with a
  clear description. Update docs when behaviour changes.
- **Security issues**: don't open a public issue — see
  [SECURITY.md](../SECURITY.md).

Commit messages use conventional prefixes:

```
feat: add bulk link import

- Add CSV import to the admin panel
- Validate rows server-side
```

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`.

Licensed MIT — see [LICENSE](../LICENSE).

# Mack.link 🔗

A fast, personal URL shortener. A single Cloudflare Worker handles
redirects, the API and the React admin panel, with Cloudflare D1 for
storage and Cloudflare Access guarding the admin side.

✨ **[Live site](https://link.mackhaymond.co)** | 🔧 **[Admin Panel](https://link.mackhaymond.co/admin)** (owner only)

## ✨ Features

- 🚀 **Fast**: redirects served from Cloudflare's edge network
- 🔒 **Secure**: Cloudflare Access in front of the admin panel and API;
  password-protected links (PBKDF2); native rate limiting
- 🎨 **Admin panel**: React SPA with dark/light themes, search, bulk CSV
  import, QR codes and keyboard shortcuts
- 📊 **Analytics**: clicks, referrers, UTM parameters, device/browser/OS
  and country breakdowns, JSON export
- ⏰ **Scheduling**: links can activate and expire at set times
- 💰 **Cheap**: fits in Cloudflare's free tier

## 🏗️ Architecture

```
                 Visitors / admin
                        │
                        ▼
          ┌───────────────────────────┐
          │  Cloudflare edge          │
          │  Access: /admin*, /api/*  │
          └─────────────┬─────────────┘
                        ▼
┌──────────────────────────────────────────────────────┐
│           Cloudflare Worker "mack-link"              │
│                                                      │
│  /{shortcode}        /admin/*          /api/*        │
│  redirect +          React SPA from    REST API,     │
│  password prompt     Static Assets     verifies      │
│                      binding           Access JWT    │
└───────────────────────────┬──────────────────────────┘
                            ▼
              ┌──────────────────────────┐
              │  Cloudflare D1 (SQLite)  │
              │  links, analytics, users │
              └──────────────────────────┘
```

A daily cron trims old analytics and deletes expired links.

## 🔐 Security

- **Cloudflare Access** authenticates admins at the edge; the Worker
  verifies the `Cf-Access-Jwt-Assertion` JWT on every `/admin*` and
  `/api/*` request. The Worker has no admin sessions and no secrets.
- **Per-user data**: every link query is scoped to the signed-in user.
- **Password-protected links**: PBKDF2 (100k iterations, SHA-256).
- **Rate limits** on link creation, edits, bulk ops and password attempts.
- **Security headers**: HSTS, CSP, `X-Frame-Options: DENY` and friends.

Details in [SECURITY.md](./SECURITY.md).

## 🛠️ Technology Stack

- **Worker**: Cloudflare Workers (JavaScript), D1, Static Assets,
  Rate-Limit bindings, Cron Triggers
- **Auth**: Cloudflare Access (Zero Trust)
- **Admin**: React 19, Vite, Tailwind CSS v4, TanStack React Query,
  React Router, Chart.js, Lucide icons
- **Tooling**: npm workspaces, Wrangler, Vitest
  (`@cloudflare/vitest-pool-workers`), ESLint, GitHub Actions

## 📁 Project Structure

```
mack.link/
├── apps/
│   ├── worker/          # Cloudflare Worker (API, redirects, cron)
│   │   ├── src/
│   │   ├── scripts/     # D1 migration runner
│   │   ├── test/
│   │   └── wrangler.jsonc
│   └── admin/           # React admin SPA (served at /admin)
├── packages/
│   └── shared/          # Shared types and API contracts
├── scripts/             # validate-deployment.js
├── docs/                # Documentation
├── AGENTS.md            # Dev / agent workflow guide
└── SECURITY.md
```

## 🚀 Development

Requires Node.js 22 (`.nvmrc`).

```bash
npm install
cp apps/worker/.dev.vars.example apps/worker/.dev.vars
npm run db:apply:local
npm run dev
# Worker: http://localhost:8787
# Admin:  http://localhost:5173/admin/
```

Local dev uses a localhost-only auth bypass, so there's nothing to log in
to. Useful commands:

- `npm run dev` — worker + admin dev servers (auth bypassed)
- `npm run build` — build the shared package and admin SPA
- `npm test` — worker test suite (run `build` first)
- `npm run lint` — ESLint for admin and worker
- `npm run validate:local` / `validate:prod` — endpoint checks
- `npm run db:apply:local` / `db:apply:prod` — D1 migrations
- `npm run deploy` — build and deploy the Worker

Pushes to `main` deploy automatically via GitHub Actions.

## 📖 Documentation

- 🤖 [**AGENTS.md**](./AGENTS.md) — dev / agent workflow (start here)
- 🔧 [**Development Guide**](./docs/DEVELOPMENT.md) — local setup, testing, contributing
- 🚀 [**Deployment Guide**](./docs/DEPLOYMENT.md) — hosting, CI/CD, Access, first-time setup
- 📡 [**API Reference**](./docs/API.md)
- 📖 [**User Guide**](./docs/USER_GUIDE.md) — using the admin panel
- 🔐 [**Security**](./SECURITY.md)
- 💡 [**Feature Ideas**](./docs/FEATURE_IDEAS.md)

## 🤝 Contributing

Bug reports and PRs are welcome — see the
[Development Guide](./docs/DEVELOPMENT.md#-contributing).

## 📄 License

MIT — see [LICENSE](./LICENSE).

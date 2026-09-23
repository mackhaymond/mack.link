# @mack-link/admin

The React 19 + Vite admin SPA. It is built to `dist/` and served by the
Worker at `/admin` through the Static Assets binding (Vite `base: '/admin/'`).
Run tasks from the repo root.

## Common tasks (from repo root)

- Dev server (http://localhost:5173/admin/, pointed at the worker on
  :8787 with auth bypassed): `npm run dev:admin`, or `npm run dev` for
  worker + admin
- Build: `npm run build`
- Lint: `npm run lint` (or `npm -w @mack-link/admin run lint`)
- Preview a build: `npm -w @mack-link/admin run preview`

## Environment variables

Production builds need none: the SPA calls the API on its own origin and
derives the short-link host from `window.location`. Identity comes from
Cloudflare Access (`/cdn-cgi/access/get-identity`).

For dev, `npm run dev:admin` sets `VITE_API_BASE` and `VITE_AUTH_DISABLED`.
If you run Vite some other way, copy `.env.example` to `.env.local`
(git-ignored) and add `VITE_AUTH_DISABLED=true`.

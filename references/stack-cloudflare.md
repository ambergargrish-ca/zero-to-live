# Cloudflare stack: Pages, Functions, D1, R2

The preferred path: static files and server code in one Pages project, a SQLite database (D1) and object storage (R2), all on the free tier to start.

## Free plan limits that shape the design

Check the current numbers at https://developers.cloudflare.com/pages/platform/limits before relying on them.

| Limit | Value (Nov 2026) | Design consequence |
|---|---|---|
| Builds per month | 500 | Batch deploys (see `deploys.md`) |
| Concurrent builds | 1 per account | Two pushes queue; don't push twice for one change |
| Files per site | 20,000 | Don't ship test screenshots or source maps you don't need |
| File size | 25 MiB per asset | Large video or files go to R2 or a video service, not `dist/` |
| `_headers` | 100 rules, 2,000 characters per header | Keep CSP compact; generate the file |
| `_routes.json` | 100 rules (include + exclude) | Exclude asset folders with wildcards, not file by file |

Function requests count against the Workers request quota, so keep static files off Functions with `_routes.json`.

## Project layout

```
functions/api/[[path]].js     catch-all: export onRequest = ctx => handle(ctx) from server/
server/                       router, auth, schema, handlers (bundled into the Function, not served)
dist/                         build output (Build output directory)
dist/_headers                 security headers
dist/_redirects               redirects
dist/_routes.json             which paths run Functions
```

Pages settings: Build command `bash scripts/build.sh` (or your build), Build output directory `dist`, production branch `main`.

## Bindings

Set in the Pages project under Settings, Bindings (separately for Production and Preview):

| Binding | Type | Used as |
|---|---|---|
| `DB` | D1 database | `env.DB.prepare("SELECT ... WHERE id = ?").bind(id).first()` |
| `FILES` | R2 bucket | `env.FILES.put(key, body, { httpMetadata })`, `env.FILES.get(key)` |
| `SITE_URL` | Variable | Absolute URLs in emails and redirects |
| `ADMIN_EMAILS` | Variable | Bootstrap admins (only after their email is confirmed) |
| API keys | **Secret** (encrypted) | Never a plain variable, never in the repo |

Locally, `wrangler pages dev dist --d1 DB --r2 FILES --binding DEV_MODE=1` gives a throwaway database and bucket under `.wrangler/state`. `scripts/serve_local.sh` wraps this.

## D1

- Create tables with `CREATE TABLE IF NOT EXISTS` on first request, or with `wrangler d1 migrations`. Pick one and keep it.
- Always bind values (`?`). Never build SQL with template strings from request data.
- Add an index for every column used in `WHERE`, `JOIN` or `ORDER BY`.
- Use `env.DB.batch([...])` for multi-statement writes that must succeed together.
- For "reserve a limited resource" flows (seats, stock), count and insert in one guarded statement and cap how many pending holds one account can have, so one user cannot exhaust capacity with unpaid holds.
- Export regularly: `wrangler d1 export <db> --remote --output backup.sql`. D1 also offers point-in-time restore (Time Travel); know how to use it before you need it.

## R2

- Keep the bucket private. Serve files through a Function that checks permission, then streams `env.FILES.get(key)`.
- Check the file type by its first bytes (magic numbers), not the name or the `Content-Type` header, and cap size before writing.
- Use lifecycle rules to delete temporary files (recordings, exports) automatically.
- R2 requires a payment method on the account even on the free tier.

## `_headers`

Generate it from one source of truth in the build so headers never drift. See `templates/_headers` for a starting point: strict CSP without `unsafe-eval` or inline scripts, HSTS, `nosniff`, strict referrer policy, permissions policy, `frame-ancestors 'none'`. Add `X-Robots-Tag: noindex` for `https://:project.pages.dev/*` so preview URLs stay out of search.

**One rule per path.** Write each path line (`/*`, `/app/*`) once and put every header for it under that one rule. In the case study a second `/*` rule, added later for `Link` and `Vary` headers, replaced the first one, and public pages silently stopped sending HSTS, the CSP and `X-Frame-Options`. It had already happened once with a repeated `/app/*` rule. A check that the header names appear somewhere in the file passes either way, so:

- Have the generator merge extra headers into the existing rule and refuse to write a repeated path (`assert` on duplicates). `scripts/compliance_check.py` fails on a repeated path.
- Anything that appends to `dist/_headers` in a build step (a noindex header on dev builds, say) adds its line inside the existing rule, never a new rule for the same path. See the dev build snippet in `deploys.md`.
- Confirm on the live site, not in the file: `scripts/post_deploy_check.py` checks the response headers of key pages after every deploy.

**Functions do not get `_headers`.** Headers from `_headers` apply to static files only. A page a Function draws itself (a record added in an admin screen, served when the static lookup is a 404) gets none of them, so set the security headers on that response too. A simple way that never drifts: copy `Content-Security-Policy`, `Strict-Transport-Security` and `X-Frame-Options` from the static 404 response that `next()` returned.

## `_routes.json`

Without it, every request (images, CSS) invokes your Function. `scripts/make_routes.py` writes:

```json
{ "version": 1, "include": ["/*"], "exclude": ["/assets/*", "/favicon.ico", "/robots.txt", "/sitemap.xml"] }
```

## Secrets and environments

- Production and Preview have separate variables and secrets. Previews must never hold live payment keys.
- Development flags (`DEV_MODE`, test-only bypasses) must be honoured only when `DEV_MODE` is set, and `DEV_MODE` must never be set in Production. Add a startup assertion that refuses to run with a dev flag on a production hostname.

## Rate limiting

- In code: a small per-IP counter in memory per isolate (cheap, approximate) for all API routes, plus stricter limits on sign in, password reset and code entry.
- At the edge: one free-plan rate limiting rule on `/api/*`, excluding payment webhooks.

## Custom domain

Add the domain in the Pages project, Custom domains. If DNS is elsewhere, move nameservers to Cloudflare first. Keep the old host running until the new domain serves the verified build, then remove it.

When the old site ran on a CMS, redirect its stock addresses too, with and without a trailing slash, even if you never linked them: `/contact`, `/contact-us`, `/about-us` and the like are still in search results and old emails. Check your 404 log after launch for more.

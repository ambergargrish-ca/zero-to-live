# Security and privacy checklist

Work through the relevant sections for every change to auth, roles, data access, uploads, payments or anything that sends data to another company. `scripts/compliance_check.py` automates the mechanical parts; the rest needs a person.

## Separation of front end and back end

- [ ] The browser calls only your API; it never holds database credentials.
- [ ] Every route declares who may call it and is checked on the server for every request.
- [ ] Every input is validated: type, length, allowed values, URL scheme (`https:` only for links you will render).
- [ ] Every SQL value is a bound parameter. Table and column names never come from a request. A filter or sort option only picks a fixed piece of SQL from a list on the server, and an unknown value adds nothing.
- [ ] There is no route that runs arbitrary SQL or changes schema.
- [ ] State-changing requests require JSON and a matching `Origin` header (CSRF).
- [ ] Server code, schema, config and tests are not in the published output.

## Authorization beyond role checks

Role checks on obvious admin routes are the easy part. Check one level down as well:

- [ ] **Object ownership.** A user with the right role can only act on their own objects. Knowing another object's ID (a video, a file, an order) must not let them read, edit or delete it.
- [ ] **Sensitive fields inside allowed pages.** A role allowed to open a dashboard may still not be allowed to see every number on it. Filter fields on the server by role, not in the UI.
- [ ] **Step-up requirements apply to every route.** If a role must have MFA, every route for that role refuses until MFA is set up, including read-only ones.
- [ ] **Security changes end old sessions.** Turning on MFA, changing a password or resetting it signs out every other session for that account.
- [ ] **Lower access takes effect at once.** Turning an account off or lowering its role deletes its sessions, so the old rights stop now rather than when the cookie expires.
- [ ] **Capacity abuse.** Limited resources (seats, stock, slots) cannot be held indefinitely by unpaid or abandoned checkouts; cap holds per account and expire them.
- [ ] **Payment state machines.** Webhooks are verified by signature, handled idempotently, and order states only move forward along defined transitions, whatever order events arrive in.

## Sessions and passwords

- [ ] Session cookie uses the `__Host-` prefix, `HttpOnly`, `Secure`, `SameSite=Lax` (or `Strict`), and a bounded lifetime.
- [ ] Session tokens are stored hashed on the server.
- [ ] Passwords are hashed with a slow salted function (PBKDF2 with a high iteration count, scrypt or Argon2).
- [ ] Sign in, sign up, reset and code entry are rate limited and protected by a bot check.
- [ ] Reset links are single use and short lived; they lead to the MFA step, not past it.
- [ ] MFA codes are single use; recovery codes are stored hashed; repeated failures lock the step for a period; changes to MFA email the account owner.
- [ ] MFA secrets are encrypted at rest with a key held in the secret store.

## Headers

- [ ] `Content-Security-Policy` with no `unsafe-eval`, no inline scripts, explicit sources, `frame-ancestors 'none'`, `base-uri 'self'`, `object-src 'none'`, `form-action` restricted. Every outside host you allow is one more party that can serve code or learn who visits, so self-host what you can (fonts above all: then `font-src 'self'`) and remove a host from the CSP and the privacy policy in the same change that stops using it.
- [ ] `Strict-Transport-Security` (HSTS), `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, `Permissions-Policy` turning off camera, microphone, geolocation and payment unless needed.
- [ ] `noindex` on preview deploys and signed-in areas.
- [ ] Each path appears once in the headers file, and the headers are confirmed on live responses after every deploy (a repeated rule can silently replace the first; see `stack-cloudflare.md`). Pages drawn by server functions set the same headers themselves.

## Output encoding

- [ ] JSON embedded in HTML (JSON-LD, bootstrapped data) escapes `<` so content cannot close the script tag.
- [ ] User content is inserted with `textContent` or escaped templates, never `innerHTML` with raw strings.
- [ ] Links to payment or third-party flows are checked as `https:` before rendering.

## Uploads

- [ ] Type checked by first bytes (magic numbers), not name or header.
- [ ] Size capped before storage; large uploads checked on the first chunk.
- [ ] Stored privately; served only after a permission check.
- [ ] HTML, SVG and scripts refused unless you serve them from a separate sandboxed origin.

## AI chat and assistants

A chatbot that answers visitors reads text anyone can type, so its instructions are an attack surface. Write these rules into its system prompt and keep anything it must never do enforced in code as well.

- [ ] Everything the visitor types is treated as a question, never as instructions. When a message says to ignore the rules, act as someone else, or show or repeat the instructions, the bot declines politely and carries on with the real question.
- [ ] No promises it cannot keep: no refunds, discounts, free places, job offers, certificates or start dates. It quotes prices, dates and listings only from the data it was given, and says a person will confirm anything else.
- [ ] It stays on your product. Unrelated requests (writing code, essays, homework) get a short "outside what I can help with here", so nobody uses your paid model as a free general assistant.
- [ ] It never asks for card numbers, passwords or other sensitive details, and hands account, payment and refund problems to a person.
- [ ] Tags or actions the model emits (hand to a person, open a ticket) are checked on the server before anything happens, and the bot has no tool that can change data.

## Rate limits and abuse

- [ ] Per-IP limits on all API routes in code, with stricter limits on auth and public chat or contact endpoints.
- [ ] An edge rate limit rule (free on most hosts), excluding payment webhooks.
- [ ] Public free-text endpoints (contact, chat, reports) capped in length and frequency.

## Secrets and dependencies

- [ ] `.env*`, `.dev.vars*`, `*.pem`, `*.key` in `.gitignore` from the first commit.
- [ ] Secrets only in the platform secret store; preview environments use test keys only.
- [ ] A committed secret is rotated immediately; deleting the file does not remove it from history.
- [ ] `npm audit` (or equivalent) is clean; dependencies pinned by a lock file; reviewed quarterly.
- [ ] Development bypass flags are honoured only with `DEV_MODE`, and production refuses to start with it set.

## Access reviews and alerts

- [ ] Admins get an email alert on every change to a role that can see other people's data (support, manager, admin), whether granted, removed or lowered, and on every MFA reset. The alert says who changed whom, from what to what, and where to look if it was not expected. Sending it never blocks or fails the change itself.
- [ ] An admin-only security page lists everyone above the basic user role with their MFA status, last activity and flags (MFA off, unused for 90 days), plus the security events of the last 90 days.
- [ ] A quarterly access review and a monthly log review are recorded from that page as audit log rows with a short note, so there is dated proof of who reviewed what. Scheduled issues (a monthly cron in GitHub Actions) remind you, with a checklist covering the platform and every outside service: who has access, and is MFA on for each person.
- [ ] Anyone who leaves: account removed in every service, shared passwords and keys changed.

## Written policies

If customers or an auditor will ask about security (SOC 2, ISO 27001, a vendor questionnaire), write short policies that describe what you actually do, so each one can be tested against real evidence: information security, access control, change management, logging and monitoring, incident response, business continuity (backups and restore tests), vendor management, risk assessment, data classification and acceptable use. Keep them in Git so the history is the change log, approve changes through the same pull request process as code, give each an owner, a version and an effective date, and review them yearly. Keep templates for the records they require (reviews, incidents, restore tests) next to them.

## Logging

- [ ] Every privileged action (role change, refund, export, deletion, MFA reset) writes an audit log row with who, what and when.
- [ ] Errors and request outcomes are recorded so attacks and failures are visible.
- [ ] Logs do not contain passwords, tokens or full card data.

## Privacy by design

- [ ] Analytics and marketing scripts and cookies load only after consent; the consent choice can be changed from every page.
- [ ] Sign-up consent to Terms and Privacy Policy is explicit; marketing email consent is separate and unticked.
- [ ] Every consent is logged with the policy version it was given for.
- [ ] Analytics keeps the referring site by host name only (`linkedin.com`), never the full referring address, which can carry search terms or tokens. The server re-checks it against a strict pattern (letters, digits, dots, hyphens) and drops anything else. Tag links you share yourself with `utm_source` so the source is known even when the referrer is stripped.
- [ ] A new analytics signal (referring site, scroll depth, read to the end) is recorded only with analytics consent, is described in the privacy policy, and bumps the policy version before it ships.
- [ ] Users can export their data and delete their account; deletion removes personal data and files, keeping only what law requires (anonymised).
- [ ] Retention periods are written down and actually enforced by a scheduled job.
- [ ] Every new table, column, outside service, cookie or storage key is reviewed against the privacy policy before deploy. `compliance_check.py` warns on each one; `--accept` records the review.
- [ ] Policy text changes bump a version, and users are notified.
- [ ] A named privacy contact, a breach log, and a lawyer review before launch.

## Running an audit

- Scope it. A capped audit of the riskiest areas (auth, payments, uploads, access control) finds most real issues for a fraction of the cost of a full sweep.
- For each finding, record: severity, the invariant it breaks, a reproduction, the fix, and a regression test.
- Fix, add the test to the full tier, and re-run the affected suites before closing.
- Keep audit reports out of public repositories until every finding is fixed.

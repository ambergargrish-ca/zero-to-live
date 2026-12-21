# Testing

Two tiers. The quick tier runs on every change and takes seconds to a few minutes. The full tier runs once per deploy batch and can take as long as it needs.

## Why tiers

Running every suite after a one-line copy change wastes time and, when an AI agent is doing the work, burns a lot of tokens on output nobody reads. Running nothing ships regressions. The answer is to run what the change can break, then everything before it goes live.

## Measure what checks cost and catch

Tiering is only worth it if it saves more than it misses. Every run of the quick tier, the full tier and the post-deploy check, and every deploy and rollback, appends one line to `.deploy/telemetry.jsonl` (local only, never sent anywhere): which tier, minutes taken, checks passed and failed, files changed, and optionally AI tokens and cost.

```bash
python3 scripts/telemetry.py report            # last 30 days
```

The report shows, per tier: runs, minutes, problems caught and minutes per catch; deploys, rollbacks and the change failure rate (deploys that failed the post-deploy check); and an estimate of the minutes the quick tier saved versus running the full tier on every change.

**Adding AI cost.** Scripts can't see what an agent spent, so add it yourself: set `ZTL_TOKENS` and `ZTL_COST_USD` before a run, or log a session total afterwards with `python3 scripts/telemetry.py log --event agent --tokens 180000 --cost 1.25`. In Claude Code, `/cost` shows a session's spend, and turning on its OpenTelemetry export (`CLAUDE_CODE_ENABLE_TELEMETRY=1`) emits `claude_code.token.usage` and `claude_code.cost.usage` for team dashboards. The report then shows cost per deploy and cost per problem caught before deploy.

Read it monthly. A quick tier that never catches anything is mapped too narrowly; a full tier that catches what the quick tier should have is a missing mapping; a rising change failure rate means a pre-deploy gate is missing.

## Quick tier: every change

`scripts/quick_check.py` reads the diff (`git diff --name-only` against the last deployed commit, or `HEAD` plus uncommitted changes) and runs only the commands whose patterns match. Configure the mapping in `checks.json`:

```json
{
  "always": ["python3 scripts/compliance_check.py"],
  "map": [
    { "paths": ["data/**", "build.py", "assets/**"], "run": ["python3 build.py", "python3 tests/site.py --pages changed"] },
    { "paths": ["server/auth*.js"], "run": ["python3 tests/auth_e2e.py"], "server": true },
    { "paths": ["server/payments*.js"], "run": ["python3 tests/payments_e2e.py"], "server": true }
  ]
}
```

Rules:
- `always` covers the compliance and security check. It is fast; never skip it.
- A path that matches nothing runs only `always`. If that happens for a code file, add a mapping.
- `"server": true` starts the local server with a fresh database first.
- Smoke-test layout at three sizes (390, 768, 1440) only when CSS or layout changed.

## Full tier: before each deploy batch

`scripts/run_suite.py` runs every suite in `checks.json` under `"full"`, each against a fresh local database, and writes `tests/eval/report.md` with pass counts, times and the first failures. Exit code 0 only when everything passes. `deploy_batch.sh` reads that report's timestamp and commit and refuses to deploy if it is older than the last change.

A good full tier for a site with accounts and payments:

| Suite | Covers |
|---|---|
| Compliance | Secrets, CSP, headers, SQL safety, privacy drift |
| Site | Every public page at phone, tablet and desktop: links, titles, meta, alt text, no console errors, no horizontal scroll, forms intercepted |
| Accessibility | axe-core on every page; Lighthouse Accessibility 100 |
| Auth | Sign up, confirm, sign in, reset, MFA, session invalidation |
| Roles | Every route called as every role; each must allow or refuse correctly |
| Payments | Checkout with test keys, webhook signature check, duplicate and out-of-order webhooks, refunds |
| Uploads | Allowed types pass; renamed scripts and HTML are refused; size caps |
| Screens | 16 sizes from 320 to 2560 px, every element measured |
| Lighthouse | Key pages on mobile against targets |

## Writing suites that stay useful

- **Playwright** (Python or Node) for browser journeys. Block outside fonts and images in one run to prove fallbacks work.
- **Intercept form posts** so tests never send real emails or submissions.
- **One `check(suite, id, name, ok, detail)` helper** that prints `PASS`/`FAIL` lines in a fixed format, so the runner can count them.
- **Fresh database per suite.** Shared state between suites hides bugs and creates flaky ones.
- **Link checks know your server routes.** A link to a path served by a server function (`/blog`) has no static file. Accept a link when a static file or a function route serves it, or the checker fails on valid links and people learn to ignore it.
- **Widgets that float on purpose.** Turn off elements that float over content by design (a chat greeting) in layout and overlap checks, for example by setting their once-per-visit flag in an init script, and test their timing and behaviour in their own suite.
- **Run changed SQL, not just the code around it.** A syntax check on the server code passes a query with a missing comma or a misspelled column, because the query is only text to it. Before release, run each changed query (or `EXPLAIN` on it, which needs no data) against a local database built from the real migrations. When a filter or sort adds to the query, run it once for each option. The quick tier needs this for every file that holds queries, because an admin screen can break while every public page still looks fine.
- **Test the refusal, not just the success.** For every privileged action, assert that the wrong role, a signed-out user and another user's object all get 401, 403 or 404.
- **Docs that must follow the code get a check.** When staff how-to guides (or an in-app help assistant) must cover every admin screen, keep the guides in one data file with an audience per guide (support, manager, admin) and steps that say where to go (tab, then section, then button). A quick tier check reads the list of admin tabs from the code and fails when one has no guide, or a guide has no steps or audience. Generate the readable guide document from the same file in the build, and write the rule in the project's agent instructions so the guide lands in the same change as the screen.
- **Check generated content at phone widths before it is committed.** When people or an agent write content that the site turns into layouts (articles with diagrams, stat figures, comparison tables), render each draft with the site's own renderer and page template, open it at 320, 360, 390, 430, 768 and 1280px, and fail on any element inside the content whose `scrollWidth` is wider than its box or whose right edge passes the screen, not only when the whole page scrolls sideways. Save a phone width screenshot of each diagram for a quick look. Give writers limits the layouts can hold (short figures such as `1.2M` rather than `1,200,000`, 3 to 6 workflow stages with short titles, 4 comparison columns or fewer) and have the writing instructions run the check on every draft.
- **Test bindings for local only.** Flags such as `LIMITS_OFF_FOR_TESTS` must be read only when `DEV_MODE` is set. Add a test that they are ignored without it.

## UAT

Before a launch or a major feature, walk the real journeys on a phone against a preview deploy: find a page, fill a form, sign up, pay with a test card, receive the email, sign out. Write them down as numbered steps so anyone can repeat them.

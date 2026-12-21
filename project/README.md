# Project management view

How the case-study platform behind this skill was planned and delivered, as a product backlog: epics, features, user stories, sub-tasks and bugs.

The platform went from a static launch site to a full learning and careers platform (accounts, dashboards, learning portal, payments, job board, support, blog) in **11 days and 133 commits** (Nov 5 to 15, 2026), with Claude doing most of the engineering and a product owner setting scope, priorities and release gates.

| | Count |
|---|---|
| Epics | 14 |
| Features | 25 |
| User stories | 88 |
| Sub-tasks | 264 |
| Bugs found and fixed | 52 |
| Automated checks passing before release | 1,298 |

## Files

| File | What it is |
|---|---|
| [BACKLOG.md](BACKLOG.md) | Every epic, feature and story with acceptance criteria, sub-tasks and the bugs found under it |
| [BUGS.md](BUGS.md) | Bug log: severity, type, who found it, root cause, fix and what now prevents it |
| [backlog.csv](backlog.csv) | The same backlog as a CSV you can import into Jira (or Linear, Azure Boards, GitHub Projects) |

## Hierarchy

```mermaid
flowchart LR
  E[Epic<br/>business outcome] --> F[Feature<br/>capability]
  F --> S[User story<br/>As a ... I want ... so that ...]
  S --> T[Sub-task<br/>engineering step]
  S -. found during .-> B[Bug<br/>root cause + prevention]
```

Each story has acceptance criteria written as checks, so "done" means the criteria pass, not that code exists.

## Delivery timeline

| Day | Milestone | Epics |
|---|---|---|
| Nov 5 | Launch site live: 9 pages, lead capture | E01 |
| Nov 6 | Design system, SEO and AI-engine readiness, pen test and hardening, move to Cloudflare, learning platform foundation, sign in | E02, E03, E04, E05, E06, E12 |
| Nov 7 | Checkout, tax and local currency, certificates, roles, notifications, help and support, portal dark theme | E05, E06, E07, E09 |
| Nov 9 | Responsive audit (16 screen sizes), job board, search, insights dashboard | E08, E09, E11 |
| Nov 10 | Career profiles, applicant tracking, consent and policies, evaluation kit, two-step sign in, recordings on free storage | E05, E06, E08, E10, E11 |
| Nov 11 | Performance round, two security audits, retention and data export, blog with approval badges, wider sharing and exact-time publishing, account menu on public pages, zero-to-live skill | E05, E09, E10, E12, E13, E14 |
| Nov 12 | Sitemap leaves out noindex pages, a share image per article, richer blog articles (photos, walkthroughs, quick checks, checklists, site-drawn diagrams, branded covers), covers on shared link cards, blog result in the scheduled job log, cover images in the RSS feed, SOC 2 controls (dev environment, release gate, security page with access and log reviews, staff access alerts, ten written policies) | E03, E04, E05, E09, E10 |
| Nov 13 | Help chat greeting and new-message count, live chat only in staffed hours, home animation fits its grid, link check knows server routes, blog analytics with referring site by name only | E02, E09, E11 |
| Nov 14 | Blog analytics fits phones, readable cookie banner in the app, brand kit and a rebrand of site, emails, certificates and covers, moving header logo that stops after one round | E02, E09, E10 |
| Nov 15 | Release gate goes live with a time-boxed single approver exception, replaced team photo served under new file names | E04 |
| Nov 18 | Skill gains a post-deploy health check with one-command rollback and a cost and catch log, from reader feedback | E14 |
| Nov 20 | Fonts served from the site itself, honest speed and error numbers from visitors, old CMS addresses redirected, release gate stops only for failed tests and logs every other skipped step | E04, E13 |
| Nov 25 | Security headers restored on public pages after a repeated header rule dropped them | E04 |
| Nov 26 | Posts publish on time from the host's own cron with a visit safety net, admins emailed when a share is turned down | E09 |
| Nov 28 | New courses added in the admin go live with a page and sitemap entry without a rebuild, grouped admin sections, staff how-to guides by role with a coverage check | E06, E09 |
| Nov 29 | Moving logo link named by its hidden text (WCAG 2.5.3), announcement bar and sign in panel named as regions | E02 |
| Dec 1 | Admin on phones shows which sections have something waiting, blog diagrams and figures fit phones, every draft checked at six widths before commit | E06, E09 |
| Dec 3 | Portal home screen app starts below a solid iPhone status bar | E02 |
| Dec 5 | Help chatbot treats visitor text as questions, makes no promises and stays on topic | E09 |
| Dec 16 | Admin user list shows what each person does on the site, with a filter by group | E05 |

## How the work was run

- **Definition of done before code.** Lighthouse targets, screen sizes and privacy rules were agreed per epic, then written as acceptance criteria.
- **Phase gates.** Launch site, then accounts, then money, then everything else. Each phase passed the full suite before the next started.
- **Batched releases.** Changes were held and deployed in batches against a monthly build budget, with the builds left stated before each deploy.
- **Tiered testing.** Quick checks on every change, the full suite once per batch. See [references/testing.md](../references/testing.md).
- **Every bug gets a guard.** A fix isn't closed until something (a test, a compliance rule, a runbook step) stops it recurring.

## Import into Jira

1. In Jira, go to **Settings, System, External system import, CSV** (or a project's **Import issues**).
2. Upload `backlog.csv` and map the columns: `Issue Id` to Issue Id, `Parent Id` to Parent, and the rest by name.
3. Sub-tasks attach to their story, and stories and bugs attach to their epic, through `Parent Id`.

## Notes on this reconstruction

The backlog was reconstructed after delivery from the commit history and build records, so it shows what was actually built rather than an up-front plan. Story points are deliberately omitted rather than invented. Customer data, vendor account details, credentials, pricing and the names of individuals are left out, and every bug listed here has been fixed.

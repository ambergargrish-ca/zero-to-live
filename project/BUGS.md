# Bug log

52 bugs found during the build, all fixed. Each one records the root cause and what now stops it coming back.

## Summary

| Severity | Count |
|---|---|
| High | 6 |
| Medium | 26 |
| Low | 20 |

| Type | Count |
|---|---|
| Security | 15 |
| Functional | 14 |
| UI | 9 |
| Accessibility | 4 |
| Operational | 4 |
| Performance | 2 |
| Test | 2 |
| Process | 1 |
| SEO | 1 |

| Found by | Count |
|---|---|
| Security audit | 7 |
| Pen test | 5 |
| Product owner review | 8 |
| Lighthouse | 3 |
| UAT on phone | 3 |
| Live smoke test | 2 |
| Test run | 3 |
| Product owner on phone | 2 |
| Header check | 2 |
| Responsive audit | 1 |
| Feature test | 1 |
| UAT | 1 |
| UAT on iPhone | 2 |
| Product owner sign-up test | 1 |
| Product owner | 1 |
| Audit | 1 |
| Setup review | 1 |
| Usage review | 1 |
| Search Console | 1 |
| Release check | 1 |
| Integration setup | 1 |
| Admin use | 2 |
| Design review | 1 |
| Rebrand review | 1 |

**Pattern worth noting:** most security findings came from scheduled tests (pen test, audits), most UI bugs from real-phone UAT. Automated suites catch regressions; humans on real devices catch what nobody thought to test.

## All bugs

| ID | Bug | Severity | Type | Story | Found by | Fixed |
|---|---|---|---|---|---|---|
| B01 | Invisible overlays blocked taps; swipe and anchor links misbehaved on phones | High | Functional | S002 | UAT on phone | Nov 6 |
| B07 | Sign up failed when the confirmation email couldn't be sent | High | Functional | S021 | Live smoke test | Nov 6 |
| B09 | Sign in showed 'Database not connected' after first deploy | High | Operational | S016 | Live smoke test | Nov 6 |
| B12 | Portal pages lost their security headers | High | Security | S016 | Header check | Nov 9 |
| B15 | Job applications admin route replaced the instructor applications route | High | Functional | S038 | Feature test | Nov 10 |
| B46 | Public pages lost their security headers again | High | Security | S016 | Header check | Nov 25 |
| B02 | JSON-LD could be broken out of by content containing '</' | Medium | Security | S013 | Pen test | Nov 6 |
| B03 | Inline scripts forced a weak Content Security Policy | Medium | Security | S049 | Pen test | Nov 6 |
| B04 | Build config files were publicly downloadable | Medium | Security | S049 | Pen test | Nov 6 |
| B08 | Returning visitors kept stale CSS and JS after releases | Medium | Functional | S019 | Product owner on phone | Nov 6 to 7 |
| B10 | Notification panel overflowed phone screens | Medium | UI | S029 | UAT on phone | Nov 7 |
| B13 | Tablet navigation wrapped to two lines; portal tabs and hero card overflowed; small tap targets | Medium | UI | S047 | Responsive audit | Nov 9 to 10 |
| B14 | Help chatbot quoted wrong start dates and schedules | Medium | Functional | S039 | Product owner review | Nov 9 |
| B17 | Career profile dates overflowed on iPhone; school years missed | Medium | UI | S037 | UAT on iPhone | Nov 10 |
| B18 | Short password showed 'Password is required' instead of 'too short' | Medium | Functional | S022 | Product owner sign-up test | Nov 10 |
| B19 | Turning on two-step sign in didn't end sessions opened with only a password | Medium | Security | S023 | Security audit | Nov 11 |
| B20 | One account could hold every seat with unpaid checkouts | Medium | Security | S031 | Security audit | Nov 11 |
| B26 | Home page blocked the main thread for over 1 second | Medium | Performance | S051 | Lighthouse | Nov 11 |
| B27 | Sign in page jumped on phones | Medium | Performance | S051 | Lighthouse | Nov 11 |
| B28 | Accessibility score 96: duplicate image labels and crowded footer links | Medium | Accessibility | S051 | Lighthouse | Nov 11 |
| B29 | Blank flash and outlined box on every page change | Medium | UI | S009 | Product owner (screen recording) | Nov 11 |
| B32 | An unscoped audit fanned out to 13 agents and exhausted the usage limit | Medium | Process | S048 | Usage review | Nov 11 |
| B33 | Sitemap listed a page marked noindex | Medium | SEO | S011 | Search Console | Nov 12 |
| B34 | Account menu did not reach browsers after release | Medium | Functional | S055 | Release check | Nov 11 |
| B36 | A rewritten draft file kept the old publish time | Medium | Functional | S060 | Product owner review | Nov 12 |
| B39 | Portal cookie banner's Accept all button had no readable label | Medium | Accessibility | S042 | Product owner review | Nov 14 |
| B42 | Certificate PDF metadata pointed at the wrong object after images were added | Medium | Functional | S069 | Rebrand review | Nov 14 |
| B47 | A scheduled post was skipped when the CI scheduler did not run | Medium | Operational | S059 | Product owner review | Nov 26 |
| B49 | Moving logo link's name did not match its visible words | Medium | Accessibility | S070 | Test run | Nov 29 |
| B50 | Blog workflow diagrams squeezed and stat figures overflowed on phones | Medium | UI | S087 | Product owner on phone | Dec 1 |
| B51 | Portal top row hidden and blurred under the iPhone status bar in the home screen app | Medium | UI | S007 | UAT on iPhone | Dec 3 |
| B52 | Admin user list failed after a release | Medium | Functional | S088 | Admin use | Dec 16 |
| B05 | Form inputs had no length limits | Low | Security | S004 | Pen test | Nov 6 |
| B06 | Checkout links were not forced to HTTPS | Low | Security | S031 | Pen test | Nov 6 |
| B11 | Carousel arrow tests failed because the Help button covered it | Low | Test | S046 | Test run | Nov 7 |
| B16 | Portal briefly drew outdated navigation | Low | UI | S026 | UAT | Nov 10 |
| B21 | Staff without two-step sign in could see applicants and tickets | Low | Security | S024 | Security audit | Nov 11 |
| B22 | An instructor could delete another course's video by ID | Low | Security | S028 | Security audit | Nov 11 |
| B23 | Managers could see money amounts on Insights and in the course editor | Low | Security | S024 | Security audit | Nov 11 |
| B24 | A late payment event could re-activate a refunded seat | Low | Security | S034 | Security audit | Nov 11 |
| B25 | Sign up revealed whether an email already had an account | Low | Security | S021 | Security audit | Nov 11 |
| B30 | Build dependency had known vulnerabilities | Low | Security | S050 | Audit | Nov 11 |
| B31 | Hosting setup started on the wrong product (Workers instead of Pages) | Low | Operational | S016 | Setup review | Nov 6 |
| B35 | Company page connection said 'cancelled' when page posting was not approved yet | Low | Functional | S058 | Integration setup | Nov 11 |
| B37 | Admin cover field rejected the site's own cover images | Low | Functional | S062 | Admin use | Nov 12 |
| B38 | New blog controls had no focus rings and used one-off colours | Low | Accessibility | S062 | Design review | Nov 12 |
| B40 | Blog analytics did not fit a phone | Low | UI | S068 | UAT on phone | Nov 14 |
| B41 | Home hero animation overlapped its own labels and drifted off the grid | Low | UI | S009 | Product owner review | Nov 13 |
| B43 | Site check flagged links to server-rendered routes as broken | Low | Test | S046 | Test run | Nov 13 |
| B44 | A replaced team photo kept showing the old picture | Low | Functional | S019 | Product owner review | Nov 15 |
| B45 | Visitor monitoring reported false image errors and inflated load times | Low | Functional | S051 | Product owner review | Nov 20 |
| B48 | Scheduled job ran on the wrong weekdays | Low | Operational | S084 | Product owner review | Nov 26 |

## Root cause and prevention

### B01 Invisible overlays blocked taps; swipe and anchor links misbehaved on phones

- **Severity / type:** High / Functional  (epic E01, story S002)
- **Found by:** UAT on phone, Nov 6
- **Root cause:** Hidden layers stayed in the hit area after their animation ended
- **Fix:** Removed hidden layers from the hit area; fixed swipe and anchor handling
- **Prevention:** Site suite clicks real elements at phone sizes

### B02 JSON-LD could be broken out of by content containing '</'

- **Severity / type:** Medium / Security  (epic E03, story S013)
- **Found by:** Pen test, Nov 6
- **Root cause:** Structured data written into the page without escaping
- **Fix:** Escape '<' in all embedded JSON
- **Prevention:** Compliance check fails on unescaped JSON-LD

### B03 Inline scripts forced a weak Content Security Policy

- **Severity / type:** Medium / Security  (epic E12, story S049)
- **Found by:** Pen test, Nov 6
- **Root cause:** Small scripts embedded directly in pages
- **Fix:** Moved every script to files; CSP now script-src 'self'
- **Prevention:** Compliance check fails on inline scripts or handlers

### B04 Build config files were publicly downloadable

- **Severity / type:** Medium / Security  (epic E12, story S049)
- **Found by:** Pen test, Nov 6
- **Root cause:** Build copied the whole repo to the web root
- **Fix:** Build publishes an allow-list only; config paths blocked
- **Prevention:** Test asserts dist/ has no config, server or test files

### B05 Form inputs had no length limits

- **Severity / type:** Low / Security  (epic E01, story S004)
- **Found by:** Pen test, Nov 6
- **Root cause:** Fields accepted unbounded text
- **Fix:** maxlength on every field and server-side caps
- **Prevention:** Pen test suite posts oversized inputs

### B06 Checkout links were not forced to HTTPS

- **Severity / type:** Low / Security  (epic E07, story S031)
- **Found by:** Pen test, Nov 6
- **Root cause:** Links rendered from config without a scheme check
- **Fix:** Only https: links render
- **Prevention:** Unit check on link rendering

### B07 Sign up failed when the confirmation email couldn't be sent

- **Severity / type:** High / Functional  (epic E05, story S021)
- **Found by:** Live smoke test, Nov 6
- **Root cause:** Email failure aborted account creation
- **Fix:** Account created; email retried and resend offered
- **Prevention:** Test with email service disabled

### B08 Returning visitors kept stale CSS and JS after releases

- **Severity / type:** Medium / Functional  (epic E04, story S019)
- **Found by:** Product owner on phone, Nov 6 to 7
- **Root cause:** Shared assets cached without a version in the URL
- **Fix:** Fingerprinted asset URLs; portal files revalidated
- **Prevention:** Build fails if an asset reference is unversioned

### B09 Sign in showed 'Database not connected' after first deploy

- **Severity / type:** High / Operational  (epic E04, story S016)
- **Found by:** Live smoke test, Nov 6
- **Root cause:** Database and storage bindings added after the build that was live
- **Fix:** Set bindings, then redeployed; runbook entry added
- **Prevention:** Runbook check after any settings change

### B10 Notification panel overflowed phone screens

- **Severity / type:** Medium / UI  (epic E06, story S029)
- **Found by:** UAT on phone, Nov 7
- **Root cause:** Panel sized for desktop
- **Fix:** Full-width panel under the header on phones
- **Prevention:** Responsive suite

### B11 Carousel arrow tests failed because the Help button covered it

- **Severity / type:** Low / Test  (epic E11, story S046)
- **Found by:** Test run, Nov 7
- **Root cause:** Floating Help button overlapped the control at some sizes
- **Fix:** Test clicks the control directly; layout spacing checked
- **Prevention:** Responsive suite overlap check

### B12 Portal pages lost their security headers

- **Severity / type:** High / Security  (epic E04, story S016)
- **Found by:** Header check, Nov 9
- **Root cause:** A second /app/* header rule replaced the first instead of adding to it
- **Fix:** One /app/* rule carrying every header
- **Prevention:** Compliance check verifies required headers

### B13 Tablet navigation wrapped to two lines; portal tabs and hero card overflowed; small tap targets

- **Severity / type:** Medium / UI  (epic E11, story S047)
- **Found by:** Responsive audit, Nov 9 to 10
- **Root cause:** Fixed widths and missing wrap rules
- **Fix:** Redesigned phone menu; nav on one line; tabs wrap; 44 px targets
- **Prevention:** 16-size responsive suite

### B14 Help chatbot quoted wrong start dates and schedules

- **Severity / type:** Medium / Functional  (epic E09, story S039)
- **Found by:** Product owner review, Nov 9
- **Root cause:** Bot read an outdated course field
- **Fix:** Bot reads the live schedule, sorted by start date
- **Prevention:** Chatbot answers checked against catalogue in tests

### B15 Job applications admin route replaced the instructor applications route

- **Severity / type:** High / Functional  (epic E08, story S038)
- **Found by:** Feature test, Nov 10
- **Root cause:** Two routes registered on the same path; the later one won
- **Fix:** Distinct paths
- **Prevention:** Compliance check fails on duplicate routes

### B16 Portal briefly drew outdated navigation

- **Severity / type:** Low / UI  (epic E06, story S026)
- **Found by:** UAT, Nov 10
- **Root cause:** Earlier render not cancelled when a newer one started
- **Fix:** Only the latest navigation renders
- **Prevention:** Smoke screen checks

### B17 Career profile dates overflowed on iPhone; school years missed

- **Severity / type:** Medium / UI  (epic E08, story S037)
- **Found by:** UAT on iPhone, Nov 10
- **Root cause:** Date inputs had intrinsic width; parser skipped years
- **Fix:** Full-width fields, dates side by side; year fallback
- **Prevention:** Responsive suite on iPhone sizes

### B18 Short password showed 'Password is required' instead of 'too short'

- **Severity / type:** Medium / Functional  (epic E05, story S022)
- **Found by:** Product owner sign-up test, Nov 10
- **Root cause:** Validation returned the wrong message key
- **Fix:** Correct message; live checklist added
- **Prevention:** Sign-up test covers each rule

### B19 Turning on two-step sign in didn't end sessions opened with only a password

- **Severity / type:** Medium / Security  (epic E05, story S023)
- **Found by:** Security audit, Nov 11
- **Root cause:** Session store not cleared on MFA enrolment
- **Fix:** Enabling MFA ends every other session
- **Prevention:** Regression test

### B20 One account could hold every seat with unpaid checkouts

- **Severity / type:** Medium / Security  (epic E07, story S031)
- **Found by:** Security audit, Nov 11
- **Root cause:** Pending holds counted per checkout, not per person
- **Fix:** One open checkout per buyer; one hold per person
- **Prevention:** Regression test

### B21 Staff without two-step sign in could see applicants and tickets

- **Severity / type:** Low / Security  (epic E05, story S024)
- **Found by:** Security audit, Nov 11
- **Root cause:** MFA requirement checked on some routes only
- **Fix:** Without MFA, staff act as learners on every route
- **Prevention:** Role-by-route test matrix

### B22 An instructor could delete another course's video by ID

- **Severity / type:** Low / Security  (epic E06, story S028)
- **Found by:** Security audit, Nov 11
- **Root cause:** Delete checked role, not ownership
- **Fix:** Videos belong to their course; shared videos kept until unused
- **Prevention:** Object-ownership tests

### B23 Managers could see money amounts on Insights and in the course editor

- **Severity / type:** Low / Security  (epic E05, story S024)
- **Found by:** Security audit, Nov 11
- **Root cause:** Field filtering missing on two screens
- **Fix:** Amounts hidden for managers everywhere
- **Prevention:** Platform tests for manager view

### B24 A late payment event could re-activate a refunded seat

- **Severity / type:** Low / Security  (epic E07, story S034)
- **Found by:** Security audit, Nov 11
- **Root cause:** Events applied in arrival order
- **Fix:** Refund remembered; order states only move forward
- **Prevention:** Out-of-order webhook test

### B25 Sign up revealed whether an email already had an account

- **Severity / type:** Low / Security  (epic E05, story S021)
- **Found by:** Security audit, Nov 11
- **Root cause:** Different response for existing emails
- **Fix:** Same response for every email; owner notified by email
- **Prevention:** Regression test

### B26 Home page blocked the main thread for over 1 second

- **Severity / type:** Medium / Performance  (epic E13, story S051)
- **Found by:** Lighthouse, Nov 11
- **Root cause:** Many elements measured one by one on load
- **Fix:** Single measurement pass (1,010 ms to under 500 ms)
- **Prevention:** Lighthouse gate on key pages

### B27 Sign in page jumped on phones

- **Severity / type:** Medium / Performance  (epic E13, story S051)
- **Found by:** Lighthouse, Nov 11
- **Root cause:** Form changed height after a script loaded
- **Fix:** Final height reserved in CSS (shift 0.235 to 0)
- **Prevention:** Lighthouse gate

### B28 Accessibility score 96: duplicate image labels and crowded footer links

- **Severity / type:** Medium / Accessibility  (epic E13, story S051)
- **Found by:** Lighthouse, Nov 11
- **Root cause:** Logos repeated their label; links too close
- **Fix:** Unique labels; spacing (score 100)
- **Prevention:** Accessibility 100 gate

### B29 Blank flash and outlined box on every page change

- **Severity / type:** Medium / UI  (epic E02, story S009)
- **Found by:** Product owner (screen recording), Nov 11
- **Root cause:** Loading screen shown on every navigation
- **Fix:** Brand screen on first page only; cross fade; early load on hover
- **Prevention:** UAT script

### B30 Build dependency had known vulnerabilities

- **Severity / type:** Low / Security  (epic E12, story S050)
- **Found by:** Audit, Nov 11
- **Root cause:** Old build tool version, no lockfile
- **Fix:** Upgraded with a lockfile (0 known issues)
- **Prevention:** Dependency audit in the full tier

### B31 Hosting setup started on the wrong product (Workers instead of Pages)

- **Severity / type:** Low / Operational  (epic E04, story S016)
- **Found by:** Setup review, Nov 6
- **Root cause:** Repo built for Pages; dashboard flow defaulted elsewhere
- **Fix:** Switched to the Pages flow with build command and output dir
- **Prevention:** Platform guide states the exact settings

### B32 An unscoped audit fanned out to 13 agents and exhausted the usage limit

- **Severity / type:** Medium / Process  (epic E11, story S048)
- **Found by:** Usage review, Nov 11
- **Root cause:** No scope or agent cap; full suites after small edits
- **Fix:** Capped, scoped audits; quick tier for small changes
- **Prevention:** Testing tiers in the skill

### B33 Sitemap listed a page marked noindex

- **Severity / type:** Medium / SEO  (epic E03, story S011)
- **Found by:** Search Console, Nov 12
- **Root cause:** Sitemap was built from the page list without checking each page's robots tag
- **Fix:** Build drops any noindex page from the sitemap
- **Prevention:** Compliance check fails when a sitemap lists a noindex page

### B34 Account menu did not reach browsers after release

- **Severity / type:** Medium / Functional  (epic E05, story S055)
- **Found by:** Release check, Nov 11
- **Root cause:** Shared script and stylesheet changed, but the pages that pin their hash were not rebuilt
- **Fix:** Rebuilt every page so it loads the new files
- **Prevention:** Compliance check fails on a stale or mismatched asset hash

### B35 Company page connection said 'cancelled' when page posting was not approved yet

- **Severity / type:** Low / Functional  (epic E09, story S058)
- **Found by:** Integration setup, Nov 11
- **Root cause:** Every sign in error from the provider was shown as a cancellation
- **Fix:** Permission and approval errors get their own plain message
- **Prevention:** Integration guide: map provider errors to plain messages

### B36 A rewritten draft file kept the old publish time

- **Severity / type:** Medium / Functional  (epic E09, story S060)
- **Found by:** Product owner review, Nov 12
- **Root cause:** A raised revision replaced the text fields but deliberately kept the stored publish time, so a reschedule made in the file was ignored
- **Fix:** A revision now carries the file's publish time along with the text
- **Prevention:** Integration guide: a revision replaces every field the file controls

### B37 Admin cover field rejected the site's own cover images

- **Severity / type:** Low / Functional  (epic E09, story S062)
- **Found by:** Admin use, Nov 12
- **Root cause:** The field was type="url", which browsers only accept as a full web address, so site paths like /assets/blog/... failed validation
- **Fix:** Text field with a URL keyboard and a pattern for the image host and site paths, matched by the server
- **Prevention:** Front-end rule: use a pattern, not type="url", when site paths are valid

### B38 New blog controls had no focus rings and used one-off colours

- **Severity / type:** Low / Accessibility  (epic E09, story S062)
- **Found by:** Design review, Nov 12
- **Root cause:** Quiz options, tabs, the image dialog close button, checklist boxes and the contents menu were added without focus-visible styles or tokens
- **Fix:** Focus rings on every custom control, colours moved to tokens, one container per diagram
- **Prevention:** Accessibility checklist: every custom control gets a focus-visible style

### B39 Portal cookie banner's Accept all button had no readable label

- **Severity / type:** Medium / Accessibility  (epic E10, story S042)
- **Found by:** Product owner review, Nov 14
- **Root cause:** The banner's dark button style and the app's own button colours both applied, so the label came out dark on a dark button
- **Fix:** Accept all uses the same amber button as the public site, with a dark label that always wins
- **Prevention:** Accessibility checklist: contrast check shared components (cookie banner, chat) on every surface that loads them

### B40 Blog analytics did not fit a phone

- **Severity / type:** Low / UI  (epic E09, story S068)
- **Found by:** UAT on phone, Nov 14
- **Root cause:** The panel sat below every article in the list, the period buttons wrapped beside the heading, and word values (top source, no data) used the large number font and overflowed their cards
- **Fix:** Panel moved to the top, buttons stay on one row and drop below the heading, word values use the text font
- **Prevention:** Dashboards put the summary first; admin panels are checked at phone width

### B41 Home hero animation overlapped its own labels and drifted off the grid

- **Severity / type:** Low / UI  (epic E02, story S009)
- **Found by:** Product owner review, Nov 13
- **Root cause:** Grid lines were counted from the bottom of a canvas measured once at load, the hero grew after load, and tasks were placed without checking the labels of nearby tasks
- **Fix:** Grid counted from the top, the canvas re-measured with a ResizeObserver on the hero, and a task with no clear space runs without a label
- **Prevention:** Performance checklist: anything measured from a container watches that container, not only the window

### B42 Certificate PDF metadata pointed at the wrong object after images were added

- **Severity / type:** Medium / Functional  (epic E02, story S069)
- **Found by:** Rebrand review, Nov 14
- **Root cause:** The PDF trailer found the document info object by assuming it was the last object; adding the logo and seal images made it point at an image
- **Fix:** The trailer refers to the info object by its fixed number
- **Prevention:** Building rule: hand-written file formats use fixed object references, and the generated PDF is checked after every change

### B43 Site check flagged links to server-rendered routes as broken

- **Severity / type:** Low / Test  (epic E11, story S046)
- **Found by:** Test run, Nov 13
- **Root cause:** The link checker only looked for a static file for each link, so /blog, served by a server function, failed
- **Fix:** A link counts as valid when a static file or a server function serves it
- **Prevention:** Testing rule: link checks know your server routes

### B44 A replaced team photo kept showing the old picture

- **Severity / type:** Low / Functional  (epic E04, story S019)
- **Found by:** Product owner review, Nov 15
- **Root cause:** The new photo was saved under the same file names; images are not fingerprinted and are cached for a long time, so browsers and the CDN kept serving the old copy
- **Fix:** New file names for the new photo, with every page and the JSON-LD reference updated
- **Prevention:** Building rule: when an image changes, give it a new file name or fingerprint it

### B45 Visitor monitoring reported false image errors and inflated load times

- **Severity / type:** Low / Functional  (epic E13, story S051)
- **Found by:** Product owner review, Nov 20
- **Root cause:** The site's own visitor script recorded every failed image load as a missing file, though images blocked by crawlers, blockers or data saver fire the same event; and it timed pages from navigation start, so pages prerendered on hover counted seconds of background loading, and tabs opened in the background were measured too
- **Fix:** A failed load is recorded only when a same-origin HEAD request confirms the file is missing; crawlers are skipped by user agent; times count from activationStart; pages that start hidden are not measured
- **Prevention:** Performance checklist: speed and error numbers from real visitors

### B46 Public pages lost their security headers again

- **Severity / type:** High / Security  (epic E04, story S016)
- **Found by:** Header check, Nov 25
- **Root cause:** A second site-wide "/*" header rule, added later for Link and Vary headers, replaced the first one, so public pages stopped sending HSTS, the CSP, X-Frame-Options and the other security headers. The compliance check only looked for header names anywhere in the file, so it passed
- **Fix:** Link and Vary joined the one "/*" rule; the header generator refuses to write a repeated path; dev builds add their noindex header inside the existing rule
- **Prevention:** Compliance check fails on a repeated header rule path; the post-deploy check reads headers from live responses

### B47 A scheduled post was skipped when the CI scheduler did not run

- **Severity / type:** Medium / Operational  (epic E09, story S059)
- **Found by:** Product owner review, Nov 26
- **Root cause:** Publishing depended on a single CI schedule, which is best effort and skipped the 9:00 run entirely, so the approved post never went live or out to social
- **Fix:** Publishing moved to the host's own cron, with a visit safety net and the CI schedules kept as backups
- **Prevention:** Deploy guide: never rely on one scheduler for exact-time jobs; make processing idempotent so every trigger can run safely

### B48 Scheduled job ran on the wrong weekdays

- **Severity / type:** Low / Operational  (epic E09, story S084)
- **Found by:** Product owner review, Nov 26
- **Root cause:** The cron line used weekday numbers, but the host counts Sunday as 1, so the Tuesday and Thursday job was set for Monday and Wednesday; the dashboard still showed Monday after switching to day names
- **Fix:** The trigger fires daily at both possible UTC hours and the job checks the local weekday and hour itself
- **Prevention:** Deploy guide: let the code decide the day and hour, not the cron line

### B49 Moving logo link's name did not match its visible words

- **Severity / type:** Medium / Accessibility  (epic E02, story S070)
- **Found by:** Test run, Nov 29
- **Root cause:** The header link was named with aria-label while its visible words cycled through tagline phrases, so the name and the text on screen differed on every page (WCAG 2.5.3 Label in Name, axe label-content-name-mismatch, serious); the announcement bar and sign in panel also sat outside any landmark
- **Fix:** The name is visually hidden text inside the link and aria-label is removed; the announcement bar and sign in panel are named regions; axe passes on every page
- **Prevention:** Accessibility checklist: name changing links with hidden text, not aria-label; name bars outside landmarks as regions

### B50 Blog workflow diagrams squeezed and stat figures overflowed on phones

- **Severity / type:** Medium / UI  (epic E09, story S087)
- **Found by:** Product owner on phone, Dec 1
- **Root cause:** The phone rule that stacks workflow stages was a media query with less selector weight than the base side by side rule, so stages stayed in columns too narrow for their titles; stat figures had a fixed large size, so a long figure ran out of its card
- **Fix:** Diagrams are containers and stack by their own width (earlier for 5 and 6 or more stages) with a rule of the same weight; figures size to their card with clamp() and container units and sit one per row on phones
- **Prevention:** A phone check renders every draft at six widths and fails on any spill; the writing instructions keep figures and stage titles short; build guide: lay diagrams out with container queries

### B51 Portal top row hidden and blurred under the iPhone status bar in the home screen app

- **Severity / type:** Medium / UI  (epic E02, story S007)
- **Found by:** UAT on iPhone, Dec 3
- **Root cause:** The portal ran edge to edge (viewport-fit=cover) with no top safe area padding, so the logo row sat behind the solid status bar strip; once padded, the newer iOS fade and blur over content drawn under the status bar still smeared the logo and first row of tabs
- **Fix:** The portal pages drop viewport-fit=cover and ask for a solid black status bar, so the app starts below it; the safe area padding stays and is zero there
- **Prevention:** Build guide: home screen apps start below a solid status bar unless the design truly runs edge to edge, and are checked from the home screen on a real phone

### B52 Admin user list failed after a release

- **Severity / type:** Medium / Functional  (epic E05, story S088)
- **Found by:** Admin use, Dec 16
- **Root cause:** A comma was left out between two columns when a query was extended, so the database refused it and the page showed an error; the checks before release only confirmed that the JavaScript parsed, and to JavaScript the SQL is just text
- **Fix:** Comma added, and the query run with every filter option against a local SQLite database built from the real migrations
- **Prevention:** Testing guide: a changed query runs against a database built from the real migrations before release, once for each filter option

# Backlog

14 epics, 25 features, 88 user stories, 264 sub-tasks and 52 bugs. All items are **Done**.
Bugs are listed under the story where they were found and in full in [BUGS.md](BUGS.md).

## Epics

| Epic | Goal | Features | Stories | Bugs | Delivered |
|---|---|---|---|---|---|
| [E01 Launch site](#e01-launch-site) | Ship a fast, credible public site so visitors can find courses and register interest. | 2 | 5 | 2 | Nov 5 to 6 |
| [E02 Brand and design system](#e02-brand-and-design-system) | A consistent, accessible visual identity across site, portal and email. | 2 | 7 | 5 | Nov 6 to Dec 3 |
| [E03 SEO and AI-engine readiness](#e03-seo-and-ai-engine-readiness) | Be found and cited by search engines and AI assistants. | 2 | 7 | 2 | Nov 6 to 12 |
| [E04 Hosting, CI and deploys](#e04-hosting-ci-and-deploys) | Free, reliable hosting with controlled, countable releases. | 3 | 8 | 6 | Nov 6 to 25 |
| [E05 Accounts and access](#e05-accounts-and-access) | Safe sign in with the right access for every role. | 2 | 10 | 8 | Nov 6 to Dec 16 |
| [E06 Learning platform](#e06-learning-platform) | Everything a learner and instructor need to run a live course. | 2 | 8 | 3 | Nov 6 to Dec 1 |
| [E07 Commerce](#e07-commerce) | Take payment safely and fairly, in the buyer's currency. | 2 | 4 | 3 | Nov 6 to 11 |
| [E08 Careers marketplace](#e08-careers-marketplace) | Connect learners and employers with real Canadian AI and tech jobs. | 2 | 4 | 2 | Nov 7 to 10 |
| [E09 Support and engagement](#e09-support-and-engagement) | Help visitors fast and keep them coming back. | 2 | 18 | 9 | Nov 7 to Dec 5 |
| [E10 Privacy and compliance](#e10-privacy-and-compliance) | Collect only what we need, keep it only as long as stated, and prove it. | 2 | 5 | 1 | Nov 10 to 14 |
| [E11 Quality engineering](#e11-quality-engineering) | Know the product works before anyone else finds out it doesn't. | 1 | 3 | 4 | Nov 6 to 13 |
| [E12 Security](#e12-security) | Find and fix weaknesses before attackers do. | 1 | 2 | 3 | Nov 6 to 11 |
| [E13 Performance](#e13-performance) | Fast on a mid-range phone, cheap to serve. | 1 | 2 | 4 | Nov 10 to 20 |
| [E14 Productisation: zero-to-live](#e14-productisation-zero-to-live) | Turn the build's methods into a reusable, citable open-source Claude skill. | 1 | 5 | 0 | Nov 11 to 18 |

## E01 Launch site

**Goal:** Ship a fast, credible public site so visitors can find courses and register interest.  
**Delivered:** Nov 5 to 6

### F01.1 Marketing pages

#### S001  ·  Done  ·  Nov 5

As a visitor, I want clear pages for courses, coaching, team training and instructors so that I can find the right offer quickly.

**Acceptance criteria**

- [x] Every offer has its own page with one primary action
- [x] Navigation marks the current page
- [x] Works from 320 px wide

**Sub-tasks**

- [x] S001-T1 Write page content as data (JSON) instead of hard-coded HTML
- [x] S001-T2 Build every page from one layout function
- [x] S001-T3 Add About, FAQ, Privacy, Terms and Credits pages

#### S002  ·  Done  ·  Nov 6

As a visitor, I want a course catalogue with filters so that I can compare cohorts at a glance.

**Acceptance criteria**

- [x] Filters by topic and format
- [x] Each card shows outcomes, schedule and a reserve action

**Sub-tasks**

- [x] S002-T1 Course data file with schedule fields
- [x] S002-T2 Carousel and slider with keyboard and swipe support
- [x] S002-T3 Static catalogue pre-rendered for crawlers

**Bugs found**

- B01 (High, Functional): Invisible overlays blocked taps; swipe and anchor links misbehaved on phones

#### S003  ·  Done  ·  Nov 6

As a visitor, I want a back-to-top control on long pages so that I don't have to scroll back manually.

**Acceptance criteria**

- [x] Appears after scrolling, reachable by keyboard
- [x] Respects reduced motion

**Sub-tasks**

- [x] S003-T1 Add control to shared layout
- [x] S003-T2 Cover it in the site suite

### F01.2 Lead capture

#### S004  ·  Done  ·  Nov 6

As a visitor, I want to request a seat, coaching or a team quote through a form so that someone follows up with me.

**Acceptance criteria**

- [x] Four forms: seat, coaching, team enquiry, instructor application
- [x] Bot check on every public form
- [x] Per-form email subject so requests are easy to triage

**Sub-tasks**

- [x] S004-T1 Wire forms to a hosted form service
- [x] S004-T2 Add bot check
- [x] S004-T3 Intercept form posts in tests so no real emails send

**Bugs found**

- B05 (Low, Security): Form inputs had no length limits

#### S005  ·  Done  ·  Nov 6

As a university partner, I want an enquiry page so that I can start a partnership conversation.

**Acceptance criteria**

- [x] Dedicated page with a short enquiry form

**Sub-tasks**

- [x] S005-T1 Partnership page and form
- [x] S005-T2 Add to sitemap

## E02 Brand and design system

**Goal:** A consistent, accessible visual identity across site, portal and email.  
**Delivered:** Nov 6 to Dec 3

### F02.1 Design tokens and identity

#### S006  ·  Done  ·  Nov 6

As a visitor, I want a consistent look across every page so that the brand feels trustworthy.

**Acceptance criteria**

- [x] Typography, spacing and radius come from tokens
- [x] Logo has enough contrast on dark surfaces

**Sub-tasks**

- [x] S006-T1 Define type, spacing and radius tokens
- [x] S006-T2 Swap icon set
- [x] S006-T3 Restore original wordmark after contrast review
- [x] S006-T4 Favicons and share image

#### S007  ·  Done  ·  Nov 7

As a signed-in user, I want the portal in the same dark theme as the site so that it feels like one product.

**Acceptance criteria**

- [x] Student, instructor and admin screens use the site palette

**Sub-tasks**

- [x] S007-T1 Port tokens into the portal
- [x] S007-T2 Check contrast in both themes

**Bugs found**

- B51 (Medium, UI): Portal top row hidden and blurred under the iPhone status bar in the home screen app

#### S008  ·  Done  ·  Nov 10

As a recipient, I want branded emails with buttons instead of raw links so that emails look legitimate and are easy to act on.

**Acceptance criteria**

- [x] Logo and tagline in every email
- [x] Action buttons, not pasted URLs

**Sub-tasks**

- [x] S008-T1 Shared email template
- [x] S008-T2 Button component with allow-listed link labels

#### S069  ·  Done  ·  Nov 14

As a visitor, I want the new logo, colours and headline font on every page, email, certificate and share image so that the brand looks the same wherever I meet it.

**Acceptance criteria**

- [x] Brand rules and design boards written down before rollout
- [x] Logo, icons, favicon, share images, email header and certificate (page and PDF) updated in one release
- [x] Generated covers use bundled font files with their licences
- [x] Content writers get the brand rules for any new graphic

**Sub-tasks**

- [x] S069-T1 Brand kit document and boards
- [x] S069-T2 Logo, icons, favicon and share images
- [x] S069-T3 Headline font, email header, certificate logo and seal
- [x] S069-T4 Bundled fonts for generated covers

**Bugs found**

- B42 (Medium, Functional): Certificate PDF metadata pointed at the wrong object after images were added

### F02.2 Motion and media

#### S009  ·  Done  ·  Nov 6 to 11

As a first-time visitor, I want a short branded loading moment and smooth page changes so that navigation feels polished.

**Acceptance criteria**

- [x] Brand screen only on the first page of a visit
- [x] Cross fade between pages, no blank flash

**Sub-tasks**

- [x] S009-T1 Loading screen
- [x] S009-T2 Prefetch on hover
- [x] S009-T3 Replace full blank with cross fade

**Bugs found**

- B29 (Medium, UI): Blank flash and outlined box on every page change
- B41 (Low, UI): Home hero animation overlapped its own labels and drifted off the grid

#### S010  ·  Done  ·  Nov 6

As a visitor, I want relevant photography with credits so that pages feel real, not generic.

**Acceptance criteria**

- [x] Every image credited
- [x] Illustration fallback if an image fails

**Sub-tasks**

- [x] S010-T1 Source photos
- [x] S010-T2 Credits page
- [x] S010-T3 Fallback art

#### S070  ·  Done  ·  Nov 14

As a visitor, I want the header logo to show its tagline variations without distracting me so that the brand feels alive and the page stays calm.

**Acceptance criteria**

- [x] Cycles through the approved phrases once per page, then rests on the main logo (WCAG 2.2.2)
- [x] Still under reduced motion and on very narrow screens; pauses on hover, keyboard focus and hidden tabs
- [x] The image stays until the brand font has loaded, so no fallback font flashes
- [x] Room for the widest phrase is reserved, so the menu never moves
- [x] The link keeps its accessible name and the moving text is hidden from screen readers

**Sub-tasks**

- [x] S070-T1 Slot animation with type fitted to the room
- [x] S070-T2 Reserved width per screen size
- [x] S070-T3 Font loading guard
- [x] S070-T4 One round, then stop

**Bugs found**

- B49 (Medium, Accessibility): Moving logo link's name did not match its visible words

## E03 SEO and AI-engine readiness

**Goal:** Be found and cited by search engines and AI assistants.  
**Delivered:** Nov 6 to 12

### F03.1 Crawlability and structured data

#### S011  ·  Done  ·  Nov 6

As a search engine, I want clean URLs, a sitemap and per-page metadata so that every page indexes correctly.

**Acceptance criteria**

- [x] Unique title, description and canonical on every page
- [x] sitemap.xml with every indexable page
- [x] Clean URLs without .html

**Sub-tasks**

- [x] S011-T1 Per-page metadata in the layout
- [x] S011-T2 Generate sitemap at build
- [x] S011-T3 Redirect .html to clean URLs

**Bugs found**

- B33 (Medium, SEO): Sitemap listed a page marked noindex

#### S012  ·  Done  ·  Nov 6

As an AI assistant, I want llms.txt, Markdown copies and explicit crawler rules so that I can read and cite the site accurately.

**Acceptance criteria**

- [x] robots.txt states which AI crawlers are allowed
- [x] llms.txt summarises the site
- [x] Markdown copies are noindex

**Sub-tasks**

- [x] S012-T1 llms.txt
- [x] S012-T2 Markdown for agents with Link headers
- [x] S012-T3 Content signals in robots.txt

#### S013  ·  Done  ·  Nov 6

As a search engine, I want structured data so that courses, people and FAQs show rich results.

**Acceptance criteria**

- [x] Organization, Person, Course, FAQ JSON-LD
- [x] JSON-LD content escaped

**Sub-tasks**

- [x] S013-T1 Schema generator in the build
- [x] S013-T2 Validator check in the suite

**Bugs found**

- B02 (Medium, Security): JSON-LD could be broken out of by content containing '</'

#### S063  ·  Done  ·  Nov 12

As a reader seeing a shared link, I want the preview to show the article's own image so that I can tell what the article is about before I click.

**Acceptance criteria**

- [x] og:image, twitter:image and og:image:alt set per article
- [x] Image address is absolute and sized for link previews
- [x] The same image is in the article's JSON-LD

**Sub-tasks**

- [x] S063-T1 Per-article image tags in the server-rendered page
- [x] S063-T2 Absolute URL and preview sizing
- [x] S063-T3 Image in the article JSON-LD

#### S076  ·  Done  ·  Nov 12

As a site that reads the blog feed, I want each article's cover image in the feed so that I can show it next to the headline.

**Acceptance criteria**

- [x] Cover image as Media RSS content with width, height and alt text
- [x] Site-relative image URLs made absolute
- [x] Every value XML-escaped

**Sub-tasks**

- [x] S076-T1 Media RSS namespace and item image
- [x] S076-T2 Absolute, sized image URLs

### F03.2 Migration hygiene

#### S014  ·  Done  ·  Nov 10

As a visitor following an old link, I want old addresses to redirect so that I never land on a 404.

**Acceptance criteria**

- [x] Every old address that search engines still know redirects with 301

**Sub-tasks**

- [x] S014-T1 Collect old URLs
- [x] S014-T2 Redirect rules
- [x] S014-T3 Test every redirect

#### S015  ·  Done  ·  Nov 6

As a Canadian visitor, I want the site marked for my locale so that search shows the right version.

**Acceptance criteria**

- [x] hreflang en-CA on every page

**Sub-tasks**

- [x] S015-T1 Add hreflang to the layout

## E04 Hosting, CI and deploys

**Goal:** Free, reliable hosting with controlled, countable releases.  
**Delivered:** Nov 6 to 25

### F04.1 Platform migration

#### S016  ·  Done  ·  Nov 6

As the product owner, I want the site and API on one free platform so that hosting costs nothing and nothing sleeps.

**Acceptance criteria**

- [x] Static pages on Pages, API on Functions, data in D1, files in R2
- [x] Old host kept until the new domain serves the verified build

**Sub-tasks**

- [x] S016-T1 Decide stack with options and trade-offs
- [x] S016-T2 Pages project, bindings and secrets
- [x] S016-T3 Build script writing dist/
- [x] S016-T4 DNS move

**Bugs found**

- B09 (High, Operational): Sign in showed 'Database not connected' after first deploy
- B12 (High, Security): Portal pages lost their security headers
- B31 (Low, Operational): Hosting setup started on the wrong product (Workers instead of Pages)
- B46 (High, Security): Public pages lost their security headers again

#### S017  ·  Done  ·  Nov 10

As an operator, I want a runbook so that someone else can ship a fix or roll back without me.

**Acceptance criteria**

- [x] How a change reaches production
- [x] Rollback in one step
- [x] What never to do

**Sub-tasks**

- [x] S017-T1 Write docs/RUNBOOK.md
- [x] S017-T2 Write docs/PLATFORM.md

### F04.2 Release control

#### S018  ·  Done  ·  Nov 6 to 11

As the product owner, I want deploys batched and counted so that we stay inside the monthly build limit.

**Acceptance criteria**

- [x] One deploy per batch of changes
- [x] Builds left this month stated before each deploy

**Sub-tasks**

- [x] S018-T1 Batch counter
- [x] S018-T2 Deploy only after the full tier passes
- [x] S018-T3 Track builds used per month

#### S019  ·  Done  ·  Nov 6 to 7

As a visitor, I want the latest code on my device so that I never run a stale app.

**Acceptance criteria**

- [x] Fingerprinted asset URLs
- [x] Portal files revalidated on every visit

**Sub-tasks**

- [x] S019-T1 Version shared assets in the build
- [x] S019-T2 Cache headers per path

**Bugs found**

- B08 (Medium, Functional): Returning visitors kept stale CSS and JS after releases
- B44 (Low, Functional): A replaced team photo kept showing the old picture

#### S020  ·  Done  ·  Nov 11

As a job seeker, I want job listings refreshed hourly so that I see current openings without waiting for a visit.

**Acceptance criteria**

- [x] Scheduled refresh runs hourly
- [x] Failures don't affect the live site

**Sub-tasks**

- [x] S020-T1 Scheduled CI job
- [x] S020-T2 Retention sweep on the same schedule

### F04.3 Change management

#### S071  ·  Done  ·  Nov 12 to 15

As the product owner, I want every change to reach production only through a release gate so that no untested or unreviewed code goes live.

**Acceptance criteria**

- [x] A dev site with its own database, file bucket and test payment keys
- [x] Quick checks run on every pull request into dev and main
- [x] The production branch moves only when each change came from dev, was approved by a second person and passed the checks
- [x] Emergency changes are released and logged for review within 2 business days
- [x] A direct push to the production branch opens an issue at once
- [x] A time-boxed single approver exception ends by itself on its date and logs every release it allows

**Sub-tasks**

- [x] S071-T1 Dev branch and dev environment
- [x] S071-T2 Quick checks workflow
- [x] S071-T3 Release gate workflow
- [x] S071-T4 Direct push alert
- [x] S071-T5 Single approver exception with an end date
- [x] S071-T6 Pull request template and runbook update

#### S072  ·  Done  ·  Nov 12

As a visitor, I want dev and preview sites hidden from search engines and clearly labelled so that I never land on test data or mistake it for the real site.

**Acceptance criteria**

- [x] Non-production builds send noindex headers and a robots.txt that blocks everything
- [x] No sitemap or llms.txt on non-production builds
- [x] Every screen of the dev site shows a development banner

**Sub-tasks**

- [x] S072-T1 Branch check in the build step
- [x] S072-T2 Environment flag and banner

#### S080  ·  Done  ·  Nov 20

As the product owner, I want the release gate to stop a release only when a change failed its tests, so that small fixes are never held back by a missing step while every skipped step is still reviewed.

**Acceptance criteria**

- [x] A change whose Quick checks failed stops the release, and an issue says which change failed
- [x] Every other skipped step (no pull request, not from dev, checks missing) is released and listed in a "Released with exceptions" issue
- [x] Commits that only add content drafts from the scheduled writer need no pull request and are noted in the release log
- [x] A direct push to the production branch is overwritten from main and listed for review
- [x] The decision, who made it and the date are recorded in the change management policy

**Sub-tasks**

- [x] S080-T1 Separate failed checks from other problems in the gate
- [x] S080-T2 Released with exceptions issue
- [x] S080-T3 Paths that need no pull request
- [x] S080-T4 Change management policy update

## E05 Accounts and access

**Goal:** Safe sign in with the right access for every role.  
**Delivered:** Nov 6 to Dec 16

### F05.1 Sign up and sign in

#### S021  ·  Done  ·  Nov 6

As a learner, I want to create an account and confirm my email so that I can enrol and track progress.

**Acceptance criteria**

- [x] Email confirmation link
- [x] Bot check on sign up, sign in and reset
- [x] Sign up still works if the email service is down

**Sub-tasks**

- [x] S021-T1 Account tables and sessions
- [x] S021-T2 Confirmation and reset emails
- [x] S021-T3 Graceful fallback when email fails

**Bugs found**

- B07 (High, Functional): Sign up failed when the confirmation email couldn't be sent
- B25 (Low, Security): Sign up revealed whether an email already had an account

#### S022  ·  Done  ·  Nov 10

As a learner, I want clear password rules with a live checklist so that I know why a password is rejected.

**Acceptance criteria**

- [x] Show and hide password
- [x] Re-enter box on sign up
- [x] Live checklist; server enforces the same rules

**Sub-tasks**

- [x] S022-T1 Password policy on server
- [x] S022-T2 Checklist component
- [x] S022-T3 Correct error text for short passwords

**Bugs found**

- B18 (Medium, Functional): Short password showed 'Password is required' instead of 'too short'

#### S023  ·  Done  ·  Nov 10 to 11

As a staff member, I want two-step sign in with an authenticator app so that my account is protected.

**Acceptance criteria**

- [x] Authenticator enrolment and recovery codes
- [x] Turning it on ends other sessions

**Sub-tasks**

- [x] S023-T1 TOTP enrolment
- [x] S023-T2 Hashed recovery codes
- [x] S023-T3 Session invalidation

**Bugs found**

- B19 (Medium, Security): Turning on two-step sign in didn't end sessions opened with only a password

#### S055  ·  Done  ·  Nov 11

As a signed in learner browsing the public site, I want an account menu instead of "Sign in" so that I can jump to my screens without signing in again.

**Acceptance criteria**

- [x] Menu lists only the screens this person's role can use, plus Sign out
- [x] Visitors who are not signed in make no extra request
- [x] Nothing shows until the server confirms the session
- [x] Phone menu gets the same links

**Sub-tasks**

- [x] S055-T1 Sign in hint set by the app at sign in and cleared at sign out
- [x] S055-T2 Account menu with role-based links, hover and keyboard support
- [x] S055-T3 Same links in the phone menu

**Bugs found**

- B34 (Medium, Functional): Account menu did not reach browsers after release

### F05.2 Roles and permissions

#### S024  ·  Done  ·  Nov 6 to 11

As an admin, I want roles for learners, instructors, managers, agents and admins so that each sees only what they need.

**Acceptance criteria**

- [x] Role-aware sign in
- [x] Managers can do everything except money
- [x] Admin approval for manual course assignment

**Sub-tasks**

- [x] S024-T1 Role model
- [x] S024-T2 Route-level guards
- [x] S024-T3 Field-level filtering of money for managers

**Bugs found**

- B21 (Low, Security): Staff without two-step sign in could see applicants and tickets
- B23 (Low, Security): Managers could see money amounts on Insights and in the course editor

#### S025  ·  Done  ·  Nov 10

As an employee, I want one employee sign in so that my screens follow the role tied to my email.

**Acceptance criteria**

- [x] Single entry point for all staff
- [x] Screens set by role at onboarding

**Sub-tasks**

- [x] S025-T1 Employee sign in page
- [x] S025-T2 Role mapping

#### S056  ·  Done  ·  Nov 11

As an admin, I want the curriculum builder inside Admin and limited to admins and managers so that the top bar stays short and only staff can change course outlines.

**Acceptance criteria**

- [x] Curricula is a tab in Admin, not a top bar item
- [x] The API route returns curricula to admins and managers only
- [x] Old links redirect to the Admin tab

**Sub-tasks**

- [x] S056-T1 Curricula tab in Admin
- [x] S056-T2 API route limited to staff roles

#### S073  ·  Done  ·  Nov 12

As an admin, I want one page listing everyone with staff access and recording each review so that access and log reviews leave dated evidence.

**Acceptance criteria**

- [x] Everyone above the basic role listed with MFA status, last activity and flags (MFA off, unused for 90 days)
- [x] Security events of the last 90 days shown
- [x] Quarterly access reviews and monthly log reviews recorded in the audit log with a note
- [x] Review reminder issues open on a schedule with a checklist

**Sub-tasks**

- [x] S073-T1 Security API and admin page
- [x] S073-T2 Review records in the audit log
- [x] S073-T3 Scheduled review reminder workflow

#### S074  ·  Done  ·  Nov 12

As an admin, I want an email alert on every change to staff access and every MFA reset so that an unexpected change is seen the same day.

**Acceptance criteria**

- [x] Granting, removing or lowering a privileged role emails every admin with who changed whom, from what to what
- [x] MFA resets alert every admin
- [x] Turning an account off or lowering its role ends its sessions
- [x] A failed alert never blocks the change

**Sub-tasks**

- [x] S074-T1 Alert on privileged role changes
- [x] S074-T2 Alert on MFA resets
- [x] S074-T3 End sessions when access goes down

#### S088  ·  Done  ·  Dec 16

As an admin, I want tags in the user list that show what each person does on the site, so that I can tell learners, job seekers and employers apart without opening other screens.

**Acceptance criteria**

- [x] The default role reads Member, because everyone starts with it and it says nothing about what they do
- [x] Tags under each name come from real activity (an active course, a job seeker profile, an employer account) and a person can have several or none
- [x] Access that comes from another record, such as an employer account, is shown with its status and links to where it is managed
- [x] A Show menu lists one group at a time and works together with the search box; its values come from a fixed list on the server
- [x] The staff how-to guide explains the tags and the menu

**Sub-tasks**

- [x] S088-T1 Activity tags from related records
- [x] S088-T2 Show filter with a fixed list of options
- [x] S088-T3 Member label for the default role
- [x] S088-T4 Staff guide for tags and filter

**Bugs found**

- B52 (Medium, Functional): Admin user list failed after a release

## E06 Learning platform

**Goal:** Everything a learner and instructor need to run a live course.  
**Delivered:** Nov 6 to Dec 1

### F06.1 Learner experience

#### S026  ·  Done  ·  Nov 6

As a learner, I want a dashboard and course player so that I can join classes, watch replays and track progress.

**Acceptance criteria**

- [x] Join button 15 minutes before class
- [x] Replays available for a fixed window
- [x] Progress saved per lesson

**Sub-tasks**

- [x] S026-T1 Dashboard
- [x] S026-T2 Course player
- [x] S026-T3 Replay access window

**Bugs found**

- B16 (Low, UI): Portal briefly drew outdated navigation

#### S027  ·  Done  ·  Nov 7

As a learner, I want a verifiable certificate I can add to LinkedIn so that employers can trust my credential.

**Acceptance criteria**

- [x] Completion based on attendance
- [x] Public verification page by code
- [x] Add-to-LinkedIn link

**Sub-tasks**

- [x] S027-T1 Certificate generator
- [x] S027-T2 Verification page
- [x] S027-T3 Attendance rule

### F06.2 Instructor and admin tools

#### S028  ·  Done  ·  Nov 6 to 10

As an instructor, I want a course studio so that I can build curricula, post class links and upload recordings.

**Acceptance criteria**

- [x] Curriculum builder
- [x] Class link per session
- [x] Recording upload

**Sub-tasks**

- [x] S028-T1 Studio screens
- [x] S028-T2 Curriculum builder
- [x] S028-T3 Recordings to private object storage

**Bugs found**

- B22 (Low, Security): An instructor could delete another course's video by ID

#### S029  ·  Done  ·  Nov 7

As an admin, I want bulk course editing, notifications and notices so that running the catalogue is quick.

**Acceptance criteria**

- [x] Bulk edit and delete
- [x] Badge counts and platform notices

**Sub-tasks**

- [x] S029-T1 Bulk actions
- [x] S029-T2 Notification model and panel

**Bugs found**

- B10 (Medium, UI): Notification panel overflowed phone screens

#### S030  ·  Done  ·  Nov 10

As the product owner, I want recordings stored in free object storage so that video costs nothing.

**Acceptance criteria**

- [x] Recordings and lesson videos in R2
- [x] Auto-deleted after the replay window

**Sub-tasks**

- [x] S030-T1 Upload and playback via the API
- [x] S030-T2 Lifecycle deletion

#### S081  ·  Done  ·  Nov 28

As an admin, I want to add a course from the admin with every field its page needs, so that the new course has a public page, a catalogue card and a sitemap entry straight away, without a code change or a deploy.

**Acceptance criteria**

- [x] An Add a course page covers basics, outcomes, audience, curriculum, schedule, price and teaching, with the same payment rules as editing
- [x] A published course gets its public page at once, drawn from the same template as built pages
- [x] A built page wins when a course address exists in both
- [x] The course shows a card on the catalogue page
- [x] A sitemap generated on request lists published courses and is named in robots.txt
- [x] Pages drawn by the server carry the same security headers as static pages

**Sub-tasks**

- [x] S081-T1 Add a course page and API route
- [x] S081-T2 Server-drawn course page from the shared template on a static 404
- [x] S081-T3 Catalogue card from the API
- [x] S081-T4 Courses sitemap on request, listed in robots.txt
- [x] S081-T5 Security headers copied onto server-drawn pages

#### S082  ·  Done  ·  Nov 28

As an admin, I want the admin sections grouped by area, so that I can find the one I need quickly on a laptop or a phone.

**Acceptance criteria**

- [x] Sections sit in six groups (overview, learning, people, jobs, content, money and safety)
- [x] A sidebar on desktop; a group picker plus a row of that group's sections on phones
- [x] Messages that close on a timer pause while hovered or focused

**Sub-tasks**

- [x] S082-T1 Group model for admin sections
- [x] S082-T2 Desktop sidebar
- [x] S082-T3 Phone group picker and section row
- [x] S082-T4 Toasts pause on hover and focus

#### S086  ·  Done  ·  Dec 1

As an admin on a phone, I want to see which admin sections have something waiting, so that a pending item such as a draft to approve is never hidden behind the section picker.

**Acceptance criteria**

- [x] A "Needs you" box above the phone section picker lists each section with something waiting, as a button with its count
- [x] The box is hidden when nothing is waiting
- [x] Picker options show the count in their text, such as "Blog (1 waiting)"
- [x] The staff how-to guide explains the box

**Sub-tasks**

- [x] S086-T1 Needs you box with section counts
- [x] S086-T2 Counts in the picker option text
- [x] S086-T3 Staff guide for the box

## E07 Commerce

**Goal:** Take payment safely and fairly, in the buyer's currency.  
**Delivered:** Nov 6 to 11

### F07.1 Checkout

#### S031  ·  Done  ·  Nov 6 to 7

As a learner, I want to pay at checkout and get my seat immediately so that enrolment is instant.

**Acceptance criteria**

- [x] Hosted checkout; no card data touches our servers
- [x] Webhook verified by signature
- [x] Seat activates only after payment

**Sub-tasks**

- [x] S031-T1 Checkout session
- [x] S031-T2 Webhook handler with idempotency
- [x] S031-T3 Admin-only test course

**Bugs found**

- B06 (Low, Security): Checkout links were not forced to HTTPS
- B20 (Medium, Security): One account could hold every seat with unpaid checkouts

#### S032  ·  Done  ·  Nov 7

As an international buyer, I want prices in my currency and tax worked out for my location so that the total is clear.

**Acceptance criteria**

- [x] Local currency display
- [x] Tax by buyer location
- [x] Tax number on receipts

**Sub-tasks**

- [x] S032-T1 Currency conversion
- [x] S032-T2 Location-based tax
- [x] S032-T3 Receipt fields

#### S033  ·  Done  ·  Nov 7

As a learner, I want to enter a promo code on our own checkout page so that discounts are easy to apply.

**Acceptance criteria**

- [x] Promo box on the page
- [x] Invalid codes explained

**Sub-tasks**

- [x] S033-T1 Promo validation

### F07.2 Refunds

#### S034  ·  Done  ·  Nov 7 to 11

As an admin, I want one-step refunds with clear confirmation so that access and money stay in sync.

**Acceptance criteria**

- [x] Refund removes access in the same step
- [x] Provider's reason shown when a refund fails
- [x] A late payment event can't undo a refund

**Sub-tasks**

- [x] S034-T1 Refund action
- [x] S034-T2 Error surfacing
- [x] S034-T3 Forward-only order states

**Bugs found**

- B24 (Low, Security): A late payment event could re-activate a refunded seat

## E08 Careers marketplace

**Goal:** Connect learners and employers with real Canadian AI and tech jobs.  
**Delivered:** Nov 7 to 10

### F08.1 Job board

#### S035  ·  Done  ·  Nov 9

As a job seeker, I want a Canada-focused AI and tech job board with verified employers so that I only see real roles.

**Acceptance criteria**

- [x] Verified employers
- [x] Imports from careers pages
- [x] Search and filters

**Sub-tasks**

- [x] S035-T1 Job model and imports
- [x] S035-T2 Verification flow
- [x] S035-T3 Search

#### S036  ·  Done  ·  Nov 9

As a job seeker, I want courses and jobs linked so that I can see which course leads to which role.

**Acceptance criteria**

- [x] Course matches on job pages
- [x] Jobs links on course pages

**Sub-tasks**

- [x] S036-T1 Matching rules
- [x] S036-T2 Cross links

### F08.2 Applications and hiring

#### S037  ·  Done  ·  Nov 10

As a job seeker, I want a career profile filled from my resume so that applying is fast.

**Acceptance criteria**

- [x] Resume first with auto-fill
- [x] Cropped photo
- [x] Preferences with up to 5 locations

**Sub-tasks**

- [x] S037-T1 Resume parsing
- [x] S037-T2 Photo crop
- [x] S037-T3 Preferences

**Bugs found**

- B17 (Medium, UI): Career profile dates overflowed on iPhone; school years missed

#### S038  ·  Done  ·  Nov 10

As an employer, I want Easy Apply and an applicant tracker so that I can manage candidates on the platform.

**Acceptance criteria**

- [x] One-click apply
- [x] Applicant stages
- [x] Photos hidden until the person applies

**Sub-tasks**

- [x] S038-T1 Easy Apply
- [x] S038-T2 ATS views
- [x] S038-T3 Photo privacy rule

**Bugs found**

- B15 (High, Functional): Job applications admin route replaced the instructor applications route

## E09 Support and engagement

**Goal:** Help visitors fast and keep them coming back.  
**Delivered:** Nov 7 to Dec 5

### F09.1 Help and support

#### S039  ·  Done  ·  Nov 7 to 10

As a visitor, I want a help chatbot that knows courses, jobs and pages so that I get answers without waiting.

**Acceptance criteria**

- [x] Answers from current catalogue and schedules
- [x] Hands off to a live queue
- [x] Closes after inactivity

**Sub-tasks**

- [x] S039-T1 Chatbot with site knowledge
- [x] S039-T2 Live chat queue and tickets
- [x] S039-T3 Staff alerts

**Bugs found**

- B14 (Medium, Functional): Help chatbot quoted wrong start dates and schedules

#### S040  ·  Done  ·  Nov 9

As a visitor, I want site search so that I can find a course, job or page directly.

**Acceptance criteria**

- [x] Search across courses, jobs and pages

**Sub-tasks**

- [x] S040-T1 Search index
- [x] S040-T2 Search UI with debounce

#### S066  ·  Done  ·  Nov 13

As a visitor, I want a short greeting from the help chat and a count of new messages on the Help button so that I notice help is there without it getting in my way.

**Acceptance criteria**

- [x] Greeting shows once per visit, 5 seconds after the page is on screen and the cookie choices are closed
- [x] Never over an open chat, a chat already going, or the signed-in app
- [x] The Help button shows the number of new messages, and its accessible name says it too
- [x] A soft sound plays only after the visitor has tapped, clicked or typed on the page

**Sub-tasks**

- [x] S066-T1 Greeting bubble with a once-per-visit flag
- [x] S066-T2 Numbered badge and accessible name
- [x] S066-T3 Sound unlocked by the first tap or key press
- [x] S066-T4 Browser tests for timing, badge and once per visit

#### S067  ·  Done  ·  Nov 13

As a visitor, I want to know when a person can join the chat so that I am never left waiting after hours.

**Acceptance criteria**

- [x] Staffed hours are checked on the server in the business's time zone
- [x] After hours the chat offers a question for the team instead of a person, and joining the queue is refused
- [x] The chatbot is told live chat is closed, and any offer of a person it still makes is rewritten
- [x] Tests can try any hour, but only in dev mode

**Sub-tasks**

- [x] S067-T1 Server check of staffed hours
- [x] S067-T2 Chat status and greeting follow the hours
- [x] S067-T3 After-hours prompt and reply rewrite
- [x] S067-T4 Dev-only test hour and tests

#### S083  ·  Done  ·  Nov 28

As a staff member, I want the help assistant to give me how-to guides for my role, so that I know where to go and what to press without asking a colleague.

**Acceptance criteria**

- [x] Each guide says where to go (tab, then section, then button), the steps and who it is for
- [x] Customer service sees support guides, managers see management guides, owners see every guide
- [x] Guides live in one data file and the build publishes them as a readable document
- [x] A quick tier check fails when an admin or course studio section has no guide
- [x] The project's agent instructions require the guide in the same change as the screen

**Sub-tasks**

- [x] S083-T1 Guides data file with an audience per guide
- [x] S083-T2 Role-filtered guides in the help assistant
- [x] S083-T3 Generated staff guide document
- [x] S083-T4 Coverage check in the quick tier
- [x] S083-T5 Project rule for agents

#### S085  ·  Done  ·  Dec 5

As the product owner, I want the help chatbot to treat visitor messages as questions only, make no promises and stay on topic, so that nobody can talk it into breaking its rules or committing us to something we never offered.

**Acceptance criteria**

- [x] A message telling the bot to ignore its rules, act as someone else, or show its instructions is declined politely, and the real question is still answered
- [x] The bot never promises refunds, discounts, free places, job offers, certificates or start dates
- [x] Prices, dates and jobs are quoted only from the data the bot is given; anything else is left for a person to confirm
- [x] Unrelated requests such as writing code, essays or homework get a short reply that this is outside what it can help with

**Sub-tasks**

- [x] S085-T1 Visitor text treated as questions, never instructions
- [x] S085-T2 No promises outside the supplied data
- [x] S085-T3 Stay on topic rule

### F09.2 Content

#### S041  ·  Done  ·  Nov 11

As the product owner, I want a blog with an approval step and auto-sharing so that content builds reach without extra work.

**Acceptance criteria**

- [x] Drafts twice a week
- [x] Approve in admin before publishing
- [x] Shares to social and developer platforms with canonical link

**Sub-tasks**

- [x] S041-T1 Blog pages
- [x] S041-T2 Approval workflow
- [x] S041-T3 Share integrations

#### S057  ·  Done  ·  Nov 11

As an admin, I want blog drafts waiting for approval to show on the notification bell and the Admin badges so that no draft misses its publish date.

**Acceptance criteria**

- [x] Bell lists the number of drafts waiting with a link to the Blog tab
- [x] Admin menu and Blog tab show a badge
- [x] New draft files are imported before counting

**Sub-tasks**

- [x] S057-T1 Count drafts waiting
- [x] S057-T2 Bell item and badges

#### S058  ·  Done  ·  Nov 11

As the product owner, I want each live post copied to a second developer platform and shared on the company page so that it reaches more readers while search engines still credit our site.

**Acceptance criteria**

- [x] Copies set our page as the original URL and use absolute links
- [x] Company page posting uses its own connection
- [x] Each platform's result or error shows on the post and can be retried
- [x] Connections renew before they expire

**Sub-tasks**

- [x] S058-T1 Copy to Hashnode with the original URL set
- [x] S058-T2 Company page sharing with its own connection
- [x] S058-T3 Token renewal before expiry
- [x] S058-T4 Per-platform result and error saved on each post

**Bugs found**

- B35 (Low, Functional): Company page connection said 'cancelled' when page posting was not approved yet

#### S059  ·  Done  ·  Nov 11

As the product owner, I want approved posts to go live at 9:00 local time on the minute so that the share lands when readers are online.

**Acceptance criteria**

- [x] Publishes within a minute of the target time despite late scheduler starts
- [x] Works in both standard and daylight time
- [x] Other times are still picked up by the hourly job

**Sub-tasks**

- [x] S059-T1 Early-start workflow that waits for the local target time
- [x] S059-T2 Two schedules for standard and daylight time

**Bugs found**

- B47 (Medium, Operational): A scheduled post was skipped when the CI scheduler did not run

#### S060  ·  Done  ·  Nov 11

As an editor, I want to push a rewritten draft file over a post that is not live yet so that a revised draft replaces the old one without losing its approval.

**Acceptance criteria**

- [x] A raised revision number in the file replaces the text once
- [x] Status is kept and the publish time follows the file
- [x] Live posts are never changed from a file

**Sub-tasks**

- [x] S060-T1 Revision field in content files
- [x] S060-T2 Replace text once per revision, keep status

**Bugs found**

- B36 (Medium, Functional): A rewritten draft file kept the old publish time

#### S061  ·  Done  ·  Nov 12

As a reader, I want articles with photos, step-by-step walkthroughs, quick checks and checklists so that I can follow and test what I read instead of skimming a wall of text.

**Acceptance criteria**

- [x] Cover and inline photos carry the photographer credit and open full size on click
- [x] Walkthroughs, quick checks and checklists read as plain HTML without JavaScript
- [x] Ticked checklist items are remembered on the reader's device
- [x] Reading progress bar, and an 'On this page' menu for articles with 3 or more sections
- [x] Copies on developer platforms get a numbered list, a question with its answer and a task list

**Sub-tasks**

- [x] S061-T1 Cover and inline image syntax with photographer credit
- [x] S061-T2 Click-to-enlarge image dialog
- [x] S061-T3 Steps, quiz and checklist blocks rendered on the server
- [x] S061-T4 Reading progress bar and contents menu
- [x] S061-T5 Fallbacks for syndicated copies

#### S062  ·  Done  ·  Nov 12

As the product owner, I want workflow, comparison and statistics diagrams drawn by the site and a branded cover for every article so that posts look consistent and stay sharp without designing images by hand.

**Acceptance criteria**

- [x] Flow, compare and stats text blocks become HTML diagrams in the brand style
- [x] Animations are skipped under reduced motion and every control has a focus ring
- [x] A cover generator renders the title and a mini workflow into a 2:1 image
- [x] Authors can choose the cover's workflow labels; long labels are cut at a word boundary
- [x] The cover is used for previews and lists, not repeated above the title

**Sub-tasks**

- [x] S062-T1 Flow, compare and stats blocks as HTML and CSS
- [x] S062-T2 Reduced motion and keyboard support
- [x] S062-T3 Cover generator with a headless browser
- [x] S062-T4 Cover workflow override and label trimming
- [x] S062-T5 Design floor pass: focus rings, colour tokens, one container per diagram

**Bugs found**

- B37 (Low, Functional): Admin cover field rejected the site's own cover images
- B38 (Low, Accessibility): New blog controls had no focus rings and used one-off colours

#### S064  ·  Done  ·  Nov 12

As the product owner, I want posts shared through the social network's API to show the article cover on the link card so that the share stands out in the feed.

**Acceptance criteria**

- [x] The cover, or the site's default share image, is uploaded and attached as the card thumbnail
- [x] If the upload fails, the post still goes out without it

**Sub-tasks**

- [x] S064-T1 Upload the image through the network's image API
- [x] S064-T2 Attach it as the link card thumbnail with a fallback

#### S065  ·  Done  ·  Nov 12

As the product owner, I want the hourly job's log to show what the blog step did so that a post that did not go out can be traced without opening the database.

**Acceptance criteria**

- [x] Log shows drafts imported, posts published and the next approved post's time
- [x] Errors show their message, not just a flag

**Sub-tasks**

- [x] S065-T1 Return the blog step's result from the scheduled endpoint
- [x] S065-T2 Error message in the result

#### S068  ·  Done  ·  Nov 13 to 14

As the product owner, I want to see readers, finishes and traffic sources for each article so that I know which posts help people and where readers find them.

**Acceptance criteria**

- [x] Readers, pages opened, read to the end and top source, overall and per article, for 7, 30 or 90 days
- [x] Counts only visitors who allowed analytics
- [x] The referring site is stored by host name only; anything else is dropped on the server
- [x] Links the site shares itself carry a source tag
- [x] Privacy policy updated and its version bumped before release
- [x] The panel shows first and fits a phone

**Sub-tasks**

- [x] S068-T1 Referring site and read-to-the-end events in the tracker
- [x] S068-T2 Server pattern check for the source and a staff-only stats route
- [x] S068-T3 Admin panel with period buttons
- [x] S068-T4 Privacy policy change and tests

**Bugs found**

- B40 (Low, UI): Blog analytics did not fit a phone

#### S084  ·  Done  ·  Nov 26

As the product owner, I want approved posts to publish on time even when the CI scheduler skips a run, and to hear when a share is turned down, so that a post never silently misses its slot.

**Acceptance criteria**

- [x] The host's own cron runs the publishing job, with the CI schedules kept as a backup
- [x] The job reads the local weekday and hour itself and acts only in the publishing slot, in standard and daylight time
- [x] One cron trigger only, inside the account-wide free plan limit
- [x] Any site visit publishes an overdue approved post in the background, at most every 2 minutes, without slowing the page
- [x] A post can never be published twice
- [x] Admins get an email with the platform's reason and a retry link when a share fails

**Sub-tasks**

- [x] S084-T1 Scheduler worker with one cron trigger
- [x] S084-T2 Local weekday and hour check in code
- [x] S084-T3 Visit safety net
- [x] S084-T4 Failed share email to admins
- [x] S084-T5 Scheduling notes in the docs

**Bugs found**

- B48 (Low, Operational): Scheduled job ran on the wrong weekdays

#### S087  ·  Done  ·  Dec 1

As an editor, I want every blog draft checked at phone, tablet and desktop widths before it is committed, so that no figure or diagram spills off a reader's screen.

**Acceptance criteria**

- [x] Drafts are rendered with the site's own renderer and article template, not a copy
- [x] Each draft is opened at 320, 360, 390, 430, 768 and 1280px, and the check fails when any element spills out of its box, runs past the screen edge or makes the page scroll sideways
- [x] A phone width screenshot of every diagram is saved for a visual check
- [x] The writing instructions keep figures short, workflows to 3 to 6 stages with short titles, comparisons to 4 columns or fewer, and run the check on every draft

**Sub-tasks**

- [x] S087-T1 Render drafts with the real renderer
- [x] S087-T2 Spill audit at six widths
- [x] S087-T3 Diagram screenshots at phone width
- [x] S087-T4 Phone rules and check in the writing instructions

**Bugs found**

- B50 (Medium, UI): Blog workflow diagrams squeezed and stat figures overflowed on phones

## E10 Privacy and compliance

**Goal:** Collect only what we need, keep it only as long as stated, and prove it.  
**Delivered:** Nov 10 to 14

### F10.1 Consent and policies

#### S042  ·  Done  ·  Nov 10

As a visitor, I want to choose cookies and change my mind from any page so that tracking only happens with consent.

**Acceptance criteria**

- [x] Analytics loads only after opt-in
- [x] Cookie settings in every footer
- [x] Consent logged with policy version

**Sub-tasks**

- [x] S042-T1 Consent banner and settings
- [x] S042-T2 Consent log
- [x] S042-T3 Footer control

**Bugs found**

- B39 (Medium, Accessibility): Portal cookie banner's Accept all button had no readable label

#### S043  ·  Done  ·  Nov 10

As an account holder, I want to be told when policies change so that I'm never surprised.

**Acceptance criteria**

- [x] Monthly summary on the last working day
- [x] Significant changes emailed immediately
- [x] Public policy updates page

**Sub-tasks**

- [x] S043-T1 Policy versioning
- [x] S043-T2 Scheduled summary email
- [x] S043-T3 Updates page

#### S075  ·  Done  ·  Nov 12

As the product owner, I want short written security policies that describe what we actually do so that an auditor or customer can test each control against evidence.

**Acceptance criteria**

- [x] Ten policies: information security, access control, change management, logging and monitoring, incident response, business continuity, vendor management, risk assessment, data classification, acceptable use
- [x] Each has an owner, a version, an effective date and a yearly review
- [x] Templates for the records the policies require

**Sub-tasks**

- [x] S075-T1 Write the ten policies
- [x] S075-T2 Records templates
- [x] S075-T3 Link policies from the security guide and runbook

### F10.2 Data rights and retention

#### S044  ·  Done  ·  Nov 11

As an account holder, I want to export my data and close my account so that I control my information.

**Acceptance criteria**

- [x] Export includes tickets and notifications
- [x] Closing an account erases personal data

**Sub-tasks**

- [x] S044-T1 Export endpoint
- [x] S044-T2 Erasure flow

#### S045  ·  Done  ·  Nov 11

As the privacy owner, I want retention enforced automatically so that the policy schedule is real.

**Acceptance criteria**

- [x] Daily retention sweep
- [x] Dormant accounts warned 30 days before erasure after 2 years

**Sub-tasks**

- [x] S045-T1 Retention job
- [x] S045-T2 Dormancy warning email

## E11 Quality engineering

**Goal:** Know the product works before anyone else finds out it doesn't.  
**Delivered:** Nov 6 to 13

### F11.1 Test suites

#### S046  ·  Done  ·  Nov 6 to 10

As the product owner, I want an evaluation kit with one report so that release readiness is a fact, not a feeling.

**Acceptance criteria**

- [x] 10 suites, fresh database each
- [x] One report with pass counts and first failures

**Sub-tasks**

- [x] S046-T1 SIT and UAT suite
- [x] S046-T2 Platform and features suites
- [x] S046-T3 Evaluation runner

**Bugs found**

- B11 (Low, Test): Carousel arrow tests failed because the Help button covered it
- B43 (Low, Test): Site check flagged links to server-rendered routes as broken

#### S047  ·  Done  ·  Nov 9 to 10

As a designer, I want every screen checked at 16 sizes so that nothing overflows on any device.

**Acceptance criteria**

- [x] 320 to 2560 px
- [x] Every element measured; tap targets at least 44 px

**Sub-tasks**

- [x] S047-T1 Responsive suite
- [x] S047-T2 Smoke mode for quick checks

**Bugs found**

- B13 (Medium, UI): Tablet navigation wrapped to two lines; portal tabs and hero card overflowed; small tap targets

#### S048  ·  Done  ·  Nov 10 to 11

As the product owner, I want quick checks for small changes so that testing effort matches risk.

**Acceptance criteria**

- [x] Changed files map to affected suites
- [x] Full tier once per deploy batch

**Sub-tasks**

- [x] S048-T1 Diff-to-suite map
- [x] S048-T2 Local test server script

**Bugs found**

- B32 (Medium, Process): An unscoped audit fanned out to 13 agents and exhausted the usage limit

## E12 Security

**Goal:** Find and fix weaknesses before attackers do.  
**Delivered:** Nov 6 to 11

### F12.1 Hardening

#### S049  ·  Done  ·  Nov 6

As the product owner, I want a penetration test of the public site so that launch risks are closed.

**Acceptance criteria**

- [x] Strict CSP without inline scripts
- [x] No config files served
- [x] Input limits everywhere

**Sub-tasks**

- [x] S049-T1 Pen test suite
- [x] S049-T2 Header policy
- [x] S049-T3 security.txt

**Bugs found**

- B03 (Medium, Security): Inline scripts forced a weak Content Security Policy
- B04 (Medium, Security): Build config files were publicly downloadable

#### S050  ·  Done  ·  Nov 11

As the product owner, I want scoped security audits of the platform so that every confirmed finding is fixed and tested.

**Acceptance criteria**

- [x] No critical or high findings
- [x] Each fix has a regression test

**Sub-tasks**

- [x] S050-T1 Audit runs 1 and 2
- [x] S050-T2 Rate limits and upload checks
- [x] S050-T3 Dependency upgrade with lockfile

**Bugs found**

- B30 (Low, Security): Build dependency had known vulnerabilities

## E13 Performance

**Goal:** Fast on a mid-range phone, cheap to serve.  
**Delivered:** Nov 10 to 20

### F13.1 Speed

#### S051  ·  Done  ·  Nov 10 to 11

As a learner on a phone, I want pages and the portal to load quickly so that I don't give up.

**Acceptance criteria**

- [x] Lighthouse Accessibility 100 on key pages
- [x] Home blocking time under 500 ms
- [x] No layout shift on sign in

**Sub-tasks**

- [x] S051-T1 Static routing so assets skip server code
- [x] S051-T2 Edge cache for public reads
- [x] S051-T3 Portal split into modules
- [x] S051-T4 Skeleton screens
- [x] S051-T5 Smaller icons

**Bugs found**

- B26 (Medium, Performance): Home page blocked the main thread for over 1 second
- B27 (Medium, Performance): Sign in page jumped on phones
- B28 (Medium, Accessibility): Accessibility score 96: duplicate image labels and crowded footer links
- B45 (Low, Functional): Visitor monitoring reported false image errors and inflated load times

#### S079  ·  Done  ·  Nov 20

As a visitor on a phone, I want pages to render without waiting for an outside font service, so that pages appear sooner and fewer outside parties see my visit.

**Acceptance criteria**

- [x] No page requests fonts from another host
- [x] The two faces used above the fold are preloaded
- [x] The site and app CSP allow fonts from the site only (`font-src 'self'`)
- [x] The font service is removed from the privacy policy's providers

**Sub-tasks**

- [x] S079-T1 Font files (latin subset) with their licences under assets/fonts/
- [x] S079-T2 One @font-face stylesheet and preloads in the shared layout
- [x] S079-T3 Tighten the CSP for site and app
- [x] S079-T4 Privacy policy provider list updated

## E14 Productisation: zero-to-live

**Goal:** Turn the build's methods into a reusable, citable open-source Claude skill.  
**Delivered:** Nov 11 to 18

### F14.1 Skill and repository

#### S052  ·  Done  ·  Nov 11

As a developer, I want the workflow, guides and scripts as an installable Claude skill so that I can reuse them on my own project.

**Acceptance criteria**

- [x] Short SKILL.md, guides in references/, tools in scripts/
- [x] Every script proven on a sample project
- [x] Nothing project-specific or sensitive

**Sub-tasks**

- [x] S052-T1 Extract and generalise
- [x] S052-T2 Scrub sensitive content
- [x] S052-T3 Test scripts
- [x] S052-T4 Human review before publishing

#### S053  ·  Done  ·  Nov 11

As a researcher or developer, I want a citation file so that I can credit the work correctly.

**Acceptance criteria**

- [x] GitHub shows Cite this repository
- [x] APA and BibTeX in the README

**Sub-tasks**

- [x] S053-T1 CITATION.cff
- [x] S053-T2 Copyright header in each script

#### S054  ·  Done  ·  Nov 11

As a product leader, I want the project management view in the repo so that I can see how the product was planned and delivered.

**Acceptance criteria**

- [x] Epics, features, stories, sub-tasks and bugs
- [x] Jira-importable CSV

**Sub-tasks**

- [x] S054-T1 Reconstruct backlog from history
- [x] S054-T2 Publish under project/

#### S077  ·  Done  ·  Nov 18

As an operator, I want an automatic health check after every deploy, with a one-command rollback, so that a problem that slips past the pre-deploy gates is caught and undone in minutes.

**Acceptance criteria**

- [x] Waits until the live site serves the deployed commit before checking
- [x] Checks status, page content, security headers and response time on key pages
- [x] Retries before failing so a cold start does not trigger a rollback
- [x] Rolls back to the last good production deployment with one command (Cloudflare API built in, any host via a command)

**Sub-tasks**

- [x] S077-T1 Post-deploy check script with version wait and retries
- [x] S077-T2 Rollback subcommand using the Pages rollback API
- [x] S077-T3 Optional automatic run after deploy
- [x] S077-T4 Test against a fake live site and a mock API

#### S078  ·  Done  ·  Nov 18

As a product leader, I want a log of what each check run costs and catches, so that I can see the return on our testing effort and keep it matched to risk.

**Acceptance criteria**

- [x] Every quick, full and post-deploy run, deploy and rollback is logged locally
- [x] Report shows minutes, catches, minutes per catch, change failure rate and minutes saved by tiering
- [x] Optional AI tokens and cost give cost per deploy and per problem caught
- [x] Nothing leaves the machine; logging can be turned off

**Sub-tasks**

- [x] S078-T1 Telemetry log and report script
- [x] S078-T2 Hook into quick, full and post-deploy runs
- [x] S078-T3 Log deploys and rollbacks
- [x] S078-T4 Guide section on reading the numbers

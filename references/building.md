# Building

## Repository layout

```
build.py            generates every HTML page from data + one layout function
data/               content as JSON (courses, products, FAQs); edited without touching code
assets/             css, js, images (served as-is, fingerprinted)
server/             API code (never published)
functions/          platform entry points that call server/ (Cloudflare: functions/api/[[path]].js)
tests/              suites, fixtures, reports (never published)
scripts/            build and deploy helpers
docs/               plan, runbook, security notes
```

The build copies only public files into `dist/`. Server code, tests, data sources and config never ship. Use an allow-list (or a skip-list you review) in the build script, and add a test that `dist/` contains no `.py`, `.toml`, `.env`, `server/` or `tests/`.

## One layout function

Every page goes through one function, for example `page(title, description, body, canonical)`, that renders:

- `<html lang>`, viewport meta, title, description, canonical URL, Open Graph tags
- skip link, header and navigation with `aria-current="page"`
- footer with privacy policy link, terms, cookie settings button
- deferred scripts only

A page that bypasses the layout is a compliance bug: it loses the privacy link and cookie settings. The compliance check warns on it.

## Front-end rules

- **No inline scripts or handlers** (`<script>...</script>`, `onclick=`). Put code in files so the CSP can use `script-src 'self'`. JSON-LD (`type="application/ld+json"`) is the one allowed inline block, and its content must be escaped (replace `<` with `<`) so data cannot close the tag.
- **Design tokens** for colour, spacing, radius and type in CSS custom properties. No one-off values.
- **Brand rules in one file.** Write the logo, approved wording, colours, type and misuse rules in one document before a rebrand, roll it out to pages, emails, certificates and share images in one release, and point content writers and image generators at that file.
- **Mobile first.** Build at 360px wide, then widen. No horizontal scroll at 320px.
- **Images:** width and height attributes, `loading="lazy"` below the fold, WebP or AVIF, `srcset` for sizes. Every image has alt text (empty `alt=""` for decorative ones).
- **Forms:** labels on every field, `maxlength` on every text input, a one-line privacy notice next to the submit button, a bot check (Turnstile, hCaptcha) on public forms. A field that accepts a path on your own site (`/assets/cover.jpg`) cannot be `type="url"`, because browsers reject anything that is not a full web address: use `type="text" inputmode="url"` with a `pattern` listing the allowed hosts and paths, and check the same rule on the server.
- **Fallbacks:** if a font, image CDN or API fails, the page still reads and works. Test it by blocking them.
- **Interactive content enhances plain HTML.** Walkthroughs, quizzes, checklists and tabbed comparisons are rendered by the server as readable HTML (every step, the answer, every column), and JavaScript only adds the interaction. Wrap every browser storage call in try/catch so private browsing cannot break the page.
- **Prompts wait their turn.** A greeting bubble or prompt waits until the cookie choices and any open dialog are closed and the tab is visible, shows once per visit (a session flag), and never appears over a conversation already going or inside the signed-in app.
- **Sound needs a user gesture.** Browsers block audio until the visitor clicks, taps or types. Create or resume the `AudioContext` on the first such event and treat sound as optional: the badge and text still carry the message.
- **Diagrams as HTML, not images.** Draw workflow, comparison and statistics diagrams from short text blocks in the content as HTML and CSS. They stay sharp on any screen, follow your design tokens and themes, and screen readers and search engines can read them. Lay them out by the width of their own box, not the screen: make the diagram a container (`container-type: inline-size`) and use `@container` rules to stack workflow stages top to bottom whenever each stage would get less than about 120px, with earlier breakpoints for 5 and 6 or more stages. Give the stacked rule at least the same selector weight as the base rule, or the side by side layout silently wins. Size large figures to their card with `clamp()` and `cqi` units, add `min-width: 0` to grid children, and let long words wrap.
- **Home screen apps on iPhone.** A page saved to the home screen with `viewport-fit=cover` draws under the status bar, and recent iOS versions fade and blur that strip, smearing the logo and first row of tabs. Unless the design truly runs edge to edge, leave `viewport-fit=cover` out of the app pages and add `<meta name="apple-mobile-web-app-status-bar-style" content="black">` so the app starts below a solid status bar. If you do keep `cover`, pad the body and offset sticky top bars with `env(safe-area-inset-top)` (and left and right). Check it from the home screen on a real phone, not only in the browser.
- **Native pickers cannot show badges.** A `<select>` used for navigation on phones shows plain text, so badges on the desktop menu (items waiting, unread counts) vanish. Put the count in the option text ("Blog (1 waiting)") and show a small "needs you" list of the sections with something waiting above the picker, hidden when there is nothing.
- **Fingerprint** CSS and JS (`app.js?v=3f2a9c1b`) at build time, and cache `/assets/*` for a week or more. After changing a shared asset, rebuild every page that loads it: a page still carrying the old hash keeps serving the old file, so the change never reaches browsers. `scripts/compliance_check.py` fails when a page's hash does not match the file.
- **Replace an image under a new name.** Images are often served without a hash in the URL and with a long cache, so overwriting `team.jpg` with a new photo leaves browsers and the CDN showing the old one for days. When an image's content changes, give it a new file name (or fingerprint images like CSS and JS) and update every reference, including JSON-LD.
- **Signed-in state on static pages.** To show an account menu instead of "Sign in" without slowing every visit, have the app set a harmless hint in browser storage at sign in (and clear it at sign out). Public pages only call the session endpoint when the hint is there, and show nothing until the server confirms the session. The hint is never trusted for access.

## SEO and AI-crawler basics

Ship these with the first deploy:

| File or tag | Purpose |
|---|---|
| `<title>`, meta description | Unique per page, under 60 and 155 characters |
| `<link rel="canonical">` | One URL per page; use clean URLs (`/courses`, not `/courses.html`) |
| `robots.txt` | Allow crawlers, list the sitemap; decide explicitly which AI crawlers you allow |
| `sitemap.xml` | Every indexable page with `lastmod`, and never a page marked `noindex` (search consoles flag the contradiction). Filter the sitemap by each page's robots tag at build time rather than keeping a separate list |
| `llms.txt` | Plain-text summary of the site and links to key pages for AI agents |
| `og:image`, `twitter:image`, `og:image:alt` | A share image per page or article (about 1200x630, absolute URL), not one image for the whole site. Add the same image to the article's JSON-LD |
| RSS feed | Each item carries its cover image as Media RSS (`xmlns:media="http://search.yahoo.com/mrss/"`, `<media:content url="..." medium="image" width="1200" height="630">` with the alt text in `<media:description>`), so feed readers and partner sites can show it. Make site-relative image URLs absolute and XML-escape every value |
| JSON-LD | `Organization`, `Person`, `Product`/`Course`, `FAQPage`, `BreadcrumbList` as they apply |
| `noindex` | On sign-in, dashboards, preview deploy URLs and any `/md/` agent copies |

**Generated share images.** When an article has no photo, render a branded cover from its title with a headless browser (an HTML template saved as a 2:1 screenshot). Cut labels at a word boundary instead of letting them overflow, let authors override the auto-picked text in front matter, and rerun it when the title changes. Bundle the font files the generator uses (with their licence files) instead of loading web fonts, so covers render the same on any machine. Use the cover for link previews and article lists rather than repeating it above the same title on the article page.

**Records added in an admin screen get a page straight away.** When staff can add a course, product or listing without a code change, its public page should not wait for a rebuild or a deploy:

- Serve it from a Function on the same address pattern: try the static file first, and when that is a 404 and the database holds a published record with that slug, draw the page from the same template the build uses (one template module shared by the build and the Function). Built pages win when a slug exists in both.
- List those records in a second sitemap generated on request (`/sitemap-<type>.xml`, short edge cache, only published rows, skipping slugs already in the built `sitemap.xml`) and add it to `robots.txt` with its own `Sitemap:` line.
- Give the Function's response the same security headers as static pages (see `stack-cloudflare.md`), and show the new item in the catalogue page from the API, not only from build data.

Write content that can be cited: a clear first sentence per section that answers the heading, real numbers, named authors.

## Server code rules

- One router; each route declares `auth: none | user | staff | admin` and a validator for every input (type, length, allowed values).
- Schema in code, created or migrated on start, with indexes for every lookup column.
- Paginate every list; cap admin lists.
- An audit log row for every privileged action (role change, refund, deletion, export).
- Edge-cache public reads for a short TTL; never cache anything per user.
- **Business hours on the server.** When a feature depends on staffed hours (live chat, call backs), work out the hour on the server in the business's time zone (`Intl.DateTimeFormat` with `timeZone`), refuse the action after hours instead of only hiding the button, and tell any AI assistant in its prompt as well as rewriting any offer it still makes. Let tests set the hour only when the dev-mode flag is on.
- **Hand-written file formats use fixed references.** When writing a PDF or another format with internal object numbers by hand, point at objects by a fixed number, never "the last one", and test that the output opens with its metadata after every change to its contents.
- Hide a screen in the menu **and** tighten its API route to the same role. A hidden link with an open route is not access control.

## Outside integrations

- **Syndicated copies point home.** When a post is copied to another platform, set that platform's canonical or original URL field to your page, and make relative links absolute, so search engines credit your site.
- **GraphQL errors arrive with HTTP 200.** Parse the body and treat a non-empty `errors` array as a failure; also catch HTML error pages that are not JSON.
- **Renew OAuth tokens before they expire.** Store refresh tokens encrypted and renew a few days before expiry instead of waiting for a failed call.
- **Map provider errors to plain messages.** A missing permission or an unapproved API product is not the same as the user cancelling; tell the admin which one happened and what to do.
- **Social APIs do not read your preview image.** A post created through a network's API (LinkedIn, for one) does not fetch the page's `og:image`, so the link card has no picture. Upload the image through the API and attach it as the card's thumbnail; if the upload fails, post without it rather than failing the share.
- **Record share results per item.** Save each platform's result or error on the item so a failed share can be retried without re-sharing the ones that worked.
- **Content files import once, revisions on purpose.** If content files seed database records that people then edit, import each file once, and let a raised `revision` number in the file replace an item that is not live yet, carrying every field the file controls, including its scheduled publish time (a revision that keeps the old time silently ignores a reschedule). Live items are never changed from a file.

## Build script checklist

- [ ] Fails the build on any error (`set -euo pipefail`)
- [ ] Copies only public files to `dist/`
- [ ] Minifies CSS and JS
- [ ] Fingerprints assets
- [ ] Writes `_headers`, `_redirects`, `_routes.json` (see `stack-cloudflare.md`)
- [ ] Prints a file count so a sudden jump or drop is visible

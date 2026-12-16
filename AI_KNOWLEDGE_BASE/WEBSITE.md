# TCV-Website — the marketing site

`testingcolorvision.com`. Public content, plus the **login and registration entry point** for the SPA.

| | |
|---|---|
| Stack | Next.js 15 (App Router) · React 19 · Tailwind CSS 4 (`@tailwindcss/postcss`) · GSAP 3 (ScrollTrigger + ScrollSmoother) |
| Scale | 112 source files · 38 marketing pages · 3 layouts · 6 server API routes (5 proxies + the Contact Us mailer) · 31 client views — counts as of `ws-690`, 2026-11-27 |
| Package manager | **yarn** — `package-lock.json` was deleted on 2026-08-26, so `yarn.lock` is now the only lockfile |
| Ports | dev `3001`, start `3001` (the SPA runs on `3000`) — ⚠️ **but the deployed container listens on `3000`**, see [Deployment](#deployment--docker-nginx-and-two-github-workflows) |
| Build | `output: 'standalone'`, Turbopack root pinned to the repo |
| Env | **`API_URL`** (server-side only, no `NEXT_PUBLIC_` prefix) · **`NEXT_PUBLIC_DASHBOARD_URL`** (client, used by `Pricing.jsx`). Both are documented in `.env.example`, added 2026-08-26 · since `ws-690`: **`CONTACT_TO_EMAIL`**, **`CONTACT_FORM_SECRET`**, **`MAIL_HOST/PORT/ENCRYPTION/USERNAME/PASSWORD/FROM_ADDRESS/FROM_NAME`**, `MAIL_DEBUG` — all server-only, see [Contact Us form](#contact-us-form--apiwebsite-contact-ws-690--tcv-37-2026-11-26) |
| Deploys as | Docker image → ECR → `docker compose` on a self-hosted runner, behind **this repo's own `nginx.conf`** |

Generated view: [INDEXES/WEBSITE_ROUTE_INDEX.md](INDEXES/WEBSITE_ROUTE_INDEX.md)

### Branch state — indexed from `develop` again (2026-10-13)

⚠️ **Superseded 2026-11-17:** `website-integration` is now **81 commits ahead** of `develop` (0 behind), so the
table below is stale for website work. See [Test naming](#test-naming--ws-668-2026-11-17-pr-38).

✅ **All three repos are now indexed from `develop`** (team decision, 2026-10-13). The website exception
below is retired: `develop` absorbed `website-integration` — merge `4d2c0d4` — so it now carries both
workflows (`non-prod.yml`, `uat-prod.yml`), the Docker/nginx stack, `c308caf` (signup success view), the
merged `ws-website-373` (`05e66ce`) and the distributor→HubSpot work (`deb667a`).

| Branch | State at 2026-10-13 |
|---|---|
| `develop` (`4d2c0d4`) | ⭐ **indexed.** Everything this page describes |
| `website-integration` (`6dc5223`) | **one** commit ahead of `develop`: `6dc5223` "remove gradient" — deletes the `AuthModal` top strip (12 lines, `components/AuthModal.jsx`). Not indexed; cosmetic, no route or page change |

⚠️ **The `AuthModal` strip still exists on `develop`** (`components/AuthModal.jsx:627`, painted as a
background per [the rounded-clip section](#the-auth-modals-rounded-clip--ws-website-373-merged-into-website-integration-pr-7)).
It disappears only if `6dc5223` reaches `develop`. Check which branch a QA build came from before calling
a missing/present strip a bug.

<details><summary>History — why the website was indexed from <code>website-integration</code> (2026-09-12 → 2026-10-13)</summary>

From 2026-09-12 the website indexes were generated from `website-integration` (`deb667a`), because it was
a strict superset of `develop` (`develop` sat 19 commits behind with nothing of its own) and was the branch
the deploy workflows were shaped around. Indexing `develop` then meant indexing a tree with no
`Dockerfile`, no `nginx.conf` and neither deploy workflow. That reason no longer holds now `develop` has
caught up.

</details>

The repo ships its own `CLAUDE.md`. **The "no API routes, static content only" claim was corrected on
2026-08-26** — it describes the proxy routes accurately, though it predates the fifth
(`/api/distributor-enquiry` — deleted again by WS-714) and the sixth, `/api/website-contact` (`ws-690`), which is **not a proxy at
all** — its "every API route proxies to TCV-Backend" framing is now wrong. Two caveats remain: it points at
`../docs/07-website.md`, a **legacy doc set outside this KB** that nothing here maintains, and it is
still not the authority. Trust this page.

---

## Server/client split — the one hard rule

Everything in `/app` is a **Server Component**. Each page imports its interactive half from
`/views/*Client.jsx`, which carries `'use client'`.

```
app/about/page.jsx           →  views/AboutClient.jsx        ('use client')
app/colorblindness/deutan/…  →  views/DeutanClient.jsx       ('use client')
```

**Never add `'use client'` to a file in `/app`.** The generated route index has a `'use client' in /app?`
column precisely so a regression shows up as a `⚠ yes`.

`/components` holds UI shared across pages; `/views` holds the per-page client component. `@/*` maps to
the repo root (`jsconfig.json`) — always import via `@/`, never with relative `../..` traversal.

---

## The five API routes — a server-side proxy, not a backend

```
POST /api/auth                 → {API_URL}/api/login
POST /api/register             → {API_URL}/api/register
GET  /api/countries            → {API_URL}/api/countries-with-states
POST /api/logout               → {API_URL}/api/logout
POST /api/distributor-enquiry  → {API_URL}/api/distributor-enquiry   ← added on website-integration, now on develop; deleted by WS-714 (PR #75, merged 2026-12-14)
```

They exist to solve **CORS**: the browser only ever talks to the website's own origin, and Next.js
forwards server-side. Consequences worth knowing:

- **No token is ever stored in this app's browser context.** `AuthModal.jsx` posts to `/api/auth` and
  hands off; the SPA at `/app` owns the session.
- **`API_URL` is server-only.** If it is unset, every proxy returns `500 "API_URL is not configured on
  the server."` — a deliberate guard, not a crash.
- Each proxy checks `content-type` before calling `.json()` and returns **502** when the backend replies
  with HTML instead of JSON, logging the first 400 characters. That is the fastest signal that the
  backend is down or misrouted; look for `[/api/auth] Backend returned non-JSON` in the server log.
  ⚠️ **`/api/register` alone also puts the upstream status and body into the 502 *response* — but only
  when `NODE_ENV === 'development'`** (added 2026-08-26). Production keeps the generic message. Do not
  copy that branch into the other three proxies without the same `isDev` guard.
- All five backend targets exist today — verified in
  [INDEXES/CONTRACT_DRIFT.md](INDEXES/CONTRACT_DRIFT.md#tcv-website-proxy-routes);
  `/api/distributor-enquiry` resolves to `API-032`.

⭐ **`/api/distributor-enquiry` (2026-09-12) follows the pattern exactly** — same `API_URL` guard, same
`content-type` check returning 502 with the first 400 characters logged, and a generic 500 on throw. It
correctly does **not** copy `/api/register`'s dev-only body echo. It replaced a `mailto:` link in
`views/DistributorSignupClient.jsx`, so the enquiry now reaches HubSpot through the backend
(`DistributorController@submit`, rate-limited `10/min`) instead of opening the visitor's mail client.
Nothing is stored on the website side. `components/Header.jsx` gained the Distributors entry in the same
line of work.

🔁 **WS-714 (2026-12-11; website PR #75 → `website-integration`, backend PR #415 → `develop`; both merged 2026-12-14): `/distributors/signup` is now an embedded HubSpot form, and this proxy is gone.**
PR #75 deletes `app/api/distributor-enquiry/route.js` and the custom form in
`views/DistributorSignupClient.jsx` (fields, validation, country/state lookup). The page keeps its hero,
breadcrumb and sidebar; its body is `components/HubSpotForm.jsx`, configured by `lib/hubspot.js`
(`embed: 'frame'`, `region: 'na1'`, portal `48248320`, form `1b6a9eac-7f0e-4bd7-b9fb-f624796ea27d`).
Submissions go browser → HubSpot; neither this site nor TCV-Backend sees them. Backend PR #415 switches
the old endpoint off ([SECURITY.md](SECURITY.md#s-17--five-stripe-payment-endpoints-were-public-on-develop)).

- ⭐ The IDs live in `lib/hubspot.js`, not `NEXT_PUBLIC_*`: they are public anyway, and the Dockerfile
  passes no build args (see trap 9 below).
- ☠️ **The frame embed script (`js.hsforms.net/forms/embed/<portal>.js`) runs once per page load, and
  re-inserting it does nothing.** On a second run it finds its own global `window.__HS__FORMS__EMBED__`,
  logs *"only needs to be included once on the page"* and exits without rendering. It finds
  `.hs-form-frame` elements in two ways: a scan of the page on its first run, and a `MutationObserver` on
  `<body>` that searches **only 5 levels** into each *added* node. A Next.js client-side navigation adds the
  whole page as one subtree, so a form box rendered by React sits far deeper than 5 levels and is never
  found.
  - 🔧 **Fixed by website PR #77** (`WS-714` → `website-integration`, open as of 2026-12-14; commits
    `15c9e34`, `76cee06`). As merged in PR #75, `HubSpotForm` re-inserted the script on every mount and
    let React render the `.hs-form-frame` div. So `/distributors` → `/distributors/signup` via a `<Link>`
    rendered nothing, and after 15 s showed the fallback ("The distributor inquiry form is unavailable
    right now"). A full page load always worked. The fix:
    1. React renders an empty container. The effect creates the `.hs-form-frame` div and appends it, so the
       div *is* the added node, at depth 0 for HubSpot's observer. Unmount removes it.
    2. The script is inserted once per page load (looked up by `src`). Its outcome is recorded on the tag
       as `data-state` (`loading` / `loaded` / `error`). A later mount reads that state instead of waiting
       for events that have already fired. A tag in `error` (usually an ad/tracker blocker) is replaced
       with a fresh one: a blocker rejects it again at once, so the fallback shows immediately, not after
       15 s, and a one-off network failure gets a retry.
    3. `failed` / `loaded` reset **during render** when `embed|region|portalId|formId` changes, not in the
       effect. While the fallback shows, the container isn't mounted, so an effect-side reset found no
       container and left "Loading form…" with no timeout. Don't add `failed` to the effect's deps
       instead: the effect resets it, which loops.
  - ☠️ Don't "simplify" this back: don't re-insert or remove the script per mount, don't let React render
    the `.hs-form-frame` div, and don't load the script once with `next/script` while React renders the
    div. Each of these brings the blank-form bug back.
  - ✅ Test with client-side navigation away and back, not only a refresh: that is how the bug got past
    PR #75. To simulate a blocker locally, give the hsforms `<script>` a bogus `integrity` attribute
    before it is appended. It then fires `error` like a blocked request.
- `embed: 'legacy'` supports HubSpot's older `hbspt.forms.create` snippet (`/forms/embed/v2.js`);
  the `.hubspot-form` rules in `app/globals.css` widen its 500 px fieldsets. When `window.hbspt` already
  exists (return visit), it calls `create()` directly. It shares the `data-state` script handling.
- The "send us a message / call us" fallback shows when the IDs are empty, the script fails to load, or
  nothing renders within 15 s. ⚠️ It does **not** cover a wrong or unpublished form ID in frame mode: the
  iframe still loads and shows HubSpot's own error.
- The form's content (e.g. the Waggoner logo at the top) lives in HubSpot's form editor. The iframe is
  cross-origin, so site CSS/JS can't hide parts of it. Remove them in HubSpot (Marketing → Forms → edit
  → Update); no redeploy needed.
- Test submissions may land in HubSpot's **spam** filter. That is HubSpot's classification, not a site
  bug: mark them "Not spam" in the form's submissions, and test with realistic data.
- ⚠️ **Open (review of PR #75):** the old backend route sent `allowUpdatingExistingContact: false`. A
  HubSpot embedded form normally updates an existing contact on an email match, so an anonymous visitor
  may overwrite a real contact's name, company and phone. Needs confirming by whoever owns HubSpot.
- If the commented-out CSP in `nginx.conf` is ever enabled, it must allow `js.hsforms.net` in both
  `script-src` and `frame-src` (the form iframe is served from there), or every visitor gets the fallback.
- On a 375 px phone the form is ~260 px wide (card padding + HubSpot's own padding). `InfoPageLayout`
  was left alone on purpose, since other pages share it.
- To bring the custom form back: revert website commit `3e2de6e` and set `DISTRIBUTOR_ENQUIRY_ENABLED=true`
  on the backend ([ENVIRONMENT.md](ENVIRONMENT.md)).

☠️ **`console.log`/`console.error` in these routes echo the target URL and response fragments** into the
server log. Fine for diagnosis, but they run in production too.

---

## Contact Us form — `/api/website-contact` (`ws-690` / TCV-37, 2026-11-26)

TCV-37: **remove every published email address** from the site and replace it with a Contact Us form.
Branch `ws-690`, cut from `website-integration` (15 commits, 2026-11-26..30, last `75fa184`). **Pending
merge** at the time of writing.

| Piece | File | What it does |
|---|---|---|
| Page | `app/contact/page.jsx` → `views/ContactClient.jsx` | name · email · phone (opt) · organization (opt) · topic (select) · message (≤1500); "Get in Touch" card with phone + socials. In `app/sitemap.js`, the header nav (desktop + drawer), and the footer |
| Shared rules | `lib/contactForm.js` | `CONTACT_TOPICS`, `CONTACT_LIMITS`, `CONTACT_MIN_FILL_MS`, `HONEYPOT_FIELD`, `validateContact()` — imported by **both** the form and the route, so browser and server validate identically. Ships to the browser: never put the recipient here |
| Route | `app/api/website-contact/route.js` | `GET` → `{ token }`; `POST` → validates and sends **one email over SMTP with `nodemailer`** to `CONTACT_TO_EMAIL`, `Reply-To` = the visitor |

⭐ **It is not a proxy.** Unlike the other five routes it never touches `API_URL` or TCV-Backend — it is a
**separate mail path** from the backend's four `Mail::` sites, and nothing is stored anywhere. The
generated [CONTRACT_DRIFT.md](INDEXES/CONTRACT_DRIFT.md#tcv-website-proxy-routes) lists it as _not a proxy_
(`tools/render.php` was taught that on 2026-11-27; before, a route with no `targetUrl` rendered as
"❌ none").

☠️ **Why the odd name.** `/api/contact` on this domain already belongs to Laravel
(`ContactController@submit` → HubSpot, `throttle:10,1` — the SPA's Contact page). The website's nginx is
the edge for both, so a Next.js `app/api/contact` would have to steal that path from the SPA. `9cfe9f3`
renamed it to `website-contact` and added it to the nginx regex `location`
([nginx section](#nginxconf--the-website-is-the-edge-and-the-routing-order-is-load-bearing)). **Do not
rename it back.**

**Spam protection, in order** (`POST`):

1. **Honeypot** — a hidden `website` field; if filled, a fake `200 "Message sent."` and nothing is sent.
2. **Signed time token** — `GET` issues `<issuedAt>.<HMAC-SHA256(issuedAt, CONTACT_FORM_SECRET)>`. Valid
   for 2 h; a submission **sooner than 3 s** (`CONTACT_MIN_FILL_MS`) after issue gets the **same fake
   success** and is dropped. Bad/expired → `400` (the form refetches a token).
3. **Rate limit** — 5 per IP per 10 min, **in-memory per Node process** (resets on restart, not shared
   across replicas). `429` when hit. Keys on `X-Real-IP` — see the trap below.
4. **Validation** — `validateContact()` again server-side, plus ≤3 links in the message. `422` with
   `{ errors: { field: msg } }`, which the form maps back onto its fields.

Mail: `MAIL_ENCRYPTION=tls` → STARTTLS (587), `ssl` → implicit TLS (465); same variable names as
TCV-Backend's Laravel mail config (`2a0e945` switched from `SMTP_*`). Subject is `Testing Color Vision -
Contact Us`, matching the prefix the backend's `PrefixEmailSubject` listener stamps. The HTML body copies
the backend `dynamic-template` look and **escapes every visitor value**; header values are forced onto
one line. `MAIL_DEBUG=true` logs the SMTP conversation. In **dev with no `MAIL_HOST`** the email is printed
to the console instead; in **production** a missing `CONTACT_TO_EMAIL` / `MAIL_HOST` / `MAIL_FROM_ADDRESS`
is a `500`, and an SMTP failure a `502` with the SMTP reply logged.

Review fixes (2026-11-27, `ws-690` review):

- ☠️ **Silent message loss** — when the token fetch on page load failed, or on a retry after a `400`, the
  form fetched a fresh token *at submit time* and posted at once — under 3 s, so the server's bot branch
  returned a fake success and the visitor's message vanished. `ContactClient` now records when its token
  arrived and waits out `CONTACT_MIN_FILL_MS` before posting. **Any client of this route must do the same.**
- `Dockerfile` had dropped `--frozen-lockfile` to get past a lockfile mismatch (`yarn.lock` keyed
  `nodemailer@^7`, `package.json` asked `^7.0.13`). Lockfile re-keyed and the flag restored — see trap 13.
- The ten new env vars were added to `.env.example`.

Follow-up (2026-11-30, `75fa184` "link update"):

- **Legal pages now point at `/contact` too**, so the TCV-37 open question (below) is closed: the site
  publishes **no email address anywhere**. `LEGAL_CONTACT_EMAIL` was deleted from `lib/legalLinks.js`.
  `RefundPolicyBody` ("Send us a message through our Contact Us page…") and `AccessibilityClient`
  ("Contact form:") use `<Link href="/contact">`. In `lib/legalContent.js` the two Terms sentences that named
  `sales@waggonerdiagnostics.com` now say "Contact Us page", and `TermsClient`'s `linkify()` turns **every
  literal `Contact Us`** in the copy into a `/contact` link (it used to turn email addresses into `mailto:`).
  ⚠️ So any future Terms copy containing the words "Contact Us" becomes a link automatically, and an email
  address pasted into `legalContent.js` is **no longer** linked — it would render as plain text and
  quietly break TCV-37.
- ☠️ **nginx `X-Real-IP` changed for the Next.js API block only**: `$realip_remote_addr` → `$remote_addr`
  (the post-`real_ip` address). Every other `location` still sends `$realip_remote_addr`. This fixes the
  "behind a load balancer every visitor shares one bucket" case, but makes the Contact Us rate limit
  **forgeable when nothing appends to `X-Forwarded-For` in front of this nginx** — see trap 14.

**Emails removed** (TCV-37): every `info@waggonerdiagnostics.com` / `sales@testingcolorvision.com`
`mailto:` in the footer (text + mail icon), `Pricing.jsx` (Unlimited CTA now `href="/contact"`), every
info/test sidebar (`Sidebar`, `TestsSidebar`, `ColorblindnessSidebar`, `InfoPageLayout`, the five Advice
views), `DistributorSignupClient` (link + error string) and `InterestingLinksClient`. The home page's
`ORG_SCHEMA.contactPoint` swapped `email` for `url: …/contact`. The legal pages'
`sales@waggonerdiagnostics.com` (`lib/legalLinks.js`, `lib/legalContent.js`) was at first left as
client-supplied legal copy, then replaced by `75fa184` (above). ✅ **No email address is published on the
site** as of `ws-690`. (The SPA's `ContactPage.js` and the backend's `EmailSignature` still carry
addresses — different repos, out of TCV-37's scope.)

---

## Dev-only rewrites

`next.config.mjs` adds rewrites **only when `NODE_ENV === 'development'`**:

| Source | Destination | Why |
|---|---|---|
| `/app/:path*` | `http://localhost:3000/app/:path*` | serve the React SPA through the same origin |
| `/backend/:path*` | `${API_URL}/:path*` | relative Axios paths (`axiosInstance.get('api/validate-token')`) |
| `/api/:path*` | `${API_URL}/api/:path*` | absolute Axios paths (`axiosInstance.get('/api/users/1')`) |

Local setup: set `REACT_APP_BASE_URL=http://localhost:3001/backend/` in `TCV-Frontend/.env.local` so the
SPA's calls become same-origin.

**In production these rewrites do not exist** — nginx does the routing. ⭐ **Corrected 2026-09-09:** that
nginx is now **this repo's own `nginx.conf`**, not `TCV-Frontend/nginx.conf` / `nginx.integration.conf`
as this page said while the website had no deployment of its own. The website container is the **edge**;
it proxies to the SPA, not the other way round. See [Deployment](#deployment--docker-nginx-and-two-github-workflows).

A behaviour that works in dev and 404s in production is still almost always this difference — but the
rewrite table above and the nginx `location` blocks below are now **two independently maintained copies
of the same routing decisions**, so check both.

Next.js **built-in API routes take precedence over rewrites**, so `/api/auth`, `/api/register`,
`/api/countries` and `/api/logout` hit the local handlers even in dev while everything else under
`/api/*` is forwarded.

---

## Deployment — Docker, nginx and two GitHub workflows

New since the `3ec94ec` sync (`49571b1` onward, 2026-09-05..09). The website went from "no deployment of
its own" to **owning the front door for the whole product**.

### The container

`Dockerfile` — three stages on `node:22-alpine`: `deps` (`yarn install --frozen-lockfile` behind a
BuildKit cache mount), `builder` (`yarn build`), `runner` (copies `public`, `.next/standalone` and
`.next/static`, boots `node server.js` under `tini`). This is what `output: 'standalone'` exists for.

`docker-compose.yml` — two services on the **external** `tcv_network`, the same network the backend
compose file uses:

| Service | Container | Notes |
|---|---|---|
| `nextjs` | `frontend-next-tcv` | image pulled from ECR by tag; **`expose: 3000`**, never published |
| `nginx` | `frontend-nginx-tcv` | `nginx:1.27-alpine`, host **80** → 80, mounts `./nginx.conf` read-only |

☠️ **The container listens on `3000`, not the `3001` `package.json` uses.** `ENV PORT=3000` in the
Dockerfile and `PORT: "3000"` in compose. `3001` is a local-dev convention only — it exists so the SPA
can hold `3000` on a developer's machine. Do not "fix" one to match the other.

### `nginx.conf` — the website is the edge, and the routing order is load-bearing

Two upstreams: `nextjs_upstream` → `frontend-next-tcv:3000`, `react_upstream` → `frontend-app-tcv:80`.
`location` blocks, in the order nginx resolves them:

| Match | Goes to | Why it is where it is |
|---|---|---|
| `~ ^/api/(auth\|register\|countries\|logout\|website-contact)(/\|$)` | **Next.js** | a regex, so it beats the `/api/` prefix block. `website-contact` added by `ws-690` |
| `/api/` | React nginx → Laravel | everything else |
| `/app` | React nginx | the SPA |
| `/images/` | Next.js, **`404` → `@images_fallback`** → React nginx | marketing images live in Next's `/public`; backend-served ones do not |
| `/_next/static/` | Next.js | `max-age=31536000, immutable` — safe, the names are content-hashed |
| `/` | Next.js | `proxy_buffering off`, **required for App Router RSC streaming** |

☠️ **Adding a file under `app/api/` is a two-repo-file change.** The regex above is a hardcoded list of
five names. A new route handler that is not added to it falls through to the `/api/` block and is
proxied to **Laravel**, which answers `404` — in production only. Dev works, because there the Next.js
handler wins by framework precedence and no nginx is involved. The config says so in a comment; believe
it.

⚠️ **`distributor-enquiry` is not in the regex** (still true on `ws-690`). It does not 404 only by luck:
Laravel has the **same path** (`API-032`), so in production the browser's request skips the Next.js
proxy and hits the backend directly. Harmless today; a change made to the Next.js proxy alone will not
reach production. Moot once WS-714 merges: the Next.js handler is deleted and nothing calls the path.

⚠️ `set_real_ip_from 0.0.0.0/0` with `real_ip_header X-Forwarded-For` **trusts a client-supplied
`X-Forwarded-For` from anywhere**. The file carries its own `# restrict in production` comment, still
unactioned. The security headers (`X-Frame-Options`, `nosniff`, HSTS, `Referrer-Policy`) are set; the
**CSP line is commented out**.

⚠️ **`X-Real-IP` is not the same in every block.** The Next.js API regex block sends
`X-Real-IP $remote_addr` (post-`real_ip`, i.e. taken from `X-Forwarded-For`) since `75fa184` (`ws-690`,
2026-11-30); every other block still sends `$realip_remote_addr` (the TCP peer). With
`real_ip_recursive` off, `$remote_addr` is the **last** `X-Forwarded-For` entry. Trap 14.

Access logs are JSON (`json_combined`) and health-check noise is filtered out by a `map` chain — `/health`,
`/api/health` and any `ELB-HealthChecker` user agent are excluded. So **a missing log line is not
evidence a request never arrived.**

### The two workflows

Both are `workflow_dispatch`-only, both run every real step on **self-hosted runners**, one per
environment, and both build the image on the deploy runner rather than a hosted one.

| | `non-prod.yml` — `TCV-WEBSITE(Dev/QA)` | `uat-prod.yml` — `TCV-WEBSITE(uat/prod)` |
|---|---|---|
| Environments | `dev` · `qa` | `uat` · `prod` |
| Region | `us-east-1` | ⚠️ **`us-east-2`** |
| Runners | `tcv-website-dev` / `-qa` | `tcv-website-uat` / `-prod` |
| Approval | none | ⭐ `trstringer/manual-approval@v1`, **1 approval from `Dynamisch-Thiru`**, as a GitHub issue |
| Default branch input | `develop` | ☠️ **`uatelop`** |

Jobs are the same six in both: detect-environment → build-and-push → check-disk-space → deploy →
notification / failure-notification.

☠️ **`uat-prod.yml`'s `branch_to_deploy` defaults to `uatelop`, which is not a branch.** Almost certainly
a typo for `develop`. Dispatching uat or prod without editing that field fails at checkout — noisily, so
it is a nuisance rather than a hazard, but it means **nobody has yet run that workflow on its defaults.**

⭐ **This is the production pipeline [DEPLOYMENT.md](DEPLOYMENT.md) says does not exist.** That statement
is still true of `TCV-Backend`; it is no longer true of the product.

### How configuration actually reaches the app — read this before debugging an env var

One secret, `FRONTEND_ENV`, holds the whole `.env` body, and it is consumed **twice, for two different
purposes**:

1. **Build job** — written to `.env` in the checkout *before* `docker build`, then deleted in an
   `if: always()` step. `yarn build` reads it, so this is the only point at which a **`NEXT_PUBLIC_*`**
   value can be inlined into the client bundle.
2. **Deploy job** — written to `/opt/workspace/tcv-website/.env` (`chmod 600`) with `ECR_REGISTRY`,
   `ECR_REPOSITORY` and `IMAGE_TAG` appended, for `docker compose` to interpolate. This is where
   **`API_URL`** comes from, correctly, at runtime.

☠️ **`NEXT_PUBLIC_*` is baked at build time and cannot be changed by redeploying.** Compose passes
`NEXT_PUBLIC_API_URL` in the `nextjs` service environment, and that line **does nothing at all**: no
source file reads it, it is absent from `.env.example`, and a runtime env var cannot reach an
already-compiled client bundle regardless. Meanwhile `NEXT_PUBLIC_DASHBOARD_URL`, which *is* read
(`Pricing.jsx`), is **not** in compose — and does not need to be, because it was inlined during the
build. Changing it requires a **rebuild**, not a restart.

⚠️ Trap 4 below still stands, and the stray `NEXT_PUBLIC_API_URL` line is exactly the mistake it warns
about, caught before it did any harm. Delete the line rather than wiring it up.

⚠️ **There is no `.dockerignore`.** `COPY . .` in the builder stage therefore copies `.git` and the
build-time `.env` into the build context and the builder layer. Neither reaches the runtime image —
that stage copies only `public`, `.next/standalone` and `.next/static` — so the secret does not ship,
but the build context is far larger than it needs to be, and the margin is thinner than it looks.

The image tag is the **8-character commit SHA**. Redeploying the same commit reuses the tag, so
`docker compose pull` is a no-op; to force a rebuild you need a new commit.

---

## Content architecture

| Route family | Layout | Pattern |
|---|---|---|
| `/advice/*` (5) · `/colorblindness/*` (9) | `InfoPageLayout` | props: `breadcrumb`, `badge`, `heading`, `subheading`, `sections[]`, `sidebar` |
| `/test/*` (9) | `app/test/layout.jsx` + `TestsSidebar` | gradient hero |
| `/terms-of-service` · `/refund-policy` · `/accessibility` (PR #43, pending) | `InfoPageLayout` (gradient hero since ws-713) | sidebar = `LEGAL_SIDEBAR`; see [Legal pages](#legal-pages--terms-refund-accessibility-2026-11-24-pr-43) |
| `/`, `/about`, `/pricing`, `/distributors`, `/distributors/signup` | root layout | bespoke |
| `/faqs` (Learn → FAQs) · `/test/faqs` (FAQs on Tests) | `InfoPageLayout` via `views/FaqClient.jsx` | two fixed, ordered lists — see [FAQ split](#faq-split-and-order-gradient-page-headers--ws-713-2026-12-07-branch-ws-713-unmerged) |

Two React contexts, no Redux/Zustand:

| Context | Purpose |
|---|---|
| `ThemeContext` | Single fixed brand theme `BRAND_THEME` (Logo Blue `#1450a0`; the header theme picker was removed in WS-706); components read `theme.hex` / `.bg` / `.hoverBg` / `.text` / `.hoverText` and apply them as **inline styles**, keeping the brand colour defined in one place |
| `CVDContext` | The colour-vision-deficiency simulator — `CVD_CONDITIONS`, `CVD_SEVERITIES`, `CONDITION_TO_TAB` |

`SmoothScrollProvider` wraps content with GSAP ScrollSmoother **on desktop only** (disabled via
`isTouchDevice()`). The DOM structure `#smooth-wrapper > #smooth-content` **must be preserved** or GSAP
silently stops working.

---

## Plate counts — the numbers QA already corrected once (`edc69f8`, 2026-09-08)

The same physical test is described on four pages, and they disagreed with each other and with the
product for as long as the site has existed. `947ddc6` spotted the conflict and deliberately **did not
guess**; `edc69f8` fixed it after QA confirmed the real figures. **These are the confirmed numbers — do
not re-derive them from page copy:**

| Section | Scored plates | Note |
|---|---|---|
| General / adult | **25** | plus **1 demo plate** = **26 delivered**. ⚠️ The "PiPiC 26-Plate Edition" label is retired — now "PIPIC 24 Plate Edition" (WS-668 decision, applied in WS-688/TCV-15) — see [Test naming](#test-naming--ws-668-2026-11-17-pr-38) |
| Protan | 32 | confirmed correct, never changed |
| Deutan | 32 | confirmed correct, never changed |
| Tritan | 12 | confirmed correct, never changed |
| **Site-wide total** | **101** | `25 + 32 + 32 + 12`, plus the one demo plate |

Pages carrying these figures: `TestOverviewClient.jsx`, `TestCredibilityClient.jsx`,
`TestExamplesClient.jsx`, `TestInstructionsClient.jsx`. **Change one, change all four.**

✅ **Pass threshold resolved (TCV-10).** The Instructions page (`views/TestInstructionsClient.jsx`, the
`/test/instructions` Waggoner CCVT tab) said a user *"must correctly identify 26 of the 29 plates"* — a
threshold against the **old** 29-plate count, deliberately left alone in `edc69f8` because the corrected
figure is a business decision (`26/29` is not `22/25`). The business-confirmed figure is now
**23 of the 25 plates** (branch `TCV-10-instructions-plate-count`, cut from `website-integration`). Do not
re-derive it by ratio.

⚠️ TCV-10 was scoped to `/test/instructions` only. `views/AdultTestInstructionsClient.jsx:41`
(`/test/adult-instructions`) still says "one demo plate and 29 test plates" — a known stale count, left
alone by decision, not an oversight. Branch note: `develop` is stale for the Website (it still shows 29 and
`105` on these pages); the base for this work is `website-integration`.

⚠️ The earlier `24-Plate Edition` label was not a different edition — it was the same wrong count under
another name, and was changed to `26-Plate Edition`. **2026-11-17 update:** the client's naming decision
(WS-668) now says the plate set, *if it must be named at all*, is **"PIPIC 24 Plate Edition"** — which
contradicts the 25 + 1 = 26 figure above. Unresolved; see the next section.

---

## Test naming — WS-668 (2026-11-17, PR #38)

**Client decision:** the specific test is **"Waggoner CCVT - Adult Diagnostic"**; the whole suite is
**"Waggoner CCVT"**. "Waggoner PIPHRR", "PiPIC 26-Plate Edition" and "26 Plate Edition" are removed; if the
plate set itself must be named, use "PIPIC 24 Plate Edition".

[PR #38](https://github.com/Waggoner-Diagnostics/TCV-Website/pull/38) (`WS-668` → `website-integration`)
did only the listed pages:

| Page | File | Change |
|---|---|---|
| `/test/faqs` | `views/FaqClient.jsx` | "Waggoner PIPHRR" → "Waggoner CCVT" in the Ishihara, "why prefer online", "valid and reliable" answers and the "comparable to" question. "What does PIPHRR stand for?" is **commented out, not deleted** (kept for future) |
| `/test/credibility` | `views/TestCredibilityClient.jsx` | title → "Pseudoisochromatic Plate Ishihara Compatible" (edition suffix dropped; superseded by WS-688/TCV-15 below) |
| `/test/adult-instructions` | `app/test/adult-instructions/page.jsx` | meta description uses "Waggoner CCVT - Adult Diagnostic" |
| same | `views/AdultTestInstructionsClient.jsx:36`, `app/test/layout.jsx:37` | subheading uses the same wording |

### WS-688 / TCV-15 — PIPIC 24 Plate Edition naming (2026-11-25)

[PR #44](https://github.com/Waggoner-Diagnostics/TCV-Website/pull/44) (`WS-688/TCV-15` → `website-integration`):

| Page | File | Change |
|---|---|---|
| `/test/overview` | `components/TestOverviewClient.jsx` | "PiPiC 26-Plate Edition" → **"PIPIC 24 Plate Edition"** |
| `/test/credibility` | `views/TestCredibilityClient.jsx` | title → **"Pseudoisochromatic Plate Ishihara Compatible (PIPIC) 24 Plate Edition"** |

Only labels changed; the overview's "26 total" description sentence is intentionally untouched (see below).

### Hero image + credibility citations (2026-11-27)

Branch `feat/hero-image-credibility-citations` (cut from `website-integration`, **not** from `WS-688/TCV-15`, so it
does not contain the PIPIC 24 rename above — expect a trivial merge if both land). Commits `5af1a9f`, `adec6b4`.

| Area | File | Change |
|---|---|---|
| Home hero carousel, slide `clinically-validated` (array index 0) | `components/HeroCarousel.jsx:12` | image `/images/hero-carousel-1.jpg` → `/images/hero_carousel_3_ishihara_vision_test.webp`; the old jpg was **deleted** (nothing else referenced it). Requested as "the 2nd hero image" but the path given was `hero-carousel-1.jpg`, which is the **first** slide — confirm if the 2nd slide (`hero-carousel-2.jpg`) was meant |
| `/test/credibility` "Published Research Articles" | `views/TestCredibilityClient.jsx` | the 4 old Cotter/Barnhardt/preliminary-validation entries replaced by **8 APA citations** (Almustanyir 2025, Cole 2004, Gao 2023, Jung 2025, Ng 2015, Simunovic 2016, Walsh 2016, Zhang 2025), each with a doi.org link |

Citation data lives in the `ARTICLES` array (`authors, year, title, journal, volume, issue?, pages, doi`);
`SORTED_ARTICLES` sorts **newest first**, ties alphabetical by first author. Add a paper by appending an object.

Citation card UI (decided with the client contact, friendly rather than strict APA):
- number (`1.`) bold in `theme.hex`, no background circle;
- bold title (`text-base`, trailing period stripped) → italic journal, *volume*(issue), pages + year pill →
  `By:` line listing **all** authors (no "et al.") → "View article ↗" link (`theme.hex`, semibold, underline on
  hover — same style as other in-content links, e.g. `Pricing.jsx`) + `doi:` text in `text-gray-600`;
- the `doi:` text is `hidden sm:inline` — **hidden on mobile** to avoid ugly wrapping.

Notes: the three `/test/credibility/*` sub-pages (`cvtme-evaluation`, `cvtme-testability-special-olympics`,
`neitz-vs-cvtme-intellectual-disabilities`, data in `lib/credibilityArticles`) still exist but, on
`website-integration`, were not linked from the list — nothing was removed. The 3 product cards in "About Dr.
Terrace L. Waggoner" keep their indigo number circles (only the citation numbers were restyled).

Later change ([PR #46](https://github.com/Waggoner-Diagnostics/TCV-Website/pull/46), merged): the **Cole 2004**
entry is commented out in `ARTICLES` because its DOI link does not open the published article. The list now shows
**7** citations. Uncomment it once a working link is found.

### U.S. Navy validation section on `/test/credibility` (2026-11-30, [PR #47](https://github.com/Waggoner-Diagnostics/TCV-Website/pull/47))

Branch `feat/navy-validation-section`, cut from and PR'd into `website-integration`. Commit `34a1b0b`.
**Pending merge.**

| Area | File | Change |
|---|---|---|
| New section **"U.S. Navy Validation"** (shield-check icon), placed **between** "About Dr. Terrace L. Waggoner" and "Published Research Articles" | `views/TestCredibilityClient.jsx` (2nd object in the `sections` array) | a plain paragraph (the client asked for **no** indigo card/box): "The test has been validated in a study by the U.S. Navy. To review a PDF of the poster, please click here:", then the link **"Preliminary Validation of a Computerized Color Vision Test (PDF) ↗"**. It is styled like "View article" (`theme.hex`, semibold) and opens in a new tab |
| Poster file | `public/downloads/navy-validation-poster.pdf` (~550 KB) | served at `/downloads/navy-validation-poster.pdf`, next to `color-blind-essentials.pdf` |

Why it has its own section and is not in the citation list: the poster has no DOI and no printed year, and
`SORTED_ARTICLES` sorts by year and builds every link from the DOI. It also fills the "clinical validation" that the
page's meta description (`app/test/credibility/page.jsx`) already mentions.

⚠️ **Open with the client:** the poster (CDR Picken, CDR Mann, CAPT Rings, Naval Aerospace Medical Institute
(NAMI), Pensacola) says **NAMI developed** the "CCVT" and never names Waggoner. Confirm that "The test has been
validated…" is acceptable wording before release. Key numbers from the poster, in case the client wants a supporting
line (not on the page now): every one of the 35 color-deficient applicants was correctly identified, confirmed by
Nagel anomaloscope (p < 0.001). Sensitivity: CCVT 1.00, anomaloscope 1.00, Ishihara 0.80, FALANT 0.52.
The old citation list had a title-only entry with this exact title. Commit `5af1a9f` removed it when it added the
APA citations above, so this section brings the study back as a link to the PDF.

⚠️ **Local dev trap (Windows):** starting `yarn dev` from Git Bash (`/d/...`, lowercase drive) makes webpack load
Next twice (`d:\` vs `D:\`) and every page throws "invariant expected app router to be mounted" from
`Header.js` `useRouter()`. Start from an uppercase `D:\` path (PowerShell/cmd) and clear `.next`.

⚠️ **Deliberately left open — do not "finish" these without confirmation:**
- `components/TestOverviewClient.jsx` (`/test/overview`): the heading was renamed in WS-688/TCV-15 (below), but
  the description still says "1 demo + 25 scored (26 total)", which conflicts with "24 Plate". The client is
  confirming the counts; do not change that sentence until they do.
- **Suite-name sweep skipped by decision:** `app/layout.jsx`, `app/page.jsx`, `app/pricing/page.jsx`,
  `app/about/page.jsx`, `views/AboutClient.jsx`, `components/TestingPath.jsx`, `views/TestExamplesClient.jsx`,
  `app/test/overview/page.jsx`, `app/test/credibility/page.jsx`, `views/HospitalInfoClient.jsx` and
  `app/test/layout.jsx:11` still say "Waggoner Computerized Color Vision Test". Not an oversight.
- **Pediatric test naming is undecided** (`views/TestInstructionsClient.jsx:24` "Waggoner Pediatric CCVT",
  `TestExamplesClient`, `app/advice/parents/page.jsx`). The "Adult Test Instructions" heading, breadcrumb and
  sidebar label were left as is.
- The `/faq` JSON-LD in `app/faq/page.jsx` had no PIPHRR text **on `website-integration`**; the PIPHRR
  wording exists only in the stale `develop` copy.

☠️ **Branch trap found doing this:** on 2026-11-17 `develop` was **0 ahead / 81 behind** `website-integration`
(local and `origin` agree), contradicting the 2026-10-13 branch note above. `develop` has no
`/test/faqs` topic split and already says "24 Plate Edition". Wording from the client's change requests
matched `website-integration`, so WS-668 was cut from it. Confirm the base branch before any website work.

☠️ **Process trap:** the first commit of WS-668 carried an unrelated `.env.example` edit (`API_URL` set to a
shared dev URL). It was removed by amending and force-pushing with `--force-with-lease`; the PR now lists
only the five naming files. `.env.example` must keep `API_URL=http://localhost:8000`.

Two more content claims are flagged unverified and still live on the FAQ page: the **"U.S. Army"** and
**"Kaiser Permanente"** customer references. Treat them as unconfirmed until someone with authority says
otherwise. *(2026-12-07, checked during ws-713: neither string appears anywhere in the website's `app/`,
`views/`, `components/` or `lib/` on branch `ws-713` — they are no longer live. Re-check before re-adding them.)*

---

## SEO, canonicals and legacy URLs (2026-11-17)

The old PHP site's URLs (`/tcv-protan.php`, `/about-us.php`, …) were never carried over; production
returned **404** for all of them. Source: the SEO consultant's "Website Migration SEO Recommendations".

| Thing | Where | Behaviour |
|---|---|---|
| Canonicals | `alternates.canonical` in each `app/**/page.jsx`; `metadataBase` in `app/layout.jsx` | Self-referencing, absolute on `https://www.testingcolorvision.com` |
| Title template | `app/layout.jsx` | `'%s \| TestingColorVision'`; the homepage uses `title.absolute` |
| `robots.txt` | `app/robots.js` | Dynamic by `Host`: `uat`/`dev`/`qa`/`stage`/`staging`/`localhost` → `Disallow: /`; any other host → allow all except `/app/`, `/api/` |
| `sitemap.xml` | `app/sitemap.js` | Hand-kept list of 34 routes — add new pages here |
| Old-URL redirects | `lib/legacyUrls.mjs` → spread into `redirects()` in `next.config.mjs` | 45 permanent 301s, old URL → final page, no chains. Matching is case-insensitive |

**Option B was chosen** (new clean URLs + 301s), not "keep the old `.php` URLs". Keep the redirects **at least one year**.
Rewrites were tested as the alternative: they work (incl. query-string via `has`, and a 301 from new→old does not loop), but
it would mean ~400 hard-coded `href`s, every `canonical`, and the `pathname === href` active-link checks all changing together.

☠️ **Traps here:**
- `lib/legacyUrls.mjs` must stay `.mjs` — `next.config.mjs` imports it and `package.json` has no `"type": "module"`.
- A 301 keeps the query string: `/test-instruction.php?type=sample` lands on `/test/instructions?type=sample`.
- The three `credibility-article*.php` pages were **rebuilt** as `/test/credibility/cvtme-evaluation`,
  `/cvtme-testability-special-olympics`, `/neitz-vs-cvtme-intellectual-disabilities` (text in `lib/credibilityArticles.js`),
  and their old URLs 301 to them. `anamalous-trichromacy.php` 301s to the existing anomalous-trichromacy page, which already holds all its text.
- **Decided not to rebuild** `tcv-pediatric-test-instruction.php`, `test-listing-visitor.php`, `test-instruction.php?type=sample`
  and `sample-test-ques.php` (pediatric pages were removed in TCV-13; the others are test-player screens). They 301 to the nearest page
  (`/test/overview`, `/test/overview`, `/test/instructions`, `/test/examples`) — a guess the SEO owner has not signed off.
- Old-site content was restored on `/faq` (old Q&As in `views/FaqLegacyEntries.jsx` — since ws-713 they are the first nine entries of `LEARN_FAQS` on `/faqs`), `/about`, `/colorblindness/interesting-links` (⚠️ that restore brought back a dead link and a thank-you that TCV-32 had removed — removed again in [WS-723](#interesting-links-cleanup--ws-723-2026-12-16))
  and `/colorblindness/anomalous-trichromacy`. The other matched pages were **not** diffed against the old site.
- The Rabin PowerPoint and "Color Blind Essentials" PDF from Interesting Links are now in `public/downloads/`; the old `/includes/fckeditor/.../file/*` URLs 301 to them (45 redirects total).
- The old site (`compare.testingcolorvision.com`) has a wrong-name certificate plus HSTS: normal Chrome gives no "Proceed" link; use incognito.
- `/app/*` is the React SPA behind nginx; a redirect to `/app/login` only works through the edge, not on a bare Next.js server.
- The FAQ page lives at `/faqs` (was `/faq`, renamed per SEO feedback; `/faq` and `frequently-asked-questions.php` 301 to it). Meta keywords were removed site-wide; titles/descriptions for several pages were set to the SEO team's exact wording.
- Old `/v2/login`, `/v2/sign_up`, `/v2/login/forgot` redirect to the SPA routes `/app/login`, `/app/register`, `/app/forgot-password` (routes from `TCV-Frontend/src/router`).
- Production pages send `s-maxage=31536000`; any CDN/cache in front needs a purge after a redirect or metadata change.
- No analytics / Search Console tag exists anywhere in this repo.
- **Not done:** content-parity check of the remaining ~26 matched pages, baseline and monitoring (SEO owns those).

## Legal pages — Terms, Refund, Accessibility (2026-11-24, [PR #43](https://github.com/Waggoner-Diagnostics/TCV-Website/pull/43))

Branch `feat/legal-pages`, cut from and PR'd into `website-integration` (**not** `develop`, which is stale for
the Website). Content source: the client's "TCV Legal Pages.docx". **Pending merge** — until PR #43 lands, the
pages and the generated `WEBSITE_ROUTE_INDEX.md` / `FILE_INDEX.md` will not show them; regenerate after merge.

| Route | Files | Notes |
|---|---|---|
| `/terms-of-service` | `app/terms-of-service/page.jsx` → `views/TermsClient.jsx`, copy in `lib/legalContent.js` | intro + 18 titled sections; the refund section is rendered from the shared `RefundPolicyBody`. Every literal "Contact Us" in the copy is auto-linked to `/contact` by `linkify()` in `TermsClient` (until `75fa184` it linked email addresses to `mailto:` instead) |
| `/refund-policy` | `app/refund-policy/page.jsx` → `views/RefundPolicyClient.jsx` | body is `components/RefundPolicyBody.jsx` (shared with Terms — **edit refund wording there only**) |
| `/accessibility` | `app/accessibility/page.jsx` → `views/AccessibilityClient.jsx` | "Last Updated: 11 Nov 2026" lives in the sidebar `meta` card, not the heading |

- **One link list:** `lib/legalLinks.js` (`LEGAL_LINKS`, `LEGAL_SIDEBAR`; `LEGAL_CONTACT_EMAIL` was removed by `ws-690`) feeds the
  footer's new **Terms & Policies** column (`components/Footer.jsx`, grid now `lg:grid-cols-5`), the page
  sidebars, and `app/sitemap.js`. Adding a legal page = add it to `LEGAL_LINKS` + create the route.
- **Renaming/moving a legal route also breaks the SPA checkout** — TCV-Frontend hardcodes these paths in
  `src/constants/legalLinks.js` (WS-663, see [BILLING_CONTEXT](CONTEXT/BILLING_CONTEXT.md)).
- **`InfoPageLayout` gained a `meta` sidebar widget** — `{ type: 'meta', title, value }` renders a small card with
  a calendar icon. On mobile the sidebar stacks after the content cards, so it sits just above the in-page links.
- **Breadcrumb is `Home › Page`.** "Terms & Policies" is a badge only: there is no parent page to link to, so it
  was removed from the trail rather than shown as dead text.
- **EULA Terms is not built.** Add `{ label: 'EULA Terms', href: '/eula' }` to `LEGAL_LINKS` when its content arrives.
- ⚠️ **Content left as supplied, needs client confirmation:** the Accessibility text claims the **UserWay
  widget** is installed — nothing in this repo loads it (only the in-house Vision Mode panel). The docx email
  `waggonerdiagostics.com` was a typo and is `waggonerdiagnostics.com` here. Terms and Refund show no
  "Last Updated" date.
- **No legal emails any more.** The legal pages used `sales@waggonerdiagnostics.com` until `ws-690` (TCV-37,
  `75fa184`, 2026-11-30) replaced every one with a link to `/contact` — Refund Process, Accessibility "Contact
  form:", and the Terms "Accepted Payment Methods" / "Submissions and Ideas" sentences. After that branch the
  site publishes **no** email address. See [Contact Us form](#contact-us-form--apiwebsite-contact-ws-690--tcv-37-2026-11-26).

---

## ☠️ Traps

1. **The repo's own `CLAUDE.md` undercounts the API routes.** It lists four proxies; there are six routes —
   five proxies plus `/api/website-contact`, which proxies nothing (`ws-690`).
2. **`'use client'` belongs in `/views`, never in `/app`.** The route index flags violations.
3. **Rewrites are dev-only.** Production routing lives in nginx — **this repo's own `nginx.conf` since
   `49571b1`**, no longer the SPA's. The two are separate copies of one routing decision.
4. **`API_URL` has no `NEXT_PUBLIC_` prefix on purpose** — adding one would ship the backend URL to the
   browser and reintroduce the CORS problem the proxies exist to avoid. ⚠️ `docker-compose.yml` passes a
   stray, unread `NEXT_PUBLIC_API_URL`; delete it rather than wiring it up.
5. **Theme colours must be inline styles.** Tailwind cannot compile a runtime value; a `bg-[${hex}]`
   will not exist in the built CSS.
6. **Use yarn.** `package-lock.json` was deleted on 2026-08-26 (re-checked on `ws-690`: still gone); npm
   would produce a divergent tree and recreate it.
7. **This site and the SPA are separate deployments** on separate ports. A "login is broken" report may
   belong to either — check whether the failure is at `/api/auth` (here) or after redirect to `/app`
   (there). **This site's nginx is now in front of both**, so it is also the first place to look.
8. ☠️ **A new file under `app/api/` needs a matching name in `nginx.conf`'s regex `location`** or it
   404s in production while working perfectly in dev. Five names are hardcoded there since `ws-690`
   (`website-contact` added; `distributor-enquiry` is absent and only works because Laravel has the same path;
   WS-714 deletes that handler).
9. ☠️ **`NEXT_PUBLIC_*` values are frozen at image-build time.** Changing one and redeploying the same
   image does nothing. Only `API_URL` and friends are live at runtime through compose.
10. ⚠️ **The deployed container listens on `3000`, not `3001`.** `3001` is a dev-only convention that
    keeps `3000` free for the SPA locally.
11. ☠️ **Plate counts appear on four pages, plus a stale 29 on `/test/adult-instructions`.** The
    Instructions page's pass threshold is now `23 of the 25` (TCV-10). See the plate-count section.
12. ☠️ **`AuthModal`'s top gradient strip is a *background*, not a child element** — `ws-website-373`
    (2026-09-09, merged as PR #7 `05e66ce`, on `develop` via `4d2c0d4`). See below; do not "simplify" it back into a child `<div>`.
13. ☠️ **Never drop `--frozen-lockfile` from the `Dockerfile` to get a build through.** `ws-690` did, to
    get past `yarn.lock` keying `nodemailer@^7` while `package.json` asked `^7.0.13` — so every image then
    resolved its own tree. The fix is `yarn install` locally and committing the re-keyed `yarn.lock`;
    `yarn install --frozen-lockfile` passing locally is the check. Restored in the 2026-11-27 review.
14. ☠️ **The Contact Us rate limit is only as good as `X-Real-IP`, and that header changed.** Until
    `75fa184` (2026-11-30) nginx set it to `$realip_remote_addr` — the TCP peer: unspoofable, but behind a
    load balancer every visitor shared one bucket (**5 messages per 10 minutes for the whole site**).
    `75fa184` switched the Next.js API block to `$remote_addr`, the post-`real_ip` address. Because
    `set_real_ip_from 0.0.0.0/0` still trusts everyone and `real_ip_recursive` is off, that is the **last
    `X-Forwarded-For` entry**:
    - **An LB/CDN that appends the client IP** in front → correct per-visitor key. ✅
    - **Nothing in front (nginx is the internet edge)**, or an LB that passes the header through → the
      client writes `X-Forwarded-For` itself, so a bot rotating that header gets a fresh bucket per request
      and the limit is **bypassed**. Honeypot, time token and validation still apply.
    Which case production is in is still not confirmed. The real fix is unchanged: narrow
    `set_real_ip_from` to the LB's range ([S-16](SECURITY.md#s-16--every-client-shares-one-ip-rate-limits-and-ip-restriction-are-both-inert)).
    Once that is done `$remote_addr` is the right key in both cases.
15. ☠️ **An unstyled or out-of-date page on `localhost:3001` is usually the dev server or the tab, not the code** (ws-713, 2026-12-07).
    - *Unstyled* (Times font, blue underlined links, only inline-style gradients showing) = `/_next/static/css/app/layout.css`
      is **404**. Seen when a `next build` ran into the same `.next` (`BUILD_ID`, `standalone/` appear) while `yarn dev` was
      up. Fix: stop dev, delete `.next`, restart. Don't `yarn build` while a dev server is running.
    - *Old version after a dev-server restart* (e.g. the white hero after `de6951d`): the tab still runs the previous
      server's client bundle and router cache, so client-side navigation keeps rendering stale pages. `curl` the URL to see
      what the server really sends; then Ctrl+Shift+R, or DevTools → Network → Disable cache.

---

## The auth modal's signup success view — `c308caf` (on `develop` since merge `4d2c0d4`)

`SignUpForm` renders its own "Account created!" panel on success, but the **parent** owns the chrome
around it. Until `c308caf` the Sign In / Sign Up tab switcher and the "Create your account" headline
stayed on screen above that confirmation, so a finished signup still looked like an open form.

The parent now tracks `signupDone` and hides both. Three things reset it, and **all three are needed** —
`SignUpForm` is unmounted by the tab switch, so nothing inside it can do this:

| Reset | Why |
|---|---|
| `useEffect` on `mode` | modal reopened in a different mode |
| the tab buttons' `onClick` | user clicked back to Sign In |
| `SignUpForm`'s `onSwitch` | the success panel's own "Go to Sign In" button |

`SignUpForm` reports success upward through a new optional `onSuccess?.()` prop. It is optional on
purpose — the form still works standalone, showing its panel with the chrome left alone.

⚠️ **The countries fetch is now guarded with `Array.isArray`.** `/api/countries` returns an error
*object* when the backend proxy fails, and the old `d?.data ?? d ?? []` happily passed that object
through to `SelectField`, where `options.map` threw. The guard means **a failed country fetch now
degrades to an empty dropdown instead of a crash** — quietly. If country and state are empty, check the
proxy's 502 path, not the component.

---

## The auth modal's rounded clip — `ws-website-373` (merged into `website-integration`, PR #7)

⚠️ **This is the *website* branch `ws-website-373`, not the backend `ws-373`** that
[INVITATION_CONTEXT](CONTEXT/INVITATION_CONTEXT.md) and [AUTH_CONTEXT](CONTEXT/AUTH_CONTEXT.md) flag for
the email-template work. The two are unrelated despite the shared number; `TCV-Website` carries local
branches under **both** names, so check which repo you are in before reading a `ws-373` note. Same
pairing as `ws-343` / `ws-website-343`.

`components/AuthModal.jsx`'s panel is `rounded-3xl overflow-hidden`, and its decorative top strip used to
be a child element relying on that clip:

```jsx
<div className="h-1.5 w-full" style={{ background: `linear-gradient(90deg, …)` }} />
```

**A rounded `overflow` clip is dropped on a composited layer, and this panel forces compositing twice
over** — `animation: 'authModalIn … both'` leaves a transform applied *after* the entry animation
finishes (fill mode `both`), and the overlay behind it sets `backdropFilter: 'blur(6px)'`. The strip
therefore painted as a square bar straight across the modal's rounded top corners. QA reported it as
"the top blue border line is misaligned and overlaps the modal corner radius".

The strip is now painted on the panel itself, which cannot detach from its own background:

```jsx
className="… rounded-3xl overflow-hidden pt-1.5"   // pt-1.5 holds the 6px the child used to occupy
style={{
  backgroundImage: `linear-gradient(90deg, ${theme.hex}, ${theme.hex}88, ${theme.hex})`,
  backgroundSize: '100% 0.375rem',
  backgroundRepeat: 'no-repeat',
}}
```

An element's background is always clipped to its own border box **including the radius**, on the same
paint layer, so no compositing path can square it off. The strip now tucks into the corner curve, which
is what the design intended.

**Generalise this, don't just remember the one case:** any decorative edge — strip, border, ribbon,
image bleed — placed as a *child* of a rounded container that animates a transform or sits under a
`backdrop-filter` is at risk of the same square-corner artifact. Reach for a background, an inset
element with its own matching radius, or a pseudo-element before reaching for `overflow-hidden`.

## Organization plan copy & Take the Test (WS-698, 2026-12-02)

Branch `feat/WS-698-organization-plan-copy`, cut from `origin/website-integration` (**not** `WS-689`), pushed, no PR yet.

**Copy: "Unlimited" → "Organization plan"** (display strings only):
- `Pricing.jsx` Large Orgs card: `name: 'Organization'`, `credits: '1,000+'`, compare-table credits `1,000+`, "Call … for custom
  packages", payment note "For Organization plans, …". ☠️ The card renders **`{plan.name} plan`**, so the name is `Organization`,
  giving "Organization plan · 12 Months" (`'Organization Plan'` would show "Organization Plan plan"). **The plan `id` stays `'unlimited'`**
  on purpose — `getCtaHref`, `handlePurchaseClick` and `getCtaLabel` special-case it; never rename it for a copy change.
- `HowItWorks.jsx` step 1 no longer says "or enterprise unlimited" (still says "Credits never expire" — ☠️ **now wrong for new purchases**: WS-670, merged 2026-12-10, makes purchases expire after 12 months ([CREDITS_CONTEXT](CONTEXT/CREDITS_CONTEXT.md#credits-expiry-ws-670-merged-2026-12-10)); website copy work is on a separate branch);
  `WhoNeedsTesting.jsx` "Organization plan for large orgs".
- Deliberately **unchanged**: the SEO description in `app/pricing/page.jsx` ("Enterprise unlimited licensing") and "unlimited retesting" in
  `HospitalInfoClient.jsx` (a product claim, not a plan).

**"Take the Test" for signed-in users** — `lib/takeTheTest.js` + `components/TakeTheTestButton.jsx`:
- Signed out: `/pricing`, unchanged (there is **no** checkout modal on `website-integration` — that is WS-689). Signed in: a full navigation
  to `getDashboardUrl(user)` (`/app/dashboard` for `usertype === 1`, else `/app/user-panel`) — `/app/*` is the SPA, not a Next route, so no
  `<Link>` client navigation. `getDashboardUrl` moved out of `Header.jsx` into this lib; Header imports it (user menu + `handleTakeTest`).
- Auth is read from `localStorage.auth` and kept fresh via the `storage` event and `AuthModal`'s `tcv-auth-changed` event.
- Ctrl/Cmd/Shift/Alt-click and middle-click are **left to the browser** (new tab works on link CTAs). Header CTAs are `<button>`s and cannot open in a new tab.
- Uses it: Header desktop dropdown + CTA + mobile CTA, `WhoNeedsTesting` Clinicians card, `InfoPageLayout` hero widget, `AdviceClient`,
  `ParentsClient`, `ProblemsClient`, `SchoolsClient`, `StudentsClient`.
- ☠️ **The Header "Pricing" nav buttons must stay `navigate('/pricing')`** — a bulk replace once pointed them at the dashboard.
- ⚠️ **Not converted yet (decided to leave until tested):** `Sidebar` (Home), `TestsSidebar` (`/test/*`), `ColorblindnessSidebar` (`/colorblindness/*`),
  `Hero` and `HeroCarousel` (Home), `ColorPerceptionDemo` (`/colorblindness/how-people-see`), `TestingPath`. Signed-in users clicking those still land on `/pricing`.
- The dashboard's get-credits popup flag is shared browser storage with this site; see [CREDITS_CONTEXT](CONTEXT/CREDITS_CONTEXT.md#get-test-credits-popup--the-enterprise-enquiry-ws-698-2026-12-02-merged-backend-pr-397-frontend-prs-519520) — this site never has to clear it.

---

## FAQ split and order, gradient page headers — ws-713 (2026-12-07, branch `ws-713`, unmerged)

Commits `f9bd560` (FAQ lists), `de6951d` (page headers) and `498d0cc` (`/advice` H1) on branch `ws-713` (cut from `website-integration`;
**not merged yet** — the generated indexes were **not** regenerated and will not show `views/FaqEntries.jsx` until it lands). Client-supplied lists fix
which question appears on which page, and in what order.

**Before:** one array in `FaqClient.jsx` plus `LEGACY_FAQS`, each entry tagged `topic: 'general' | 'test'`,
filtered per page (the TCV-19 split). Order was array order, not the client's.
**After:** `views/FaqEntries.jsx` exports two explicit, ordered arrays; the `topic` field is gone.

| Page | Nav entry | List | Questions, in order |
|---|---|---|---|
| `/test/faqs` (`<FaqClient noHero />`) | The Test → FAQs on Tests | `TEST_FAQS` | Ishihara? · industries requiring normal colour vision · online test vs test book · valid and reliable? · organizations using TCV · LMS integration · cost |
| `/faqs` (`<FaqClient />`) | Learn → FAQs | `LEARN_FAQS` = `...LEGACY_FAQS` + CCVT comparable | colour normal → deficient? · how a deficient person passes · how people get CVD · treatments · women? · who should be tested · how they see the world · how they cope · how teachers can help · what the Waggoner CCVT is comparable to |

Moves vs before: cost, organizations, LMS and industries went `/faqs` → `/test/faqs`; "What is the Waggoner CCVT
comparable to?" went `/test/faqs` → `/faqs`. No question was added or dropped; answers moved verbatim.
"What does PIPHRR stand for?" (WS-668) stays commented out, now inside `TEST_FAQS`.

- **Reorder or move a question by editing `FaqEntries.jsx` only.** `FaqClient` just picks `noHero ? TEST_FAQS : LEARN_FAQS`.
  `LEGACY_FAQS` order *is* the `/faqs` order for the first nine — reorder inside `FaqLegacyEntries.jsx`.
- **FAQPage JSON-LD is generated, not hand-written.** `faqSchema(list)` in `FaqEntries.jsx` emits every entry whose
  `a` is a plain string, or that carries a plain-text `schemaText` (the CCVT entry does — its JSX answer has study links).
  `/faqs` and `/test/faqs` both render it from their own list, so schema always matches visible questions.
  ☠️ Before ws-713, `app/faqs/page.jsx` hand-wrote schema for cost/organizations/industries — questions now on the other page.
  Legacy answers containing JSX (images, lists, links) are **silently left out** of the schema; add a `schemaText` to include one.
- ☠️ `FaqEntries.jsx` must **not** get `'use client'`: the server `page.jsx` files import the data to build schema, and a
  client module's exports reach a Server Component as client references, not data.
- Meta descriptions were rewritten to match: `/faqs` now describes colour-vision-deficiency topics (no more "pricing");
  `/test/faqs` lists Ishihara compatibility, validity, pricing, LMS integration (no more "comparisons").
- Verified 2026-12-07 on `next dev` (localhost:3001): both pages 200, rendered question order and schema matched the lists.
- **`InfoPageLayout`'s hero is now always the blue gradient** (ws-713, `de6951d`, 2026-12-07): the white
  editorial hero (left accent border, dark text) is **gone**; the gradient + dot-grid hero is copied from `app/colorblindness/layout.jsx`.
  Pages it changed: `/faqs`, `/about`, `/distributors`, `/distributors/signup`, `/terms-of-service`, `/refund-policy`, `/accessibility`.
  ☠️ Two copies of that hero exist (`InfoPageLayout` and `app/colorblindness/layout.jsx`) — change one, change both. `app/test/layout.jsx`,
  `AdviceClient`/advice sub-pages and `ContactClient` build their own gradient heroes too; `noHero` pages are unaffected.
  `/faqs` breadcrumb is Home › Colorblindness (→ `/colorblindness/what-is`) › Frequently Asked Questions; badge stays "Help Center".
  No page file changed for this — it is one layout edit. A page that still shows the white hero is a stale browser tab (trap 15).
- `/advice` H1 (`views/AdviceClient.jsx`) is now just "Common Issues & Solutions" — the "Helpful Advice:" prefix was removed (ws-713, `498d0cc`, 2026-12-07); the badge and breadcrumb still say "Helpful Advice".

Earlier ws-713 commits on the same branch (2026-12-04):
- `61566b9` `HeroCarousel` slide badges: "Used in `${COUNTRY_COUNT}` Countries" and "Clinically Diagnostic".
- `6277e41` / `d6b798a` breadcrumbs: hub pages now show the full trail — `/test/overview` is Home › Tests › Color Vision Testing
  Overview, `/colorblindness/what-is` is Home › Colorblindness › What is Colorblindness? (the middle crumb links to the page
  itself; the `isWhatIs` special case was removed, `isOverview` stays because the overview hero still uses it).
  Labels: Distributors → "Become a Distributor", About → "About Testing Color Vision", FAQ → "Frequently Asked Questions".
- `6f27a9a` `/advice` breadcrumb: Home › Helpful Advice (links to `/advice`, i.e. itself) › Common Issues & Solutions.

## Interesting Links cleanup — WS-723 (2026-12-16, [PR #81](https://github.com/Waggoner-Diagnostics/TCV-Website/pull/81))

Branch `WS-723`, cut from and PR'd into `website-integration`. **Merged** into `website-integration` 2026-12-16 (`dc5df78`, change commit `6f09720`); not on website `develop`. Only `views/InterestingLinksClient.jsx` changed:
- Removed the dead `colorfilter.wickline.org` entry ("Websites to a Colorblind Person").
- Removed the "thank Ben" paragraph from the "A Nurse's Guide to Assessing Color Blindness" description (it now ends after "...color vision deficiencies.").

History of those two items (so nobody removes them a third time and loses them again):
- `a5c1d1c` (TCV-32, 2026-11-12) removed both; `6af2c6d` (SEO migration, 2026-11-18, "restore old content") put both back; WS-723 removes them again.
- ☠️ A "restore old content" pass over this page will reintroduce them. The Maryville URL itself (`nursing.maryville.edu/blog/...`) was changed in `911e8e6` and is unaffected.
- The per-view `const INFO_LINKS` lists (e.g. in `WhyClient.jsx`) are **not rendered** — the live sidebar is the exported `INFO_LINKS` in `components/ColorblindnessSidebar.jsx` — so the stale `Interesting Links` -> `/distributors` entry in `views/WhyClient.jsx:33` is dead code and was left as is.

---

## Sign Up: State optional for countries with no states (2026-12-15, [PR #80](https://github.com/Waggoner-Diagnostics/TCV-Website/pull/80) → `website-integration`)

Branch `fix/signup-state-optional-no-states-country`, one commit `35e29a7`, `components/AuthModal.jsx`
(`SignUpForm`) only. Merged into `website-integration` as `fa50b03`; ⚠️ **not on `develop`** as of 2026-12-16.

**The bug:** `validate()` always set "State is required", but for a country with no states (Aruba, Vatican
City) the State dropdown was empty and disabled — those users could not sign up. The payload also sent
`state_id: Number('')` = `0`, which would fail `exists:states,id`.

**Now** (`hasStates = states.length > 0`, `noStates = !!form.country_id && !hasStates`):
- State is required only when `hasStates`.
- When `noStates`, the State `SelectField` is wrapped in an `invisible` div (layout kept, `aria-hidden`), and an
  `sr-only` `aria-live` status reads "State is not required for the selected country."
- Payload: `state_id: hasStates && form.state_id ? Number(form.state_id) : null`.
- Before a country is picked, State is visible and disabled (unchanged).
- Other signup rules unchanged — zip stays letters/numbers ≤ 10 (stricter than the backend's `max:20`).

Backend side needs nothing: `POST /api/register` → `AuthController::register(UserRequest)`, and
`UserRequest.php:88-92` makes `state_id` `nullable` when the country has no states (verified on backend
`origin/develop`, 2026-12-16). The portal counterpart is Settings ▸ Profile, frontend PR #544 —
[FRONTEND.md](FRONTEND.md#settings--profile-address-validation-merged-2026-12-15-frontend-pr-544).

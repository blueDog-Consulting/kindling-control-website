# Website and presets hub (kindlingcontrol.app)

kindlingcontrol.app is one Cloudflare Worker with static assets:

| Path | What | Source |
|---|---|---|
| `/` | landing page | `site/index.html`, `site/site.css`, `site/invite.js`, `site/api-client.js`, `site/screenshots/` |
| `/guide/` | user guide (same file the apps show under **Help**) | `vendor/app/guide/`, synced from the app repo |
| `/presets/` | presets hub: browse, preset detail, share, finish sign-in | `site/presets/` |
| `/api/*` | presets API | `worker/` |

`tools/build.js` assembles `dist/`. **The app is not published here** (the build fails if `dist/app/` appears): people install the desktop or Android app from the app repo's releases. Old `/app/…` links redirect (`site/_redirects`).

`worker/index.js` runs only for `/api/*` (`run_worker_first` in `wrangler.jsonc`) and runs a daily cleanup from a cron trigger. Static requests never reach it, so `www.` → apex is a Cloudflare Redirect Rule on the zone (setup step 1); the Worker's own www check only covers `/api/*` as a fallback. Everything else is served straight from the static assets, with headers from `site/_headers` (a strict Content-Security-Policy on `/presets/*`).

## Presets hub

People share presets made with KindlingControl. Anyone can browse and download; sharing needs an email sign-in.

- **Download:** `GET /api/presets/:id/download` returns the preset as an Ignitron-compatible `.json` file, the same format the app's Presets tab exports and imports (**Import JSON…**). It has `Access-Control-Allow-Origin: *`, so the apps can fetch shared presets directly later.
- **Upload:** the share page reads the exported file in the browser and posts it as JSON. The Worker validates and **re-serialises** it (`worker/preset.js`, using the app's own preset code from `vendor/app/spark/`): exactly 7 blocks, effect ids matching `[A-Za-z0-9 ._+()-]`, finite parameters, a sane BPM, cleaned text. It then runs the app's own import check, `validatePreset()` (parameters 0 to 1, at most 15 per block, effect names up to 31 bytes), so the hub never accepts a preset the app's **Import JSON…** would refuse. Nothing from the upload is stored verbatim. Parameters keep their exact float values.
- **Licence:** uploaders confirm they made the preset and dedicate it to the public domain under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Uploads without that confirmation are refused.
- **Moderation:** anyone can report a preset (one report per person per preset; signed-out reporters are identified by a salted hash of their IP). After **3** reports it's hidden from the list, the detail page and downloads, but stays visible to its owner and to moderators. Moderators are the addresses in the `ADMIN_EMAILS` secret: they see hidden presets on the share page, and can restore or delete any preset. Owners can delete their own.

### Android test invites

The Android app's Google Play test is an **internal test**, so its opt-in link only works for Google accounts already on the testers list in Play Console. The landing page's **Request an invite** links open a dialog (`site/invite.js`) that asks for a name, the email of the person's Google Play account, and consent to use them for the invite.

1. `POST /api/testers/request {name, email, consent: true}` stores the name as `pending_name` with a SHA-256 hash of a one-time token (24 hours), and emails a link to `/#invite-token=…` (`sendTesterConfirmEmail` in `worker/mail.js`). It needs a real `consent: true` and gives the same answer whether or not the address already asked.
2. The token is in the URL **fragment**, as with sign-in, so mail scanners can't spend it. `invite.js` picks it up (on load or on `hashchange`), clears it from the address bar, and the person presses **Confirm my request**, which `POST`s it to `/api/testers/confirm`. That copies `pending_name` to `name` and sets `confirmed_at`.
3. Moderators see **confirmed** requests only, on the share page. They copy the addresses into the testers list in Play Console, then press **Mark invited** (or **Mark all invited**, which needs a second click), which `POST`s the ids to `/api/admin/testers/invited` and **deletes** the rows in one query. The dialog promises that emails aren't kept after the invite, so don't add a "done" flag instead of deleting.

Why the confirmation step: without it anyone could queue a stranger's address, or rename someone's request. A re-request only touches the pending fields, so the confirmed name changes only when the address owner confirms again.

- **Retention** (daily cleanup): unconfirmed requests go once their link expires (a day); confirmed ones left unhandled go **90 days** after the latest confirmation (confirming a new request restarts it); expired pending names and tokens on confirmed rows are cleared. The dialog and the privacy FAQ say this, so keep them in step.
- **Abuse:** 5 requests per IP and 3 per address per hour (the per-address limit also caps confirmation emails to someone else's inbox). A visually hidden honeypot field `kc_hp` (named so browsers and password managers have no reason to autofill it) makes the API answer normally without storing or sending anything.
- Nothing notifies moderators; check the share page. Without JS the links stay hidden, because requests must be sent as JSON.

### Sign-in (email magic link)

1. `POST /api/auth/request {email}` creates a one-time token (15 minutes) and emails a link to `/presets/signin.html#token=…`.
2. The token is in the URL **fragment**, so mail scanners that pre-fetch links never send it to the server. The page clears it from the address bar, and the person presses **Finish signing in**, which `POST`s it to `/api/auth/verify`.
3. That sets an `HttpOnly; Secure; SameSite=Lax` session cookie (30 days). Tokens and session ids are stored only as SHA-256 hashes.

The request endpoint gives the same answer for new and existing addresses, and is rate-limited (5 per address and 10 per IP per hour). Uploads are limited to 20 per person per day, reports to 20 per hour, and Android test invite requests to 5 per IP and 3 per address per hour.

**Cross-site protection:** every write must be `Content-Type: application/json`, which browsers can't send cross-site without a CORS preflight that the API never approves. A request with an `Origin` other than `SITE_ORIGIN` is refused.

### Email

`worker/mail.js` sends sign-in links and Android test confirmation links through **Cloudflare Email Service**. There's no third-party provider.

1. **Cloudflare Email Service:** a `send_email` binding named `EMAIL` (enabled in `wrangler.jsonc`). The sender `MAIL_FROM` (`KindlingControl <presets@kindlingcontrol.app>`, in `wrangler.jsonc` `vars`) must be on a domain onboarded to Email Service. The call is `env.EMAIL.send({ to: 'person@example.com', from: { email, name }, subject, text, html })`. Cloudflare's `EmailAddress` objects need both `email` and `name` as strings (a missing `name` throws a `TypeError`), so the recipient is a plain address string, and so is the sender when `MAIL_FROM` has no display name. If the call throws, the Worker logs `Email Service send failed: <name>: <code>: <message>` (never the recipient). Sign-in and invite requests then answer 503 ("Couldn't send the … email").
2. **Development:** `DEV_SHOW_LINKS=1` returns the link to the page instead of sending it. `tools/serve.js` sets this. Never set it in production.

With neither, sign-in and invite requests answer 503 and say email isn't set up.

**If emails stop:** open the Worker's logs in the Cloudflare dashboard (Workers & Pages → `kindling-control-website` → Logs) and find the `Email Service send failed:` line on the `POST /api/auth/request` (sign-in) or `POST /api/testers/request` (invite) call. Common causes are the domain or sender address no longer being verified for sending, or a change to the binding's types. If the page says the link was sent but nothing arrives, Cloudflare accepted the message, so check the spam folder and the Email Service activity in the dashboard.

### Data and privacy

| Table | Holds |
|---|---|
| `users` | email (only for sign-in links, never shown), display name, banned flag |
| `login_tokens`, `sessions` | hashes and expiry times; cleaned up daily |
| `presets` | the normalised preset, name, description, amp model, chain summary, download count, hidden flag |
| `reports` | preset id, reporter key (user id or hashed IP), reason |
| `rate_events` | rate-limit keys and times; cleaned up after 2 days |
| `tester_requests` | email, confirmed name, pending name and token hash of people asking for an Android test invite; deleted when a moderator marks them invited, a day after an unconfirmed request, or 90 days after the latest confirmation |

Public API responses carry the display name, never the email. Schema: `migrations/` (`0001_presets_hub.sql`, `0002_tester_requests.sql`).

## API

| Method | Path | Who | |
|---|---|---|---|
| GET | `/api/presets?q=&amp=&sort=new\|popular&page=` | anyone | 24 per page, `hasMore` |
| GET | `/api/presets/:id` | anyone | hidden ones: owner and moderators only |
| GET | `/api/presets/:id/download` | anyone | counts a download |
| POST | `/api/presets` `{preset, description, license: true}` | signed in | returns `{id}` |
| DELETE | `/api/presets/:id` | owner, moderator | |
| POST | `/api/presets/:id/report` `{reason}` | anyone | |
| POST | `/api/presets/:id/restore` | moderator | un-hide and clear reports |
| GET | `/api/admin/hidden` | moderator | hidden presets with report counts |
| POST | `/api/testers/request` `{name, email, consent: true}` | anyone | emails a confirmation link |
| POST | `/api/testers/confirm` `{token}` | anyone with the link | confirms the request |
| GET | `/api/admin/testers` | moderator | confirmed requests waiting (name, email) |
| POST | `/api/admin/testers/invited` `{ids}` | moderator | deletes those requests |
| POST | `/api/auth/request` `{email}` · `/api/auth/verify` `{token}` · `/api/auth/logout` | | |
| GET / PATCH | `/api/me` `{displayName}` · GET `/api/me/presets` | signed in | |

## Running it locally

```sh
npm run dev          # build dist/, then serve site + API on http://localhost:8788
```

`tools/serve.js` runs the real Worker code against an in-memory SQLite database (`tools/d1-sqlite.js`, built on Node's `node:sqlite`). Sign-in links appear on the page. The moderator is `admin@localhost.test` (override with `ADMIN_EMAILS=…`). The data disappears when it stops.

`test/presets-hub.test.js` covers the API the same way. For a closer match to Cloudflare, `npx wrangler dev` runs the Worker with a local D1 database (`npx wrangler d1 migrations apply kindling-presets --local` first).

## Setting up Cloudflare (once)

1. **Domain:** add `kindlingcontrol.app` to your Cloudflare account as a zone. `wrangler deploy` then attaches `kindlingcontrol.app` and `www.kindlingcontrol.app` as custom domains (`routes` in `wrangler.jsonc`). Then add a **Redirect Rule** (Rules → Redirect Rules) on the zone: when the hostname equals `www.kindlingcontrol.app`, 301-redirect to `https://kindlingcontrol.app` with the request path, preserving the query string.
2. **Database:** `npx wrangler d1 create kindling-presets`, and paste the printed `database_id` into `wrangler.jsonc`.
3. **Email:** onboard `kindlingcontrol.app` to Cloudflare Email Service and verify it for sending, so `presets@kindlingcontrol.app` (`MAIL_FROM`) can send. The `send_email` binding in `wrangler.jsonc` is already enabled. Then request a sign-in link on the live site to check it.
4. **Secrets:** `npx wrangler secret put ADMIN_EMAILS` (moderators, comma-separated) and `npx wrangler secret put IP_HASH_SALT` (any long random string).
5. **CI:** add these secrets to this repository `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID`. The token needs Workers Scripts: Edit, D1: Edit and, for the custom domain, Workers Routes: Edit on the zone.

After that, `.github/workflows/deploy.yml` deploys on every push to `main`. It runs the tests, checks `vendor/app/`, builds `dist/`, applies D1 migrations (`wrangler d1 migrations apply --remote`), then runs `wrangler deploy`. `npm run deploy` does the same from your machine. Without the secrets, the workflow builds and tests, and skips the deploy.

Schema changes go in a new numbered file in `migrations/`. Never edit a migration that has already been applied.

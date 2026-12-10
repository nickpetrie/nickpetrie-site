# Runbook: how nickpetrie.co fits together, and how to rebuild or restore it

Last checked 30 October 2026. No secrets here: secret *names* only. Values live in Cloudflare (Worker secrets) and can be regenerated at the service that issued them.

## The pieces

| Piece | Where | Notes |
|---|---|---|
| Website | Cloudflare Worker `nickpetrie-site`, built from this repo by Workers Builds on every push to `main` | Astro site in `src/`, Worker in `worker/` (redirects, 410s, `/api/subscribe`) |
| Newsletter | beehiiv, publication `pub_dc13bc61-8017-4e9f-9827-57bbd16ff777` (Free plan) | Issue template "WNMP issue (v0.3)"; welcome email in Settings → Emails |
| Studio | Cloudflare Worker `nickpetrie-studio` at `studio.nickpetrie.co`, deployed with `node studio/deploy.mjs` | Spec: `studio/CONTRACT.md` |
| Social scheduling | Buffer, Nick's own account (organisation "My Organization"), LinkedIn channel `nick-elliot-petrie` | Never Birth By You's Buffer |
| Email | Cloudflare Email Routing: `nick@` and `hello@nickpetrie.co` forward to Nick's Gmail | Sending as nick@ is set up in Gmail ("Send mail as" through Gmail's SMTP) |
| Booking | SavvyCal, `savvycal.com/NickPetrie/0977e9aa` | Linked from the mentoring page |
| Brand and social designs | `.claude/skills/nick-petrie-brand` (template, renderer, voice guide) | `brand/v0.3/` holds the marks and tokens |
| Old site | Ghost(Pro), cancelled; data deleted 24 November 2026 | Export (28 Oct 2026) is in Nick's Drive folder `nick-petrie_1793184018` |

## Cloudflare

Account `97b38e997c8ed5ed5eb3264ef052e31f`, zone `nickpetrie.co` (`260472b9edb00f470f7b5d3221036779`).

**DNS** (since the switch from Ghost on 30 October 2026):

| Type | Name | Points to | Notes |
|---|---|---|---|
| AAAA | nickpetrie.co, www, studio | 100:: | Workers custom domains, created by Cloudflare. Change them under the Worker's Domains, not in DNS |
| MX ×3 | nickpetrie.co | route1/2/3.mx.cloudflare.net | Email: never touch |
| TXT | nickpetrie.co | SPF: Cloudflare Email Routing and Google | Email: never touch |
| TXT | cf2024-1._domainkey | DKIM for Email Routing | Email: never touch |
| TXT | _dmarc | `v=DMARC1; p=none` | |

Before the switch, `www` was a CNAME to `nick-petrie.ghost.io` and the bare domain an A record to 192.0.2.1.

**Redirect rule** (zone): "Bare domain to www (301)". It runs before the Worker, which does the same redirect, so it is harmless and can be deleted.

**Access** (Zero Trust team `misty-hall-b273.cloudflareaccess.com`):
- "Studio (nickpetrie.co)" on `studio.nickpetrie.co`: Allow, `nicholas.petrie@gmail.com` and `nicholaspetrie@gmail.com`, one-time PIN by email. Its AUD is `ACCESS_AUD` in `studio/wrangler.jsonc`.
- "Studio images (public, for Buffer)" on `studio.nickpetrie.co/p`: Bypass, everyone.

**Storage:** D1 `nickpetrie-studio` (`c6080381-5b9b-44c0-bee0-19de01eff234`); R2 `nickpetrie-social` (Studio images and PDFs at the root, Studio's screens under `studio-web/`, backups under `backups/`).

**Other:** Web Analytics for nickpetrie.co uses Cloudflare's automatic setup (the site adds no script of its own, so visits aren't counted twice). Turnstile widget "nickpetrie.co newsletter sign-up" (managed) covers nickpetrie.co, www and the workers.dev preview: site key in `src/site.ts`, secret in `TURNSTILE_SECRET`. `TURNSTILE_MODE` in `wrangler.jsonc` is `enforce` (since 10 December 2026, after a bot signed up around 800 real people's addresses from 24 November): failed checks are refused. `log` records results without blocking. The sign-up endpoint (`worker/subscribe.js`) also refuses posts that don't come from our own pages (Origin header), allows 5 tries a minute per IP (`SUBSCRIBE_LIMIT` in `wrangler.jsonc`), only accepts Turnstile passes issued for our hostnames and the `subscribe` action, and refuses everyone if `TURNSTILE_SECRET` is missing. Every refusal is logged (Workers → nickpetrie-site → Logs, search `subscribe refused` or `turnstile`).

**Secrets:**

| Worker | Secret | Comes from |
|---|---|---|
| nickpetrie-site | `BEEHIIV_API_KEY` | beehiiv → Settings → API |
| nickpetrie-site | `TURNSTILE_SECRET` | Cloudflare → Turnstile → the widget |
| nickpetrie-studio | `BUFFER_API_KEY` | publish.buffer.com/settings/api |

Set one with `npx wrangler secret put NAME` (add `--config studio/wrangler.jsonc` for Studio), or in the dashboard under the Worker's Settings → Variables and secrets.

## Backups

| What | How | Restore |
|---|---|---|
| Site code, posts, pages, images | Git (GitHub `nickpetrie/nickpetrie-site`, full history); Cloudflare keeps earlier Worker versions | Redeploy from any commit, or roll back in Workers → Deployments |
| Studio database | Weekly, Sunday 03:00 UTC: `backups/studio-0..3.json.gz` in R2 (four rolling copies, a few KB each; `studio/src/backup.js`). D1 also has Cloudflare's built-in point-in-time restore for recent days | D1: `npx wrangler d1 time-travel restore nickpetrie-studio --timestamp=<ISO>`. From a snapshot: download it, gunzip, and `put` each doc back with `studio/claude_db.py` |
| Studio images | Not backed up, on purpose: cards redraw from their saved specs, and posted ones are on LinkedIn | Re-render from `spec` with the brand skill |
| Newsletter subscribers | beehiiv. Export a CSV every few months (Subscribers → Export) and keep it somewhere private: never in this repo | Import the CSV into beehiiv or any other newsletter tool |
| Newsletter issues | beehiiv, and every issue is also a post in this repo | |
| Ghost | Final export in Drive | Not needed again after the switch |

## Rebuilding from scratch

1. Clone the repo; `npm ci`.
2. Site: create a Worker from the repo in Workers & Pages (build: none, deploy: `npx wrangler deploy`; `wrangler.jsonc` runs the build). Set `BEEHIIV_API_KEY`. Add the custom domains.
3. Studio: create D1 `nickpetrie-studio` and run `studio/schema.sql`; create R2 `nickpetrie-social`; update the ids in `studio/wrangler.jsonc`; create the two Access apps above and put the new AUD in `ACCESS_AUD`; set `BUFFER_API_KEY`; `node studio/deploy.mjs`; restore the latest backup.
4. Check: `node scripts/check-urls.mjs https://www.nickpetrie.co <old-urls file>`, a sign-up, a Studio login.

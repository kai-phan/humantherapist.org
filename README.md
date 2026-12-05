# humantherapist.org

Website for [humantherapist.org](https://humantherapist.org), running on Cloudflare Workers.

A static site (`public/`) plus a Worker (`src/`) that copies new Instagram videos from Zernio into R2 and serves them on the site.

## Structure

| Path | Content |
|---|---|
| `public/` | Static pages, CSS and JS |
| `src/worker.js` | Worker entry: `/api/*`, `/media/*`, `/videos/*`, `/sitemap.xml` |
| `src/sync.js` | Cron job: Zernio -> R2 |
| `src/` (others) | Posts, text, storage, Instagram helpers, config |
| `scripts/scan-instagram-tags.mjs` | One-off helper to find reels tagged `#aiharms` |
| `source-assets/` | Original design files (not deployed) |
| `test/` | Unit tests |
| `wrangler.jsonc` | Worker config |

## Setup

Needs Node.js and a Cloudflare account.

```bash
npm install
cp .dev.vars.example .dev.vars   # fill in ZERNIO_API_KEY and ZERNIO_ACCOUNT_ID
```

Create the R2 bucket once:

```bash
npx wrangler r2 bucket create human-therapist-videos
```

## Commands

| Command | Job |
|---|---|
| `npm run dev` | Run locally at http://localhost:8787 |
| `npm test` | Run tests |
| `npm run deploy` | Deploy to Cloudflare |

## Secrets

For production, set:

```bash
npx wrangler secret put ZERNIO_API_KEY
npx wrangler secret put ZERNIO_ACCOUNT_ID
```

`.dev.vars` is for local use only and is git-ignored.

## Config

- `INSTAGRAM_URL` in `wrangler.jsonc`: public Instagram profile link. Empty hides the "Follow" links.
- Cron: every 15 minutes, `wrangler.jsonc` -> `triggers.crons`.
- Tag overrides: `OVERRIDES` in `src/config.js`.

## API

`GET /api/posts?category=all|ai|human|therapists&limit=12&offset=0`

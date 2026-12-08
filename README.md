# stilltrue.io

Independent engineering & operational research trust page, plus unlisted research notes.

| Path | File | What |
|---|---|---|
| `/` | `public/index.html` | Minimal non-product trust page (`StillTrue · founder@stilltrue.io`) |
| `/notes/nordic-b2b-2026` | `public/notes/nordic-b2b-2026.html` | Unlisted (`noindex`, disallowed in `robots.txt`, unlinked from `/`) 1-page Nordic B2B ordering snapshot shared after discovery calls |
| `/robots.txt` | `public/robots.txt` | Blocks crawlers from `/notes/` |

## Archives (`archive/`)
Archived pages live outside `public/` so old experiments remain preserved without being served:

- `archive/2026-12-08/` — `index.html`, `ada.html` (ADA Title II website conformance pages archived when clearing `/` to a neutral research trust page)
- `archive/2026-08-31/` — `payroll.html`, `payroll-recon-workbook.xlsx`, `fedramp.html`, `index-umbrella.html`

## Conventions
Static files, no build step, **no trackers, no analytics**, and no personal name in public markup (`StillTrue · founder@stilltrue.io`).

Deploys automatically to Cloudflare Workers static assets on `git push origin main` (`wrangler.jsonc`, `assets.directory` = `./public`).

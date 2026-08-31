# stilltrue.io

One venture, one page.

| Path | File | What |
|---|---|---|
| `/` | `index.html` | ADA Title II website conformance |
| `/ada` | `ada.html` | identical copy — the 3 emails sent 2026-08-06 link here, keep it working |

`index.html` and `ada.html` are byte-identical. **Edit `ada.html`, then `cp ada.html index.html`.**

## Archived 2026-08-31 (`archive/2026-08-31/`)
Payroll ↔ GL was killed on K2b (`../experiment/runs/2026-08-31/KILL-LEDGER.md`); FedRAMP has been
stalled since 25 sends / 0 replies. Their pages and the payroll workbook were moved out of `public/`,
not deleted — **this repo is not under git, so nothing here is recoverable once removed.**

- `payroll.html`, `payroll-recon-workbook.xlsx` — killed venture, lead magnet withdrawn
- `fedramp.html` — stalled
- `index-umbrella.html` — the old three-venture root

FedRAMP outreach sent before 2026-08-13 pointed at the root, which now serves the ADA page.
Those visitors land on ADA rather than a 404.

## Conventions
Static files, no build step, **no trackers, no analytics** — the Cloudflare Web Analytics beacon was
removed 2026-08-31 because the page footer claims "No trackers on this page" and a page selling
signed attestation cannot carry a false statement about itself.

Deploys to Cloudflare Workers static assets via `npx wrangler deploy` (`wrangler.jsonc`,
`assets.directory` = repo root).

# stilltrue.io

Landing pages for StillTrue.

| Path | File | What |
|---|---|---|
| `/` | `index.html` | umbrella — links to the three |
| `/fedramp` | `fedramp.html` | FedRAMP 20x continuous verification |
| `/ada` | `ada.html` | ADA Title II website conformance |
| `/payroll` | `payroll.html` | payroll register → general ledger, plus the free workbook |

Note: FedRAMP outreach sent before 2026-08-13 points at the root, which is now the umbrella.
Those visitors reach `/fedramp` in one click from the first link on the page.

`payroll-recon-workbook.xlsx` is served directly from the root and linked from `/payroll`.
It is built and verified in `../experiment/runs/2026-08-07/` — rebuild with `build_workbook.py`,
check with `verify_workbook.py`, then copy the result here.

Static files, no build step, no trackers, no analytics. Each page is self-contained with its own
inline CSS (three pages — not worth a shared stylesheet or a pipeline).

Deploys to Cloudflare Workers static assets via `npx wrangler deploy`, configured in
`wrangler.jsonc` (`assets.directory` is the repo root).

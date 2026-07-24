# stilltrue.io

Landing page for StillTrue — continuous verification for FedRAMP 20x.

Static single page in `public/`, no build step, no trackers.
Deploys automatically to Cloudflare (Workers static assets) on every push to `main`
via `npx wrangler deploy`, configured in `wrangler.toml`.

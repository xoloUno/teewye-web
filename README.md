# teewye-web

The website for TeeWye: the support page, the privacy policy, the terms of service and the page that
equipment codes open. Live at https://teewye.app.

Static HTML with no build step. Cloudflare Workers serves `public/` and publishes every merge to
`main`. See [AGENTS.md](AGENTS.md) before changing anything.

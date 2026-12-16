# AGENTS.md: teewye-web

The public website for TeeWye, at https://teewye.app. Static HTML with no build step.
`CLAUDE.md` is a symlink to this file. The app's code is in the private repo `../teewye-app`.

## What changes here

Everything people read or fetch on the website: the landing and support page, the privacy policy,
the terms, and the universal-links file. The app repo keeps only the links to them.

| File | Rule |
|---|---|
| `public/index.html` | App Store support and marketing URL. It must always show a contact address. |
| `public/privacy.html`, `public/terms.html` | The app and App Store metadata link here. Never rename or move them. Update "Last updated" with every change of substance. |
| `public/.well-known/apple-app-site-association` | Universal links. JSON, no file extension, served without a redirect. |
| `public/equipment-code.html` | What people without the app see when they scan an equipment code. |
| `public/_redirects` | Shows that page at every `/a/…` address without redirecting. |
| `public/_headers` | Serves the universal-links file as JSON, and keeps equipment addresses out of referrers and search. |
| `wrangler.jsonc` | Cloudflare settings. Only `public/` is published. |

## Publishing

- **Merging to `main` publishes the site, so every merge needs the owner's OK.** Work on a branch
  and open a PR; Cloudflare adds a preview link to it.
- This repo is public. Keep secrets, private plans and unreleased details out of files, commits
  and PRs.
- Check a change locally with `npx wrangler dev`.

## Universal links

QR codes stuck on equipment hold `https://teewye.app/a/<id>`. The app opens them, and everyone else gets
`equipment-code.html`. **Printed codes can't be changed, so these must always work:**

- `/.well-known/apple-app-site-association` returns 200 and JSON, without a redirect, and names
  `3UH727U953.uno.xolo.teewye` with the path `/a/*`
- any `/a/<id>` returns 200, without a redirect

Check both after every publish. Apple keeps its own copy of the file, at
https://app-site-association.cdn-apple.com/a/v1/teewye.app, which can take a day to follow a change.

## Old addresses

`https://xolouno.github.io/teewye-web/` served the site until December 2026. GitHub Pages now serves the
`gh-pages` branch there, which only redirects to teewye.app, because TestFlight builds up to 3 link to it.

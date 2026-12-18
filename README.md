# robertroderick.com (old repo, docs only)

This is **not** the source of [robertroderick.com](https://robertroderick.com).

The live site is built and published from a separate, private GitHub repo
(`RoderickNV/robertroderick-website`). Every push to its `main` branch is published by Vercel
(project `robertroderick`). Nothing pushed to this repo changes the live site.

## What is here

- [`CONTEXT.md`](./CONTEXT.md): what the site is, who it is for, and where we left off.
- [`ENGINEERING.md`](./ENGINEERING.md): how the site is built and published.
- [`CLAUDE.md`](./CLAUDE.md): ground rules for Claude sessions that open this repo.
- `.github/workflows/jekyll-docker.yml`: a leftover check from when this repo was a GitHub Pages site.
  It test-builds the repo on each push. It does not publish anything.

The docs were last checked against the live site on December 18, 2026.

## What was removed on December 18, 2026

- An old copy of the site's pages from October 2026 (`index.html`, `life.html`, `work.html`, `about.html`,
  `contact.html`, `404.html`, `blog/`, `assets/`, the feed, sitemap, robots file, manifest and favicon).
  The live site had moved on a long way since, so the copy was out of date.
- The deploy files used once, on October 30, 2026, to publish a fix from this repo (`vercel.json`,
  `.vercelignore`, `tools/`). Deploying from them would have put October's pages over the live site.
- Three identical copies of a one-page test site from February 2026 ("Pilot & Professional").

Nothing is lost: all of it is still in this repo's history. The last commit that has it is `cdc54d3`.

## Still to do

GitHub Pages is still switched on for this repo, so whatever is on `main` is published on the web.
To turn it off: repo **Settings → Pages → Branch → None → Save**. Only the repo owner can do this.

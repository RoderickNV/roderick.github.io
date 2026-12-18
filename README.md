# robertroderick.com (old repo)

This is **not** the source of [robertroderick.com](https://robertroderick.com).

The live site is built and published from a separate, private GitHub repo
(`RoderickNV/robertroderick-website`). Every push to its `main` branch is published by Vercel
(project `robertroderick`). Nothing pushed to this repo changes the live site.

## What is here

- **The docs:** [`CONTEXT.md`](./CONTEXT.md) (what the site is and where we left off) and
  [`ENGINEERING.md`](./ENGINEERING.md) (how it is built and published). Both were last checked against
  the live site on December 18, 2026.
- **An old copy of the site's pages, from October 2026:** `index.html`, `life.html`, `work.html`,
  `about.html`, `contact.html`, `404.html`, `blog/`, `assets/styles.css`, `assets/main.js`, `feed.xml`,
  `sitemap.xml`, `robots.txt`, the manifest and the SVG favicon. The live site has changed a lot since
  (new pages, a new design, more blog posts), so these files are out of date. No photos are kept here.
- **Leftover deploy tooling:** `vercel.json` and `tools/` were used once, on October 30, 2026, to publish a
  fix from this repo. The site moved to its own repo the next day. **Do not deploy from this repo:** it
  would put October's pages over the live site.
- `Roderick site.html`, `Roderick.github.io.html` and `roderick.github.io.html` are an even older test page.

## Open question

GitHub Pages is still switched on for this repo, so the old copy above is published on the web. Whether
to turn Pages off and remove the old copy is Rob's decision (see CONTEXT.md §9).

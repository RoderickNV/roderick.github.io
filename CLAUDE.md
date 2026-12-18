# Notes for Claude

This repo used to hold the **old** GitHub Pages version of Rob Roderick's personal site. It now holds only the
docs for the live site. The live site, **robertroderick.com**, is a separate static site on Vercel (project
`robertroderick`). Since October 31, 2026 it is published from the private GitHub repo
**`RoderickNV/robertroderick-website`** (folder `website/`): every push to `main` goes live.

Before doing anything on robertroderick.com, read:

1. [`CONTEXT.md`](./CONTEXT.md): what the site is, who it's for, voice, facts, SEO status, and **where we left off**
2. [`ENGINEERING.md`](./ENGINEERING.md): how it's built, deployed, how to publish a blog post, the SEO implementation
3. `CLAUDE.md` in the site repo (`RoderickNV/robertroderick-website`): the day-to-day working notes.
   If it disagrees with the docs here, the site repo wins. Add that repo to the session to work on the site.

Ground rules:
- **Do the site work in the site repo, not here.** This repo has no site files: the old October 2026 copy of
  the pages and its deploy files were removed on Dec 18, 2026 (still in the history, last at commit `cdc54d3`).
  Don't add site files back.
- **Publish by pushing to `main` in the site repo. Never use the Vercel command line** (`vercel deploy`,
  `vercel --prod`): the free plan's upload cap is shared by both of Rob's sites (ENGINEERING.md §10).
- Keep the `Person` structured data identical on every page that has it (ENGINEERING.md §8).
- This repo is public: no secrets, `.vercel/` folders, or personal contact details. Don't copy private notes
  from the site repo into it (account logins, other people's names, profile IDs).
- GitHub Pages is still switched on for this repo, so anything merged to `main` here is published on the web.
- At the end of a session, update CONTEXT.md §9 "Where we left off", and the blog and ranking tables if they changed.
- Rob is a product manager: explain changes in plain, step-by-step language.

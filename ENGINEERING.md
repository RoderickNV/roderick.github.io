# robertroderick.com — Engineering Doc

> The "how it's built and how to change it" doc. For the "what and why", read [`CONTEXT.md`](./CONTEXT.md).
> Last verified: **December 18, 2026**, against the live production deployment
> (`dpl_4uJAtr6Ai7sijTte9HT797fitw7q`, commit `9d81e15`, published Dec 16, 2026) and its source.
>
> Legend: ✅ = confirmed on Dec 18 from the Vercel connector or the source at the live commit ·
> ⚠️ = taken from the site repo's own notes, not re-checked that day.
>
> **The day-to-day working notes live in the site's own repo** (`RoderickNV/robertroderick-website`, private):
> its `CLAUDE.md` (deploy rules, photos, movies, snow page, search engine steps) and `DESIGN.md` (the look).
> This doc is the public summary. If the two disagree, the site repo wins.

---

## 1. Quick facts

| Thing | Value |
|---|---|
| Live URL | https://robertroderick.com (canonical, no `www`) |
| Type | Static HTML site, no framework, no server code ✅ |
| Source code | GitHub, private repo **`RoderickNV/robertroderick-website`**, folder `website/` ✅ |
| Host | Vercel, team `rob-9799s-projects`, project **`robertroderick`** ✅ |
| Vercel project ID | `prj_9jXVyCPBaJOMvu0CSwX63aGEHeaw` (team ID `team_VLlyvadxsmUbwDByqetWJPSR`) ✅ |
| How it's deployed | **From GitHub.** Every push to `main` is built and published by Vercel in about a minute ✅. Root Directory in Vercel is `website` ⚠️ |
| Last production deploy | `dpl_4uJAtr6Ai7sijTte9HT797fitw7q`, Dec 16 2026 16:18 UTC, commit `9d81e15` ✅ |
| Build step on Vercel | None. Vercel serves the committed files as they are (`build.js` is kept off Vercel by `.vercelignore`) ✅ |
| Build step before a push | `node build.js` in `website/` writes the HTML pages, sitemap, feed, robots.txt and llms.txt ✅ |
| Domain registrar / DNS | GoDaddy (nameservers `ns11/ns12.domaincontrol.com`), A record → Vercel ✅ |
| Analytics | **Vercel Web Analytics is on** (since Oct 17, 2026); every page loads the snippet ✅ |
| Search Console | Verification tag on every page ✅; the property is set up and in use ⚠️ |

---

## 2. Where the code lives (read this before changing anything)

**The source of truth is the private GitHub repo `RoderickNV/robertroderick-website`.** ✅
(Until October 31, 2026 it was a folder on Rob's computer. That is no longer true.)

- The site is the `website/` folder in that repo. The repo root also holds `CLAUDE.md`, `DESIGN.md`,
  `PRODUCT.md` and the design audits.
- Both the **source** and the **generated pages** are committed. You edit the source, run the build,
  and commit everything.
- `website/.vercelignore` keeps the build-only files off the public site:

```
photo-picker.html   add-photos.py   gallery.json   /photos-inbox/   serve.py
build.js   render.js   assets/content.js   /posts/
movies.json   movies-stats.js   render-movies.js   export-movies.py
music.json   render-music.js   export-music.py      # unused since /music was replaced
snow.json   render-snow.js
```

- `website/.gitignore` keeps `.vercel/` and `photos-inbox/` out of GitHub (photo originals still carry GPS location).

**This repo (`RoderickNV/roderick.github.io`) is not the source.** It holds these docs and an old copy of the
site's pages from October 2026. Pushing here does not change robertroderick.com. See §12 for the open
question about what to do with it.

**Rule:** never hand-edit a generated `.html` file. Change `content.js`, a post's JSON, a data file or a
template, then run `node build.js`. The next build would overwrite a hand edit.

---

## 3. Architecture

```
website/assets/content.js   (words, links, roles, patents, hobbies, slides)
website/posts/*.json        (blog posts)
website/gallery.json        (the /photos page)
website/movies.json         (the /movies page)        ──►  node build.js  ──►  *.html, blog/*.html,
website/snow.json           (the /snowboarding page)       (+ render*.js)      sitemap.xml, feed.xml,
                                                                               robots.txt, llms.txt
                                                                                    │
                                   git commit + git push to main  ◄─────────────────┘
                                                │
                    Vercel builds the push ──► Vercel CDN ──► robertroderick.com
                                                │
                    GitHub Action "IndexNow" ──► tells Bing about new and changed pages
```

- Every page is a complete, standalone HTML file with the same header, phone menu and footer. ✅
- One stylesheet (`/assets/styles.css`) and one script (`/assets/main.js`). ✅
- `main.js` runs the phone menu, the home slideshow, the photo viewer on `/photos`, the scroll and page
  animations, the animated backdrops behind each page title, and the charts and maps on `/snowboarding`. ⚠️
- **Cache-busting:** CSS and JS are linked as `styles.css?v=YYYYMMDDHHMMSS` (currently `v=20261216160741`). ✅
  Those files are cached for a year, so the `v=` stamp must change whenever they change. `build.js` stamps
  it with the build time on every run, so this is automatic.
- Clean URLs: `about.html` is served at `/about`, `blog/hello-from-lake-tahoe.html` at `/blog/hello-from-lake-tahoe`. ✅

---

## 4. File map (the `website/` folder)

```
website/
├── index.html                  Home (slideshow, 12 photos)
├── life.html                   /life
├── work.html                   /work
├── photos.html                 /photos   (229 photos)
├── movies.html                 /movies   (1,231 films)
├── snowboarding.html           /snowboarding   (menu label "Snow")
├── about.html                  /about
├── contact.html                /contact   (not in the menu or sitemap)
├── 404.html                    Not-found page (noindex)
├── blog/
│   ├── index.html              /blog
│   └── <slug>.html             one page per post (9 posts)
├── assets/
│   ├── styles.css              All styling
│   ├── main.js                 All behaviour
│   ├── rob-roderick-pilot-flying-over-lake-tahoe.jpg   Share image for every page, 1200×630
│   ├── photos/                 Page photos: 25 photos, 3 files each (see §7)
│   ├── gallery/<year>/         The /photos gallery, by year, plus undated/
│   └── posts/<slug>/           Each blog post's photos, videos and interactives
├── sitemap.xml                 17 pages, with image entries
├── feed.xml                    RSS 2.0 blog feed (9 items)
├── llms.txt                    Plain-text summary of the site for AI assistants
├── robots.txt                  Allow all + sitemap link
├── site.webmanifest            App name, colours, icons
├── favicon.ico, favicon-96x96.png, favicon.svg, icon-192.png, icon-512.png, apple-touch-icon.png
├── <key>.txt                   IndexNow key file; must stay in the site root
├── vercel.json                 Redirects + headers (see §5)
├── .vercelignore               Keeps the build-only files off the public site (see §2)
│
│   Build-only (never public):
├── build.js, render.js, render-movies.js, render-snow.js, movies-stats.js
├── assets/content.js, posts/*.json, gallery.json, movies.json, snow.json
└── add-photos.py, export-movies.py, photo-picker.html, serve.py
```

---

## 5. Hosting, domains and config

### Domains on the Vercel project ✅
`robertroderick.com` (primary), `www.robertroderick.com`, `admin.robertroderick.com`,
`robertroderick.vercel.app`, `robertroderick-rob-9799s-projects.vercel.app`,
`robertroderick-git-main-rob-9799s-projects.vercel.app`.

### DNS (at GoDaddy) ✅
- Apex `robertroderick.com` → A record `76.76.21.21`. It works; Vercel *recommends* `216.198.79.1`,
  an optional change.
- `admin.robertroderick.com` → CNAME `cname.vercel-dns.com`.
- Vercel reports both as correctly configured (`misconfigured: false`).

### `vercel.json` ✅
- `cleanUrls: true`, `trailingSlash: false`
- **Redirects:**
  - `/music` → `/snowboarding` (permanent; the Music page was replaced on Dec 7, 2026)
  - `/admin`, and anything on `admin.robertroderick.com` → the Vercel Web Analytics dashboard (temporary)
  - anything on `www.robertroderick.com` → `https://robertroderick.com/…` (permanent)
- **Headers:**
  - `/assets/photos/*` → `Cache-Control: public, max-age=2592000` (30 days)
  - `/assets/*.css|js` → `Cache-Control: public, max-age=31536000, immutable` (1 year; hence the `?v=` stamp)
  - Every path → `X-Content-Type-Options: nosniff`, `X-Frame-Options: SAMEORIGIN`,
    `Referrer-Policy: strict-origin-when-cross-origin`, `Permissions-Policy: camera=(), microphone=(), geolocation=()`

### Protection ✅
Vercel login protection is on for all deployments **except custom domains**. So `robertroderick.com` is public,
but `*.vercel.app` preview URLs require a Vercel login.

### Design tokens (top of `styles.css`) ✅
The "sharp blue" look went live on December 8, 2026. The full system is in the site repo's `DESIGN.md`.

| Token | Value | Used for |
|---|---|---|
| `--bg`, `--bg-2`, `--bg-3` | `#04122e`, `#071a3d`, `#0b2350` | Deep navy page background and two raised steps |
| `--ink` | `#f3f6fb` | Headings, key figures |
| `--text` | `#c3d0e6` | Body text |
| `--muted` | `#8ea2c2` | Captions, small labels |
| `--blue` | `#1a56d6` | The one accent colour: buttons, bars, marks (same blue as the favicon) |
| `--sky`, `--ice` | `#5aa8ff`, `#7fc4ff` | Focus ring and data; links and active states |
| `--max` | `1200px` | Page width |
| `--r`, `--r-lg` | `4px`, `6px` | Corner radius |
| Fonts | Schibsted Grotesk (all text) and Martian Mono (figures and dates), from Google Fonts | |
| Menu | The burger menu replaces the top menu below 1000px ⚠️ | |

---

## 6. Blog: how to publish a post

All steps happen in the site repo (`RoderickNV/robertroderick-website`), inside `website/`. ✅ format, ⚠️ commands

1. Add `posts/<slug>.json`. The format, with every field explained, is in `posts/README.md`.
   Required fields: `slug`, `title`, `date`, `location`, `summary`, `hero`, `body`. `build.js` stops with an
   error if one is missing.
2. Put the post's photos in `assets/posts/<slug>/` (about 2000px wide, descriptive file names, `alt` text that
   says who, what and where).
3. Run `node build.js`. It regenerates the post page, `/blog`, `feed.xml`, `sitemap.xml` and `llms.txt`.
4. Optional preview: `python3 serve.py`, then open the address it prints.
5. `git pull --rebase origin main` (other sessions push often), rebuild if the pull brought changes,
   then commit and `git push` to `main`. It is live in about a minute.
6. Run the checks in §11, including the Google and Bing steps.
7. Add the post to the table in CONTEXT.md §5.

Extras a post can use: `[text](url)` links in the body, `[[photo:N]]` to place a photo inline,
`[[embed:key]]` to place an interactive page (a scorecard, a map) from the post's assets folder. Details are in
`posts/README.md`.

`build.js` writes all of this for each post, so nothing is built by hand: the title, description, canonical
URL, Open Graph tags, the `Person`, `BlogPosting` and `BreadcrumbList` structured data, the card on `/blog`,
the feed item and the sitemap entry.

---

## 7. Photos

There are three kinds, in three folders:

| Kind | Folder | How they get there |
|---|---|---|
| Page photos (home slides, Life grid, portrait) | `assets/photos/` | By hand: three files per photo (below), then list the photo in `content.js` |
| The `/photos` gallery | `assets/gallery/<year>/` | `python3 add-photos.py` (below) |
| Blog post photos | `assets/posts/<slug>/` | By hand, listed in the post's JSON |

- **Three files per page photo** ✅: `NAME.jpg` (used in `src`, structured data and the sitemap) plus
  `NAME-1200.webp` and `NAME-2000.webp` (what browsers actually download).
- **Adding gallery photos** ⚠️: drop JPEG, PNG or iPhone HEIC files in `website/photos-inbox/` and run
  `python3 add-photos.py`. It turns each photo upright, resizes it to 2000px, **strips all metadata including
  GPS location**, saves the three files, adds the photo to `gallery.json` and rebuilds. Then replace each new
  photo's placeholder caption and alt text in `gallery.json`, rebuild, commit and push.
- **File names are SEO keywords** ✅: lowercase, hyphens, the name and the place, for example
  `rob-roderick-hiking-lobo-lake-tahoe`.
- **Alt text and captions** ⚠️: photos with Rob in them lead with "Robert Roderick (Rob Roderick)" and what he
  is doing. Other photos name "Rob Roderick (Robert Roderick)". Name Lake Tahoe or another place only where it
  is clearly visible. Other people are "a friend" unless Rob has asked for them to be named.
- The full photo rules (who may be named, date handling, the viewer's iPhone fixes) are in the site repo's
  `CLAUDE.md` under "Photos page".

---

## 8. SEO implementation

### Head tags on every page ✅
`title`, `meta description`, `meta robots = index, follow, max-image-preview:large`, `link canonical`,
`meta author`, `google-site-verification = onFeBq0H7dNbDWD7gG1qTM3JiGMdviweZ9R0CYrt30g`,
Open Graph (`og:type`, `og:site_name`, `og:title`, `og:description`, `og:url`, `og:image` with width, height
and alt), `twitter:card = summary_large_image`, icons (`favicon.ico` first, because Google Search does not
accept SVG favicons), manifest, `theme-color #04122e`. The 404 page uses `noindex`.

Every page shares one share image: `assets/rob-roderick-pilot-flying-over-lake-tahoe.jpg`.

**Format rules** ⚠️: titles 60 characters or fewer, descriptions 155 or fewer, one `<h1>` per page,
descriptive alt text and file name on every image.

### Titles now live ✅
| Page | Title |
|---|---|
| `/` | Rob Roderick \| Product Leader, Pilot, Founder of Cash Balancer |
| `/work` | Rob Roderick \| Work History, Patents & Education |
| `/life` | Rob Roderick \| Flying, Snowboarding, Lobo & Lake Tahoe |
| `/photos` | Robert Roderick Photos \| Rob Roderick in Lake Tahoe & More |
| `/movies` | Rob Roderick's Movies \| 1,231 Films, Sci-Fi & Horror |
| `/snowboarding` | Rob Roderick's 2026–27 Snowboard Season \| Vert & Maps |
| `/about` | About Rob Roderick \| Product Leader, Founder & Pilot |
| `/blog` | Rob Roderick's Blog \| Lake Tahoe, Flying & Building |
| `/contact` | Contact Rob Roderick |
| post | `<Post title> \| Rob Roderick` |

### Structured data (JSON-LD) by page ✅
| Page | Blocks |
|---|---|
| `/` | `WebSite` + full `Person` (`@id: https://robertroderick.com/#rob`) |
| `/about` | `Person` + `ProfilePage` + `BreadcrumbList` |
| `/photos` | `Person` + `ImageGallery` (one `ImageObject` per photo) + `BreadcrumbList` |
| `/work` | `VideoObject` + `BreadcrumbList` |
| `/life` | `ItemList` of 11 `VideoObject`s (YouTube) + `BreadcrumbList` |
| `/movies`, `/snowboarding`, `/contact` | `BreadcrumbList` |
| `/blog` | `Blog` (with `blogPost` list) + `BreadcrumbList` |
| post | `Person` + `BlogPosting` + `BreadcrumbList` |

The **`Person`** block is the most important SEO asset. It contains: `name`, `alternateName`
["Robert Roderick","Rob Roderick"], `image`, `description` (the one-line bio), `jobTitle`, `hasOccupation`,
`worksFor` [Cleo, Cash Balancer], `alumniOf`, `homeLocation`, `knowsAbout`,
`sameAs` [LinkedIn, GitHub, Instagram, YouTube, X].
**It appears on 12 pages (home, about, photos and all 9 posts) and must be identical on each.** `build.js`
writes it from `content.js`, so the copies stay in step as long as nobody hand-edits a page. Checked Dec 18:
all 12 copies match.

### When Rob's facts change (checklist)
New job, title, company or city?
1. Edit `website/assets/content.js` (the role entry, bio, `lead`, `location`, `socials`).
2. Run `node build.js`. This updates `/work`, `/about`, the `Person` block on all 12 pages, the meta
   descriptions and `llms.txt` in one go.
3. Set `lastmod` for the changed pages in `build.js`, then commit and push.
4. Update CONTEXT.md §3 facts table.
5. Off-site: LinkedIn first (it is the source of truth for the bio wording), then the other profiles and
   Cash Balancer's `/about` founder text. The full list of profiles to walk is in the site repo's `CLAUDE.md`
   under "When personal data changes".

### Sitemap, robots, feed and llms.txt ✅
- `sitemap.xml`: 17 URLs: `/`, `/work`, `/life`, `/movies`, `/snowboarding`, `/about`, `/blog`, the 9 posts
  and `/photos`, with `lastmod` and image entries. `/contact` is **not** included.
- `robots.txt`: `User-agent: * / Allow: /` + `Sitemap: https://robertroderick.com/sitemap.xml`
- `feed.xml`: RSS 2.0, 9 items; linked from `/blog` and each post.
- `llms.txt`: a plain-text summary for AI assistants (llmstxt.org format), rewritten on every build.
  Cash Balancer has its own and the two link to each other. ⚠️

### Telling the search engines ⚠️
- **Bing (automatic):** the GitHub Action `.github/workflows/indexnow.yml` runs on every push to `main` that
  touches `website/`. It waits for Vercel, then sends every URL in the live sitemap to IndexNow. Bing also
  feeds DuckDuckGo and Yahoo.
- **Google (by hand):** Google does not use IndexNow. In Search Console, inspect each new or much-changed URL
  and click **Request indexing**. Google allows about 10 a day. This needs Rob's own browser, where he is
  signed in to Google; a cloud session cannot do it.

---

## 9. Deploy and rollback

### Deploy ✅ method, ⚠️ commands
From the site repo, inside `website/`:
```bash
node build.js                       # regenerate HTML, sitemap, feed, llms.txt, ?v= stamp
git pull --rebase origin main       # pick up other sessions' pushes; rebuild if it brought changes
git add -A && git commit -m "..."   # commit the source and the generated pages together
git push origin main                # Vercel publishes it in about a minute
```

**Do not use `vercel deploy` or `vercel --prod` from the command line.** See §10 for why.

One gotcha ⚠️: Vercel blocks a deployment when it does not recognise the commit's author (seen Nov 10, 2026).
Commit with the same author earlier sessions used; the site repo's `CLAUDE.md` has the details.

### Rollback
Two ways, slowest first:
1. **Undo the change in GitHub** (always works): `git revert <bad commit>`, then `git push origin main`.
   The fixed site is live in about a minute.
2. **Vercel dashboard** → project `robertroderick` → **Deployments** → the previous production deployment →
   **Instant Rollback**. This takes seconds, but on the free plan Vercel only lets you roll back to the
   *immediately previous* production deployment (Vercel's rollback docs), and old deployments are deleted
   after one day (§10).

Recent production deploys ✅:
| Deploy ID | When (UTC) | Commit |
|---|---|---|
| `dpl_4uJAtr6Ai7sijTte9HT797fitw7q` (current) | Dec 16 2026, 16:18 | `9d81e15` |
| `dpl_GTmxh334CsjNHLpoW2BakmU5o2XS` | Dec 16 2026, 16:08 | `d0d2b67` |
| `dpl_BQZmgy22MzdYuaW1gA3B4MNQHjon` | Dec 15 2026, 18:20 | `ca93a57` |

---

## 10. Vercel limits, and how deploying from GitHub keeps us under them

Both sites (robertroderick.com and cashbalancer.com) are on Vercel's free "Hobby" plan and share one account,
so they share its limits. ⚠️ unless marked

**The limits that have bitten us**

| Limit | What happened |
|---|---|
| **5,000 uploaded files per 24 hours**, across the whole account. Publishing from a computer with the Vercel command line uploads files and uses this up. | On **October 31, 2026** the cap blocked deploys for a day. That is why this site moved to GitHub. |
| **10 GB of storage for saved deployments.** Every saved copy counts, including deleted ones for up to 30 days. | Hit 100% on **November 15, 2026**, mostly from this site's photo-heavy copies (about 210 MB each at the time). |
| **One build at a time.** A second push waits in a queue. | The IndexNow step can fire before the second push is live (seen Nov 2, 2026). |

**The process**

1. **Publish by pushing to GitHub, never from the command line.** Vercel fetches the files from GitHub
   itself, so nothing is uploaded from a computer and the 5,000-file cap is not touched.
2. **Bundle changes.** Every push to *any* branch makes Vercel build a copy (a "preview"); merging to `main`
   builds the live one ✅ (seen Dec 15: a push to a blog branch made its own preview). Fewer pushes means
   fewer saved copies and less storage used.
3. **Let Vercel clean up.** Since November 15, 2026 the account's Deployment Retention Policy is **1 day**
   for every kind of deployment, on all projects. Vercel always keeps the live deployment and the last 3
   production ones. (Team Settings → Build and Deployment.)
4. **After two quick pushes,** check the second one is live, then re-run IndexNow by hand
   (GitHub → Actions → IndexNow → Run workflow).

If a command-line deploy is ever truly needed, Vercel's docs offer `vercel deploy --archive=tgz`, which packs
the files into one upload to stay under the file cap. It has not been used here.

---

## 11. After-deploy checks

- [ ] **Before deploying:** every number on a changed page is verified on its official source and linked (CONTEXT.md §3, data accuracy rule).
- [ ] Open the changed pages and the newest post: all load, photos show, the phone menu works.
- [ ] View source on a changed page: correct `title`, `canonical`, `og:url`, and a new `?v=` stamp.
- [ ] `/sitemap.xml` and `/feed.xml` include anything new, with today's `lastmod`.
- [ ] **Bing:** the IndexNow run for the push says "IndexNow accepted" (GitHub → Actions).
- [ ] **Google:** Search Console → URL Inspection → **Request indexing** for new or changed pages (Rob's browser).
- [ ] Paste a changed URL into Google's Rich Results Test (search.google.com/test/rich-results); no errors.
- [ ] Tell Rob what was submitted where.

**From a cloud session** ⚠️: the network policy blocks `robertroderick.com`. Check live pages with the Vercel
connector instead: `list_deployments` (project and team IDs in §1, target production) to find the deployment
for the commit, then `web_fetch_vercel_url` on that deployment's URL plus the path.

---

## 12. Known issues and small fixes

| Issue | Impact | Fix |
|---|---|---|
| **This old repo still publishes a GitHub Pages site** ✅. Pages is on for `RoderickNV/roderick.github.io` and last published on Nov 15, 2026 from `main`. It serves the October 2026 copy of the site's pages. | Medium: a stale public duplicate that could confuse Google | Rob to decide: turn Pages off (repo Settings → Pages), and remove or archive the old copy |
| The old copy here can still be deployed by hand (`vercel.json` + `tools/deploy-build.js`, used once on Oct 30, 2026) | Medium: would publish October pages over the live site | Don't. Remove these files if Rob agrees |
| `/contact` is orphaned (not in the menu or sitemap) but indexable ✅ | Low | Add to the sitemap and menu, or delete it |
| On `/contact`, the LinkedIn menu link gets `class="on"` ✅ | Cosmetic | Mark nothing active, or point Contact at `/contact` |
| `/life` JSON-LD lists 11 videos but the page shows 6 ✅ | Low (Google prefers structured data to match the page) | Show all 11, or trim the JSON-LD to 6 |
| `/blog` uses `og:type = profile` ✅ | Cosmetic | Use `website` |
| Apex A record is `76.76.21.21` ✅ | None (still works) | Optionally switch to Vercel's newer `216.198.79.1` |
| Unused Music files are still in the site repo (`music.json`, `render-music.js`, `export-music.py`) ✅ | None | Delete when convenient |

Fixed since the October version of this doc: the source is in GitHub (Oct 31), analytics is on (Oct 17),
and the unused `fly-7` and `lobo-3` photos are gone.

---

## 13. Tools and access

- **GitHub:** account `RoderickNV`.
  - `robertroderick-website` (private): the site. Claude's GitHub app has access.
  - `cash-balancer`: Cash Balancer's app and website.
  - `roderick.github.io` (public, this repo): these docs and the old October copy.
- **Vercel:** team `rob-9799s-projects`. Three projects: `robertroderick`, `cashbalancer-website`, `admin` ✅.
  Claude can read projects, deployments, deployed files, domains and DNS through the Vercel connector, and can
  fetch protected preview URLs with `web_fetch_vercel_url`.
- **Google Search Console and Bing Webmaster Tools:** need Rob's own browser, signed in to his Google account.
- **GoDaddy:** DNS for robertroderick.com and cashbalancer.com.
- Never commit secrets, the `.vercel/` folder, or personal contact details to a public repo.

# robertroderick.com — Context Doc

> **Read this first.** This is the "what and why" doc for Rob Roderick's personal site.
> The "how it's built" details are in [`ENGINEERING.md`](./ENGINEERING.md).
> Last verified against the live site: **December 18, 2026** (the production deployment of Dec 16, 2026).
>
> The site's day-to-day working notes now live in its own repo (`RoderickNV/robertroderick-website`, private,
> file `CLAUDE.md`). This doc is the public summary. If the two disagree, the site repo wins.

---

## 1. What the site is (in one paragraph)

**robertroderick.com** is Rob Roderick's personal site: his career, his life outside work, his photos, and a blog.
It has two jobs:

1. **Own the search results for his name.** When someone Googles "Rob Roderick" or "Robert Roderick",
   this site should be the first result, ahead of other people with the same name.
2. **Point people to Cash Balancer** (cashbalancer.com), Rob's free iOS app that helps young adults get out of debt.

It is a small, fast, static site (plain HTML pages, no app or database), hosted on Vercel and published from GitHub.

---

## 2. Who it's for

| Audience | What they want | Where they land |
|---|---|---|
| Recruiters and hiring managers | Career history, impact numbers, patents | `/work`, `/about` |
| Founders, investors, product peers | Who Rob is and what he's building | `/about`, `/work`, Cash Balancer links |
| Friends, the flying and Tahoe community | Photos, flying videos, Lobo, the snowboard season, league banter | `/life`, `/photos`, `/snowboarding`, `/movies`, `/blog`, YouTube |
| Google and other search engines | Clear signals that this site *is* Rob Roderick | Every page (structured data, titles, image names) |
| AI assistants (ChatGPT, Claude, Perplexity) | A plain-text summary of who Rob is | `/llms.txt` |

---

## 3. Positioning and voice

- **Tagline (in the logo):** *Friend · Pilot · Product leader*
- **One-line bio (used everywhere, keep it identical):**
  "Rob Roderick is a fintech and AI product leader, the founder of Cash Balancer, a pilot, and Lobo's human."
  (The "(Robert Roderick)" form was dropped from this line in October 2026. Photo alt text still carries both names.)
- **Voice:** first person, warm, plain English, a little playful ("Average chef. Makes an excellent PB&J").
  Real numbers over buzzwords ($3.7B, 7M+ alerts, $1.5B+ a year).
- **Motto:** "Work hard & be nice!"
- **Contact method:** LinkedIn messages only (no email address or phone number on the site, on purpose).

### Facts the site currently states (keep these in sync everywhere)

| Fact | Current value |
|---|---|
| Current role | Director of Product Management, **Cleo** (Jun 2026 to now), remote: London & Lake Tahoe |
| Side company | Founder, **Cash Balancer AI** (Jan 2026 to now) |
| Location | Lake Tahoe & the San Francisco Bay Area |
| Education | M.B.A. and B.S. Business Entrepreneurship, University of San Francisco |
| Pilot | Certificated pilot since December 2022 (Cessna 172) |
| Dog | Lobo, Siberian husky, adopted September 2025 |
| Patents | 6 US applications filed March 2026, all pending (numbers are on `/work`) |
| Noonlight (since Dec 16, 2026) | #1 safety app on iOS and Android, more than 3 million customers, over 10,000 positive reviews, sold to Alarm.com. The same sentence is on Cash Balancer's `/about` |
| Social profiles | LinkedIn `/in/robroderick`, GitHub `RoderickNV`, Instagram `rob_roderick`, YouTube `@robroderick`, X `RoboRoderick` |

> **If any of these change** (new job, new title, new city), follow the checklist in
> ENGINEERING.md §8 "When Rob's facts change". One edit to the site's content file updates every page,
> but the outside profiles (LinkedIn first) have to be changed by hand.

---

### Data accuracy rule (Rob, Nov 15, 2026: "we need to be 100% correct")
Applies to this site **and** cashbalancer.com (where it's CLAUDE.md rules 23–25).
- **Every figure is verified at the official source and linked.** Tax/IRS limits, Social Security, rates,
  laws, statistics: Claude checks the official page (irs.gov, ssa.gov, bls.gov, federalreserve.gov,
  consumerfinance.gov, congress.gov, ftc.gov, or the original study) in the same session, never from memory,
  and links it right next to the figure. If the source can't be reached, the figure doesn't go live.
- **Year labels follow the data.** In a new year with no new figures yet, say e.g. "2027 (based on 2026 IRS
  limits, link)". Never relabel an old figure as the new year's.
- **Always link sources**, and treat this as a pre-production check: no page goes live with an unlinked figure.

## 4. Pages on the site

Menu order: Life, Work, Photos, Movies, Snow, About, Blog, Contact (Contact goes straight to LinkedIn).

| URL | Purpose | Notes |
|---|---|---|
| `/` (Home) | Full-screen photo slideshow of Rob around Lake Tahoe | 12 photos, no text, a slide counter ("01 / 12") |
| `/life` | Hobbies, photo grid, YouTube videos, "Things I believe in" | 8 hobbies, 9 photos, 6 videos shown; links to `/photos` |
| `/work` | Career since 2010, impact stats, 6 patents, education | 14 roles, newest first |
| `/photos` | "Rob's fun life photos" by month, with a full-screen viewer | 229 photos. Indexed by Google since Oct 31, 2026; in the menu since Nov 3 |
| `/movies` | Rob's Apple TV movie library: stats, favourites, the full list | 1,231 films. Refreshed by hand, only when Rob asks |
| `/snowboarding` | The 2026–27 snowboard season: the 350,000 ft goal, day cards, maps | Menu label "Snow". Replaced `/music` on Dec 7, 2026 (`/music` redirects here) |
| `/about` | Bio, accolades, patents summary, licenses, education | Main "who is Rob" page for Google |
| `/blog` | List of blog posts | 9 posts. Has an RSS feed at `/feed.xml` |
| `/contact` | "Message me on LinkedIn" page | Exists but isn't in the menu or the sitemap |
| 404 page | Friendly "page not found" | Hidden from Google (`noindex`) |
| `/llms.txt` | Plain-text summary for AI assistants | Rewritten on every build |
| `/admin` | Shortcut to the Vercel Web Analytics dashboard | Also `admin.robertroderick.com`; needs Rob's Vercel login |

**Look and feel:** the "sharp blue" design went live on December 8, 2026 (deep navy, one royal blue accent,
modern animations, an animated backdrop behind each page title). Details: ENGINEERING.md §5.

---

## 5. Blog

- **Topics:** flying the Sierra Nevada, snowboarding and skiing, hiking Lake Tahoe with Lobo, building
  products (Cash Balancer, credit and lending), plus a running fantasy football series for Rob's league and
  the odd disc golf round.
- **Format:** short posts with lots of photos. Each post has a hero photo, more photos with captions, tags and
  a location. Posts can also carry an interactive piece (a scorecard, a map of a snowboard day).
- **Cadence:** 9 posts in about 10 weeks. The fantasy football update runs every two weeks or so during the
  season; everything else is as it happens. (Cash Balancer publishes SEO posts automatically; this site does
  **not**, and shouldn't copy that. A personal site is better served by fewer, genuine posts.)
- **Posts published:**

| Date | Title | URL |
|---|---|---|
| 2026-10-07 | Hello from Lake Tahoe | `/blog/hello-from-lake-tahoe` |
| 2026-10-15 | 2026 Fantasy Football Update For my Loser Friends | `/blog/2026-fantasy-football-update-for-my-loser-friends` |
| 2026-10-27 | 2026 Fantasy Football Update #2: The Queen Bleeds | `/blog/2026-fantasy-football-update-week-7` |
| 2026-11-07 | Rob Crushes Aditya 99–107 at Bijou Disc Golf | `/blog/bijou-disc-golf-rob-vs-aditya` |
| 2026-11-10 | 2026 Fantasy Football Update #3: I Did Not Delete the Blog | `/blog/2026-fantasy-football-update-week-9` |
| 2026-11-22 | Northstar Opening Day: Pow and a Box Fail | `/blog/northstar-opening-day-2026` |
| 2026-11-24 | 2026 Fantasy Football Update #4: Double-Fisted Ice Season | `/blog/2026-fantasy-football-update-week-11` |
| 2026-12-08 | 2026 Fantasy Football Update #5: Too Scared to Ice | `/blog/2026-fantasy-football-update-week-13` |
| 2026-12-15 | 2026 Fantasy Football Update #6: I Iced Myself | `/blog/2026-fantasy-football-update-week-14` |

> When you publish a post, add a row here. How to publish is in ENGINEERING.md §6.

---

## 6. SEO strategy and status

### The goal
Rank #1 for **"Rob Roderick"** and **"Robert Roderick"**, and show up for Rob plus a topic
(for example "Rob Roderick Cash Balancer", "Rob Roderick pilot", "Rob Roderick Cash App").

### The competition (other people with the same name)
Search results for the name have included: a finance executive at Kirchner Group, an operations leader
in Las Vegas, a Muzi Chevrolet sales consultant, several obituaries, and an old Crunchbase profile and X account
(@RoboRoderick) that are *this* Rob's (both now link to the site).

### What's already done on the site
- Every page has a unique title, description, canonical URL and social-sharing (Open Graph) tags.
- **Structured data** (hidden labels Google reads) tells Google that "Rob Roderick" and "Robert Roderick" are the
  same person, his job, school, and that the LinkedIn, GitHub, Instagram, YouTube and X profiles are his (`sameAs`).
- Photo file names and descriptions carry both name forms plus the place (Lake Tahoe, Sierra Nevada).
- `/photos` is indexed as an image gallery: each photo is labelled as created by Rob, and photos of Rob are
  labelled as being about him.
- Sitemap with image entries, `robots.txt`, RSS feed, `llms.txt`, a favicon Google can show.
- `www.robertroderick.com` redirects to `robertroderick.com` so Google sees one site, not two.
- **Google Search Console** and **Bing Webmaster Tools** are set up, and the sitemap is submitted in both.
- **Bing is told automatically** about every change (the IndexNow step that runs after each publish).
- **Vercel Web Analytics** is on (since Oct 17, 2026).
- **Links both ways:** every outside profile Rob controls links back to the site, and cashbalancer.com and
  this site link to each other inside their content.

### Ranking status (snapshot, not Google's official numbers)

| Date | "Robert Roderick" | "Rob Roderick" | "robertroderick.com" | Notes |
|---|---|---|---|---|
| 2026-10-09 | Not in top results | Not in top results (LinkedIn profile is) | Not in top results | Site was ~5 days old; new sites usually take 2 to 8 weeks to appear |

> Official numbers come from **Google Search Console → Performance** (average position per search term).
> Add a new row each time you check. **Not re-checked on Dec 18, 2026:** it needs Search Console in Rob's
> own browser, which a cloud session can't reach. The table is overdue for a new row.

### Open SEO to-dos
- [x] Google Search Console set up for robertroderick.com (in use since Oct 31, 2026).
- [x] Sitemap submitted in Search Console (resubmitted Oct 31, Nov 3 and Nov 23, 2026).
- [x] "Request indexing" for `/about` and `/work` (done Dec 16, 2026).
- [ ] "Request indexing" for the home page `/` (no record of it being done).
- [ ] "Request indexing" for `/snowboarding` and `/photos` (still open in the site repo's notes as of Dec 16).
- [ ] Click **Validate Fix** on Search Console's Image Metadata report (open since Nov 1, 2026).
- [x] Vercel Web Analytics turned on (Oct 17, 2026).
- [x] LinkedIn, GitHub, Instagram, YouTube and X all link back to robertroderick.com (confirmed Nov 2, 2026).
- [x] cashbalancer.com links to robertroderick.com: its /about "Meet the Founder" section and Organization `founder` schema (confirmed Nov 15, 2026).
- [x] Publish more real posts (9 so far).
- [ ] Add a new row to the ranking table from Search Console.
- [ ] Decide whether `/contact` should be in the menu and sitemap, or removed.
- [ ] Turn off GitHub Pages on the old public repo (Rob; see §9). Its old copy of the pages was removed Dec 18, 2026.

---

## 7. Related properties

| Property | What it is | Relationship |
|---|---|---|
| GitHub repo `RoderickNV/robertroderick-website` (private) | **The site's source.** Vercel publishes every push to `main` | Where all site work happens |
| cashbalancer.com | Cash Balancer marketing site (Next.js, Vercel project `cashbalancer-website`, GitHub repo `RoderickNV/cash-balancer`) | Rob's company; linked from `/work`, `/about` and blog posts |
| Cash Balancer AI (iOS) | App Store ID 6760627227, listed as "Cash Balancer USA" | Rob is the developer |
| YouTube @robroderick | Flying and Tahoe videos, plus a Cash Balancer walkthrough | Embedded as thumbnails on `/life` |
| This GitHub repo (`RoderickNV/roderick.github.io`, public) | These docs only. Its **old** copy of the site's pages (October 2026) was removed on Dec 18, 2026 | **Not** what's live, and not the source. GitHub Pages is still switched on for it, so the docs are published on the web |

---

## 8. Decisions log

| Date | Decision | Why |
|---|---|---|
| Oct 2026 | Plain static HTML on Vercel, no framework | Fast, cheap, nothing to break, great for SEO |
| Oct 2026 | Use "Rob Roderick (Robert Roderick)" in alt text | Rank for both name forms |
| Oct 2026 | Canonical domain is `robertroderick.com` (no www) | One version of each page for Google |
| Oct 2026 | Contact = LinkedIn only | No spam; no personal email or phone on a public site |
| Oct 2026 | Personal blog stays human-paced (not automated like Cash Balancer) | Authenticity matters more than volume for a personal brand |
| Oct 31, 2026 | **Publish from GitHub, not from the command line** | Vercel's free plan allows 5,000 uploaded files a day across the account; that cap blocked deploys for a day. Publishing from GitHub doesn't use it (ENGINEERING.md §10) |
| Oct 31, 2026 | `/photos` is public and indexed | More pages and images that rank for Rob's name |
| Nov 3, 2026 | The Movies page is updated by hand, only when Rob asks | No scheduled job to look after |
| Nov 15, 2026 | Vercel deletes old deployments after 1 day | The free plan's 10 GB of deployment storage filled up |
| Dec 7, 2026 | `/snowboarding` replaces `/music` | Rob's request; the season is the story this winter |
| Dec 8, 2026 | "Sharp blue" redesign, then modern animations added back | Rob: "very modern and sharp, using the blues I like", without losing the fun |

---

## 9. Where we left off (update this every session)

**December 18, 2026 (cloud session): docs refresh, no changes to robertroderick.com**
- Rob asked how GitHub keeps the sites under Vercel's limits. The answer wasn't written down in this repo, so
  it is now: ENGINEERING.md §10.
- Brought `CONTEXT.md`, `ENGINEERING.md`, `CLAUDE.md` and `README.md` up to date. They were last accurate in
  October/November and still said the site was published from Rob's computer. Every fact was checked against
  the live deployment (Dec 16, commit `9d81e15`) through the Vercel connector and the site's source.
- What had changed since these docs were written: the site moved to GitHub (Oct 31); three new pages
  (`/photos`, `/movies`, `/snowboarding`); 8 more blog posts; the sharp blue redesign (Dec 8); analytics on;
  Search Console and Bing set up; X added to the profiles.
- **Found:** GitHub Pages is still switched on for this old repo (last published Nov 15, 2026), and it was
  serving the October copy of the site's pages kept here: a stale public duplicate of the site.
- **Cleaned up this repo (Rob: "Update everything"):** removed the October copy of the pages, the one-off deploy
  files (`vercel.json`, `.vercelignore`, `tools/`) and three copies of a February 2026 test page. Only the docs
  are left. Everything removed is still in the history (last at commit `cdc54d3`).
- Also took a personal email address out of this doc (public repo rule).
- Not done: Pages itself is still on (only Rob can switch it off), and the ranking table (§6) wasn't
  refreshed, because Search Console needs Rob's own browser.

**November 15, 2026 (cloud session): Cash Balancer audit, no changes to robertroderick.com**
- Rob set the data accuracy rule (§3). Cash Balancer PR #66 was held until its figures were verified, then
  **merged and deployed the same afternoon**: every IRS figure was checked on irs.gov and linked, and 2027-aimed
  posts use the IRS's published 2027 limits (IR-2026-136 / IR-2026-133). ssa.gov, congress.gov and ftc.gov block
  automated checks, so facts that need them are checked in a real browser. Open items: `docs/checklist.md` in the
  cash-balancer repo. A scheduled task fires **Jan 3, 2027, 10:00 AM Pacific** for the remaining 2026 → 2027 refresh.
- Audited cashbalancer.com end to end (security, SEO, performance, images, copy) and shipped the fixes in
  the `RoderickNV/cash-balancer` repo (PR #66): package updates, branded 404, paginated blog, 2027 refresh
  of 200 blog posts, corrected 2026 contribution limits, accessible text colors. Details are in that repo's
  `docs/website.md`.
- Confirmed cashbalancer.com links back to this site (to-do in §6 ticked).
- Cash Balancer's public contact is support@cashbalancer.com again (2026-11-15, Cash Balancer PR #68). cashbalancer.com
  is a user alias domain on the robertroderick.com Google Workspace, so mail lands in Rob's existing robertroderick.com inbox
  with no second Workspace bill. The old standalone Cash Balancer Google account that held the domain was deleted.

**October 30, 2026 (cloud session, from Rob's phone)**
- `/life`: the NYC City Council testimony video (TurboTax Benefit Assist, YouTube `A0NGvuHRIMs`) showed its
  YouTube upload date, **October 30, 2026**. It now shows the day of the hearing, **June 27, 2017** (on the
  video's caption bar: NYC Council Committee on General Welfare, 06/27/2017). Structured data keeps
  `uploadDate` 2026-10-30 and adds `dateCreated` 2017-06-27.
- Deployed from this repo (branch `claude/seo-ranking-cash-balancer-rgbp1v`) through the Vercel API. The build
  now copies the live pages from robertroderick.com first (`tools/live-pages.txt`, each checked against the
  SHA-1 Vercel reports, so a repo deploy can't overwrite newer pages) and then applies the fix (`FIXES` in
  `tools/deploy-build.js`). *(This was a one-off. The site moved to GitHub the next day, and these files were removed from this repo on Dec 18, 2026.)*
- **Done Oct 30 on Rob's computer:** the site folder now has `recorded: "2017-06-27"` on this video in
  `assets/content.js`; `render.js` shows `recorded` when set and `build.js` adds it as `dateCreated`, so the next
  `vercel --prod` from the folder keeps the hearing date.

**October 15, 2026**
- Wrote this context doc and the engineering doc.
- Found that the site's **source files were not in GitHub**. *(Fixed Oct 31, 2026: the source is in
  `RoderickNV/robertroderick-website`.)*
- Last production deploy at the time: **October 8, 2026** (Vercel CLI).

**Next up**
1. **Turn off GitHub Pages on this old repo** (Rob): repo Settings → Pages → Branch → None → Save. Until then,
   whatever is on `main` here is published on the web. After that, the "Open question" about this repo in the
   site repo's `CLAUDE.md` can be closed.
2. In Search Console (Rob's browser): add a ranking row to §6, request indexing for `/`, `/snowboarding` and
   `/photos`, and click Validate Fix on the Image Metadata report.
3. Decide whether `/contact` goes in the menu and sitemap, or goes away.

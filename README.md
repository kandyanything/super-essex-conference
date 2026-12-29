# Super Essex Conference — Website

Static website for the **Super Essex Conference (SEC)** — 43 member high schools in
Essex County, New Jersey. **Live at https://secconferencenj.com**

This repo is fully self-contained. Everything the site serves is here; there is no
database and no separate backend.

---

## What it is

- A **static site** — plain HTML/CSS/JS, no framework, no build step.
- Content is **data-driven** from JSON files in `data/`.
- The **conference schedule** is aggregated automatically from **ArbiterLive** every
  3 hours by a GitHub Action and committed back to this repo.
- Hosted on **Netlify** (auto-deploys on every push to `main`).

## Run it locally

Requires **Node.js 18+**. No install needed just to preview:

```
node scripts/preview-server.js 9200
```

Then open **http://localhost:9200**.

## Repository layout

| Path | What it is |
|------|-----------|
| `index.html`, `schools.html`, `calendar.html`, `info.html`, `websites.html`, `links.html`, `videos.html` | The pages |
| `css/redesign*.css` | Styles |
| `js/redesign-*.js` | Front-end scripts that render the data-driven sections |
| `data/*.json` | **Editable content** (see below) |
| `data/schedule.json`, `data/schedule/` | **Generated** schedule data — do not hand-edit |
| `scripts/` | Node scripts: the schedule pipeline + image tools |
| `images/logos/optimized/<slug>.png` | School crests |
| `images/photos/` | Homepage hero photos |
| `images/sec-mark.svg`, `images/sec-logo.svg` | Brand marks |
| `.github/workflows/schedule.yml` | The 3-hour schedule auto-rebuild |
| `admin/` | Decap CMS config (staged, not yet activated) |

> **Note:** many CSS classes and JS selectors use an `njac-` prefix inherited from
> the original template (e.g. `.njac-today`). They are load-bearing — **do not rename
> them.** Only the *display text* was rebranded to SEC.

## Editing content (the common tasks)

- **Hero photo:** drop a JPG in `images/photos/`, add an entry to `data/slides.json`.
- **SEC Vision video:** add `{ "id": "<youtube-id>", "title": "…", "sport": "…" }` to
  `data/videos.json`. The first entry is the large feature.
- **Standings — turn a sport on for its season:** in `data/standings.json`, rename that
  sport's `"pendingSlug"` to `"slug"`.
- **Announcement pop-up:** in `data/announcement.json`, set `"active": true`, write the
  message, and change `"id"` to something new so returning visitors see it.
- **Athletic directors:** fill the `ad`/`email`/`phone` fields in `data/directory.json`.
- **Schools:** `data/schools.json` (name, slug, ArbiterLive schedule URL).
- **All-Conference:** add one entry per honoree to `selections` in
  `data/all-conference.json` — `year` (school year, e.g. `2026-27`), `season`, `sport`,
  `division` (e.g. `American`), `team` (`First Team`, `Second Team`, `Honorable Mention`),
  `name`, `school`. Use the school's full name from `data/directory.json` so its crest
  shows. Names and schools only — no grades, photos or contact details. A new sport
  appears on its own in the **All-Conference** menu dropdown (A–Z) and gets its own page
  at `all-conference.html?sport=<sport-name>`, e.g. `?sport=boys-soccer` — nothing else to edit.

## Schedule pipeline (automatic)

40 schools are on **ArbiterLive** (each entity ID lives in `scripts/arbiter-schools.json`).
Newark School of Global Studies and West Caldwell Tech are on **DigitalSports** (`DS_SCHOOLS`
in `scripts/build-schedule.js`). American History High School has no online schedule yet;
its games still appear wherever an opponent lists them.

- Full rebuild: `node scripts/build-schedule.js` → writes `data/schedule.json`
- Split for the site: `node scripts/split-schedule.js` → writes `data/schedule/`
  month files (this is what the calendar actually loads)

The schedule scripts use **Node built-ins only** — no `npm install` required.
`.github/workflows/schedule.yml` runs both every 3 hours and commits the result.
For that commit to succeed, the repo's **Settings → Actions → General → Workflow
permissions** must be set to **"Read and write."**

## Social wall (Facebook + Instagram)

`scripts/build-social.js` pulls the newest posts from the conference's Facebook Page and
its linked Instagram into `data/social.json`. It runs inside every schedule rebuild, and
on demand from **Actions → Refresh social posts → Run workflow**.

It uses one secret, **`META_PAGE_TOKEN`** (repo **Settings → Secrets and variables →
Actions**): a Facebook **Page** access token for the SEC Page, made with Meta app
`1155662930231734`. Never put the token in the repo, a log or a chat.

**If a run goes red with "Social posts are not updating"**, the schedule still published,
but the social wall is frozen on its last posts. Meta saying it *"cannot call API for
app … on behalf of user …"*, or that the token is invalid or expired, means the token
needs replacing — usually after a Facebook password change, "log out of all sessions",
a security check on the account, the app being removed under Facebook **Settings →
Business Integrations**, or the account losing admin on the Page. To make a new one:

1. Log into Facebook as an SEC Page admin and clear any security prompts.
2. In [Graph API Explorer](https://developers.facebook.com/tools/explorer), pick app
   `1155662930231734` and generate a **User Token** with `pages_show_list`,
   `pages_read_engagement` and `instagram_basic`.
3. Click the ⓘ next to the token → **Open in Access Token Tool** → **Extend Access Token**.
4. Back in the Explorer, use that long-lived token to run `me/accounts` and copy the
   `access_token` listed for **Super Essex Conference**. A Page token made this way does
   not expire.
5. Paste it into the `META_PAGE_TOKEN` secret, then run **Refresh social posts**. Green
   means it's fixed.

## Visitor statistics

Google Analytics is loaded by `js/analytics.js`, which every public page includes in its `<head>`. The measurement ID lives only in that file. A new page needs `<script src="js/analytics.js" async></script>` before `</head>` and the Privacy link in its footer.

- Only visits to secconferencenj.com are counted. Previews, local copies, `admin/` and the login area are not.
- Google's advertising features are switched off, and `privacy.html` says so. Change one and update the other.
- To count a sponsor's views and clicks, add `data-sponsor="Name"` and `data-sponsor-slot="home-top"` (where it sits) to the sponsor's link.
- To leave your own visits out, use the button on `privacy.html` once in each browser you use.

## Deploy

- **Netlify**, connected to this repo's `main` branch.
  Build command: *(none)* · Publish directory: `.`
- **Domain:** secconferencenj.com — GoDaddy DNS pointed at Netlify
  (A `@` → `75.2.60.5`, CNAME `www` → the Netlify subdomain). SSL is automatic.

## Regenerating brand images (rare)

`scripts/build-brand-images.js` needs the `sharp` library — run `npm i sharp` first.
Not needed for normal operation.

## Handing this off

To transfer ownership, give the new maintainer:
1. Access to this **GitHub repo**,
2. The **Netlify** site, and
3. The **GoDaddy** domain.

That's everything — the site is entirely contained in this repository.

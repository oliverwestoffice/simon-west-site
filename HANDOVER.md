# simonwestfilms.com — handover guide

This is the website of film director Simon West. It is run by his son, Oliver West,
who sends change requests (text, YouTube links, screenshots, photos). Read this whole
file before making any change.

## How the site works

- **Everything is in one file: `index.html`.** There is no build step, no framework and
  no other page. CSS, HTML and JavaScript all live in that file.
- **Pictures live in `img/`.** Each file is named after the first 12 characters of the
  SHA-1 hash of its contents, e.g. `img/96bca1fa2bb1.jpg`. Keep that naming for new
  pictures so names never clash.
- **Publishing is automatic.** The site is hosted on GitHub Pages from the `main` branch,
  root folder. Any commit pushed to `main` is live on https://simonwestfilms.com within
  about a minute. There is no staging site and no review step, so check your change
  before pushing.
- **Undoing:** every version is in the Git history. To undo a bad change, revert that commit.

## Never touch

- **`CNAME`** — it contains `simonwestfilms.com` and keeps the domain connected.
  Deleting or editing it takes the site off its domain.
- **`.nojekyll`** — tells GitHub Pages to serve the files as they are.
- **The domain settings at GoDaddy** (DNS for simonwestfilms.com): four A records for `@`
  (185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153) and a CNAME
  `www` → `oliverwestoffice.github.io`. These must stay as they are.
- **GitHub Pages settings** (repo Settings → Pages): source `main` / root, custom domain
  `simonwestfilms.com`, Enforce HTTPS on.

## Page structure

The menu order is FILMS · MUSIC VIDEOS · COMMERCIALS · TV · REEL · BTS · CONTACT.
Each page is a `<section class="page" id="...">` in `index.html`:

| Page | Section id | What it holds |
|---|---|---|
| Films | `films` | Poster grid in worldwide box-office order (Fortitude first as "Coming Soon", Skyfire last), then the box-office totals. Clicking a poster opens the film page. |
| TV | `tv` | "MADE FOR" row of network logos (CBS, FOX, NBC, Prime Video), then five show posters. |
| Music Videos | `music-videos` | Three video tiles and a views total. |
| Commercials | `commercials` | Grid of commercial tiles (see below). |
| Reel | `reel` | Plays YouTube video `km4ZTweDNJk` (set by `data-yt` on `.reel`). |
| BTS | `bts` | Behind-the-scenes photos, built from the `BTS` list in the script. |
| Contact | `contact` | Three cards, left to right: Manager (MGMT Entertainment), Talent Agency (Independent Artist Group), Industry Inquiries (Robert Leader); then the unsolicited submissions policy. There is deliberately **no contact form**. |

## Film and TV pages (`FILMS` and `CAST_IMG`)

Clicking any poster (film or TV) opens one shared detail page filled from data in the
script near the bottom of `index.html`:

- `var FILMS={...}` — one entry per film or show, keyed by its exact title (it must match
  the poster's `data-film="..."`). Fields:
  - `year`, `role` (`"Director"`, `"Executive Producer"` or `"TV"`), `bo` (box office, or `null`)
  - `cast` — list of actor names, in billing order
  - `net` — studio or network shown in brackets next to the title, e.g. `"Paramount"`.
    Only big studio films have one.
  - `trailer` — YouTube video id for the **TRAILER** button next to the title
  - TV only: `kicker` and `meta` (the lines above and below the title)
- `var CAST_IMG={...}` — actor photos, keyed by a slug of the actor's name: lowercase,
  accents removed, spaces → hyphens (e.g. `"Jordi Mollà"` → `"jordi-molla"`). Value is the
  picture path, e.g. `"img/71798a883852.jpg"`. An actor with no entry shows without a photo.

`FILMS` is a single line of JSON. The safest way to edit it is to parse it, change it and
write it back (for example with a short script), rather than editing the text by hand.

### Common film tasks
- **Change cast order / add an actor:** edit that film's `cast` list. To add their photo,
  save the photo to `img/<sha1-12>.jpg` (portrait crop, about 600 px wide) and add the slug
  to `CAST_IMG`.
- **Change a trailer:** set `trailer` to the new YouTube id. Before using a video, check
  it allows embedding: `https://www.youtube.com/oembed?format=json&url=https://www.youtube.com/watch?v=ID`
  must return 200 (401 means embedding is turned off).
- **Change a poster:** replace the `src` in that film's `<img class="real">` in the grid;
  the detail page reuses the same picture.

## Commercial and music video tiles

Each tile is one line inside `<div class="grid">`:

```html
<div class="clip" data-yt="YOUTUBE_ID" style="--c1:#3f8a3a;--c2:#0b2109;background-image:linear-gradient(0deg,rgba(0,0,0,.8),rgba(0,0,0,0) 55%),url(img/FILE.jpg);background-size:cover;background-position:center"><div class="play corner">&#9654;</div><div class="meta"><div class="who">Brand</div><div class="what">Title</div></div></div>
```

- `data-yt` makes the tile play that YouTube video in the pop-up player. A tile with no
  video has no `data-yt` and **no** `<div class="play corner">` (otherwise it looks broken).
- `who` = brand (top line), `what` = title (big line). Optional third line for awards:
  `<div class="yr">Clio Award</div>`.
- Pictures are frames from the ad itself. When given a screenshot, crop away black bars,
  YouTube's title, play bar, buttons and any TV-channel logo, then save to `img/`.
  `background-position` (e.g. `center 30%`) moves the framing up or down.
- No picture yet: use a radial gradient instead of the `url(...)`, e.g.
  `background-image:radial-gradient(circle at 30% 20%,var(--c1),var(--c2) 75%)`.
- **Commercials order:** top row is Budweiser "Alligator", Orange, Ford "Quality Care";
  then Levi's "Zippers Freeze"; then the rest roughly from best to worst video quality;
  the logo-only tiles with no video (AT&T, Sprint, Miller Beer) always stay at the bottom.
- Known gaps: no video found yet for Levi's "Zippers Freeze", AT&T, Sprint or Miller Beer.
  Pepsi "Gnat" currently uses a Rolling Stones logo instead of a frame from the ad.

## BTS photos

`var BTS=[...]` in the script lists every photo as
`{"film": "Con Air", "cap": "", "img": "img/FILE.jpg"}`. Photos are grouped by film in
box-office order. Add new ones to the right film's group.

## Phone layout

Below 700 px wide, the logo sits centred at the top and the menu wraps onto two lines
underneath. Check any layout change at phone width (about 390 px) as well as desktop.

## Before you push

1. Open `index.html` in a browser (or serve the folder with any static server) and check the page you changed, on desktop and phone width.
2. Make sure nothing else changed by accident (`git diff`).
3. Commit with a short message saying what changed, push to `main`, then check the live site.

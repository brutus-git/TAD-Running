# Vienna Marathon training site

Three pages for Tim's build to the Vienna City Marathon (April 18, 2027), published with GitHub Pages at **https://run.tdubois.com**.
All read the same `data.json`, so one refresh updates them all.

- **`index.html`** — *The Road to Vienna*, the shareable story page at the site's main address (story, race board, race-day photos, headline numbers).
- **`TAD-Training-Dashboard-x6j9szpy.html`** — *Vienna Marathon Build*, the detailed personal dashboard (load, recovery, plan, questions for the coach). It isn't linked from the public page.
- **`TAD-Glass-Dashboard-k7m2qx9d.html`** — the same dashboard in a glass design. Also not linked.

## What's in this repo

| File | What it is |
|------|------------|
| `index.html` | The public story page. Its story text and race descriptions are written by hand; its numbers come from `data.json`. |
| `TAD-Training-Dashboard-x6j9szpy.html` | The personal dashboard: layout, styles, charts and the written commentary. |
| `TAD-Glass-Dashboard-k7m2qx9d.html` | Glass version of the personal dashboard (frosted panels, bridge countdown). Not linked from the public page. Holds no data of its own; see "Glass dashboard" below. |
| `Illness-Check-uk064es3.html` | *Morning illness check*, a gauge of early illness signs from overnight HRV and resting heart rate. Not linked from either page. |
| `illness-1mcyzk90.json` | The illness check's numbers: last night's score, band, per-metric values vs. 7-night baseline, and a 60-night score history. Only the illness check page reads it. |
| `scripts/illness_check.py` | Computes the illness check from Kailo's HRV and resting heart rate answers and rewrites its JSON. |
| `img/` | Race photos used on the story page and the glass dashboard (resized, metadata stripped). `gg-bridge-wide.jpg` is the glass dashboard's desktop background. |
| `data.json` | The numbers: runs, weekly mileage, fitness/fatigue, HRV, resting HR, sleep, PBs, marathon-projection trend (`proj`). All three pages read it when they open. |
| `.nojekyll` | An empty file that tells GitHub Pages to serve the page as-is. |
| `README.md` | This file. |

The page loads two things from the internet when it opens: Chart.js (for the charts) and Google Fonts.
Everything else comes from the two files in this repo. (Opening either page straight from your computer won't load `data.json` — browsers block that. It works on the GitHub Pages URL.)

## How the data gets updated

One scheduled Claude task, "Daily running refresh (illness check + dashboard)", runs at 9:13 AM and 8:13 PM Pacific.
It pulls from the Garmin Personal API first (through Tim's Mac, so the Mac must be awake), with Strava and Kailo as backups,
plus TrainingPeaks (via Chrome) and the TrainingPeaks calendar feed. It does two separate commits:

1. **Illness check:** runs `scripts/illness_check.py` and commits only `illness-1mcyzk90.json`.
2. **Dashboard refresh:** rewrites `data.json`, the dashboard's numbers and plan cards, and its written commentary (plan, load, recovery, races), and commits those.

A failure in one part doesn't block the other. GitHub Pages republishes about a minute after each push. Tim can also ask Claude for a refresh at any time.

### Glass dashboard

`TAD-Glass-Dashboard-k7m2qx9d.html` needs no edits during a refresh. Each time it opens, it reads:

- `data.json`: run, mileage, load, projection and recovery numbers
- `illness-1mcyzk90.json`: illness check band and advice
- `TAD-Training-Dashboard-x6j9szpy.html`: TrainingPeaks tiles and ramp rates, both week cards, fueling, races, questions for Chas, and the commentary

Rules for every refresh:

1. Keep writing plan, commentary and race changes to `TAD-Training-Dashboard-x6j9szpy.html` only. Don't copy them into the glass page or edit its HTML.
2. Keep that file's name, its section headings and these class names and ids: `fftile`, `ramp`, `week`, `days`, `wk-title`, `wk-sub`, `chip`, `done`, `csub`, `cnote`, `callout`, `stat`, `race-row` (with `up` for upcoming), `rd`, `rn`, `rx`, `rt`, `qcard`, `qt`, `qd`, `#fueling`, `#fuelNext`. Week headings start like "This week · Dec 28 – Jan 3" and include the planned miles ("~24.5 mi").
3. In the render test, load the glass page too: no page errors, and `#err` must stay hidden. If it shows, it names the sections it couldn't read.

### Adding a race

Add it in two places: the race board in `index.html` (with a `data-date`), and both the Races rows and the `RACES` list in `TAD-Training-Dashboard-x6j9szpy.html`. The glass dashboard picks it up from there.

### Morning illness check

Uses overnight HRV, resting heart rate and sleeping respiration (blood oxygen too, if Pulse Ox is turned on for sleep).
The page shows the data source from `method.source` in the JSON. The illness part never touches `data.json` or the other pages,
and the dashboard part leaves the illness files alone.

## One-time setup (GitHub Pages)

1. **Settings** → **Pages** (left sidebar).
2. Under **Build and deployment** → **Source**, choose **Deploy from a branch**.
3. Under **Branch**, pick `main` and `/ (root)`, then **Save**.
4. Wait 1–2 minutes. The site is live at https://run.tdubois.com (custom domain set via the `CNAME` file; domain verified in GitHub account settings; HTTPS enforced).

## Privacy note

On a free GitHub plan, Pages only works for **public** repos. That means anyone with the URL
can see the pages, and anyone can view the repo's files, including the HRV, resting heart rate and sleep data.
The dashboard has a `noindex` tag, so search engines are asked not to list it, but the page itself isn't private.

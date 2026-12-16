# Harvest Team: static site

A static demo of the Harvest Team website, built from the published preview
(revision `filerevision-01M903751GTJBD9D6QNW1353SW`, published 4 December 2026).
It is a working front end, not the live club system.

## What it is, and is not

- **Sample data only.** Every event, team, price, volunteer entry and history
  milestone is demo content compiled into `main.js`. Nothing here is connected
  to a database.
- **No backend.** Sign-in with a team code, equipment booking, volunteer
  sign-up and the officer control panel are inert in this build: they either do
  nothing or reset on reload. There is no Firebase project behind it.
- **Deep links do not work.** The app keeps its route in memory, so only the
  site root and in-page navigation work. Opening `/harvest/materials` (or any
  other path) directly returns 404; links copied from the navigation point at
  the site root.
- **Twelve item photos never existed** in the published preview. They ship here
  as neutral placeholder tiles with the item name, so nothing renders as a
  broken image.

## Files

| Path | What it is |
| --- | --- |
| `index.html` | Loader. Supplies `window.instinctFile` (the global the preview host used to provide), then loads the app. |
| `main.js` | The whole site: React app, all pages, sample content. Readable, not minified. |
| `main.css` | Original stylesheet, including the font faces. |
| `mauve.css` | Mauve theme pass, loaded after `main.css`. Overrides the palette only. |
| `assets/` | 29 site photos, 12 placeholder tiles, 13 font files, the logo mark. |
| `CONTENTS.md` | Inventory of the recovered build, and what it is missing compared with the source project. |

## Run it locally

Serve the folder as a web root, not from a subfolder of another site:

    python3 -m http.server 8000

Then open http://localhost:8000/.

It also works when served from a subfolder, which is how a GitHub Pages project
site is served (`https://<user>.github.io/<repo>/`), because every asset path is
relative.

## What it would take to be the real club site again

The Firebase backend (sign-in, OTP, booking, stock, the officer panel), a router
that reads the real URL so deep links and refresh work, and the real content
loaded from that backend. That is a rebuild, not a patch.

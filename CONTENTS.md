# Harvest Team site - recovered published build

Recovered on 16 December 2026 from the published preview link
(https://files.instinct.com/viwt2j468bj6, revision filerevision-01M903751GTJBD9D6QNW1353SW).
It is the built site exactly as it was published on 4 December 2026, not a source project.
The original source folder was lost when the build machine was reset, so these are the
files the preview server was serving, fetched byte for byte and saved under their
original paths.

## What is here

| Path | Bytes | What it is |
| --- | --- | --- |
| index.html | 298 | Plain loader I added so the folder runs outside the preview host. Loads ./main.js and ./main.css into #root. |
| index.published-instinct-wrapper.html | 28320 | The page the preview host actually served, unchanged. It carries the host's own loader and a signed content lease that has expired, so it will not run on its own. Kept for reference only. |
| main.js | 739602 | The whole site: React app, all pages (Home, Materials, Events, Teams, History, Volunteer), styles-in-JS, sample content. Readable, not minified. |
| main.css | 129748 | Stylesheet, with the font faces. |
| assets/*.jpg | 29 files, 1.77 MB | The site's photos (hero, court, materials, history, item pictures). 600x600 to 1200x800. |
| assets/*.woff2, .ttf, .otf | 13 files, 712 KB | Web fonts. |
| assets/6TFRIHGX.png | 41583 | The logo mark. |

## How to run it

Serve the folder as a web root, not from a subfolder (the bundle asks for `assets/...`):

    cd harvest-preview-build
    python3 -m http.server 8000

Then open http://localhost:8000/.

## What is missing compared with the source project

- No source code: the React/TypeScript pages, the components and the styles exist only as the compiled main.js and main.css.
- No build setup: no package.json, no Vite config, no lockfile, so the bundle cannot be rebuilt from here.
- No Firebase: no firebase.json, .firebaserc, Firestore rules, Storage rules, indexes, or Cloud Functions (the OTP code path, order handling, the control panel and every staff-only callable).
- No tests, no seed script, no STATE notes.
- No control panel in the build: the officer panel and sign-in lived in the newer live-data version, which is not part of this preview.
- No live data: every event, team, volunteer entry and price is sample content baked into main.js. The site has no backend here.

## Known gaps in this build

Twelve asset names in the bundle were already empty in the published preview (the server
answers 33 bytes, not an image): VKK7LLZP, VRX7YEGJ, VWTYHV7J, WGMMVOGM, WHEC26MU,
WS3NCFAW, XFT7MJQO, XZGRI4UD, Y242OAVI, YJDXLREK, YPTXERXM, YULMCWBY.
They render as empty picture boxes - the same empty boxes that were reported on the
Equipment page on 4 December.

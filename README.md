# daedalus productions

An infinite sliding lightbox of projects by daedalus productions: calendAI, Scrapify, status of ai, Washtag, NATO CUAS, Taro Teddy, Make a Change Homes and dmphotos.

Plain static HTML, no build step. Set in DM Sans.

## Edit

Projects live in the `PROJECTS` array near the bottom of `index.html`: name, url, a very short caption and a screenshot path. Leave `url` empty for a project that has not launched.

## Screenshots

`shots/` holds real screenshots. The Screenshots workflow refreshes the public sites (status of ai, with an 8-second clip of its animations; dmphotos and Washtag in dark mode; Make a Change Homes; NATO CUAS, fed a made-up data folder from `scripts/fake-cuas.mjs` and caught mid-replay on its Tracker page) every Monday; run it from the Actions tab to refresh now. calendAI (History page, dark mode) and Scrapify (dashboard) need sign-in, so their shots were taken from local copies of each app with a mock account and mock data, and the workflow leaves them alone. Taro Teddy (home page with the music panel open) also needs sign-in; its shot was taken by hand in Chrome with the student's name, classes and Spotify playlist owner swapped in the page only.

## Deploy

Live at https://daedalus.productions

Hosted on Cloudflare Pages (project `daedalusproductions`, Git-connected). Framework preset: None. No build command, output directory is the repo root. Every push to `main` redeploys to daedalus.productions.

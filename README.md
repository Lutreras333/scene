# Scene

A drop tracker I built for myself. I use it to keep up with fashion: it shows new pieces from the brands I follow, grouped by brand and by drop, with photos, prices, sizes and release times. It is a web app that can be added to the iPhone home screen, not an App Store app.

Live app: https://lutreras333.github.io/scene/

## How it works

There is no server and no database. A scheduled job writes JSON files and a static page reads them.

1. `fetch.py` is the collector. It uses only the Python standard library. For each shop brand in `brands.json` it reads the store's public `/products.json` list. A store that answers 401 or 423 is recorded as locked, which I treat as a sign that a drop is close. For news it reads the RSS feeds of Hypebeast, Highsnobiety and WWD, keeps stories whose title or tags name a tracked brand, and filters out celebrity and business stories by keyword.
2. `.github/workflows/update.yml` runs the collector on GitHub Actions, commits the JSON under `site/data/` back to this repository and deploys `site/` to GitHub Pages.
3. `site/` is the front end: plain HTML, CSS and JavaScript, no framework and no build step. `app.js` renders five tabs (Drops, News, Catalog, Saved, Alerts). Brand switches and saved pieces stay in the browser's `localStorage`.
4. `site/sw.js` is the service worker. It caches the app shell, answers from the network first with the cache as fallback, and shows a notification when a push message arrives.
5. `notify.py` is the push sender. It turns what the collector just found (new pieces, store locked, store reopened, drop date announced, release news) into web push messages for each subscribed phone. No phone is subscribed today, see below. It uses `pywebpush` and a VAPID key pair. The public key is in `site/config.js`. The private key is a repository secret and has never been committed.

`make_icons.py` draws the three app icons as PNG files without an image library.

## What works and what does not

Checked on 3 December 2026 against the committed data and the public Actions logs.

Works:

- 23 shop brands have answered on every run so far, either open with products or locked: Mutimer, Ktwo Studios, Berlinc, Ditch, Lox & Chain, Corteiz, Hellstar, Sp5der, Eric Emanuel, Trapstar, Cole Buxton, Represent, Madhappy, Warren Lotas, Protect LDN, Stüssy, Kith, Aimé Leon Dore, Fear of God, Amiri, Gallery Dept., Denim Tears and BAPE. Ditch and Lox & Chain were added on 30 November 2026. Drops shows the newest 80 pieces per store. Catalog holds the whole store by collection and is rebuilt four stores per run, so a catalog can be a few days old.
- Lock detection. Hellstar, Warren Lotas, Mutimer and Protect LDN each locked and reopened between 24 November and 1 December 2026, and the committed data shows it.
- Release news for any tracked brand that the three publishers write about. The data of 2 December 2026 held 21 stories.

Does not work yet:

- Push alerts reach no phone. The code is written end to end, but subscribing is manual and single user: the app shows an alert code and I have to paste it into a repository secret named `PUSH_SUBS`. That secret does not exist, so no phone is subscribed. All 29 runs up to 2 December log `phones=0`, and no notification has been sent from GitHub Actions.
- The schedule is slower than the cron line. The workflow asks for a run every 15 minutes. GitHub started it one to four times a day (25 scheduled runs from 23 November to 2 December 2026).
- 10 of the 29 runs failed: nine at the Pages deploy step, one on a rebase conflict while saving data. After a failed deploy the site keeps its previous version until the next good run.
- Rhude and Broken Planet are in `brands.json`, but their stores have returned an error on every run and have never shown a product.
- Supreme pieces are frozen. The collector does not read Supreme's own store. It reads weekly droplists from the SupremeCommunity fan site. That read has worked once, in a run outside GitHub Actions whose data was committed on 22 November 2026. It has not succeeded on GitHub Actions, so the pieces stop at the week of 19 November. Supreme release news is collected like any other brand's.
- Eight news-only brands have never matched a story: Balenciaga, Chrome Hearts, Arc'teryx, Rick Owens, Bottega Veneta, Prada, Dior and Maison Margiela. Saint Laurent, Tom Ford and Louis Vuitton have.
- The Kith catalog stops at the collector's cap of 60 pages (15,000 products), has no collections, and is a 14.5 MB file.
- There are no automated tests.

## Run it locally

```
python fetch.py
python -m http.server 8765 --directory site
```

`fetch.py` sends requests to every store in `brands.json`, to SupremeCommunity and to the news sites, then rewrites `site/data/`. The workflow runs it on Python 3.11. `notify.py` also needs `pywebpush` 2.0.3.

## Data and attribution

Scene is a personal, non-commercial tracker. It is not affiliated with, sponsored by or endorsed by any brand, store or publisher named here. Product data, text and images belong to the stores and publishers. No store or publisher image is stored in this repository. The app loads images from the stores' and publishers' servers (for Supreme, from SupremeCommunity's), and every piece and story links to its source page. The JSON under `site/data/` holds the collected listings (titles, prices, sizes, short descriptions, image links) and, for each story, the headline, a short summary and up to 16 photo links. The collector identifies itself in its User-Agent, pauses between requests, and stops reading a store's collections when the store answers 429.
